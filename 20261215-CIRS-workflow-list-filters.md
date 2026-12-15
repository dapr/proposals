# Searching and filtering workflow instances

* Author(s): Javier Aliaga
* State: Draft
* Updated: 2026-12-15

## Overview

This proposal affects the workflow engine in daprd, the actor state stores in components-contrib, the durabletask protos, the SDKs, the CLI and the docs.

It proposes the following:

- `ListInstances` filters workflow instances by runtime status, workflow name, created-time range, completed-time range and duration, one page at a time.
- The state store serves these filters from an index it keeps next to each instance's metadata row. For a filter on one attribute, a page reads about as many index entries as it returns, whatever the number of instances.
- Instances saved before the upgrade are added to the index by an automatic backfill in daprd.
- A preview feature flag, `WorkflowsListIndex`, gates the daprd side. The PostgreSQL v2 migration runs whatever the flag.

It follows the same line as `KeysLike`, the state store feature behind `ListInstanceIDs`: a basic filtering tool built into the state store, that works with no extra setup. It does not replace the event sink of dapr/proposals#77, which is more powerful but requires users to implement and run their own collector.

## Background

Dapr 1.19 added `ListInstanceIDs` (dapr/dapr#9729). It returns instance IDs only, with a page size and a continuation token. To find workflows by status or age, a client lists every ID and then reads the metadata of each instance. With tens of thousands of instances (60 to 70 thousand in one production deployment) this is slow and costly, and users query the state store directly instead (dapr/dapr#11100).

The use cases in dapr/dapr#11100:

- Operations: find workflows RUNNING for longer than N hours.
- Reporting: count workflows COMPLETED in a date range.
- Duration: workflows running for longer than N hours, and how long finished workflows took.

There are several ways to serve these filters, with very different costs at scale.

## Related Items

### Related proposals

- dapr/proposals#93: RPCs for workflow list and get history. The list RPC this builds on.
- dapr/proposals#77: event streaming, with a wider scope: lifecycle events for every API. The two are independent.

### Related issues and PRs

- dapr/dapr#11100: server-side status and created-time filters.
- dapr/durabletask-protobuf#66, dapr/durabletask-go#158 and #159, dapr/dapr#11233 and #11234: the filter messages and a summary of each instance in its metadata row.
- dapr/components-contrib#4826: `state.WorkflowLister` for in-memory, MongoDB and PostgreSQL v2.

## Expectations and alternatives

### In scope

- Filters: runtime status (one or more, combined with OR), workflow name (exact match), instance ID prefix, created-time range, completed-time range, minimum and maximum duration. Different filters combine with AND.
- Paging with a continuation token.
- State stores: in-memory, MongoDB and PostgreSQL v2 first.
- A backfill for instances saved before the upgrade or while the flag was off.

### Not in scope

- Filters on tags, custom status or input.
- A consistent snapshot. A list is not a snapshot, as with `ListInstanceIDs` today. An instance that changes status during a walk can be missed or returned twice.
- Counts and aggregations.

### Alternatives for the filters

Measured through daprd on 10,000 instances (about 320,000 rows), 1% RUNNING, time to get the first 100 matches:

| | Full walk (alternative 2) | Store index (proposed) |
|---|---|---|
| RUNNING, PostgreSQL | 10,000 rows read, 272 ms | 100 rows, 2.5 ms |
| RUNNING, MongoDB | 10,000 rows read, 330 ms | 100 rows, 1.3 ms |
| COMPLETED in a 1% created range, PostgreSQL | 10,000 rows, 247 ms | 99 rows, 4 ms |
| COMPLETED in a 1% created range, MongoDB | 10,000 rows, 330 ms | 99 rows, 12 ms |

| Option | How it works | Pros | Cons |
|---|---|---|---|
| 1. Client side (today) | List every ID, read each instance's metadata, filter in the client. | No change. | One call per instance. The cost users report in dapr/dapr#11100. |
| 2. Summary and full walk in daprd (dapr/dapr#11234) | Each save keeps a summary (status, times, name) in the metadata row. A filtered list reads every metadata row of the app and filters in daprd. | Works on every store with `KeysLike`. Small change. | A selective filter reads every instance: the cost grows with the total, not with the page. |
| 3. Index rows in daprd | Each save also writes an index row whose key holds the status and the times. A filtered list asks `KeysLike` for a key prefix. | Works on every store with `KeysLike`, with no contrib change. | One more row per instance, and a delete plus an insert on each status change. Time ranges only narrow by key prefix. Stores that page `KeysLike` by row ID can return an instance twice after a status change. |
| 4. Store index (proposed) | The store keeps the attributes next to the metadata row, in its own engine, and returns the matching keys through an optional interface, `state.WorkflowLister`. | A page reads about a page of index entries. Real time ranges. The write is in the same transaction as the row. | Each store implements it. A store without it cannot filter. A filter that combines a created range with more than one status, a completed range with a status, or two time ranges, reads the index entries of the whole range until the page is full. An instance ID prefix with other filters does not narrow the walk. An instance whose order attribute changes during a walk can be missed or returned twice. |

### Trade-offs of the proposal

- Each save of a workflow metadata row writes the attributes too: a row in a side table on PostgreSQL (eleven indexes), a field on MongoDB (eleven partial indexes). The two duration indexes hold only finished instances. An index on status then created time serves "instances in one status created before a time", such as RUNNING for longer than N hours.
- On PostgreSQL the foreign-key cascade makes the TTL cleanup slower. The index table exists whatever the flag, so this cost applies with the flag off too.
- With the flag on, `ListInstances` fails with FailedPrecondition on a store without `WorkflowLister`. `ListInstanceIDs` keeps working on every `KeysLike` store.
- MongoDB builds its indexes on the first list, and returns Unavailable until they exist. A build that fails for good, for example without the `createIndex` privilege, returns FailedPrecondition with the cause.
- The index holds the scope, name, status and times of each instance. Workflow payload encryption (dapr/dapr#11035) leaves these fields readable, and state store encryption never covered workflow state. If payload encryption ever seals the workflow name, the index must store a keyed hash of the name instead.
- A save whose attributes the store rejects does not update the index, and the save still succeeds. This happens with a malformed attribute, a name over 1024 bytes, or on PostgreSQL a name plus key over 2560 bytes. A new instance is then missing from every list the index serves, and is found only through `ListInstanceIDs`. An existing one keeps its previous attributes. daprd logs a name over the 1024-byte limit before the save. It cannot check the PostgreSQL limit.

## Implementation Details

### Design

Protos, in `orchestrator_service.proto` of durabletask-protobuf. They are the messages of dapr/durabletask-protobuf#66, plus the `name` filter (field 8):

```proto
service TaskHubSidecarService {
  // ...
  // Lists workflow instances with their summaries, filtered by the server.
  rpc ListInstances (ListInstancesRequest) returns (ListInstancesResponse);
}

// ListInstancesFilter selects the instances that ListInstances returns. An
// instance matches when it matches all the fields that are set. Each time
// range includes its "from" time and excludes its "to" time.
message ListInstancesFilter {
  google.protobuf.Timestamp createdTimeFrom = 1;
  google.protobuf.Timestamp createdTimeTo = 2;
  repeated OrchestrationStatus runtimeStatus = 3;
  google.protobuf.Timestamp completedTimeFrom = 4;
  google.protobuf.Timestamp completedTimeTo = 5;
  // The duration of a finished instance is its completed time minus its
  // created time; of an instance that has not finished, now minus its created
  // time. ContinueAsNew resets the created time, so the duration covers the
  // current generation only. A zero duration is the same as unset.
  // minDuration includes its bound, maxDuration excludes it. A duration bound
  // needs runtimeStatus set to statuses that are all finished (COMPLETED,
  // FAILED, TERMINATED, CANCELED), or all not finished.
  google.protobuf.Duration minDuration = 6;
  google.protobuf.Duration maxDuration = 7;
  // name, when set, matches the instances of this workflow name. A name that
  // is empty, over 1024 bytes or contains a NUL byte is rejected with
  // InvalidArgument.
  optional string name = 8;
}

message ListInstancesRequest {
  optional string continuationToken = 1;
  optional uint32 pageSize = 2;
  optional string instanceIdPrefix = 3;
  ListInstancesFilter filter = 4;
}

// WorkflowInstanceSummary has no inputs, outputs, custom status or failure
// details.
message WorkflowInstanceSummary {
  string instanceId = 1;
  string name = 2;
  OrchestrationStatus runtimeStatus = 3;
  google.protobuf.Timestamp createdTimestamp = 4;
  optional google.protobuf.Timestamp startedAt = 5;
  google.protobuf.Timestamp lastUpdatedTimestamp = 6;
  optional google.protobuf.Timestamp completedTimestamp = 7;
  optional string version = 8;
  string parentInstanceId = 9;
  optional string parentAppId = 10;
}

message ListInstancesResponse {
  repeated WorkflowInstanceSummary instances = 1;
  // continuationToken is null when there are no more pages. A page can have
  // fewer than pageSize instances while the token is not null.
  optional string continuationToken = 2;
  // incomplete is true until the backfill reaches COMPLETED: instances saved
  // before the upgrade may be missing from the list. It stays true while the
  // backfill is FAILED or suspended, until an operator recovers it. A client
  // that gets true on any page must restart the list once the backfill has
  // completed. false does not cover instances the backfill skipped for good,
  // nor rows saved with the flag off after it completed (see Backfill).
  bool incomplete = 3;
}
```

In `backend_service.proto`, `BackendWorkflowStateMetadata` gains `optional BackendWorkflowSummary summary = 8`: the name, status and times of the instance at its last save, so that a list does not read each history.

How it works:

- On each save of an instance's metadata row, daprd passes the instance's name, status and times to the state store, in the same transaction. The store keeps them in an index next to the row, with the duration of a finished instance (COMPLETED, FAILED, TERMINATED or CANCELED).
- A new optional state store interface, `state.WorkflowLister`, returns the keys that match a filter, one page at a time. daprd reads only those metadata rows, and checks each summary against the filter again, so a row that no longer matches after the index lookup is not returned.
- Only the workflow engine writes under an app's workflow keys, so no app can add instances to the list of another app. Those keys start with `<appID>||<workflow actor type>||`, and the state API rejects a key that contains `||`. The store also keeps attributes only for a key under the request's scope.
- The store request carries the instance ID prefix, matched literally (`_` and `%` are not wildcards). A request whose only filter is the prefix walks the key index, in key order, and lists only rows with attributes. With other filters, the store walks the index of those filters and checks the prefix, so a selective prefix does not make the walk shorter.
- A duration filter needs statuses that are all finished or all not finished; other requests are rejected with InvalidArgument. For instances that have not finished, the duration becomes a created-time bound, with now computed once on the first page and carried in the page token: `minDuration` d becomes a created time at or before now minus d, and `maxDuration` d a created time after now minus d. These bounds are intersected with any explicit created range.
- Pages are in ascending order: by created time when a created bound is set, or a duration bound on statuses that have not finished (oldest first, so longest running first); else by completed time when a completed bound is set; else by duration, for a duration bound on finished statuses; else by status; else by key. Ties are broken by key. An instance that changes during the walk can be out of this order, as a list is not a snapshot. Times have nanosecond precision.

### Backfill

Only rows saved with attributes are listed. After an upgrade no instance has them. Most have no summary either, so the summary must be derived from each instance's full history. A row saved with the flag off has a summary but no attributes.

| Option | Verdict |
|---|---|
| CLI reindex: `dapr workflow reindex --app-id <app>` calls a new alpha RPC that walks the instances. | Works, but the operator must know to run it, and it needs a new RPC and a CLI release. |
| An internal actor with a reminder. | Works, but operators get no status, pause or retry, and relaunching it means deleting its state from the store by hand. |
| Each workflow writes its attributes when it next activates. | Rejected: an idle workflow never activates, so stuck instances are never listed. |
| A scheduler job per app. | Rejected: jobs have no target inside daprd. |
| A store migration. | Rejected: the store cannot derive the summary. |
| An internal workflow per app (recommended). | daprd runs it in process, as it runs the built-in workflow schedules. It walks the app's instances page by page, and each page is an activity that loads every instance and saves it unchanged, inside that instance's workflow actor turn. That writes the summary and the attributes, never changes an instance's history and never recreates a purged instance. |

With the recommended option:

- It starts when a workflow worker connects to daprd, and again right after its instance ID is purged, only with `WorkflowsListIndex` on and a state store that implements `WorkflowLister`.
- Its instance ID is `dapr-internal-listindex-backfill` in every app, as instance IDs are scoped to the app. It is created with unique-ID enforcement, so each app has one backfill whatever the number of replicas. Its workflow name is `dapr.internal.listindex.backfill`. Creating a workflow with that name, or with an instance ID that starts with `dapr-internal-listindex-`, is rejected with InvalidArgument, as for workflow schedules. The check runs where the instance is created, so it also covers child and detached workflows. Only daprd starts it.
- The instance is its own done marker: once COMPLETED, it never starts again.
- Each page is retried a bounded number of times, so a single store error does not fail the run.
- Pages run one at a time, and a page saves its instances one at a time, so one run of the backfill holds at most one instance's turn at a time. After a restart, a redelivered page can overlap the earlier run of the same page for a short time. That is harmless, as each save happens inside the instance's turn and saves it unchanged. It rewrites the metadata row of each instance, never its history.
- An instance held in a stall is woken first, as deactivation does, so the page can take its turn.
- A FAILED backfill stays FAILED, and `ListInstances` keeps setting `incomplete`, until an operator purges its instance ID. daprd then starts it again. Nothing purges it automatically.
- It continues as new every few pages, so its history stays small.
- It has no list attributes, so it never shows in `ListInstances`. `ListInstanceIDs` skips its exact ID, so a cleanup loop that purges completed IDs does not restart it. Operators still reach it by its ID. The retention policy does not purge it.
- Operators use the existing workflow APIs on its ID. Get shows progress, suspend and resume pause it, terminate stops it, and purge starts it again. Suspend and terminate stop the next page; the page that is running finishes. Rerun is refused for its reserved ID, as for workflow schedules.
- An instance whose history cannot be read (it does not decode, or fails verification) is logged and skipped. The backfill loads it without the repair that a cold actor load makes on a verification failure, so its history stays unchanged. Other errors, such as a store timeout, fail the page activity, which retries. An instance whose attributes the store rejects is saved without them; daprd cannot see that. Both are missing from the list even after the backfill completes.
- Until the backfill completes, `ListInstances` sets `incomplete` in its response, so a client can tell an empty page from a list that is not ready. daprd checks the backfill before the index read of each page.

### Feature lifecycle outline

- Preview feature `WorkflowsListIndex`, off by default.
- Off: daprd sends no attributes, and `ListInstances` fails with FailedPrecondition, naming the flag. `ListInstanceIDs` keeps working. The PostgreSQL v2 index table is still created, empty, because contrib cannot see Dapr features.
- Rollback to an older daprd, or a daprd with the flag off during a rolling upgrade: a row it saves keeps the attributes of its last save with the flag on. Such a row can be listed with a stale status or times, or missed, until a daprd with the flag on saves it again. An instance that no daprd saves again stays stale.
- Every daprd of an app needs the same flag value.
- Flag on, then off, then on again: the completed backfill does not run again, so rows saved with the flag off stay stale or missing. Purging the backfill instance runs it again over every instance.
- There is no separate flag for the backfill. The index without the backfill would make `ListInstances` return fewer instances than exist, with no error. Suspend and terminate cover the need to hold the backfill.

### Acceptance Criteria

- For a filter on one attribute, a page reads about as many index entries as it returns, on MongoDB and PostgreSQL v2, at 10,000 and at 120,000 instances.
- The same holds for RUNNING instances created before a time, with 1% of instances RUNNING.
- After an upgrade with the flag on, once the backfill completes, every instance whose history can be read and whose attributes the store accepts appears in the list, including idle and stalled ones.
- The backfill resumes after a restart, never changes an instance's history, and runs once per app whatever the number of replicas.
- While the backfill runs over 120,000 instances, the p99 latency of starting a workflow rises by less than 20%.
- With the flag on, the p99 latency of saving a workflow rises by less than 10% compared to the flag off, on MongoDB and PostgreSQL v2, at 10,000 and at 120,000 instances.

## Completion Checklist

- durabletask-protobuf and durabletask-go: the filter messages, the `name` filter, the `incomplete` field and the instance summary (dapr/durabletask-protobuf#66, dapr/durabletask-go#158 and #159).
- components-contrib: `state.WorkflowLister` for in-memory, MongoDB and PostgreSQL v2 (dapr/components-contrib#4826), with the duration.
- dapr: the feature flag, the attribute writes, the list from the store, the backfill and the `incomplete` field.
- Tests: contract tests in contrib, conformance, integration tests in dapr.
- SDKs and CLI: the filters in every SDK and in `dapr workflow list`.
- Docs: the flag, the supported stores, the backfill and MongoDB readiness.
