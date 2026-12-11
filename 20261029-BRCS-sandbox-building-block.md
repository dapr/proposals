# Sandbox building block: isolated environments managed by Dapr actors

* Author(s): Xavier Geerinck
* State: Draft
* Discussion: [dapr/proposals#110](https://github.com/dapr/proposals/issues/110)
* Proof of concept: [XavierGeerinck/poc-dapr-sandbox](https://github.com/XavierGeerinck/poc-dapr-sandbox) (driver, benchmark, deploy scripts, raw results) and the Dapr branch [feat/sandbox-building-block](https://github.com/XavierGeerinck/dapr/tree/feat/sandbox-building-block)
* Updated: 2026-11-30
* Flags: B (building block), R (runtime), C (components), S (SDKs)

## Overview

Dapr gives each isolated environment a stable ID and manages its lifecycle through actors.
Providers supply the isolation.

MicroVMs are the main use, but the contract doesn't require one.

> Paths such as `results/…`, `bench/`, `deploy/` and `proposal/dapr-poc-patches/` refer to the [proof-of-concept repository](https://github.com/XavierGeerinck/poc-dapr-sandbox). Result summaries and charts are also in [`resources/20261029-BRCS-sandbox-building-block/`](resources/20261029-BRCS-sandbox-building-block/).

This proposal adds an alpha **Sandbox** building block to Dapr. A sandbox is an isolated
environment, usually a microVM, in which an app runs commands it does not trust.

**Status labels.** Part of this proposal is built and measured, and part is only designed. Each
feature carries one of four labels, so that planned work never reads as built:
- *measured*: built in the PoC and timed. The numbers are in
  [Acceptance Criteria](#acceptance-criteria).
- *built, not measured*: built in the PoC, with no benchmark behind it.
- *designed*: described in this proposal. Nothing of it is built.
- *open question*: not decided. The proposal says what has to be decided.

**Lifecycles and capabilities.** A sandbox has one of two lifecycles, and a component can ask for
optional capabilities:
- **Disposable.** The VM is discarded on delete or when idle. A **lease** lets a VM outlive its
  actor for a limited time. A sandbox with a lease is discarded on delete or when the lease ends,
  and the idle timeout doesn't apply to it. Without a lease, the VM is lost when its actor moves, as
  in the PoC.
- **Persistent.** The sandbox exists until an explicit delete. Deactivating its actor never
  deletes it.
- **Capabilities** are optional extras, such as outbound network, background jobs and leases. A
  component asks for the ones it needs, and its provider must support them.

The PoC has only the disposable lifecycle without leases. Leases, the persistent lifecycle and
the capabilities are *designed*. The [Design](#design) section describes them.

| Use case | Lifecycle | Capabilities | Status |
|---|---|---|---|
| Functions, short agent tasks | Disposable | None | *Measured* (warm pool, no leases) |
| GitHub runner | Disposable | Egress, jobs, leases | *Designed*, phase 1 |
| Dagger engine | Persistent | Egress, jobs, disk, endpoint | *Designed* in outline, phase 2 |
| Notebooks, long-lived agents | Persistent | Per-sandbox settings; disk (phase 2) or suspend (phase 3); egress if needed | *Designed* in outline, phases 2 and 3 |

In phase 1, the GitHub runner could use a separately hosted Dagger engine. Hosting the engine in a
sandbox would be phase 2.

**Phases.** The work comes in four phases, and each has its own gate (see
[Acceptance Criteria](#acceptance-criteria)). A later phase never holds up an earlier one. The
proposal gives the order and the gates, not dates.
- **Phase 0: move the PoC.** Move the PoC into [`dapr-sandbox`](https://github.com/dapr-sandbox) and
  keep it working. The move is *designed*. The PoC is *measured* for the workloads listed at the
  start of [Design](#design), and *built, not measured* for the rest, including the
  [instance ID fix](#known-limitations).
- **Phase 1: GitHub runner.** *Designed.* A leased disposable sandbox that outlives its actor,
  background jobs, outbound network under rules, and monitoring.
- **Phase 2: Dagger engine.** *Designed* in outline, with open questions. The persistent
  lifecycle, a disk with one writer at a time, and a private endpoint.
- **Phase 3: suspend and resume.** *Designed* in outline, with open questions. Saving and
  resuming memory and disk under the same sandbox ID.

**What it is, as built in the PoC**
- A sandbox ID is a Dapr actor ID. It belongs to an internal actor type that daprd hosts
  itself, the way it hosts workflow actors.
- The isolation comes from a **provider**. In the PoC that is a **driver**: a Dapr component
  behind a gRPC contract that does not depend on any one VMM.
- The first exec or session start for an unknown ID activates it. (That is the disposable
  lifecycle without a lease. A leased sandbox would be created explicitly.) The driver then does
  one of three things:
  - hands out a running VM from a warm pool (POOL);
  - restores one from a template snapshot (RESTORE);
  - boots one (BOOT).

**Areas affected**
- **Runtime (daprd):**
  - a new alpha API, `/v1.0-alpha1/sandboxes`, over HTTP and gRPC;
  - a new internal actor target;
  - a new component category, `sandbox`.
- **Components:** a new pluggable component contract, `dapr.proto.components.v1.Sandbox`. There
  is also a built-in `sandbox.process` driver without isolation, used for tests and as the
  reference implementation; it is opt-in (see [Inside daprd](#inside-daprd)).
- **SDKs:** new alpha client methods.
- **Docs:** a new building block page and component reference.

**What a proof of concept measured**
- **Setup.** The PoC is a `dapr/dapr` branch plus a microVM driver. It ran on Kubernetes: kind on
  a bare-metal Linux host with KVM.
- **Metric.** The time from the caller's sidecar receiving the request to it sending the
  response.
- **Result, for disposable sandboxes without leases only.** For a new sandbox ID served from the
  warm pool, the first command ran at:
  - p99 16.44 ms when requests came one after another (482 of 500 requests; the other 18
    found the pool empty and were served by a restore, see the caveats);
  - p99 11.36 ms at 20 new sandboxes per second per host pod (all 3600 from the pool).
- **Not covered.** Leases, jobs, egress and persistence don't exist in the PoC, so none of these
  numbers applies to them.
- **Routing.** Every request crossed pods, because the caller pod hosts no sandboxes.
- [Acceptance Criteria](#acceptance-criteria) has the details and the caveats.

## Background

**The problem**
- Developers who run untrusted code need one isolated environment per session. Examples: AI
  agents, function execution, notebooks.
- The environment must start fast, behave the same on a laptop and on Kubernetes, and not
  require a separate orchestration system.

**Two CI use cases** show why one lifecycle is not enough:
- **A GitHub Actions runner** (see GitHub's
  [self-hosted runner reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners))
  is disposable. It runs one job, and its sandbox is deleted afterwards, as for a function. But
  it needs outbound network, and its jobs can run for a long time. In the PoC, pool VMs have no
  network, are released when idle and are lost when their actor moves, so a long job doesn't fit.
- **A Dagger engine** is persistent. Dagger's
  [self-hosting guide](https://github.com/dagger/dagger/blob/main/docs/current_docs/self-hosting/index.mdx)
  says not to run engines on ephemeral machines, because each starts with an empty cache. The
  engine's disk must therefore outlive its VM.

**What exists today**
- **Kata Containers** gives each pod its own VM. A new sandbox is then a new pod, so it pays for
  pod scheduling and for a VM boot.
- **Dedicated sandbox products** solve the problem outside Dapr:
  - microsandbox;
  - Azure Container Apps dynamic sessions;
  - kubernetes-sigs/agent-sandbox.

**Why Dapr fits.** Dapr already solves the distributed part of the problem with virtual actors:
- **One owner per ID.** Placement assigns each actor ID to one host at a time. During a move or a
  network partition, an old instance may not yet know that it has been replaced.
- **Routing.** Every call for that ID goes to the pod that owns it. The lookup is local: the
  placement table is disseminated to each sidecar, so a call is one mTLS gRPC hop from the
  caller's sidecar to the owner's sidecar.
- **Turn-based concurrency.** Calls to one actor run one at a time.
- **Idle cleanup.** Idle actors are deactivated.
- **Internal actors.** Workflows show that daprd can host actor types itself, with no app in the
  loop. These are internal actor targets in `pkg/actors/targets`, registered from
  `pkg/runtime/wfengine/backends/actors/actors.go`.

A sandbox maps onto this directly: the sandbox is the actor, and its VM is the actor's state in
memory.

That holds for a disposable sandbox without a lease. Actors alone can't keep a VM when its actor
moves. So phase 1 would add leases (*designed*): a leased VM would outlive its actor, and a
record in the host app's actor state store would say where it runs. Components with neither leases
nor persistence would have no such record.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="resources/20261029-BRCS-sandbox-building-block/sandbox-management-plane-dark.svg">
  <img alt="Sketch of the management plane. Two app pods call sandboxes through their own daprd sidecars. Each call is one mTLS gRPC hop to the daprd of the sandbox-pool pod that owns the sandbox ID. In each host pod, daprd hosts the sandbox actors and talks to the microVM driver over a Unix socket, and the driver runs the microVMs and the warm pool. Placement and Sentry form the control plane. The live call is orange. The actor state store's lease records, host forwarding between host pods, and monitoring carry a Phase 1 tag, because they are only designed." src="resources/20261029-BRCS-sandbox-building-block/sandbox-management-plane.svg">
</picture>

*Sketch of the management plane. Parts tagged "Phase 1" are designed and not built. Everything
else is built in the PoC. The orange line is a live call. Names and counts are examples.
Inspired by [ate.dev](https://ate.dev/).*

How to read it:
- **A call.** An app calls its own daprd, passing the host app ID, `sandbox-pool`. That daprd
  finds the owner of the sandbox ID in its local copy of the placement table, and sends the call
  over one mTLS gRPC hop to the owner's daprd (see [Hosting model](#hosting-model)).
- **On the host pod.** daprd hosts one sandbox actor per sandbox ID, and asks the driver for a VM
  when an actor activates. The driver hands out a warm VM, or restores or boots one (see
  [Inside daprd](#inside-daprd)).
- **What phase 1 adds.** Lease records in the host app's actor state store, host forwarding when a
  leased VM's actor moves, and monitoring (see
  [Phase 1: leases and ownership](#phase-1-leases-and-ownership) and
  [Phase 1: monitoring](#phase-1-monitoring)). None of these is built.

## Related Items

### Related proposals

None filed for sandboxes. This proposal builds on two things that exist, and relates to one open
proposal:
- **Workflows' internal actor targets.** The sandbox target is modelled on them.
- **The binary store alpha API** (`/v1.0-alpha1/binarystore/{name}/{fileName}`). It is a
  candidate place to store snapshots for phase 3, suspend and resume. Where snapshots are
  stored is an *open question*.
- **[dapr/proposals#97](https://github.com/dapr/proposals/pull/97) (sticky actors).** It would
  make actor moves rarer, but this proposal does not depend on it: #97 is still open, and it
  deactivates sticky actors when a host's stream disconnects. A leased VM must survive a move
  either way.

### Related issues

- **dapr/dapr#9128 (multi-cluster).** A Dapr maintainer confirmed there that multi-cluster
  would need a shared scheduler, a flat network and a shared trust domain. Cross-cluster
  sandboxes are therefore future work here.
- **[dapr/dapr#10939](https://github.com/dapr/dapr/issues/10939) (v1.20.0 release planning).** It
  lists this proposal as under consideration, to start as a proof of concept in the Dapr sandbox and
  merge into the runtime only if it works. It asks an open question about languages: most microVMs
  are written in Rust, while the runtime and components are Go. It also says that the proposal needs
  "global workflow state". This design uses actor state for leased and persistent sandboxes, and no
  workflow state; what the plan means by "global workflow state" is an *open question*. This
  proposal makes no commitment to v1.20 or to any date.
- **[dapr/dapr-agents#939](https://github.com/dapr/dapr-agents/issues/939) (community follow-ups).**
  A comment there suggests Agent Substrate as one possible adapter for this building block, and the
  person who replied would like flexible support for different sandbox projects. See the
  alternatives below.
- **[dapr/proposals#110](https://github.com/dapr/proposals/issues/110)**, the discussion issue for this proposal.
- **An upstream issue for microsandbox** about a guest-kernel exec delay that the PoC found and
  worked around (see [Findings](#what-the-measurements-showed)). Drafted in
  [`proposal/microsandbox-issue.md`](https://github.com/XavierGeerinck/poc-dapr-sandbox/blob/main/proposal/microsandbox-issue.md); not filed yet.

## Expectations and alternatives

### In scope

Each phase has its own gate, and its work carries the status labels defined in the Overview.

- **Phase 0: move the PoC.** The PoC is *measured* for the workloads listed at the start of
  [Design](#design), and *built, not measured* for the rest, including the instance ID fix. The move
  is *designed*.
  - **The disposable lifecycle without leases** (functions, AI agents), built in the PoC.
  - **One API.** It covers one-shot exec, long-lived sessions, create with a sidecar-chosen ID,
    and delete.
  - **The driver contract.** It does not depend on a VMM, so other drivers can implement it.
  - **The move.** The PoC would go into `dapr-sandbox`, once its repository is ready. It must build
    and pass its tests there, the benchmark must still pass the existing gate, and the security
    review of the [cross-app access (ACL) change](#upstream-changes-in-the-poc-branch) must be
    finished. The [fix for repeated instance IDs](#known-limitations) must also pass the phase 0 ID
    tests.
- **Phase 1: GitHub runner** (*designed*).
  - **Leases.** A disposable VM that outlives its actor for a limited time, with a record, fencing
    (rejecting calls from a replaced owner) and forwarding to the VM's host.
  - **Jobs.** Background processes with status, output and cancel.
  - **Egress and security.** Outbound network denied unless a rule allows it; each leased
    sandbox bound to the app that created it; mTLS required.
  - **Monitoring.** Metrics, a paginated list and a Grafana dashboard.
  - **An example runner controller app,** outside Dapr.
  - **Driver contract changes**, with contract tests for each capability.
- **Phase 2: Dagger engine** (*designed* in outline).
  - **The persistent lifecycle,** with explicit create and delete and per-sandbox settings.
  - **Disk and endpoint capabilities.**
  - **A feasibility spike first,** because Dagger in microsandbox is untested.
- **Phase 3: suspend and resume** (*designed* in outline).
  - **The suspend capability,** which replaces the earlier save-and-restore idea. Where snapshots
    are stored is an *open question*.

[Lifecycles](#lifecycles) and [Capabilities](#capabilities) describe these in detail.

### Not in scope (future work)

**Not in the proposed product**
- A CI scheduler, GitHub webhooks or runner registration.
- Management of Dagger's cache.
- **Multi-cluster, or cross-cluster, sandboxes.** Placement and the scheduler are per cluster.
  dapr/dapr#9128 lists what multi-cluster would need.
- Live migration of VMs between hosts.
- Surviving the loss of a VM's host, in phase 1.

**Future work that no phase covers**
- **A Cloud Hypervisor driver for `/dev/mshv`**, which AKS Pod Sandboxing nodes use.
  libkrun and microsandbox do not support mshv; Cloud Hypervisor does.
- **Native Windows (WHP).** Pluggable components use Unix domain sockets, and Dapr's own tests
  skip them on Windows (`pkg/components/pluggable/grpc_test.go`). Windows developers can run
  the Linux setup inside WSL2 with nested virtualization, which provides `/dev/kvm`. The PoC
  did not test WSL2.
- **An unprivileged KVM device plugin.** It would replace the privileged driver container.
- **Capacity-aware placement.** Placement has no weights and no per-host actor limit (see
  [Known limitations](#known-limitations)).
- **Warm-pool refill tuning.** Refill throughput is the next bottleneck (see
  [Findings](#what-the-measurements-showed)).
- **Production hardening** that phase 1 doesn't cover:
  - a per-sandbox owner binding for unleased sandboxes, which is still needed before beta;
  - multi-tenancy policy.

### Alternatives considered

1. **An app on Dapr actors.** A regular app registers a sandbox actor type, implements the
   app-side actor contract, and drives the VMM.
   - **For:** it needs no runtime change.
   - **Against:**
     - The app sits in every call path, as an extra hop from the sidecar to the app. (This hop
       was not measured.)
     - Every team builds and operates its own.
     - It gets no component YAML, no first-class API and no SDK methods.
     - Each app would rebuild the pool, the readiness gating and the admission control
       described below.
2. **Kata Containers.** It gives strong isolation per pod, but a sandbox is then a pod:
   - creating one goes through the Kubernetes API, the scheduler and a VM boot;
   - there is no warm pool of running VMs to hand out by ID;
   - it isolates pods, so addressing, routing and cleanup of sandboxes still have to be built
     on top.

   Kata could serve as a node-level runtime under a driver, but it does not replace the
   addressing.
3. **kubernetes-sigs/agent-sandbox.** It is Kubernetes-native: custom resources and a
   controller, where each sandbox is a pod and isolation comes from the pod's runtime class.
   - It needs a cluster, so it does not give the same API on a laptop.
   - It does not use Dapr's addressing, mTLS identities or resiliency policies.
   - **It is also the first planned components-contrib provider** (*designed*, not built or
     published): `sandbox.agentsandbox`. Dapr would then keep the sandbox IDs, routing, access
     control and idle cleanup, and agent-sandbox would supply the isolated environment. It would
     start as core-only, without leases.
   - It is a different project from Agent Substrate (alternative 5).
4. **Azure Container Apps dynamic sessions.** A managed service with sessions keyed by an
   identifier and a pre-warmed pool. It is Azure-only and cannot run self-hosted or on another
   cluster.
5. **[Agent Substrate](https://github.com/agent-substrate/substrate).** It is a different project
   from kubernetes-sigs/agent-sandbox (alternative 3). It was raised in
   [dapr/dapr-agents#939](https://github.com/dapr/dapr-agents/issues/939).
   - **As an alternative:** choose it when you want its Kubernetes control plane directly. It
     doesn't give you Dapr's API, Dapr identities or self-hosted mode.
   - **As a provider** (*open question*, untested): a Substrate provider is possible, if Dapr keeps
     the sandbox ID, access control and idle policy, and Substrate keeps the physical placement and
     the snapshots, with Dapr storing a reference. Any such provider must answer how to run commands
     (its control API has no exec call), how to map release and delete without losing state, how to
     reject calls from replaced owners, and how to reconcile two idle policies. If Dapr couldn't
     keep its role, that would be a separate integration, not a provider.
   - This proposal doesn't ask for or plan a Substrate proof of concept, and no phase depends on
     one.
6. **[OpenSandbox](https://github.com/opensandbox-group/OpenSandbox), a sandbox runtime for AI
   agents.** Considered as the first provider, and dropped. Its lifecycle server duplicates what
   Dapr's actors already do. The part Dapr would need from it, warm pods plus an exec agent, is what
   agent-sandbox offers on its own, as Kubernetes custom resources with no extra server.
7. **Workflows-style internal actors in daprd. This is the proposal.** It reuses placement,
   routing, turn-based locking, idle deactivation and mTLS. Dapr keeps the sandbox ID, access
   control and idle policy for every provider. The new parts are:
   - one actor target;
   - one component category;
   - one API group;
   - later, as capabilities by phase: leases and jobs (phase 1), disk and endpoint (phase 2),
     suspend (phase 3).

### Trade-offs

**Trade-offs made**
- **Speed for durability.** A disposable sandbox without a lease keeps no state outside the VM, so
  the hot path has no state-store write. The cost: such a sandbox is lost when placement moves it
  (see [Lost sandboxes](#lost-sandboxes)). Phase 1's leases would be the answer for a job that must
  survive a move, and they have their own costs, below.
- **Generality for simplicity.** The template guarantees a warm disk and page cache only, not a
  running interpreter with libraries already imported (see
  [Known limitations](#known-limitations)).
- **Privileges.** On Kubernetes, the host deployment's driver container runs privileged until a
  KVM device plugin exists (see [Operational requirements](#operational-requirements)).
- **State-store calls on the leased path** (*designed*). A leased sandbox would have a record in
  the host app's actor state store, which must meet the state-store requirements in
  [Phase 1: leases and ownership](#phase-1-leases-and-ownership). Creating, renewing,
  taking over and deleting a sandbox would each write it. A component that enables leases would
  make every sandbox on it leased, so use a separate component when the lowest latency matters.
  A component with neither leases nor persistence would make no state-store calls per sandbox.
- **Host forwarding** (*designed*). When a VM lives beside one daprd and its actor moves, the
  new owner would forward provider calls to that daprd over an internal route. That is an extra
  hop, and a new route that needs a security review.
- **Waiting for the provider** (*designed*). Create and renew would return only after the
  provider confirms and the record is updated, so a lease operation waits on both the provider
  and the store. Deleting a leased sandbox would also wait for the provider.
- **Interface and test work moves later.** Phase 1 would be built in `dapr-sandbox`, on the PoC's
  gRPC contract, and would not wait for the provider work in components-contrib. So some
  interface and test work would move there later, and phase 1 would first be proven with a
  single microVM driver.

**Advantages**
- One API on a laptop (self-hosted) and on Kubernetes.
- Configured with component YAML.
- Untrusted code runs only on a known, isolated set of pods: the sandbox host deployment.

**Disadvantages**
- New surface in daprd.
- A pluggable driver per isolation technology.

## Implementation Details

### Design

**What is built, and what is planned**
- **The PoC.** The sections from [User-facing shape](#user-facing-shape) to
  [Operational requirements](#operational-requirements) describe the PoC (*built*), except where
  something is marked as proposed or as future work. They cover disposable sandboxes without
  leases.
- **What is *measured*.** The results cover only paths (a) to (d), `python3 -c 'print(1)'` on a
  new ID, and an import turn in a session on a new ID (see
  [Acceptance Criteria](#acceptance-criteria)). The rest of the PoC is *built, not measured*.
- **What is planned.** The sections from [Lifecycles](#lifecycles) up to
  [Known limitations](#known-limitations) describe what comes next. Each starts with its status.

#### User-facing shape

A sandbox component for disposable sandboxes without leases:

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: py-fast
spec:
  type: sandbox.microvm          # the pluggable driver registers as sandbox.microvm
  version: v1
  metadata:
  - name: image
    value: python:3.12-slim
  - name: setup                  # runs once in the template VM, before the snapshot
    value: mount -o remount,favordynmods /sys/fs/cgroup
  - name: warmPoolSize
    value: "8"
  - name: refillConcurrency
    value: "4"
  - name: maxSandboxesPerHost
    value: "32"
  - name: memoryMiB
    value: "512"
scopes:
- sandbox-pool                   # only the host deployment loads it
```

Component metadata parsed by daprd (`pkg/components/sandbox/config.go`):

| Key | Default | Meaning |
|---|---|---|
| `image` | required | OCI image of the sandbox |
| `cpus` | `1` | vCPUs per VM |
| `memoryMiB` | `512` | memory per VM |
| `setup` | empty | shell command (`sh -c`) run once in the template VM before the snapshot; with `template: none`, run in every VM |
| `template` | `snapshot` | `snapshot`: pool VMs are restores of one template snapshot. `none`: every VM boots from the image. |
| `warmPoolSize` | `4` | running VMs kept ready per host |
| `refillConcurrency` | `2` | pool refills that run in parallel |
| `maxSandboxesPerHost` | `32` | admission limit per host; activation beyond it fails fast |
| `idleTimeout` | `5m` | a sandbox with no calls for this long is released |

daprd rejects a component with `cpus` or `memoryMiB` of 0, or an `idleTimeout` that is not
positive.

The PoC's microVM driver adds one key of its own: `warmupCommand`. It is off by default (see
[Findings](#what-the-measurements-showed)).

Different environments are different components. A dependency can come from three places:
1. **The image.** Built with a normal Dockerfile.
2. **The template snapshot.** `setup` runs once, before the snapshot.
3. **Runtime installs by the sandbox itself.** In the PoC they are lost on deactivation.

#### API (alpha)

HTTP routes, all under `/v1.0-alpha1/sandboxes`:

| Method and route | gRPC (`dapr.proto.runtime.v1.Dapr`) | What it does |
|---|---|---|
| `POST /{component}` | `SandboxCreateAlpha1` | Creates a sandbox with an ID chosen by the sidecar and returns the ID. If the host is full, it retries with a fresh ID, up to 5 attempts. |
| `POST /{component}/{sandboxId}/exec` | `SandboxExecAlpha1` | Runs a one-shot command. The first call for an unknown ID activates it. |
| `DELETE /{component}/{sandboxId}` | `SandboxDeleteAlpha1` | Releases the sandbox. Idempotent. It does not wait for a running command: that command ends, and its caller gets 410 `ERR_SANDBOX_LOST`. An exec or session start that had not started yet (queued for the turn, or still acquiring) can run on a fresh sandbox under the same ID, unless it carries `expectedActivation`. |
| `POST /{component}/{sandboxId}/sessions` | `SandboxSessionStartAlpha1` | Starts a long-lived process and returns a session ID. |
| `POST /{component}/{sandboxId}/sessions/{sessionId}` | `SandboxSessionSendAlpha1` | Writes input to the session, then reads output until a marker (`until`), the process exits, or `timeoutMs` passes. |
| `DELETE /{component}/{sandboxId}/sessions/{sessionId}` | `SandboxSessionCloseAlpha1` | Closes the session. |

**Requests**
- **Exec fields:** `command`, `args`, `env`, `cwd`, `stdin` and `timeoutMs`.
- **Target app ID:** it defaults to the caller's own app ID.
  - **HTTP:** the `dapr-app-id` header or `appId` in the body; the header wins when both are
    set.
  - **gRPC:** the `app_id` field. The header is HTTP-only.
- **`expectedActivation`:** exec, session start and session send take it optionally (see
  [Lost sandboxes](#lost-sandboxes)). Session close and delete do not.

**Responses**
- **Fields:** `stdout`, `stderr`, `exitCode`, `truncated` and `timedOut`.
- **Activation token:** `activation`.
- **Timing:** `timing` (`totalUs`, `hostUs`, `activateUs`, `execUs`, `acquirePath`). The
  benchmark reads this, and it lets any caller see where the time went.

Errors:

| HTTP | gRPC | `errorCode` | Meaning |
|---|---|---|---|
| 400 | InvalidArgument | `ERR_SANDBOX_NOT_FOUND` | no such sandbox component |
| 400 | InvalidArgument | `ERR_SANDBOX_INVALID_REQUEST` | bad request, for example an unknown session |
| 410 | FailedPrecondition | `ERR_SANDBOX_LOST` | the sandbox was found to be lost, or was deleted, during the call, or `expectedActivation` is stale |
| 429 | ResourceExhausted | `ERR_SANDBOX_HOST_FULL` | no host can take it now: no host is ready for this sandbox type, the host app ID is unknown, the host is at capacity, or its driver is unavailable or gave no sandbox in time when a VM is needed. Retry later. |
| 500 | Internal | `ERR_SANDBOX_EXEC` | the driver failed (the message carries the first line of the driver's error, shortened), or the call was interrupted by actor rebalancing and the command may have partly run |

#### Hosting model

Dapr only lets an app host the internal actor types it owns, `dapr.internal.<namespace>.<appID>.*`.
So each sandbox component becomes the actor type
**`dapr.internal.<namespace>.<hostAppID>.sandbox.<component>`** on the app that loads it.

- **Kubernetes:** sandboxes run in a dedicated host deployment, for example app ID
  `sandbox-pool`.
  - Only those pods load the sandbox component (component `scopes`).
  - Only those pods get `/dev/kvm` and the driver container.
  - Any other app in the namespace calls them through its own sidecar, passing the target app
    ID. This works like calling actors that another app hosts.
- **Self-hosted (local development):** one daprd both hosts and calls, and the target app ID
  defaults to itself.
- **Callers need no actor state store.** Only the host app needs one, because hosting actors
  requires it.

#### Inside daprd

1. **Component category `sandbox`.** It is loaded like the other categories. A pluggable
   component registers as `sandbox.<name>`, and daprd finds it in the components socket
   folder.
2. **Driver contract** `dapr/proto/components/v1/sandbox.proto`, service `Sandbox`:

   | RPC | Purpose |
   |---|---|
   | `Init`, `Features`, `Ping` | the usual component lifecycle |
   | `Ready` | template and warm pool are ready |
   | `Acquire` | claim from the pool, restore or boot. It returns the instance ID and the path: `POOL`, `RESTORE` or `BOOT`. `RESOURCE_EXHAUSTED` when full. |
   | `Exec` | one-shot command |
   | `SessionStart`, `SessionSend`, `SessionClose` | long-lived processes |
   | `Release` | returns at once; the driver tears the VM down in the background |
   | `Reconcile` | the live instance IDs, so the driver can reap VMs daprd no longer owns |

   No VMM type appears in the contract.

   **Open items in the contract** (future work):
   - **Streaming exec output.** `Exec` is unary, so the PoC measures time to completion, not
     time to the first byte of output. The benchmark runs `echo ok`, so the response follows
     its output directly.
   - **A component close or remove RPC**, so that a driver learns that a component went away.
     Today the PoC's driver keeps a removed component's warm pool, across driver restarts,
     until its state file is deleted.
   - **A capacity and stats RPC.** Phase 1 proposes one (see
     [Proposed driver contract changes](#proposed-driver-contract-changes)).
3. **Internal actor target** (`pkg/actors/targets/sandbox`), one actor type per sandbox
   component:
   - **Activation:** `Acquire` from the driver, bounded at 60 s. Past that bound, or when the
     driver is unavailable, the call answers 429 (retry later).
   - **`InvokeMethod`:** exec and session operations. A release does not wait for the running
     call's turn: it ends the running command at once (see the API table).
   - **Deactivation:** `Release`, asynchronously. Deactivation holds the per-type lock on the
     host, so a slow release would otherwise block new activations of that type.
4. **Readiness before placement** (`pkg/runtime/sandboxhost`). daprd registers the sandbox actor
   type with placement only after the driver's `Ready` reports that the template and the warm
   pool are ready. Until then, calls for that component answer 429 (retry later), whether they
   come from the host app itself or from another app.
   - **At first start,** no sandbox lands on a pod that is still building its pool.
   - **After a driver restart,** daprd does not check `Ready` again and the type stays
     registered. Until the restarted driver serves, an exec or session start without a token
     answers 429 (retry later) for a new ID routed to that pod. The sandboxes of the old
     driver process are lost, but a call to one doesn't always get 410 (see
     [Lost sandboxes](#lost-sandboxes)). Before the [instance ID fix](#known-limitations), it
     could even reach another sandbox's VM.
5. **Admission.** At `maxSandboxesPerHost`, `Acquire` fails fast with `RESOURCE_EXHAUSTED`, and
   the API answers 429. Callers rely on Dapr resiliency policies. Placement does not change.
6. **The built-in `sandbox.process` driver** (`pkg/components/sandbox/process`) runs commands as
   host processes, without isolation. It is for unit tests, integration tests and CI, and it is
   the reference implementation of the contract. It is opt-in twice:
   - it is not in stable builds, only in builds with the `allcomponents` or `sandbox_process`
     tag (not on Windows);
   - its Init fails unless the component sets the metadata `allowNoIsolation: "true"`.

#### Acquire paths, the warm pool and the template

**On startup, the driver prepares each component:**
1. it pulls the image;
2. it boots one VM;
3. it runs `setup`;
4. it takes a full snapshot of that VM as the template;
5. it fills the warm pool by restoring from the template;
6. it reports ready.

**Acquire paths**
- **POOL (path a).** A new ID takes a running VM from the pool, and the pool refills in the
  background.
- **RESTORE (path c).** When the pool is empty, activation restores from the template on demand.
- **BOOT (path d).** With `template: none`, every VM boots from the image.
- **Warm exec (path b).** An exec on an existing ID goes straight to its VM.

#### Lost sandboxes

This section describes the PoC, which has no leases. Dapr halts actors whenever placement changes
for them:
- the placement stream drops;
- the hash ring moves because a host pod joins or leaves, for example on scale-out, a rolling
  update or a failed health check.

**What that means for a sandbox**
- Its VM and sessions are gone, and the next exec or session start would silently get a fresh
  sandbox.
- The PoC does not try to keep VMs across a halt. It makes the loss visible instead, without
  adding a state write to the hot path.

**How the loss is made visible**
- Successful create, exec, session start and session send responses carry the sandbox's
  **activation token**, a new value per activation.
- A caller may send it back as `expectedActivation` on exec, session start and session send. The
  rules below cover calls that reach the actor and get their turn. They don't cover calls that are
  interrupted, or whose actor is removed by something else during the call.
- **The token doesn't match the current activation.** The call gets 410 `ERR_SANDBOX_LOST`, even
  if no VM has been recreated. The command doesn't run.
- **The actor has a VM, and the token matches or is absent.** An exec or session start gets 410 if
  the driver is unavailable or doesn't know the VM. That call removes the actor.
- **After that removal,** a later or queued exec or session start without the token can run in a
  fresh VM. If it can't get one, it fails, for example with 429 if the driver is still unavailable.
  Only sending the old token stops a call from running in a fresh VM.
- **The actor has no VM.** An exec or session start without a token gets 429 if the driver is
  unavailable. A token from an earlier response never matches here, so it gets 410: callers only
  get a token once its actor has a VM, and every new actor has a new token.
- **Session send and close** never acquire a VM. They get 400 `ERR_SANDBOX_INVALID_REQUEST` if the
  actor has no VM, or if the driver doesn't know the VM or session. The actor stays. A send whose
  token doesn't match still gets 410. Close doesn't take a token.
- **These unknown-VM rules need unique instance IDs.** Before the
  [instance ID fix](#known-limitations), an old ID could match another sandbox's VM after a driver
  restart, and `expectedActivation` couldn't catch that.
- **Outside these cases,** exec and session start without a token get the usual virtual-actor
  behaviour.

**Calls during a rebalance**
- While placement moves a sandbox type's hash ring, new calls for that type stall: the type is
  locked until the new table is in place.
- In-flight calls of that type get the drain timeout to finish: 2 s when the host app sets
  none. Then their placement claim is cancelled, which cancels the driver call, and the driver
  kills the command.
- Such a command never runs again. Its caller gets 500 `ERR_SANDBOX_EXEC` with "sandbox call
  interrupted by actor rebalancing: the command may have partly run", or 410
  `ERR_SANDBOX_LOST` if the sandbox was halted first.
- A call that was still waiting for its turn has not run, and Dapr retries it on the new host
  as usual. The rules above apply there.
- One edge case remains at-least-once: a remote host that ran the command but whose
  connection drops before the response arrives. See
  [`docs/poc-known-gaps.md`](https://github.com/XavierGeerinck/poc-dapr-sandbox/blob/main/docs/poc-known-gaps.md).

**PoC behaviour that phase 1 must handle**

A moved call is cancelled after the drain timeout (above), so a long job can't be one `Exec`
call. The facts below mean that it can't be a background process either.
[Phase 1: leases and ownership](#phase-1-leases-and-ownership) is designed around them.
- **Halting an actor releases its VM.** `HaltAll` and `HaltNonHosted` remove the actors and
  release their VMs in the background (`pkg/actors/targets/sandbox/factory.go`).
- **Only calls delay idle cleanup.** A call that is waiting or running keeps the sandbox, and the
  idle period starts again when each call ends. A background process doesn't count, so its VM is
  released once the idle timeout passes without a call.
- **After a daprd restart, `Reconcile` starts with an empty list.** daprd lists only the instances
  held by active actors. The contract lets a driver release everything that isn't listed. The
  PoC's microVM driver keeps an unlisted VM for 60 s after handing it out
  (`driver/src/pool.rs`).
- **Every `Init` replaces the pool.** In the PoC's microVM driver, `Init` destroys the component's
  old VMs, even when the configuration is unchanged (`driver/src/service.rs`). daprd calls `Init`
  when it starts, before any `Reconcile`. With this driver, `Init` therefore ends any VMs left
  from before the restart, so protecting them in `Reconcile` alone wouldn't be enough.
- **VMs are started detached,** whether they are booted or restored, so a VM doesn't end just
  because the driver process does.
  - On SIGTERM, the driver tries to destroy its VMs before it exits, and its shutdown wait is
    bounded. If it is killed, they may outlive it.
  - When it starts again, it destroys leftover VMs of each component it restores from its state
    files. For any other component, it does so at the next `Init`.
- **Instance IDs could repeat after a driver restart.** The driver now has a fix (*built, not
  measured*, see [Known limitations](#known-limitations)).

#### Full hosts

**Caller-chosen IDs.** Hashing pins an ID to one host. If that host is at
`maxSandboxesPerHost`, retrying the same ID keeps failing until capacity frees up.

**Sidecar-chosen IDs** (`POST /v1.0-alpha1/sandboxes/{component}`) avoid that:
- On a full host, the sidecar picks a new random ID, which most likely hashes to a different
  host.
- This needs no change to placement.
- It is the recommended way to get a fresh sandbox.

#### The microVM driver in the PoC

- **Language and transport.** Rust, serving the contract over a Unix socket as a pluggable
  component.
- **Backend.** libkrun through microsandbox 0.7.11: KVM on Linux, Hypervisor.framework on macOS
  (Apple silicon). microsandbox is one driver behind the contract, not part of the design.
- **Pool VMs.** Copy-on-write restores of the template snapshot, with no network access.
- **One driver process per daprd.** The driver's `Reconcile` releases every VM of a component
  that the calling daprd does not list, so two daprds sharing one driver (one socket folder)
  destroy each other's sandboxes.
- **Other drivers** (proposed, not built). Firecracker and Cloud Hypervisor drivers would
  implement the same contract.

#### Upstream changes in the PoC branch

**The branch.** `dapr/dapr` at `v1.19.0`, branch `feat/sandbox-building-block`, 27 patches in
[`proposal/dapr-poc-patches/`](https://github.com/XavierGeerinck/poc-dapr-sandbox/tree/main/proposal/dapr-poc-patches), also pushed as the branch [feat/sandbox-building-block](https://github.com/XavierGeerinck/dapr/tree/feat/sandbox-building-block). Patches 1–15 are the PoC as measured; patches 16–27
are the fix wave after the final review (see [Acceptance Criteria](#acceptance-criteria) for
what that means for the results).

| # | Patch |
|---|---|
| 1 | component contract and pluggable client |
| 2 | register the `sandbox` component category |
| 3 | built-in `sandbox.process` driver for tests |
| 4 | per-send session output cap and lifecycle tests |
| 5 | internal actor target backed by sandbox drivers |
| 6 | context-aware turn wait; review fixes |
| 7 | register sandbox actor types once drivers are ready |
| 8 | alpha runtime API (gRPC) |
| 9 | pass context errors through; review fixes |
| 10 | alpha HTTP API |
| 11 | treat an unavailable driver as lost; fail fast before ready |
| 12 | integration tests |
| 13 | lost only on `DAPR_SANDBOX_LOST`; review fixes |
| 14 | let other apps invoke hosted sandbox actors under mTLS |
| 15 | classify hosted sandbox types before workflow suffixes |
| 16 | move the sandbox actor-type helper to `pkg/components/sandbox` |
| 17 | make the no-isolation `sandbox.process` driver opt-in |
| 18 | release stops a running command; bound Acquire to 60 s |
| 19 | a driver unavailable on Acquire is retry later |
| 20 | never re-run a command cut short by a rebalance |
| 21 | name the causes in the 429 message |
| 22 | `ERR_SANDBOX_EXEC` carries the failure's message |
| 23 | reject a zero `idleTimeout`, `cpus` or `memoryMiB` |
| 24 | pluggable `Close` does not panic before Init |
| 25 | close a driver that failed to initialise |
| 26 | process driver `Reconcile` spares fresh instances |
| 27 | test cross-app sandbox calls under mTLS |

**One existing behaviour had to change: the cross-app fix (patches 14 and 15, commits f220cbd5d
and b0ce41dac).**
- **The problem.** In v1.19, `validateSameAppInternalActor` denies any call from another app ID
  to a `dapr.internal.*` actor under mTLS. That includes the sandbox host's own types, which
  exist precisely for other apps to call. The symptom: every cross-app exec on kind returned
  500 `ERR_SANDBOX_EXEC`.
- **What the patch admits.** Cross-app calls from the same namespace, only for this daprd's own
  sandbox actor prefix, `dapr.internal.<ns>.<appID>.sandbox.` followed by a non-empty
  component.
- **What stays as it was:**
  - reminders on these types stay same-app;
  - other namespaces are denied;
  - another app's sandbox types are denied;
  - workflow access policies still apply when loaded.
- **Ordering.** Patch 15 checks sandbox types before the workflow and activity suffix check, so
  a component name ending in `.workflow` cannot take the workflow path.
- **Tests.** Unit tests in `pkg/api/grpc/workflow_acl_test.go`, and an integration suite with
  Sentry identities, `daprd/sandbox/crossappmtls` (patch 27): a caller of the same namespace is
  allowed; callers from another namespace and calls to another app's sandbox type are denied.
  Without patches 14 and 15, its allowed cases fail: the direct actor call with PermissionDenied,
  the call through the sidecar as 500 `ERR_SANDBOX_EXEC` carrying that error.

#### Operational requirements

- **A larger body limit.** daprd needs `--max-body-size 16Mi` (on Kubernetes, the annotation
  `dapr.io/max-body-size: 16Mi`).
  - The driver caps each exec output stream at 4194304 bytes, and a response carries two:
    stdout and stderr.
  - daprd's default limit applies to its HTTP and gRPC servers and also to the pluggable
    component connection, so a capped exec (two streams plus framing) does not fit under it.
  - Over the limit, the client gets 429 instead of `truncated: true`. That mislabel is an open
    item.
- **A privileged driver container.** It needs this to open `/dev/kvm`.
  - An unprivileged container's device cgroup denies the device even when it is mounted, and
    kind has no KVM device plugin.
  - daprd and the caller pods are not privileged.
- **`singleProcessOOMKill: true` on the kubelet.** Without it, on cgroup v2 the kubelet sets
  `memory.oom.group=1` for the container. One OOM kill then takes the driver and every VM in
  the pod. The PoC sets it on the kind nodes, but no OOM kill was triggered live, so the
  behaviour under OOM was not exercised.
- **A postStart hook on the driver container.** It holds daprd back until the driver's socket
  exists, because daprd discovers pluggable components only when it starts.
  - This relies on daprd being a regular container.
  - `dapr.io/enable-native-sidecar` would break it: the injector then makes daprd a native
    sidecar, which starts before the driver.
- **An actor state store on the host app.** Callers need none.
- **macOS on Kubernetes is functional only.** kind on macOS runs in a Lima VM, under nested
  virtualization. It works, but its latency does not represent a real host (see
  [Acceptance Criteria](#acceptance-criteria)).

#### Lifecycles

**Status.** The disposable lifecycle without leases is the PoC: *measured* for the workloads
listed at the start of [Design](#design), *built, not measured* for the rest. Leases are
*designed* (phase 1). The persistent lifecycle is *designed* in outline only (phase 2).

A sandbox's **lifecycle** says what ends it. A **lease** lets a VM outlive its actor until an
expiry time, which the caller can extend by renewing the lease.

- **Disposable**
  - **Without a lease,** the VM is discarded on delete or when idle, and is lost when the actor
    moves, as in the PoC.
  - **With a lease,** the VM is discarded on delete or when the lease ends. The idle timeout
    doesn't apply to it.
- **Persistent.** The sandbox exists until an explicit delete. Deactivating its actor never
  deletes it. Its compute may stop and start, and what survives depends on its capabilities.

Phase 2 delivers the basic persistent lifecycle: explicit create and delete, plus per-sandbox
settings (image and resources). Phase 1 uses only the component's settings.

#### Capabilities

**Status: designed.** Nothing in this section is built, and the capabilities of phases 2 and 3
are designed in outline only. The present tense describes the plan, except for today's behaviour.

A **capability** is an optional feature that a component can require and a provider can support.
- **The component's metadata declares what it needs.** The proposed key is `capabilities`, for
  example `egress,jobs,leases`.
- **The provider reports what it supports** through `Features`.
- **Today, daprd doesn't read `Features` for sandboxes.** The RPC is in the contract, but daprd's
  Go interface for drivers (`pkg/components/sandbox/sandbox.go`) has no such method, so reading it
  is new work.
- **daprd refuses to load a component whose needs are not met.** The error names each missing
  capability.
- **A provider that reports nothing supports only the core,** which means none of the capabilities
  below.

| Capability | Adds | Phase |
|---|---|---|
| `egress` | Outbound network, denied unless allowed by rule | 1 |
| `jobs` | Background processes with status, output and cancel | 1 |
| `leases` | A disposable VM that outlives its actor for a limited time | 1 |
| `disk` | A disk that outlives the VM and has one writer at a time | 2 |
| `endpoint` | A private, authenticated address for a port in the sandbox | 2 |
| `suspend` | Saving and resuming memory and disk | 3 |

#### Phase 1: jobs

**Status: designed.** Nothing in this section is built, and no result covers it. The present tense
describes the plan.

A **job** is a process that the provider starts inside the VM. It isn't tied to one call, so it
keeps running between calls. **Record**, **owner** and **generation** are defined in
[Phase 1: leases and ownership](#phase-1-leases-and-ownership). There are four operations. Their
routes are proposed, and sit under `/v1.0-alpha1/sandboxes/{component}/{sandboxId}`:

| Operation | Proposed route | Behaviour |
|---|---|---|
| Start | `PUT /jobs/{jobId}` | Takes a `jobId` chosen by the caller and a command spec, including its stdin. Returns at once. It never creates a sandbox or changes its lease. The same `jobId` and spec return the same job. A different spec, or a second `jobId`, is a conflict (proposed error: 409 `ERR_SANDBOX_JOB_CONFLICT`). |
| Get | `GET /jobs/{jobId}` | Returns running, exited (with its exit code) or cancelled. |
| Read output | `GET /jobs/{jobId}/output` | Takes a byte offset, and returns a bounded chunk and the next offset. The provider keeps a bounded buffer, and the response says if older output was dropped. |
| Cancel | `POST /jobs/{jobId}/cancel` | Kills the process tree. Idempotent. An unknown `jobId` uses up the VM's one job ID and then reads as cancelled, so a delayed Start can't run it. If another ID is in use, cancelling an unknown one is a conflict and stores nothing. |

**Limits**
- **Only while the sandbox is leased.** In phase 1, a component that needs `jobs` therefore needs
  `leases` too.
- **One `jobId` per VM lifetime** in phase 1. A second one is a conflict, even after the first job
  ends.
- **`Exec` still works** while the job runs.

**Calls that don't wait for the actor's turn.** Lease renewal, Get, Read output, Cancel and delete
don't wait for the turn, so a long `Exec` can't block them. Whether Start waits is an *open
question* (see **Starting a job** under **Open questions** in
[Phase 1: leases and ownership](#phase-1-leases-and-ownership)).
- They are protected by the provider's checks (see **Fencing** in
  [Phase 1: leases and ownership](#phase-1-leases-and-ownership)) and the record's
  compare-and-swap. The provider applies each renewal and job call atomically.
- As in the PoC, a delete ends an `Exec` that the same owner is running, and its caller gets 410.

**The activation token is required.** Every job, lease, session and `Exec` call to a leased sandbox
must carry its activation token, and so must its delete. The token travels in `expectedActivation`,
which is optional in the PoC's exec, session start and session send. It is proposed as a new value
in the other calls. How GET and DELETE requests carry it is an *open question* (see **API details**
under **Open questions** in [Phase 1: leases and ownership](#phase-1-leases-and-ownership)).

**Safe retries.** Two rules work together to stop a retried Start from running a job twice:
1. While the VM can be used, the provider recognises a repeated `jobId`. It records the `jobId`
   before it starts the job. After a driver restart, an old VM can't be used, even if it is still
   running.
2. A retry with the old token never reaches another VM, because any new sandbox has a different
   token.

Neither rule is enough alone. The first covers only one VM while it can be used, and the second
can't tell two starts in the same VM apart.

**What a retry can return when the VM can't be used**
- **410 `ERR_SANDBOX_LOST`,** from an owner that has seen that the record is `releasing`,
  `released` or `lost`, has been removed, or now has a different token. That owner starts nothing
  and creates no sandbox.
- **The *unreachable* error,** while the record is `active` with a matching token (see **Unreachable
  is not lost** below). No sandbox is created, but the job may have started if only the reply was
  lost.

Unless the response says that the stop is confirmed, neither answer proves that the job has stopped,
or that it won't still start. An old owner may still be able to use the VM (see **What `lost`
means** below). Anything that tells callers that a job failed must allow for this.

**What "never runs twice" covers.** It covers only retries of Start with the same activation
token. Dapr can't stop a caller from creating a new sandbox and starting the job there.

**`Exec` isn't covered.** A retried `Exec` can run twice on a leased VM, because the token doesn't
change when the actor moves. Use a job when a retry must not run twice. An idempotency key for
`Exec` is an *open question*.

**Comparing specs.** The provider compares a keyed hash (a hash that can only be computed with a
secret key) of each spec. Neither the spec nor its secrets are stored in the actor state.

**When the job ends,** the VM stays until it is deleted or its deadline passes, so that the caller
can collect the result. The caller is expected to delete the sandbox afterwards.

#### Phase 1: leases and ownership

**Status: designed.** Nothing in this section is built, and no result covers it. The present tense
describes the plan. Some parts are an *open question*. They are listed under **Open questions**
below.

The aim is for a leased VM to keep running when its actor moves. Once a new owner's claim is
confirmed, the provider rejects late calls from older owners. Until then, it may still accept
them. An **owner** is one activation of the sandbox's actor, on one daprd. During a move or a
network partition, an old owner may not know that it has been replaced.

**Four values, which are not interchangeable**
- **Activation token:** identifies the VM. It stays the same when the actor moves but the VM
  survives, so `expectedActivation` keeps working. A new VM gets a new token.
- **Owner ID:** a new unique ID that each activation of the actor picks for itself.
- **Generation:** a number that puts owners in order. Every new activation that takes over a
  sandbox raises it, even on the same daprd.
- **Lease expiry:** how long the VM may live without a renewal.

**Two mechanisms**
- **Compare-and-swap:** an update or removal that succeeds only if the stored value hasn't changed
  since it was read. Here it compares the record's ETag, the store's version tag for it. Comparing
  ETags alone isn't enough (see **State stores** below).
- **Fencing:** rejecting calls from an owner that has been replaced, even if it doesn't know
  that.
  - **What calls carry.** `Acquire`, `Claim` and every call to a leased VM, including `Release`,
    carry the activation token, generation and owner ID.
  - **What the provider stores.** It keeps the generation and owner ID per instance and
    activation, for as long as the VM can be used. They aren't kept only in daprd's memory, so
    they survive a daprd restart.
  - **What it rejects:** a token that doesn't match the instance, an older generation, and the
    same generation from a different owner ID. Only `Claim` takes over with a newer generation.
    Repeating a `Claim` with the same generation and owner ID succeeds.
  - **When it checks.** Checking these values and accepting the call is one atomic step, ordered
    against `Claim`. A call accepted before a `Claim` may still be running after it, so a
    confirmed claim doesn't prove that the old owner's commands have stopped.
  - **What a replaced owner does.** When an owner learns that it was replaced (for example, from a
    write conflict or a rejected call), it stops accepting calls and deactivates without releasing
    the VM. If another owner wins a takeover, or the provider rejects a claim because of its
    generation or owner ID, the owner treats this as a sign that it may have been replaced, and
    stops in the same way. The only exception is a VM from a failed create, below. A conflict with
    its own update isn't a replacement. This narrows the gap before a confirmed claim, but can't
    close it. Reading the record before each call couldn't either, because the record can change
    after the read.

**The record.** Only leased and persistent sandboxes have one. It is in the host app's actor state
store. A component that enables neither leases nor persistence makes no state-store calls per
sandbox. The record holds:
- the sandbox ID, activation token, generation and owner ID;
- the creator's app ID and namespace;
- the instance ID and the **host locator**, which says where to reach the VM's host;
- the lease expiry;
- the sandbox's own maximum lifetime, as a duration, set when the record is created;
- a state: `acquiring`, `active`, `releasing`, `released` or `lost`;
- whether the VM's stop was confirmed. This is written with the final state (`released` or
  `lost`), and is "not confirmed" unless the provider confirmed the stop. A later confirmation
  may change it only to "confirmed", with a compare-and-swap.

The record never holds job specs, output or credentials.

**Writing the record**
- **The first write** is create-if-absent: it succeeds only if no record exists. Every later update,
  and removing the record, is a compare-and-swap on the record's ETag.
- **After an unclear write** (for example, a timeout), the owner reads the record again with a
  strong read. It continues only if the record has its owner ID and the state it meant to write. For
  a renewal, the record must also have the new expiry or a later one.
- **If the owner can't confirm the result,** it stops accepting calls for that sandbox and
  deactivates without releasing the VM. The one exception is a VM from a failed create, which it
  tries to release. The next activation marks an `acquiring` record `lost`. If the record is
  `active` or `releasing`, it takes over with a new owner ID and generation.
- **State stores.** A store can be used with leases only if it supports transactions, ETags,
  create-if-absent writes and strongly consistent reads, and if a confirmed write survives
  failover. Each supported store and its configuration is tested.
  - **Stale writes.** A delayed update or removal must fail if its record has since been removed,
    even if the ID has been used again. How this is guaranteed is an *open question*, below. ETag
    support alone isn't enough.
  - **Redis.** This comes from reading the code, not from a test. The
    [Redis store in components-contrib v1.19.0](https://github.com/dapr/components-contrib/blob/v1.19.0/state/redis/redis.go)
    accepts an update with an old ETag when the key is missing. A key created again can also get the
    same ETag. Its transactions ignore the first-write option, so they don't provide the supported
    create-if-absent write that leases need. Dapr's actor state path uses transactions. So as these
    work today, Redis can't be used with leases.
- **New work.** Dapr's actor state path has no create-if-absent option today, and its reads don't
  ask for strong consistency. Phase 1 has to add both, and some stores may need changes too.

**State changes**

| From | Event | To |
|---|---|---|
| none | Explicit create (create-if-absent) | `acquiring` |
| `acquiring` | `Acquire` succeeded and its result is saved | `active` |
| `acquiring` | `Acquire` failed or its outcome is unknown, its result can't be saved, or a new owner finds the record | `lost`, but only if that update is saved. An owner that holds a VM tries to release it. Any leftover VM ends at its deadline |
| `active` | A new owner takes over | Stays `active`. The new owner raises the generation, and needs a confirmed claim before it accepts calls |
| `active` | Delete | `releasing`, written before `Release` is called |
| `releasing` | The provider confirms that the VM is gone | `released` |
| `releasing` | A new owner finds the record | Stays `releasing`. The new owner raises the generation, claims, and finishes the release |
| `releasing` | The recorded expiry plus the margin has passed | `lost` |
| `active` | The VM is confirmed gone, or the recorded expiry plus the margin has passed | `lost` |
| `released` or `lost` | The retention time has passed, and the record is removed with a compare-and-swap | none |

Three parts of this table depend on an *open question* (see **Open questions** below):
- **Confirming that a VM is gone.** "Not found" is never proof. Until this is settled,
  `released` can't be reached with today's contract. A new owner also may not be able to claim
  or finish a release if the instance has already been removed.
- **Sandboxes without an active actor.** The design doesn't yet say what makes these changes,
  including removing the record, when no actor is active.
- **Delayed writes after a removal.** They must fail, but the design doesn't yet say how that is
  guaranteed.

**Rules for these states**
- **If an update to `lost` can't be saved,** the record stays as it is, and the next owner
  handles it.
- **`acquiring` never becomes `active` under a different owner.**
- **Delete** with the right token is idempotent while its record exists. After removal, the old
  token gets 410, as explained below. A delete resumes in `releasing` and succeeds in `released`. It
  is never reported as done before the provider confirms that the VM is gone, which depends on the
  first open question above. In `lost`, it gets 410.
- **All other calls** in `releasing`, `released` or `lost` get 410 `ERR_SANDBOX_LOST`.
- **These answers come only from an owner that has seen the state.** An old owner may not have,
  as explained next.
- **Whether the stop was confirmed.** For a sandbox in `lost`, the API returns this from the
  record, including in the 410 to a delete.

**What `lost` means.** Owners that have seen `lost` no longer use the sandbox. It doesn't prove
that the VM has stopped, or that every old owner was fenced.
- **The gap.** Suppose that a new owner's `Claim` never reaches the provider, and the new owner
  later marks the record `lost`. The provider still accepts the old owner. If the old owner
  hasn't learned that it was replaced, it may still use a live VM. It may even start the sandbox's
  job for the first time, after another owner reported `lost`. This stays possible until the
  provider confirms a newer claim, or the VM ends.
- **What always holds.** A retry with the same token never runs the job twice, and never reaches
  another VM.
- **A stronger rule** is an *open question*, below.

**Creating a leased sandbox**

Only an explicit create with a lease duration makes a leased sandbox. `Exec` and job calls never
do. The proposed route is `PUT /v1.0-alpha1/sandboxes/{component}/{sandboxId}`, with a
`leaseDuration`. The caller chooses the ID, so it can retry a create whose response it lost.

Every sandbox on a component with `leases` enabled is leased. Use a separate component without
leases when the lowest latency matters.

1. The owner writes an `acquiring` record with a new activation token, generation 1, its owner
   ID, the intended host and the maximum lifetime.
2. It calls `Acquire` on the intended host with the token, generation, owner ID, lease duration
   and maximum lifetime.
3. It writes the instance ID, host locator and expiry, and sets the state to `active`.
4. Only then does it return the token to the caller. No job can start before this.

**When create doesn't go to plan**
- **Retried create.** While the sandbox is `active`, the same creator gets the existing sandbox
  and its token back, but only from an owner that finished the create itself or has a confirmed
  claim. Otherwise, it gets *unreachable*. No other app gets the sandbox or its token.
- **Failed create.** The record becomes `lost` once that update is saved, as in the table. This
  happens even when the host was only full. A new owner never calls `Acquire` again for a record
  it finds in `acquiring`. Once the record is `lost`, retrying the same ID gets 410, so the
  caller creates a sandbox with a new ID.
- **The last write was saved, but the owner couldn't confirm it.** The record is `active`. The
  old owner tries to release the VM, but that release may arrive late or never. The next owner
  tries to claim the VM. No job can start before a create returns the token.
  - **If the claim is confirmed,** create can return the token, and jobs can start. The provider
    rejects a late release from the old owner.
  - **If the claim can't be confirmed,** calls, including a retried create, get *unreachable*
    until the record is `lost`.
- **No replacement while the record exists.** During that time, phase 1 never creates a replacement
  VM under the same ID, and the recorded expiry never permits one. This needs every host to keep
  `leases` enabled for the component. Turning them off is an *open question* (see **Turning leases
  on or off** under **Open questions** below).
- **How long records are kept.** A record in a final state (`released` or `lost`) is kept for a
  configurable time, which is at least the maximum lifetime in the record. The time counts from
  when the record enters that state. What removes the record when no actor is active is an *open
  question*.
- **After a record is removed,** even a delayed *create* can make a new sandbox with its ID and a
  new token. Its VM may overlap with an old VM left by a delayed `Acquire` or a stopped driver.
  Callers should never reuse IDs.
- **The old token after removal.** An owner that finds no record, or a record with a different
  token, answers 410 `ERR_SANDBOX_LOST` to any call with the old token, including a delete. The
  old token is never accepted for the new sandbox. An old owner that hasn't seen the removal might
  not give this 410.

**When an actor moves**
1. The old owner sees that the sandbox has a lease, and detaches without releasing the VM. This
   is only an optimisation. The old owner can't always be told that it was replaced (for example,
   during a partition), so safety must not depend on this step.
2. The new owner reads the record with a strong read. With one compare-and-swap, it raises the
   generation and writes its own owner ID. It then calls `Claim` on the instance's host with the
   same token and the new values.
3. The provider stores the new generation and owner ID **before** it replies. From then on, it
   rejects every state-changing call and every job read from the old owner.
4. The new owner accepts calls only once the host has confirmed the claim. This includes the
   calls that don't wait for the actor's turn.

These steps are for an `active` sandbox. The state table covers the other states.

In the diagram, "VM host" is the provider on the host where the VM runs. With a host-bound
provider (see below), the old owner in a first move is on the daprd beside the VM, and the new
owner reaches the provider through that daprd. The diagram leaves out that forwarding, the
placement service and the caller's sidecar. The brackets on calls to the VM host show the
activation token, generation and owner ID. Here, the token is T, and the owner IDs are A (old)
and B (new).

```mermaid
sequenceDiagram
    participant C as Caller
    participant O as Old owner (A)
    participant N as New owner (B)
    participant S as State store
    participant H as VM host

    C->>O: JobStart (token T, job J)
    O->>H: JobStart J [T, 1, A]
    H-->>O: Job J started
    O-->>C: Job J started
    Note over H: Job J runs.<br/>Stored: generation 1, owner A

    Note over C,H: Placement moves the actor, and the VM stays where it is
    Note over O: Detaches without releasing the VM.<br/>Safety doesn't depend on this step.

    N->>S: Read the record (strong read)
    S-->>N: Generation 1, owner A, and the ETag
    N->>S: Compare-and-swap to generation 2, owner B
    S-->>N: Updated
    N->>H: Claim [T, 2, B]
    Note over H: Stores generation 2, owner B,<br/>then replies
    H-->>N: Claim confirmed

    C->>N: JobGet (same token T, job J)
    N->>H: JobGet J [T, 2, B]
    H-->>N: Running
    N-->>C: Running

    O->>H: Late call [T, 1, A]
    H-->>O: Rejected, 1 is older than 2
```

**Reaching the VM** depends on where the provider runs it:
- **Host-bound,** like the PoC's microVM driver. The VM lives beside one daprd.
  - The new owner forwards its provider calls to that daprd over an internal route authenticated
    with mTLS. The route only serves the same host app and namespace, and can't be reached
    through the public API.
  - The host locator includes an ID that is unique to the host pod, so a reused address can't be
    mistaken for the old host.
- **Cluster-reachable.** Any owner can call the VM through its own provider. The same fencing
  checks apply, and must be enforced on the provider's side.

**Renewal and expiry**
- **Two limits, both proposed metadata keys.** The caller renews through the actor.
  `maxLeaseDuration` limits how far each renewal can extend the lease, not the total job time.
  `maxSandboxLifetime` limits the total lifetime. Each sandbox keeps the value that was set when
  its record was created. The provider receives that value in `Acquire` and enforces it.
- **The order of a renewal:**
  1. the provider confirms the new deadline;
  2. the record is updated;
  3. only then does the caller get a success.
- **Renewals only move a deadline later.** A failed or late renewal can't shorten the deadline or
  extend it past the sandbox's maximum lifetime. If the record update conflicts, the owner reads
  the record again. It retries only if the record still has its owner ID and is `active`, and it
  only ever moves the recorded expiry later.
- **The provider enforces the deadline** on its own clock, even when daprd is down. It may kill the
  VM late, by a documented margin, but never early. A stopped or frozen driver can't do this itself,
  as explained below. If VMs end with the driver, they may end early when it stops. Whether a
  restarted driver may end an old leased VM early is an *open question* (see **How VMs end on time
  when the driver stops** under **Open questions** below).
- **Token and fencing checks never compare clocks.** The recorded expiry is used only for reporting
  and cleanup. It never permits a replacement while the record exists, under the condition in **No
  replacement while the record exists** above. **After a record is removed** above says what can
  happen later.
- **When the deadline passes,** the provider kills the VM and any running job, within the margin.
  The record changes as in the state table. Once it is `lost`, owners that have seen this answer
  410 to calls with the old token.
- **If a renewal is confirmed but not recorded,** the VM can outlive the recorded expiry plus the
  margin. The sandbox may already be `lost` by then. That never permits a replacement while the
  record exists, under the same condition.
- **A stopped or frozen driver can't enforce a deadline.** The PoC starts VMs detached, so they may
  outlive the driver, and nothing would enforce their deadlines until it restarts. Phase 1 needs
  either VMs that end with the driver or a separate watchdog, and either one must also cover a
  frozen driver, so VMs that end only when the driver exits aren't enough. The phase 1 gate tests
  the result.

**`Init`,** for providers that support leases or persistence:
- **Unchanged configuration, while the driver keeps running:** it reattaches to the existing pool
  and leased VMs.
- **Changed configuration, with `leases` still enabled, while the driver keeps running:** new
  sandboxes use the new configuration. Leased VMs keep the old one until they end, and count towards
  `maxSandboxesPerHost`. Turning `leases` off is an *open question*, below.
- **After a driver restart,** it never reattaches leased VMs. They can't be claimed or used again.
  This doesn't depend on the configuration. Whether it may end them early is an *open question* (see
  **How VMs end on time when the driver stops** under **Open questions** below).

**`Reconcile`,** for providers that support leases or persistence:
- It covers only instances on the calling host.
- It never releases an instance with an unexpired lease while the driver keeps running, even if the
  caller doesn't list it. Whether a restarted driver may end an old leased VM early is an *open
  question* (see **How VMs end on time when the driver stops** under **Open questions** below). If
  daprd restarts while the driver keeps running, leased VMs survive until they are claimed again (or
  until their deadline).
- It never deletes a persistent sandbox. Only an explicit delete ends one.
- Removing a component stops new sandboxes but honours existing leases. Two things are an *open
  question*, below: who then serves them, and which rule sets the time limit if the host is being
  removed too. Forced cleanup is a separate, explicit operation. An empty list never means "delete
  everything".

**What survives**

| Event | Leased sandbox |
|---|---|
| A host pod joins, or a pod other than the VM's host leaves | Survives |
| The actor's placement stream drops | Survives. Calls may fail until it recovers |
| daprd restarts while the driver and its VMs keep running | Must survive. Calls that need this host fail until it returns |
| Planned removal of the VM's host | The host takes no new sandboxes and waits up to a drain limit. Jobs that outlast the limit fail. How the shutdowns are coordinated is an *open question* |
| The driver stops or restarts | Can't be claimed or used again, even after `Init`. It becomes `lost` as in the state table. VMs must end with the driver or at their deadline. Whether a restarted driver may end an old leased VM early is an *open question* (see **How VMs end on time when the driver stops** under **Open questions** below). When the PoC driver starts, it deletes leftover VMs only for the components it restores |
| The VM's host crashes | Can't be used again, and the job isn't retried. It becomes `lost` as in the state table |
| The state store is down | The VM runs until its deadline. Creates, deletes, renewals and takeovers fail. An owner that can't confirm a write also stops accepting calls, so every call to that sandbox can fail until a new owner takes over |

In each row where the sandbox survives, it still ends if it's deleted or its deadline passes.

**Unreachable is not lost.** A network partition doesn't prove that a host crashed, and neither does
"not found" from a driver. So while the record is `active`, a call that can't use the VM gets the
proposed *unreachable* error, not 410. A delete that can't finish in `releasing` gets it too. This
error applies only when the token matches the record, or when the same creator retries the create. A
different token follows **The old token after removal** above, even before the VM is claimed. The
error says whether the stop is confirmed. That is "not confirmed" unless the owner has the
provider's confirmation. The error's name and codes are an *open question*, below. *Unreachable* is
something the owner reports. It isn't one of the record's states.

**Open questions** for phase 1 (each an *open question*):
- **How VMs end on time when the driver stops:** with the driver, or through a separate watchdog.
  A frozen driver hasn't exited, so ending VMs when the driver exits isn't enough. May a restarted
  driver end an old leased VM, which can no longer be used, before its deadline?
- **How hosts are identified.** Phase 1 has to prove whether a pod that keeps its identity across
  a daprd container restart can serve as the host ID. Whatever the form, the ID must be unique to
  the host pod, as described above.
- **The host-to-host transport.** It must meet the requirements listed under **Reaching the VM**.
- **Commands accepted before a claim.** Does `Claim` wait for an `Exec` that was accepted
  earlier, or cancel it?
- **A key for safe `Exec` retries.** Should `Exec` get an idempotency key (see
  [Phase 1: jobs](#phase-1-jobs))?
- **API details.** Which routes do renewal and the list use? How do GET and DELETE carry
  `expectedActivation` without putting it in the URL? What are the *unreachable* error's name and
  codes? They mustn't make Dapr retry a call automatically, as gRPC `Unavailable` from another daprd
  can today.
- **Starting a job.** Does Start wait for the actor's turn? What does it return for a job ID that
  was cancelled while unknown, or when the process can't start? When does Start use up a job ID?
- **Updates from the same owner.** If its renewal and delete conflict, which is retried, and what
  does each caller get?
- **Claiming a VM that is being released.** What does `Claim` return after the provider has accepted
  `Release`, but before it confirms that the VM is gone?
- **The existing create route.** What does `POST /{component}` do when leases are enabled? If it
  creates leased sandboxes, how does it get a lease duration and avoid leaving a failed record for
  each ID it tries?
- **Confirming that a VM is gone.** `Release` returns before that, so its reply isn't proof. How
  does the provider prove it, including after a lost reply, a driver restart or its own removal
  of the instance?
- **A stronger rule for `lost`.** Should `lost` need confirmed fencing or a confirmed stop first?
- **Sandboxes without an active actor.** What marks their records `lost` and later removes them?
  It could be a reminder or a fenced cleanup job. How are failed creates limited, since each one
  leaves a record?
- **Stale writes after removal.** How is a delayed update or removal stopped once its record is
  gone, including after the ID is used again? Options include a store guarantee, or keeping a marker
  after removal.
- **Removing a component.** Who serves renewals, job reads, deletes and forwarding for its existing
  leases? If its host is being removed at the same time, which rule sets the time limit?
- **Turning leases on or off.** An unleased component doesn't read records. If leases are turned
  off, an `Exec` without a token could create a VM while a leased sandbox's record still exists.
  Hosts with different settings during a rollout, or a reused component name, could do the same.
  Turning leases on could overlap with an unleased VM. How does phase 1 prevent this without
  state-store calls for unleased sandboxes? One option is to require a new component name.
- **Draining a host.** How are daprd's shutdown and the driver's coordinated? On
  SIGTERM, the PoC driver waits up to 5 s for in-flight calls, then tries to destroy its VMs. It
  has no drain period for leased jobs.

#### Proposed driver contract changes

**Status: designed,** except the microVM driver's [instance ID fix](#known-limitations), which is
*built, not measured*. These are proposed changes, not the PoC's contract (see
[Inside daprd](#inside-daprd)). Nothing else here is built. The phase 2 and 3 rows are designed
in outline only. All new RPC and field names are proposed.

| Proposed change | Phase |
|---|---|
| Instance IDs are never reused, including across restarts (all sandboxes) | 0 |
| Capability names returned by `Features` | 1 |
| `Acquire` gains a generation, owner ID, lease duration and maximum lifetime. It already carries the activation token, which the provider would check and keep | 1 |
| While the driver keeps running, `Init` reattaches to existing VMs when the configuration is unchanged. After a driver restart, it never reattaches leased VMs | 1 |
| `Claim` (take over with a newer generation) and `RenewLease` | 1 |
| `JobStart`, `JobGet`, `JobReadOutput`, `JobCancel` | 1 |
| The activation token, generation and owner ID on `Claim` and every call to a leased VM, including `Release` | 1 |
| A way for the provider to confirm that a VM is gone (form: *open question*) | 1 |
| `Reconcile` protects leased and persistent instances | 1 |
| An optional stats RPC for pool counts and capacity | 1 |
| Per-sandbox settings, disk attach and detach, endpoint lookup, and an explicit persistent delete | 2 |
| `Suspend` and `Resume` | 3 |

- **Instance IDs.** A provider must never reuse one. For example, its names could include a random
  ID for each driver start. For random IDs, "never" means that the chance of a repeat is negligible,
  including after cleanup. The rule covers all sandboxes, leased or not, and has its own contract
  test. The PoC's microVM driver broke it, and now has a fix (*built, not measured*, see
  [Known limitations](#known-limitations)). Phase 0 must check every provider against the rule,
  including `sandbox.process`, which hasn't been checked across restarts.
- **Compatibility.** Alpha allows breaking changes, but the message and RPC changes are additive.
  The stricter `Init` and `Reconcile` rules apply only to providers that support leases or
  persistence. Other providers keep working unchanged, unless they reuse instance IDs, which they
  must stop doing.
- **`Release` keeps its meaning:** discard a disposable VM. Detaching from a leased VM makes no
  driver call. Persistent delete is a separate operation, so `Release` can't destroy persistent
  data.
- **Contract tests.** Each capability has its own, and a provider must pass them before its docs
  claim support.
- **Phase 1 doesn't wait for the provider refactor,** which moves the Go interface and the
  in-process providers to components-contrib. Phase 1 is built in `dapr-sandbox`, on the PoC's
  gRPC contract plus the additions above. The refactor doesn't change the gRPC contract, so the
  two can be done in parallel.
- **The move to components-contrib.** Before any phase moves into the runtime, components-contrib
  must have the Go interface, the in-process providers and the conformance suite. That phase's
  interface additions and contract tests move there too. Pluggable drivers stay outside daprd.
- **The cost.** Some interface and test work is moved later, and phase 1 is first proven with a
  single microVM driver.
- **`sandbox.agentsandbox` starts as core-only** (*designed*, not built). Its claim (the
  Kubernetes object that requests a sandbox, not the `Claim` RPC) has an owner reference to its
  host pod, so Kubernetes deletes the claim along with that pod. This is right for unleased
  sandboxes. Leases on it need their own design.

#### Phase 1: the GitHub runner

**Status: designed.** Nothing in this section is built, and no result covers it. The present tense
describes the plan.

This is an example of how to use leases and jobs. A separate **controller** app, outside Dapr,
handles everything that is specific to GitHub. The runner's component needs `egress`, `jobs` and
`leases`. Its egress rules must let the runner reach GitHub. Two kinds of job are involved:
- **A GitHub job** is a job in a GitHub Actions workflow.
- **A Dapr job** is the background process described in [Phase 1: jobs](#phase-1-jobs). Here, it
  runs the GitHub runner.

For each queued GitHub job that it receives, the controller does the following:
1. **It gets a configuration.** It asks GitHub for the configuration of a runner that takes
   [at most one GitHub job](https://docs.github.com/en/actions/reference/security/secure-use#using-just-in-time-runners).
2. **It starts the runner.** It creates a [leased sandbox](#phase-1-leases-and-ownership) and starts
   the runner in it as a Dapr job, with the configuration on the Dapr job's stdin. A retried Start
   uses the same activation token, `jobId` and command spec, including the configuration on its
   stdin.
3. **It follows the Dapr job.** It renews the lease and polls the Dapr job. If the sandbox is
   lost, it reports the loss, as described below.
4. **It cleans up.** Once the Dapr job has ended, it collects the Dapr job's result. Its last step
   is to delete the sandbox.

**The runner may take a different GitHub job.** GitHub
[matches GitHub jobs to runners by label and group](https://docs.github.com/en/actions/reference/runners/self-hosted-runners#routing-precedence-for-self-hosted-runners).
So the runner may take a different matching GitHub job from the one that triggered it, and the
controller must not assume that the two are the same. The Dapr job's result describes the runner
process, not a particular GitHub job. Three things are an *open question* for this example:
- which GitHub job a runner took;
- how the controller finds that out;
- where the controller reports a failure.

**The runner's configuration is a secret**
- **In Dapr.** The configuration is only ever passed on stdin. It is never in the Dapr job's
  arguments or environment, in the record or in logs.
- **In the VM.** The official runner takes its configuration from an argument or an environment
  variable, not from stdin. So a small wrapper inside the VM reads stdin and sets the variable
  for the runner. The runner then writes the configuration to disk.
- **The limit.** Code in the VM may be able to read the configuration, including the workflow's
  own code.

**When the sandbox is lost**
- **What the controller reports.** Until the open questions above are settled, it reports that
  the runner or its sandbox was lost. It doesn't report that a particular GitHub job failed.
- **The report says whether the stop was confirmed.** A 410 or *unreachable* error alone doesn't
  prove that the Dapr job, or any GitHub job that its runner took, has stopped. Neither does the
  `lost` state. An exited result from Get proves that the Dapr job's process ended. It doesn't show
  how any GitHub job ended. If Get can't show that the process ended, only the provider's
  confirmation that the VM stopped proves that the Dapr job ended. That confirmation also proves
  that no GitHub job is still running in the VM. Without the proof needed, the controller never says
  that either kind of job has stopped. If the API doesn't say that the stop was confirmed, the
  report says "not confirmed".
- **The Dapr job may still be running, or may not have started yet.** Without proof that it ended,
  it could even start for the first time after another owner has reported the sandbox as `lost` (see
  **What `lost` means** in [Phase 1: leases and ownership](#phase-1-leases-and-ownership)). Its
  runner could then take a GitHub job.
- ***Unreachable* isn't `lost`.** The sandbox may become usable again. How long the controller keeps
  trying before it reports a problem is an *open question*. While the sandbox is *unreachable*, the
  controller never starts a replacement.
- **The controller doesn't retry.** It never retries the GitHub workflow or automatically starts a
  lost Dapr job again, because a GitHub job's steps may already have had side effects. Running
  those steps again could duplicate effects outside the VM, such as a deployment. Dapr only
  prevents a Dapr job from running twice when Start is retried with the same activation token.
  It can't prevent duplicates for a new sandbox or for `Exec` (see **What "never runs twice"
  covers** in [Phase 1: jobs](#phase-1-jobs)).
- **If no runner took the GitHub job** that triggered the runner, that GitHub job may still be
  queued. May the controller start a new runner for it in a new sandbox, and what must it confirm
  first? This is an *open question*. It is separate from the rule above, which still applies: the
  controller never automatically reruns the workflow or the lost Dapr job.

**Deleting the sandbox.** A delete isn't reported as done until the provider confirms that the VM
is gone. How a provider proves that is an *open question* (see **Open questions** in
[Phase 1: leases and ownership](#phase-1-leases-and-ownership)).

**What the example covers.** It is for GitHub jobs that need no container engine inside the VM. A
GitHub job that uses Dagger can set `DAGGER_ENGINE` to an existing engine outside the sandbox, if
the egress rules allow it.

#### Phase 1: security

**Status: designed.** Nothing in this section is built. The present tense describes the plan,
except for today's behaviour.

Today, any authenticated app in the namespace can run commands in, or delete, any sandbox of a
host app. That isn't acceptable for CI credentials, so phase 1 can't pass its gate without these
requirements:
- **Owner binding.** Here, a sandbox's owner is an app, not the activation that the leases section
  calls an owner.
  - A leased sandbox belongs to the app ID and namespace that created it. They come from the
    verified mTLS identity, never from a request field.
  - Only that app can use, renew or delete the sandbox. Sharing one is future work.
- **mTLS.** Leases and Dapr jobs require it. Without it, daprd refuses to load the component. A
  development-only opt-out must be explicit, log a warning and be refused on Kubernetes. Without
  mTLS, owner binding has no verified identity to check. Which connections the requirement covers,
  and what the opt-out does about owner binding and host forwarding, are an *open question*.
- **Egress** (outbound network)
  - It is denied by default. Rules allow specific destinations and ports.
  - It is enforced outside the guest, so code in the VM isn't relied on to enforce it.
  - Metadata addresses (such as those of cloud instance metadata services), the host, cluster
    services and other sandboxes stay blocked unless a rule allows them.
  - The rules also cover DNS. A name that resolves to a blocked address must not bypass them.
  - The syntax of the rules and how they are enforced are an *open question*. Any answer must
    meet the requirements above.
- **Secrets.** They are kept out of Dapr's state, logs and traces. Templates and warm VMs contain
  no secrets for GitHub jobs or Dapr jobs. Code in the VM can still read any secret given to it.
- **Reviews.** Two changes need a security review: the existing ACL change (see
  [Upstream changes in the PoC branch](#upstream-changes-in-the-poc-branch)), which is reviewed
  in phase 0, and the new host-to-host route.

**What stays the same**
- **Privileges.** The driver container is still privileged. This remains a limitation (see
  [Operational requirements](#operational-requirements)).
- **Unleased sandboxes** keep the PoC's access model during alpha. They still need owner binding
  before beta.

#### Phase 1: monitoring

**Status: designed.** Nothing under **What phase 1 adds** is built. The present tense there
describes the plan.

**What exists today**
- **Active actors.** Dapr's metadata API reports the number of active actors of each type on each
  daprd. This includes sandbox types, but an active actor may not have a VM yet.
- **Timing.** Each `Exec` response includes its own timing.
- **Components.** Dapr's generic component metrics cover loading the component.
- **What's missing.** There are no metrics for sandboxes themselves, and no way to list them. The
  PoC's microVM driver counts its warm, live and filling VMs, but daprd can't read those counts.
  (A **filling** VM is being prepared for the warm pool.) The old Dapr dashboard,
  [dapr/dashboard](https://github.com/dapr/dashboard), is archived.

**What phase 1 adds**
- **States.** There are five monitoring states: *starting*, *running*, *leased*, *unreachable* and
  *releasing*. They aren't the states stored in the [record](#phase-1-leases-and-ownership).
  - **What is counted.** A leased sandbox is counted at most once, even if its actor has moved. An
    unleased sandbox is counted at most once for each activation of its actor. So the same
    unleased ID can appear more than once. For example, its old activation can be *releasing*
    while a new one is *running*, even on another host. Nothing is counted in two states, but the
    five states may not cover every case (see the open questions below).
  - ***Unreachable*** is only for leased sandboxes whose record is `active`. It means that the
    sandbox's current owner can't use its VM. The VM's host being down is only one possible cause.
    A sandbox whose record is `acquiring` always counts as *starting*.
  - ***Releasing* comes before *unreachable*.** A releasing sandbox that can't be reached still
    counts as *releasing*, even if a delete call gets the *unreachable* error.
  - **Unleased sandboxes are never *unreachable*.** If the host of one doesn't answer, the result
    says so, and the sandbox may be missing from it.
  - **Where unleased states come from.** They come from new in-memory tracking on the daprd that
    hosts the sandbox. This tracking is lost when that daprd restarts. Where the states of leased
    sandboxes come from is an *open question*, below.
  - **Releasing without a lease.** An unleased sandbox counts as *releasing* from when its actor
    is removed until the `Release` call returns. That doesn't prove that the VM is gone.
  - **Released and lost.** A `released` sandbox isn't counted in any of these states. Recently
    lost sandboxes are counted separately, and `lost` doesn't mean that the VM has stopped. These
    counts may be late or incomplete. For example, what marks a record `lost` when no actor is
    active is an *open question* (see **Sandboxes without an active actor** under
    **Open questions** in [Phase 1: leases and ownership](#phase-1-leases-and-ownership)).
- **Metrics,** per host and component. Sandbox IDs are never metric labels, because there can be too
  many of them. Metrics never include commands, output, activation tokens or secrets.
  - **State counts** use the VM's host. For *starting*, that is the intended host. So a leased
    sandbox whose actor has moved isn't counted twice.
  - **All other metrics** use the host that records them:
    - lost sandboxes;
    - warm and filling VMs, and capacity;
    - live VMs (how they are defined and where the figure comes from is an *open question*);
    - the acquire path and latency, and `Exec` latency;
    - Dapr jobs by result;
    - lease renewals and expiries;
    - owner takeovers (when a new activation of the actor takes over a leased sandbox).
- **Counts from the provider.** The optional stats RPC (see
  [Proposed driver contract changes](#proposed-driver-contract-changes)) supplies only the
  warm, filling and capacity figures. Without it, they show as unknown, never as zero.
- **A paginated list** (proposed API). A leased sandbox has at most one entry, and an
  unleased sandbox has at most one per activation. Each entry has the sandbox's ID, component,
  state, age and lease time left. It also has two hosts (proposed fields): the VM's host and the
  actor's host. Either can be unknown. The list never includes commands, output, activation
  tokens or secrets.
  - **Where the data comes from.** Unleased sandboxes come from the in-memory tracking, with no
    state-store calls. Leased ones are reconciled with the records that can be found (see the
    open questions below).
  - **What may be missing or out of date.** The result says when it was collected, which hosts
    didn't answer and which parts may be incomplete. A host that didn't answer is never shown as
    having no sandboxes.
  - **Lost sandboxes.** If the list shows them, their entries say whether the stop was confirmed.
    When no actor is active, how a record becomes `lost` and is later removed is an
    *open question* (see **Open questions** in
    [Phase 1: leases and ownership](#phase-1-leases-and-ownership)).
  - **Access.** An app can only list sandboxes that it created. Listing other apps' sandboxes
    needs a separate operator permission. Unleased sandboxes don't record a creator today, so only
    operators can list them in phase 1.
- **A Grafana dashboard** for the metrics, next to Dapr's existing ones. This proposal doesn't
  promise a new web UI. The list API supports per-sandbox views, like the grid below. Its two
  hosts can show that an actor has moved, when both are known.

**Open questions for monitoring** (each an *open question*):
- **Finding records.** How are leased sandboxes' records found when no actor is active? This is
  separate from what marks those records `lost` and later removes them (see **Sandboxes without
  an active actor** under **Open questions** in
  [Phase 1: leases and ownership](#phase-1-leases-and-ownership)).
- **Actors on another host.** How does the VM's host learn the state of a sandbox whose actor is
  elsewhere?
- **Sources for leased sandboxes.** Which daprd reports each state of a leased sandbox, and from
  which source (memory, the record or the provider)? This includes after a daprd restart. Which
  state, if any, counts in these two cases while the record is `active`?
  - The sandbox has no current owner.
  - Its lease has expired, but the margin hasn't passed. Does *unreachable* still apply?
- **When the VM's host is down or unknown.** Who reports *unreachable* sandboxes and last-known
  values, and which host label do they use?
- **Several entries for one unleased ID.** How does the list tell them apart without exposing
  activation tokens?
- **Live VMs.** How is the live-VM metric defined, and where does it come from?
- **Incomplete metrics.** How do metrics show that their counts may be incomplete?

The list, the state counts and the counts of lost sandboxes may be incomplete. Answering these
questions won't make a result complete when hosts don't answer.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="resources/20261029-BRCS-sandbox-building-block/sandbox-overview-dark.svg">
  <img alt="Illustrative overview of 96 sandboxes by state on three hosts. One actor has moved from sandbox-pool-0 to sandbox-pool-1 while its VM keeps running on sandbox-pool-0. sandbox-pool-2 is not responding." src="resources/20261029-BRCS-sandbox-building-block/sandbox-overview.svg">
</picture>

*Illustrative view of the proposed monitoring data. Not a screenshot, and not measured results. Inspired by the overview on [ate.dev](https://ate.dev/).*

How to read it:
- **The actor that moved.** The marked sandbox's VM runs on `sandbox-pool-0`, but its actor has
  moved to `sandbox-pool-1`. The VM stays where it is because the sandbox is leased. This leased
  sandbox is counted once, under `sandbox-pool-0`, because state counts use the VM's host. How that
  host learns the sandbox's state, and which daprd reports it, are open questions above. The marker
  shows one example, and may not show every move. The actor hosts of the *unreachable* sandboxes
  aren't shown.
- **Leased and running don't overlap.** *Leased* means running with an active lease, and *running*
  means running without one. A leased sandbox that is *unreachable* or *releasing* counts only in
  that state, not as *leased*. In this example, the five states add up to 96, and the 2 sandboxes
  lost in the last hour aren't among them. Real totals may be incomplete, because of the open
  questions above and any hosts that didn't answer.
- **The number on each card** is the number of sandboxes in the five states, by VM host. It isn't
  the driver's count of live VMs or the live-VM metric. `sandbox-pool-2` shows only a last-known
  value.
- **A host that doesn't answer isn't shown as empty.** `sandbox-pool-2` shows "No response" and
  its last known count, 3 sandboxes. They are still part of the example's total:
  45 + 48 + 3 = 96. The last known count may be out of date, and doesn't show whether their VMs
  are still running or have stopped. This view of the host depends on the open question above about
  who reports *unreachable* sandboxes and last-known values, and under which host label.
- **Each card combines components.** The example has at least two components, because a component's
  sandboxes are either all leased or all unleased. Each card adds up its host's components,
  including their separate limits.
- **"n/64" isn't the capacity in use.** It compares the number of sandboxes counted on that host
  with the host's combined capacity of 64. Capacity is a limit on sandboxes only, so warm VMs aren't
  part of it. The number counted can be above or below the capacity in use, and can even be more
  than 64 sandboxes. It can be above because it includes *releasing* sandboxes, whose slots the
  provider may already have freed. It can be below if a `Release` call fails, because an unleased
  sandbox is then no longer counted, but its VM may still use a slot.

#### Phases 2 and 3: outline

**Status: designed in outline only.** Nothing in this section is built, and no result covers it.
The present tense describes the plan.

**Phase 2: Dagger engine.** This is the example for the persistent lifecycle and the `disk`
and `endpoint` capabilities. Dagger in microsandbox is untested.
- **Feasibility comes first.** Phase 2 starts with a spike (a short experiment) to find out
  whether Dagger works in microsandbox. This is what is known so far:
  - Dagger needs a privileged container.
  - microsandbox documents
    [running Docker in a sandbox](https://github.com/superradcompany/microsandbox/blob/main/docs/how-to/docker/docker-in-sandbox.mdx)
    on an ext4 disk. That doesn't show that Dagger works there.
  - In [dagger/dagger#9319](https://github.com/dagger/dagger/issues/9319), Dagger failed on Kata
    Containers because of Kata's virtio-fs storage. In that report, a memory-backed volume worked
    around it, but such a volume isn't a persistent disk.
- **Identity.** Each engine has a stable sandbox ID. The caller decides which checks use which
  engine.
- **Disk.** Before a new VM attaches the disk, the storage layer or the provider must stop the
  old VM from writing to it. A generation stored in Dapr can't do that alone. If this fencing
  can't be confirmed, the disk isn't attached elsewhere.
- **Endpoint.** The caller gets a private address and connects to it directly, so its traffic
  doesn't pass through actor calls.
  - All connections in one Dagger session must reach the same engine.
  - The endpoint needs authentication, for example Dagger's mutual TLS. Dagger's plain `tcp://`
    address has none (see its
    [self-hosting guide](https://github.com/dagger/dagger/blob/main/docs/current_docs/self-hosting/index.mdx)).
- **Idle policy.** Actor calls don't show whether an endpoint is in use. So the engine stays up
  until it is stopped explicitly, unless a provider can report activity reliably.
- **Open** (each an *open question*):
  - disk types, and where disks are placed;
  - restarting after a host crash;
  - endpoint credentials and how they are rotated;
  - upgrades.

**Phase 3: suspend and resume.** It depends on phase 2's persistent lifecycle.
- **What it replaces.** The `suspend` capability replaces the earlier idea of saving and restoring a
  sandbox.
- **Identity.** A suspended sandbox keeps its ID. Resuming it creates a new activation token,
  unless the provider proves continuity.
- **Caveats.** Open connections don't survive, and a restore on a different CPU type may fail.
  Falling back to a disk-only restore must be explicit, because it loses the memory.
- **Open** (each an *open question*):
  - where snapshots are stored;
  - encryption;
  - retention;
  - how to switch over atomically.

#### Providers and languages

**Status.** Each of the three ways to deliver a provider below has its own status. The provider
interface in components-contrib is *designed*, not built, and no provider supports a capability
yet.

**What a provider supplies.** Dapr's actors own the sandbox IDs, which host pod owns which
sandbox, routing, idle cleanup, access control and the API. A **core** provider supplies only
three things:
- a warm, isolated environment;
- a way to run commands in it;
- a way to delete and list its own sandboxes.

**Capabilities add requirements.** Each [capability](#capabilities) that a provider reports asks
more of it. For `leases`, for example, the provider must check the activation token, generation
and owner ID, and enforce each VM's deadline. A provider must pass a capability's contract tests
before its docs claim support for it (see
[Proposed driver contract changes](#proposed-driver-contract-changes)).

**Choosing a provider.** As with other building blocks, a component chooses its provider with
`type: sandbox.<provider>`. Under the plan, the Go interface would be in components-contrib.
Providers that need the host's hypervisor would stay pluggable.

**Three ways to deliver a provider**

| Way | Example | Status |
|---|---|---|
| In components-contrib, on top of a cluster API | `sandbox.agentsandbox`, on kubernetes-sigs/agent-sandbox. It would be the first contributed provider | *Designed*, not built. Core-only at first |
| Pluggable, for drivers that need the host's hypervisor | The PoC's microsandbox driver, registered as `sandbox.microvm` | Built. *Measured* for the workloads listed at the start of [Design](#design), *built, not measured* for the rest. It supports none of the capabilities |
| In components-contrib, on top of a sandbox service's API | A service such as OpenSandbox's server, E2B or Daytona | Future work, not built. No phase covers it, and whether to add one is an *open question* |

Of these examples, only the microsandbox driver is built. The PoC also has the built-in
`sandbox.process` driver, which has no isolation and is only for development and tests (see
[Inside daprd](#inside-daprd)). Moving it to components-contrib is *designed*.

**Agent Substrate as a possible provider** (*open question*, untested). Agent Substrate and
kubernetes-sigs/agent-sandbox are different projects. No phase depends on a Substrate provider.
- **The condition.** A Substrate provider is possible only if Dapr keeps the sandbox ID, access
  control and idle policy. Substrate would keep the physical placement and the snapshots, and
  Dapr would store a reference. If Dapr couldn't keep its role, this would be a separate
  integration, not a provider.
- **Questions that any such provider must answer** (each an *open question*):
  - How would it run commands? Substrate's control API has no exec call.
  - How would release and delete map to Substrate without losing state?
  - How would generations be enforced?
  - How would the two idle policies work together?

[Alternatives considered](#alternatives-considered) covers when to choose Substrate instead.

**Languages.** Pluggable providers run outside daprd and talk to it over gRPC. So the Rust driver
adds no Rust to the runtime, and a pluggable provider doesn't have to be written in Go. Where
pluggable drivers, including the Rust driver, are hosted and released is an *open question*.

**State.** Leased and persistent sandboxes need *actor* state (*designed*). They don't use
workflow state. A component with neither leases nor persistence makes no state-store calls per
sandbox, but its host app still needs an actor state store to host actors (see
[Hosting model](#hosting-model)).

#### Known limitations

These are limitations of the PoC. Each entry ends by naming the phase that addresses it, if there
is one. When a phase would cover only part of a limitation, the entry says which part. None of
this work is built, except the fix in the first entry.

- **Fixed bug: instance IDs could repeat after a driver restart.** This broke isolation between
  sandboxes of the same component: the driver accepted one sandbox's calls on another's instance.
  The PoC's microVM driver now has a fix (*built, not measured*), but it hasn't passed the phase 0
  ID tests. They must pass before others use the PoC.
  - **Cause.** The driver numbered its VMs. After a restart, it continued after the highest number
    among the leftover VMs it found, or started again if it found none. Higher numbers used before
    could repeat, so a new sandbox B could get the instance ID that an old sandbox A had.
  - **Fix.** VM names now also have a random 64-bit part, which is new for each pool. Session IDs
    have one too, which is new for each time the driver's backend starts.
  - **Tested,** with the driver's in-memory backend. One test restarts the real driver process,
    after SIGTERM and after SIGKILL, without a new `Init`. In both runs, the unfixed driver gives B
    the same ID as A. In-memory VMs end with the process, so neither run has leftover VMs. The
    SIGKILL run doesn't show what happens when real VMs outlive the driver. With the fix, the IDs
    differ, an `Exec` with A's old ID isn't found, and a `Release` with it leaves B's instance
    alone. Other tests recreate the service, pool or backend in one process. On the unfixed driver,
    they show A's old ID running an `Exec` on B's instance and a `Release` with it removing that
    instance, and session IDs repeating. They pass with the fix. Four of the driver's 11 live tests
    passed on real microVMs on macOS (arm64) with the new IDs. The other seven weren't run. None of
    the 11 restarts the driver process.
  - **Not tested:** a driver restart with daprd or with real VMs, or stale session calls after one.
    The benchmark wasn't rerun with the fix.
  - **In daprd, from reading the code.** daprd doesn't call `Init` again after a driver restart.
    A's actor keeps its instance ID and activation token until it is removed. Deletes, halts and
    idle cleanup remove it, and so does an `Exec` or session start that fails because the driver
    is down or doesn't know the ID. A failed session send or close doesn't. When the actor is
    removed, daprd sends a `Release` with the old ID. So with the unfixed driver, a later call from
    that actor, or that `Release`, could reach B's VM. `expectedActivation` wouldn't catch this,
    because A's token still matches its actor.
  - **Still to do** (*designed*, phase 0): pass the phase 0 ID tests, and check every provider (see
    [Proposed driver contract changes](#proposed-driver-contract-changes)). Addressed in phase 0.
- **Sandboxes are lost on placement changes, and a command running during the change is cut
  short** (see [Lost sandboxes](#lost-sandboxes)).
  - **What the phases would cover.** Saving and restoring state that must survive is planned for
    phase 3. Phase 1 covers only sandboxes with a lease: the VM and its Dapr job can survive a move,
    as long as the VM's host stays. An `Exec` can still be cut short, even with a lease. Sandboxes
    without a lease are still lost. Partly addressed in phases 1 and 3.
- **A full host blocks caller-chosen IDs.** Starting a sandbox under the same ID keeps giving 429
  until that host has capacity (see [Full hosts](#full-hosts)). Not addressed by these phases.
- **The template holds a warm disk and page cache only.**
  - **Why.** `setup` commands are processes that exit, and microsandbox refuses a full snapshot
    while one of its jobs is running. So the template does not hold a running interpreter
    with libraries already imported.
  - **The stretch goal** (`results/mac/notes.md`, "Step 5 stretch") put a running, pre-imported
    Python interpreter into the template, started from `setup` outside microsandbox's job
    mechanism, and it worked: restored VMs kept their own interpreter state.
  - **Why it is not claimed.**
    - The daemon path was bimodal by run: about 2.2–2.6 ms in half the runs and 25–29 ms in
      the others. A cold `python3 -c` that imports the same modules took 34–38 ms.
    - It needs a real session protocol.
    - It needs an explanation of the slow mode.
  - **Phases.** Phase 3 would save a sandbox's own memory. It wouldn't change what the template
    holds. Not addressed by these phases.
- **Any authenticated app in the namespace can exec in or delete any sandbox of a host app.**
  - There is no per-sandbox owner binding.
  - Dapr's `accessControl` policies do not cover actor calls.
  - **What phase 1 would cover.** It adds owner binding only for leased sandboxes (see
    [Phase 1: security](#phase-1-security)). Unleased sandboxes still need it before beta.
    Addressed in phase 1.
- **Admission counts VMs, not memory.** `maxSandboxesPerHost` × `memoryMiB` can exceed the
  container's memory limit, and the limit is what bounds a pod.
  - With `singleProcessOOMKill`, an OOM kill should take the VM that grew, and that sandbox
    is lost.
  - If the driver is the largest process, it is killed instead, and every sandbox in the pod is
    lost.
  - Neither case was exercised live.
  - **Phases.** Not addressed by these phases.
- **Network.** Pool VMs have no network access, and there is no egress policy beyond that. Phase 1
  would add outbound network under rules, for components with the `egress` capability.
  Addressed in phase 1.
- **`Init` replaces the pool.** When daprd restarts, it calls `Init` again. The PoC's microVM driver
  then destroys the component's old VMs, even when the configuration is unchanged (see
  [Lost sandboxes](#lost-sandboxes)). Phase 1 would change this only for providers that support
  leases or persistence (see [Phase 1: leases and ownership](#phase-1-leases-and-ownership)). While
  the driver keeps running, `Init` would reattach to the pool and leased VMs if the configuration is
  unchanged. If it has changed, but `leases` is still enabled, leased VMs would keep the old one
  until they end. After a driver restart, `Init` would never reattach leased VMs. Addressed in
  phase 1.
- **VMs may outlive the driver.** VMs are started detached, so they may keep running after the
  driver stops, for example if it is killed. A restarted driver destroys leftovers only for the
  components it restores. For any other component, that happens at the next `Init` (see
  [Lost sandboxes](#lost-sandboxes)). Phase 1 promises only that leased VMs end with the driver or
  at their deadline, and can't be claimed or used after a driver restart. How it ends them,
  and whether a restarted driver may end an old leased VM early, are *open questions* (see **How VMs
  end on time when the driver stops** under **Open questions** in
  [Phase 1: leases and ownership](#phase-1-leases-and-ownership)). Addressed in phase 1.
- **Smaller gaps** found in the PoC's reviews and not fixed are listed in
  [`docs/poc-known-gaps.md`](https://github.com/XavierGeerinck/poc-dapr-sandbox/blob/main/docs/poc-known-gaps.md).
  The phases cover only a few of these, such as the security review of the ACL change (phase 0) and
  the missing stats RPC (phase 1). The rest stay open. Partly addressed in phases 0 and 1.

### Feature lifecycle outline

**The plan** (*designed*). The building block would incubate in `dapr-sandbox`, once its repository
is ready. It would then move into the runtime one phase at a time.
- **In `dapr-sandbox`.** Each phase is built there, and its [gate](#phase-gates) is run there.
- **Into the runtime.** A phase can be proposed for the runtime once all of these are done:
  - its gate passes;
  - the provider work is in components-contrib (see **The move to components-contrib** in
    [Proposed driver contract changes](#proposed-driver-contract-changes));
  - maintainers approve the move.
- **The provider refactor** keeps its own gates. It can be done in parallel with phase 1.

The rest of this section describes the PoC, except where something is marked as *designed*.

**Expectations**
- **Alpha.** The API is under `v1.0-alpha1`, the gRPC methods carry the `Alpha1` suffix, and the
  driver contract is a new pluggable component service.
- **Breaking changes** are allowed during alpha.
- **Before beta,** the PoC still needs:
  - a per-sandbox owner binding. Phase 1 would add it only for leased sandboxes (*designed*), so
    unleased sandboxes would still need it;
  - Kubernetes end-to-end tests;
  - SDK support;
  - a decision on where pluggable drivers, including the Rust driver, are hosted and released.

**Compatibility guarantees** (for the PoC)
- **Apps that load no `sandbox` component:** no sandbox actor type is registered and no driver
  runs. The alpha routes and gRPC methods still exist in every daprd: a call for the daprd's
  own app answers 400 `ERR_SANDBOX_NOT_FOUND`, and a call with another app ID is routed to that
  app's sandbox actor type.
- **User-defined actors:** their behaviour does not change. Later phases must keep this too,
  including when phase 1 adds create-if-absent writes and strong reads to the actor state path
  (*designed*).
- **The ACL change:** it is a prefix check. Under mTLS it admits callers from the same namespace
  to any actor type that starts with `dapr.internal.<ns>.<thisAppID>.sandbox.` followed by a
  non-empty component, whether or not this daprd loads that component. Reminders on those types
  stay same-app.

**What would change after the PoC** (*designed*)
- **All providers: instance IDs.** A provider must never reuse one, with or without leases. A
  provider that does must change. The microVM driver's fix doesn't change the API.
- **Components with leases** (phase 1). Enabling leases on an existing component isn't a compatible
  change, because every sandbox on it would then be leased. How to turn leases on or off safely is
  an *open question* (see **Turning leases on or off** under **Open questions** in
  [Phase 1: leases and ownership](#phase-1-leases-and-ownership)).
  - **For callers:**
    - A sandbox must be created explicitly. `Exec` no longer creates one, and the idle timeout
      doesn't apply.
    - Every `Exec`, session, job, renewal and delete call must carry the activation token. Only
      the app that created the sandbox can use, renew or delete it.
    - A delete isn't reported as done until the provider confirms that the VM is gone.
      Callers should never reuse an ID.
    - See [Phase 1: leases and ownership](#phase-1-leases-and-ownership) and
      [Phase 1: jobs](#phase-1-jobs) for the full rules.
  - **For the host app:** mTLS is required (see [Phase 1: security](#phase-1-security)). Its actor
    state store must meet the requirements in
    [Phase 1: leases and ownership](#phase-1-leases-and-ownership).
- **Persistent components** (phase 2, *designed* in outline). They also use a record in the actor
  state store. Their other rules aren't specified yet.
- **Components with neither leases nor persistence.** The changes above for components don't
  apply, and these components make no state-store calls per sandbox. Their sandboxes keep the
  PoC's access model during alpha.
- **Providers that support leases or persistence.** Only these get the stricter `Init` and
  `Reconcile` rules. Other providers keep working unchanged, unless they reuse instance IDs (see
  **Compatibility** in [Proposed driver contract changes](#proposed-driver-contract-changes)).

**Deprecation and co-existence.** Nothing is deprecated. Sandbox actors use the same internal
actor mechanism as workflows and co-exist with them.

**Feature flags.** The PoC adds none: the building block stays inactive unless a `sandbox.*`
component is loaded. If maintainers want a preview feature flag, it can gate the loading of
`sandbox` components.

### Acceptance Criteria

#### Phase gates

**Status: designed.** None of the phase gates has been run, and all of them are *designed*. They run
in `dapr-sandbox`, once its repository is ready.
- **The benchmark gate** is the existing one, in
  [The metric and the gate](#the-metric-and-the-gate). It is only one part of the phase gates.
- **The PoC's results aren't a phase gate.** The bare-metal results below come from the PoC. They
  don't count as passing the phase 0 gate, which has to be run in the new repository.

| Phase | Gate |
|---|---|
| **Phase 0: move the PoC** | The PoC builds and its tests pass in the new repository. The bare-metal benchmark still passes the benchmark gate. The security review of the [ACL change](#upstream-changes-in-the-poc-branch) is finished. No provider reuses an instance ID, including across restarts. With the microVM driver, a stale `Exec`, session call or `Release` never reaches another sandbox's VM. Both **Phase 0 ID tests** below pass, after first failing on the unfixed driver |
| **Phase 1: GitHub runner** | All the **Phase 1 tests** below pass. Every phase 1 capability's contract tests pass too. Three named checks must pass as contract or API tests: **Fencing after a restart** (in test 5), and **Tokens** and **Job IDs** (under **Phase 1 named checks** below). The requirements in [Phase 1: security](#phase-1-security) are met, including the security review of the host-to-host route. Every phase 1 open question that the tests, the checks or those requirements depend on has an answer, and the tests or checks cover it. Optional improvements, such as a stronger rule for `lost` or an idempotency key for `Exec`, don't have to be settled |
| **Phase 2: Dagger engine** | Dagger runs in the VM. Its cache survives a VM restart. A fault test shows that two VMs can't write to one disk. The old VM is stopped from writing before a new VM attaches the disk. If that can't be confirmed, the disk isn't attached. Endpoint authentication passes a security review |
| **Phase 3: suspend and resume** | A sandbox resumes under the same ID with the state it promises, and a failed resume never silently starts empty |

**Phase 0 ID tests.** "The unfixed driver" is the PoC's microVM driver as it was before the
[instance ID fix](#known-limitations). A correct fix must pass both tests without any new sandbox
getting an old ID.
- **Contract test,** for each in-tree provider (today, only `sandbox.process`) and the microVM
  driver.
  - It records every ID handed out before a restart.
  - **Providers that number their IDs.** After the restart, the test hands out enough IDs to pass
    the point where the old numbering would have repeated them all.
  - **Random IDs,** such as those of `sandbox.process`. The test hands out a stated number of IDs
    before and after the restart. A review also checks how the IDs are made, and that the chance of
    a repeat is negligible, including after cleanup. Finishing that review is part of passing this
    test. If IDs have both a number and a random part, both points apply.
  - No ID repeats, either in one of these sets or between them.
  - It covers both a clean and a forced restart.
  - With the microVM driver and a clean restart, where the bug was found, it must first fail on
    the unfixed driver. Other providers and forced restarts don't need to fail first.
- **End-to-end test,** with the microVM driver, real VMs, daprd and a real clean restart of the
  driver process.
  - `Exec`, session start, session send, session close and `Release` each have their own run. Each
    run uses the same steps on the unfixed and the fixed driver.
  - **Steps.** Sandbox A exists before the restart, and other sandboxes are created after it. The
    send and close runs open a session in A before the restart, and sessions in the new sandboxes
    after it. Only then is the stale call sent, while A's actor still holds its old instance ID.
    Stale sends and closes use A's old session ID.
  - **On the unfixed driver,** these steps must give A's old instance ID to a live new sandbox, B.
    In the send and close runs, B must also have an open session with A's old session ID. Each run
    must first fail here, because the stale call affects B, its session or its VM.
  - **On the fixed driver,** neither ID has to match. A fix that also makes session IDs unique can
    pass.
  - **What each run checks.** The stale call must not affect any sandbox created after the restart,
    or any of their sessions or VMs.

**Phase 1 named checks.** The third one, **Fencing after a restart**, is in test 5.
- **Tokens**
  - **Contract test.** With an otherwise valid generation and owner ID, the provider rejects a
    wrong activation token on `Claim` and on every call to a leased VM, including `Release`.
  - **API test.** A missing token and a wrong token are each rejected on every call that needs one
    (see [Phase 1: jobs](#phase-1-jobs)). The app that created the sandbox makes these calls, so
    they aren't rejected just because another app sent them.
- **Job IDs**
  - After a cancel for an unknown `jobId`, a delayed Start with that `jobId` doesn't run.
  - A second `jobId` is a conflict, even after the first job ends. So is the same `jobId` with a
    different spec, including a different stdin.

**Phase 1 tests.** They run on multi-node Kubernetes with the microsandbox driver.
[Phase 1: the GitHub runner](#phase-1-the-github-runner) explains the difference between a GitHub
job and a Dapr job. "By its deadline" allows for the provider's documented margin.

1. **Long jobs**
   - **A GitHub job.** A real GitHub job that runs for longer than the idle timeout completes. Its
     sandbox is then deleted, and the provider confirms that the VM is gone.
   - **No calls.** A leased sandbox with a running Dapr job gets no calls, including polls and
     renewals, for longer than the idle timeout but within its lease. It survives, and the Dapr job
     isn't stopped.
2. **An actor move.** The GitHub job part of test 1 also passes when the actor is moved during
   that job. The test confirms that the owner changed, and that the VM, the activation token and
   the Dapr job's process did not.
3. **Retried Starts.** A Start is retried with the same token, including during the move in test 2,
   and after the sandbox is lost, expired or deleted, and after its record is removed.
   - No retry ever runs the Dapr job twice, reaches another VM or creates a sandbox.
   - An owner that has seen the record's final state, or that finds no record or a different token,
     answers 410 `ERR_SANDBOX_LOST`. Before that, while the record is `active` with the same token,
     a retry may get *unreachable*.
4. **A returning owner.** An old owner is cut off and then returns. Once the new owner's claim is
   confirmed, the VM's host rejects the old owner's calls. This doesn't test whether work accepted
   before the claim has stopped.
5. **A daprd restart.** daprd restarts while the driver keeps running.
   - **The VM survives.** While the VM's lease lasts, the VM survives `Init` and `Reconcile` and can
     be claimed again. Before the VM is claimed again, the test waits for a `Reconcile` that doesn't
     list the VM to complete. That `Reconcile` must come after `Init`, and after the driver's grace
     period for the VM (in the PoC, 60 s from when the VM was handed out). All of this also holds
     when the configuration has changed, with `leases` still enabled.
   - **Fencing after a restart.** After a confirmed takeover, the daprd on the VM's host restarts.
     Before any newer claim, the replaced owner's calls, including `Release`, reach the provider,
     and it rejects them because their owner was replaced. Calls that fail because the host can't
     be reached don't count. The VM isn't affected.
6. **Deadlines and driver restarts.** There are five separate runs. In each one, delayed renewals
   can't extend the VM's deadline past its sandbox's maximum lifetime.
   - **daprd is stopped.** The VM ends at its deadline or within the documented margin after it, and
     never earlier.
   - **The driver is frozen.** The same applies.
   - **The driver is killed, and isn't restarted.** The VM ends when the driver does, or at its
     deadline or within the margin after it. It isn't killed early for any other reason.
   - **The driver is killed and restarted, before `Init`.** Before any later `Init`, the test tries
     claims, calls with the old values and retried Starts. If the chosen mechanism and any
     allowed cleanup permit it, a leased VM with a running Dapr job still exists when they are
     tried. Either way, no old VM can be claimed or used, and retried Starts never run the job
     again. Any old VM ends by its deadline.
   - **The driver is killed and restarted, after `Init`.** In a separate run, the same checks are
     made after `Init`, with the same VM condition and results.
   - **Both restart runs.** The claims and calls, including at least one retried Start with the old
     values, must reach the restarted driver. Attempts that fail because it can't be reached don't
     count. Whether a restarted driver may end an old leased VM early must be settled before either
     run. Both runs check that answer. A VM that ends with the driver doesn't count as ended early
     by the restarted driver.
7. **Host loss and failed creates**
   - **The VM's host is killed.** The controller reports that the runner or its sandbox was lost,
     and whether the stop was confirmed. It doesn't report that a particular GitHub job failed
     unless it has confirmed which GitHub job the runner took and that this job failed. It doesn't
     rerun the workflow or start the lost Dapr job again.
   - **The `active` record becomes `lost`** once the stop is confirmed or the recorded expiry plus
     the margin has passed, and not before. This happens even when no actor is active.
   - **daprd is made to fail at each step of create.** No Dapr job starts before a create
     returns the token. Any leftover VM that hasn't been claimed ends by its deadline.
   - **The last write of create is saved but not confirmed.** This is tested both with the new
     owner's `Claim` arriving first and with the old owner's `Release` arriving first. Both
     outcomes match **When create doesn't go to plan** in
     [Phase 1: leases and ownership](#phase-1-leases-and-ownership).
8. **Access and egress.** Another app in the namespace can't use, renew or delete a leased sandbox.
   Retrying the create from another app returns neither the sandbox nor its token. Blocked egress
   stays blocked, including through DNS.
9. **Components without leases.** With the metrics enabled, a component without leases makes no
   state-store calls per sandbox, and the benchmark gate still passes on bare metal.
10. **Metrics and the list.** Both are checked through a create, an actor move, an expiry and a host
    failure. Before the run, write down what must be observable, and where.
    - They match the real sandboxes, but only for what can be observed.
    - The list says which hosts didn't answer and what may be incomplete.
    - Metrics never show missing data as zero. How they show that their counts may be incomplete is
      an *open question* (see **Open questions for monitoring** in
      [Phase 1: monitoring](#phase-1-monitoring)). It must be settled before this test is run.
    - If an unleased ID is used again before the `Release` call for its old VM returns, the list
      has two entries that can be told apart. "Returns" doesn't mean that the VM is gone.
    - An app without the operator permission can't list another app's sandboxes. Unleased entries
      need the operator permission.
    - The metrics and the list never include secrets, activation tokens, commands or output.
11. **State stores.** This runs for each supported state store and configuration. Two creates of one
    ID at once give one record. Reads are strong: a read that starts after a write is confirmed
    returns that write or a newer one. A confirmed write survives failover. When two updates use the
    same ETag at once, only one succeeds, and the stale one changes nothing. Transactions are
    atomic. Updates and removals delayed until after a record is removed change nothing. This is
    tested after removal, whether or not a marker remains, and again after the ID is reused. If the
    chosen method can still give the new record the old ETag, the test makes them match before the
    stale write arrives.
12. **Competing owners.** When two owners use the same generation, the host accepts only one owner
    ID. An owner that learns it was replaced stops accepting calls. It doesn't release the VM,
    except after a failed create. Even then, the provider rejects the release if a new owner has
    already claimed the VM.
13. **Calls during a long `Exec`, renewals and deletes**
    - A long `Exec` doesn't block renewals, job reads, cancels or deletes.
    - Overlapping or conflicting renewals never move the deadline or the recorded expiry earlier.
    - **An interrupted delete, with enough time.** The lease is long enough, the next owner's claim
      is confirmed, and the provider can confirm that the VM is gone. The next owner finishes the
      delete. The record must become `released` before the recorded expiry plus the margin.
    - **An interrupted delete, without confirmation in time.** The provider doesn't confirm that the
      VM is gone before the recorded expiry plus the margin. The record becomes `lost` only after
      that time, and the delete isn't reported as done.
    - A delete is never reported as done before the provider confirms that the VM is gone.
14. **A long partition.** A partition lasts longer than the recorded expiry plus the margin.
    `leases` stays enabled on every host for the component. At least one run stops the new owner's
    `Claim` from reaching the provider, while the old owner can still reach the VM. Retries go
    through both owners.
    - No replacement is created while the record exists.
    - Whatever an old owner does in that time, retries with the same token never run the Dapr job
      twice or reach another VM.
    - Nothing reports the VM as stopped without confirmation.
15. **Removals and cleanup.** The open questions behind this test must be settled before it is run
    (see **Open questions** in [Phase 1: leases and ownership](#phase-1-leases-and-ownership)).
    - Planned removal of a host that has leases on it stops new sandboxes on that host. It honours
      existing leases up to the documented drain limit.
    - Removing a component stops new sandboxes for that component. It honours existing leases until
      they end, with no drain limit. The one exception is that the host removal limit may apply if
      the host is also being removed (see **Removing a component** in the open questions). It never
      triggers forced cleanup, which is a separate, explicit operation.
    - Records of sandboxes with no active actor, including those of failed creates, reach a final
      state. They are removed after, and never before, their retention time has passed.
    - Failed creates are limited as documented.
    - When leases are turned on or off, when hosts have different settings during a rollout, and
      when a component name is reused, no VM is created for an ID while its record exists, except
      for the one VM made by the original `Acquire` of the create that wrote the record. A retried
      create or a new owner never makes another. Turning leases on never gives an ID a leased VM
      while its unleased VM is still running. If one of these changes isn't allowed, it is rejected
      before it can do either.

**Phase dependencies.** Phase 1 depends on phase 0. Phase 2 builds on phase 1's ownership rules,
and phase 3 on phase 2's persistent lifecycle. A later phase never holds up an earlier one.
Passing a gate isn't enough to move a phase into the runtime (see
[Feature lifecycle outline](#feature-lifecycle-outline)).

The results below cover only disposable sandboxes without leases, served from the warm pool, under
the conditions stated with them. Other paths and failures are reported for comparison. They say
nothing about leases, jobs, egress or persistence.

#### Versions measured

- **Every result below was measured at upstream b0ce41dac** (patches 1–15).
- **The fix wave** (patches 16–27, up to 62e16213e) changes error paths only: release of a
  running command, the Acquire bound, error mapping, and the opt-in of the process driver. It
  does not change the measured fast path (POOL activation and exec), and it was not
  re-measured.

#### The metric and the gate

**The metric**
- **What is timed.** `timing.totalUs`, measured by the **caller's** daprd from receiving the
  exec request to sending the response.
- **What it includes:**
  - Dapr routing, including the cross-pod hop;
  - activation and the pool claim;
  - the driver handover;
  - the command in the guest.
- **The command.** A trivial one, `echo ok`, so the response follows its output directly.
- **The harness clock.** The harness records its own wall clock too, as `client` in
  `results/*/summary.md`.

**The gate.** It is for path (a), a new sandbox ID served from the warm pool, in two modes:
- requests one after another (sequential);
- a sustained 20 new sandboxes per second per host pod (rate 20).

**What passes**
- p99 under 100 ms;
- at most 1% errors;
- at most 1% late ticks in rate mode;
- at least 100 POOL rows.

**Which rows count.** Rows served by RESTORE in path (a) are left out of the gate's percentiles
and reported as `nonpool`. The benchmark is in `bench/`.

**The four paths**

| Path | What it measures | Component |
|---|---|---|
| (a) | new sandbox ID from the warm pool (the gate) | `py-fast` (pool of 8, refilled 4 at a time) |
| (b) | warm exec on an existing ID | `py-fast` |
| (c) | new ID with no pool: restore from the template snapshot | `py-restore` |
| (d) | new ID with no template: fresh boot | `py-boot` |

#### Kubernetes: the gate (bare metal)

`results/kind-linux/summary.md`:

`GATE PASS (sequential n=482 p99=16.44ms err=0.0% nonpool=3.6%; rate20 n=3600 p99=11.36ms err=0.0% nonpool=0.0% late=0.0%)`

**Host and versions**
- **Machine.** Bare metal (`systemd-detect-virt` = none): AMD Ryzen 9 5900X (12 cores,
  24 threads), 60 GiB RAM, Ubuntu 26.04 LTS, kernel 7.0.0-38-generic.
- **Cluster.** kind v0.29.0 (Kubernetes v1.33.1): 1 control plane and 2 workers.
- **Topology.** Two `sandbox-pool` pods, one per worker, and a separate `sandbox-caller` pod
  that runs the benchmark against its own daprd.
- **Software.** Dapr from the PoC branch at b0ce41dac, with mTLS on (the chart default),
  microsandbox 0.7.11 and image `python:3.12-slim`.

**Sequential**
- **Gate basis.** p99 16.44 ms over the 482 POOL rows of 500, with 0 errors.
- **Restores.** 18 of the 500 requests (3.6%) found the pool empty and were served by a restore.
- **Over all 500 rows** the p99 is 103.9 ms, and the restore rows took 92.9–133.3 ms.

**Rate 20 per host pod** (40 requests/s in total)
- p99 11.36 ms over 3600 rows: the 60 s run and the rate-20 point of the sweep, merged by the
  report;
- 0 errors, 100% POOL, 0 late ticks.

**Where the time goes**

Median breakdown of path (a) at rate 20 (`results/kind-linux/summary.md`), in ms:

| total | daprd (total − host) | activate | exec | other on the host |
|---|---|---|---|---|
| 7.18 | 0.54 | 0.32 | 6.29 | 0.03 |

- **Dapr's share.** The caller's routing, the cross-pod hop and the owner's actor activation add
  up to less than 1 ms of the 7.18 ms.
- **Exec.** It covers the driver's handover and the command in the guest; the timing does not
  separate them.

**Other paths and workloads** (sequential, p50 / p99 total):
- **path (b), warm exec:** 1.64 / 2.37 ms;
- **path (c), restore:** 81.98 / 92.16 ms (activation 75.84 ms p50);
- **path (d), cold boot:** 227.84 / 244.74 ms;
- **`python3 -c 'print(1)'` on a new ID:** 35.86 / 39.52 ms;
- **an import turn in a session on a new ID:** 66.25 / 72.27 ms. The turn runs
  `import json, decimal, email.parser; print(1)`, timed after the interpreter has started.

#### Local development: macOS

`results/mac-favordynmods/summary.md`:

`GATE PASS (sequential n=421 p99=17.79ms err=0.0% nonpool=15.8%; rate20 n=1795 p99=16.25ms err=0.0% nonpool=0.3% late=0.0%)`

**Setup**
- **Machine.** Mac16,7, Apple M4 Pro, 14 CPUs, 48 GiB RAM, macOS 27.0.1, Hypervisor.framework.
- **Deployment.** Self-hosted, one daprd that both hosts and calls.
- **Host state.** The Mac was swapping and loaded during the runs: load average about 10.

**Results**
- **Rate 20** (the single 60 s run, 1200 rows): p50 3.0 ms, p99 9.4 ms.
- **Sequential.** The run drained the pool: 79 of 500 rows were restores, so the p99 over all
  rows is 192.0 ms.

#### All four result sets

Total and exec time, p50 / p99, in ms (from `results/kind-linux/notes.md`).

| run | Mac total | Mac exec | Mac + favordynmods total | Mac + favordynmods exec | kind nested total | kind nested exec | kind bare metal total | kind bare metal exec |
|---|---|---|---|---|---|---|---|---|
| path a seq | 34.1 / 41.2 | 33.8 / 41.0 | 6.2 / 192.0 | 4.2 / 17.5 | 244.1 / 886.9 | 242.7 / 883.7 | 8.3 / 103.9 | 7.2 / 12.4 |
| path a rate20 | 35.2 / 42.9 | 34.9 / 42.1 | 3.0 / 9.4 | 2.8 / 9.2 | 20113.8 / 29706.0 | 9164.1 / 27363.0 | 7.2 / 11.4 | 6.3 / 10.6 |
| path b seq | 0.8 / 22.0 | 0.8 / 22.0 | 1.2 / 2.0 | 1.2 / 2.0 | 4.2 / 24.1 | 3.6 / 23.5 | 1.6 / 2.4 | 1.4 / 2.1 |
| path c seq | 93.1 / 111.7 | 29.3 / 38.2 | 97.4 / 127.6 | 2.8 / 4.2 | 290.1 / 538.9 | 149.9 / 323.7 | 82.0 / 92.2 | 5.6 / 6.6 |
| path d seq | 187.6 / 209.7 | 34.0 / 37.8 | 216.4 / 264.8 | 1.8 / 4.2 | 2533.3 / 3205.9 | 51.5 / 113.3 | 227.8 / 244.7 | 1.8 / 2.3 |

**The four sets**

| Set | Folder | Where it ran |
|---|---|---|
| Mac | `results/mac` | self-hosted, before the favordynmods fix |
| Mac + favordynmods | `results/mac-favordynmods` | self-hosted, with the fix |
| kind nested | `results/kind` | Lima VM on the same Mac |
| kind bare metal | `results/kind-linux` | the gate run |

**How to read the table**
- **Sequential rows** are over all rows, restores included. The gate uses POOL rows only:
  p99 16.44 ms on bare metal and 17.79 ms on the Mac with the fix.
- **"path a rate20"** is the single 60 s run:
  - Mac: one host, 20 requests/s in total;
  - kind: two host pods, 40 requests/s in total.
- **Nested kind** ran paths (c) and (d) with 100 requests each instead of 500. Its
  "path a rate20" cells come from the 21 successful rows of 2400: 99.1% of that run's requests
  failed.

**Caveat: kind on macOS under nested virtualization (`results/kind`) failed the gate.**

`GATE FAIL (sequential n=500 p99=886.88ms ...)`
- **The cause is the nested stack, not Dapr.** The microVM runs under KVM in a Lima VM, which
  itself runs under Apple's Virtualization framework, so every guest exit traps through two
  hypervisors.
- **Evidence:**
  - Activation was 0.4 ms p50 there too, but the first exec in a freshly restored VM took
    242.7 ms p50.
  - At rate 20 per pod, 99.1% of requests failed: 429 from the host's admission limit
    ("host is full: 32 sandboxes") while restores lagged, restore timeouts, and client
    timeouts.
  - The same deployment on bare metal passes.
- **The favordynmods fix on the nested cluster.** It cut path (a) from p50 780.9 ms to
  218.2–222.1 ms in live previews (`results/kind/notes.md`; not gate results). The rest is the
  first exec after a restore under nested KVM.

**Result files.** Each set's report, as the benchmark wrote it, is in [`resources/20261029-BRCS-sandbox-building-block/`](resources/20261029-BRCS-sandbox-building-block/): [bare metal](resources/20261029-BRCS-sandbox-building-block/kind-linux-summary.md), [Mac + favordynmods](resources/20261029-BRCS-sandbox-building-block/mac-favordynmods-summary.md), [nested kind](resources/20261029-BRCS-sandbox-building-block/kind-nested-summary.md), [Mac](resources/20261029-BRCS-sandbox-building-block/mac-summary.md). Raw CSVs and notes are in the [PoC repository](https://github.com/XavierGeerinck/poc-dapr-sandbox/tree/main/results).

Rate sweep on bare-metal kind (path (a), per host pod, 2 pods):

![Rate sweep, kind on bare metal](resources/20261029-BRCS-sandbox-building-block/kind-linux-rate-sweep.svg)

#### What the measurements showed

**1. A guest-kernel exec delay, and the fix** (`results/idle-cliff/notes.md`)

*The cause*
- In microsandbox 0.7.11, the guest agent (agentd) moves every exec child into a cgroup by
  writing `cgroup.procs`.
- In the guest kernel, libkrunfw Linux 6.12.113 (aarch64, `CONFIG_HZ=100`), that write waits for
  one RCU grace period whenever the VM has been idle for longer than about one grace period.
- So any exec after more than about 20–25 ms of idle paid about 28 ms. A pooled VM always idles
  that long before its handout.

*The fix*
- Remount cgroup2 with `favordynmods` in the template's `setup`; restored VMs inherit it.
- Measured on the driver's backend without Dapr, on the Mac (Apple M4 Pro, Hypervisor.framework),
  exec p50 after ≥ 20 ms of idle went from 28.1–31.6 ms to 2.2–3.5 ms.
- Under KVM, the nested-kind gap table (`results/kind/notes.md`, live previews) shows the same
  plateau and the same fix.
- In Dapr on the Mac (`results/mac` against `results/mac-favordynmods`):
  - path (a) exec p50 went from 33.8 ms to 4.2 ms;
  - the rate-20 p99 went from 42.9 ms to 9.4 ms.
- Every component in the PoC carries this `setup`.

*Upstream.* The proper fix is for agentd to mount cgroup2 with `favordynmods`. A draft issue
for microsandbox is in [`proposal/microsandbox-issue.md`](https://github.com/XavierGeerinck/poc-dapr-sandbox/blob/main/proposal/microsandbox-issue.md).

**2. Side effect: a non-empty `setup` gives the template a network device**
- **Why.** The template VM keeps its network while `setup` runs, and a full restore cannot drop
  a captured device. Restored VMs carry an `eth0`, though their network policy refuses every
  connection.
- **Path (c), Mac baseline to Mac with the fix:**
  - restore activation p50 went from 63.6 ms to 94.5 ms;
  - total went from 93.1 / 111.7 ms to 97.4 / 127.6 ms (p50 / p99).
- **This is a reading, not an isolated measurement.** Each is one run on a loaded Mac.
- **Path (d)** runs `setup` in every booted VM, and its activation p50 rose from 154.4 ms to
  214.5 ms.
- **A possible fix.** The driver, or the upstream agentd fix, could apply the remount without a
  network device.

**3. Warm-up: `warmupCommand`, opt-in and off by default**
- **What it does.** It runs a no-op in each pooled VM before handout.
- **Its premise was wrong on the Mac.** The cost was not a first exec but the idle delay in
  finding 1. With the warm-up, the first exec after handout was 29.6–31.0 ms; without it,
  32.0–32.7 ms (p50, 3 runs). It cost about 30–33 ms per refill (`results/mac/notes.md`).
- **On nested kind** (live, not gate results; `results/kind/notes.md`):
  - **Sparse traffic, where it helps.** With 10 IDs spaced 5 s apart, p50 went from 199.9 ms
    to 72.5 ms.
  - **Back-to-back traffic, where it hurts.** p50 went from 237.6 ms to 489.7 ms and p90 from
    371.4 ms to 1171.5 ms.
  - **Why it hurts.** Each refill's warm-up took 0.3–3.8 s and competed with live requests.
- **Bare metal.** It was not measured there.
- **The committed configuration leaves it off.**

**4. The next bottleneck is warm-pool refill, not Dapr** (`results/kind-linux/notes.md`)

*Rate sweep on bare metal (per host pod; pool of 8, 4 refills in parallel, per pod)*

| Rate per pod | What happened |
|---|---|
| 10 and 20/s | every request was POOL; p99 7.90 and 11.36 ms |
| 40/s | 19.7% fell back to RESTORE; p99 208.6 ms |
| 80 and 160/s | the pool was exhausted and restores lagged, so the hosts reached their admission limit (`maxSandboxesPerHost`); 48.6% and 75.5% of requests got 429 |

*Sequential back-to-back requests on bare metal* hit RESTORE 18 times in 500.
- A sequential client takes about 8 ms per request across two pods.
- A restore takes about 76 ms of activation, 4 at a time per pod.
- So the client drains warm VMs faster than the pool restores them. This is the run's reading,
  not a separate measurement.

*Future work:* capacity-aware placement and refill tuning (pool size, refill concurrency).

## Completion Checklist

The items are grouped by phase. The ticked items were done in the PoC, and all the others are
still to do. A tick doesn't mean that a phase gate has passed, because none has been run. The
linked sections have the details.

**Phase 0: PoC and move**

*Runtime (`dapr/dapr`)*
- [x] Component category `sandbox` and the pluggable contract `dapr/proto/components/v1/sandbox.proto` (PoC).
- [x] Internal actor target `pkg/actors/targets/sandbox`, and `pkg/runtime/sandboxhost` for readiness, registration and reconcile (PoC).
- [x] Alpha runtime API: HTTP routes and gRPC methods, error codes (PoC).
- [x] Built-in `sandbox.process` reference driver (PoC).
- [x] Cross-app access to hosted sandbox actor types under mTLS (PoC, patches 14, 15 and 27; needs security review).
- [x] Unit tests (`pkg/actors/targets/sandbox`, `pkg/api/{grpc,http,universal}`, `pkg/components/sandbox/...`, `pkg/runtime/sandboxhost`, `pkg/runtime/processor/sandbox`) and integration tests (`tests/integration/suite/daprd/sandbox`, including `crossappmtls` with Sentry) (PoC).

*Components and drivers*
- [x] A microVM driver as a pluggable component (Rust, microsandbox 0.7.11, KVM and Hypervisor.framework): proof of concept, outside `dapr/dapr`.

*The move and its gate*
- [ ] Move the PoC into `dapr-sandbox`, once its repository is ready, so that it builds and its
  tests pass there.
- [ ] Pass the benchmark gate on bare metal, in the new repository.
- [ ] Finish the security review of the ACL change.
- [ ] Never reuse instance IDs, including across restarts: move the microVM driver's fix, check
  every provider, and add a contract test that each in-tree provider and the microVM driver pass
  (see [Known limitations](#known-limitations)). Review how random IDs are made.
- [ ] An end-to-end test of a real clean restart of the microVM driver, with real VMs and daprd.
- [ ] Show that both ID tests fail on the unfixed driver, as **Phase 0 ID tests** in
  [Phase gates](#phase-gates) requires, and then pass them with the fix.

**Phase 1**

*Driver contract and capabilities* (see
[Proposed driver contract changes](#proposed-driver-contract-changes))
- [ ] Capability names in `Features`, and the component metadata that declares what it needs. daprd
  refuses to load a component whose needs aren't met, and names each missing capability.
- [ ] A generation, owner ID, lease duration and maximum lifetime in `Acquire`. The provider checks
  and keeps the activation token that `Acquire` already carries.
- [ ] `Claim` and `RenewLease`.
- [ ] The activation token, generation and owner ID on `Claim` and every call to a leased VM,
  including `Release`. The provider stores them and checks them atomically.
- [ ] `JobStart`, `JobGet`, `JobReadOutput` and `JobCancel`.
- [ ] A way for the provider to confirm that a VM is gone.
- [ ] `Init` that reattaches to existing VMs when the configuration is unchanged and the driver has
  kept running. After a change with `leases` still enabled, and the driver still running, leased VMs
  keep their old configuration. After a driver restart, it never reattaches leased VMs.
- [ ] `Reconcile` that protects leased and persistent instances.
- [ ] An optional stats RPC for pool counts and capacity.
- [ ] Contract tests for each phase 1 capability, and the named contract and API checks in the
  [phase 1 gate](#phase-gates). A provider must pass a capability's contract tests before its docs
  claim support.

*Leases and ownership* (see [Phase 1: leases and ownership](#phase-1-leases-and-ownership))
- [ ] Create-if-absent writes and strong reads in the actor state path, and any changes that state
  stores need, without changing user-defined actors. Test all the state-store requirements on each
  supported store and configuration.
- [ ] The record: its states, stop status and maximum lifetime, compare-and-swap updates and
  removal, and how long it is kept. This includes marking records `lost` and removing them when no
  actor is active, and making delayed updates and removals fail once their record is gone.
- [ ] A safe answer for turning leases on or off, different settings during a rollout, and reused
  component names. How is an *open question*.
- [ ] A documented limit on failed creates.
- [ ] Explicit create, renewal and delete, with the activation token required on calls to leased
  sandboxes, and the *unreachable* error.
- [ ] Takeover by a new owner, with a new owner ID and generation, and the rules for replaced
  owners, unclear writes and failed creates.
- [ ] The host locator and the host-to-host route.
- [ ] Lease deadlines and maximum lifetimes that are enforced, including when daprd has stopped, or
  the driver has stopped or is frozen.
- [ ] Planned host removal that stops new sandboxes and honours existing leases up to the documented
  drain limit.
- [ ] Component removal that stops new sandboxes and honours existing leases until they end, with a
  separate, explicit forced cleanup. Which limit applies if the host is also being removed is an
  *open question*.

*Jobs* (see [Phase 1: jobs](#phase-1-jobs))
- [ ] The job API: one `jobId` per VM lifetime, bounded output, safe retries of Start, and specs,
  including stdin, compared by keyed hash.
- [ ] Lease renewals, job reads, cancels and deletes that don't wait for the actor's turn.

*GitHub runner example* (see [Phase 1: the GitHub runner](#phase-1-the-github-runner))
- [ ] The controller app and the wrapper that passes the runner its configuration inside the VM.

*Security* (see [Phase 1: security](#phase-1-security))
- [ ] Per-sandbox owner binding for leased sandboxes.
- [ ] mTLS required for leases and jobs, with the limits on the development-only opt-out.
- [ ] The `egress` capability: denied by default, with rules enforced outside the guest, including
  for DNS.
- [ ] Secrets kept out of Dapr's state, logs and traces, and out of templates and warm VMs.
- [ ] Security review of the host-to-host route.

*Monitoring* (see [Phase 1: monitoring](#phase-1-monitoring))
- [ ] Metrics, per host and component: sandboxes by state; pool depth (warm VMs), live and filling
  VMs, and capacity; acquire path, and acquire (activation) latency; `Exec` latency; Dapr jobs by
  result; lease renewals and expiries; owner takeovers; and lost sandboxes. Sandbox IDs are never
  labels, and missing data never shows as zero. Metrics never include secrets, activation tokens,
  commands or output. How metrics show that their counts may be incomplete is an *open question*.
- [ ] Tracking of unleased sandboxes in daprd's memory, and the paginated list, with its access
  rules and operator permission. The list shows what may be missing.
- [ ] A Grafana dashboard for the metrics.

*Open questions and the gate*
- [ ] Answer the phase 1 open questions in the sections linked above. The
  [phase 1 gate](#phase-gates) says which ones it needs, and which are optional.
- [ ] Pass all 15 phase 1 tests, every phase 1 capability's contract tests and the three named
  checks.

**Phase 2** (see [Phases 2 and 3: outline](#phases-2-and-3-outline))
- [ ] A spike to find out whether Dagger works in microsandbox. This comes first.
- [ ] The persistent lifecycle and per-sandbox settings (image and resources), with explicit create
  and a separate persistent delete.
- [ ] The `disk` capability: attach and detach, with the old VM stopped from writing before a new
  one attaches the disk. Includes its contract tests and the fault test.
- [ ] The `endpoint` capability: endpoint lookup and authentication. Includes its contract tests and
  the security review of the authentication.
- [ ] The Dagger engine example: Dagger runs in the VM, its cache survives a VM restart, and the
  engine isn't stopped just because no actor calls arrive.
- [ ] Answer the phase 2 open questions, and pass the [phase 2 gate](#phase-gates).

**Phase 3** (see [Phases 2 and 3: outline](#phases-2-and-3-outline))
- [ ] The `suspend` capability, with `Suspend` and `Resume` and their contract tests. It replaces
  the earlier idea of saving and restoring a sandbox. Where snapshots are stored is an *open
  question*.
- [ ] Resume under the same ID with the promised state. A failed resume never silently starts
  empty, and falling back to a disk-only restore must be explicit.
- [ ] Answer the phase 3 open questions, and pass the [phase 3 gate](#phase-gates).

**Before beta, and other work**

*Needed before beta*
- [ ] Per-sandbox owner binding for unleased sandboxes.
- [ ] End-to-end tests on Kubernetes in the dapr/dapr e2e suite.
- [ ] Alpha client methods in the Go, Python, .NET, Java and JavaScript SDKs.
- [ ] Decide where pluggable drivers, including the Rust driver, are hosted and released:
  `components-contrib` or separate repositories. They stay outside daprd.

*Provider refactor and runtime moves* (see
[Proposed driver contract changes](#proposed-driver-contract-changes))
- [ ] Put the Go interface, the in-process providers (including `sandbox.process`) and the
  conformance suite in components-contrib, without changing the gRPC contract. This must be done
  before any phase moves into the runtime.
- [ ] The `sandbox.agentsandbox` provider, core-only at first (see
  [Providers and languages](#providers-and-languages)).
- [ ] Before each phase moves into the runtime, move its interface additions and contract tests to
  components-contrib, and get maintainer approval.

*Runtime (`dapr/dapr`)*
- [ ] The smaller gaps from the PoC's reviews, listed in [`docs/poc-known-gaps.md`](https://github.com/XavierGeerinck/poc-dapr-sandbox/blob/main/docs/poc-known-gaps.md), including sign-offs and a history cleanup before a dapr/dapr PR.
- [ ] Report an oversized response as an output error, not 429.
- [ ] Optional preview feature flag.

*Components and drivers*
- [ ] A Cloud Hypervisor driver (`/dev/mshv`, AKS Pod Sandboxing).
- [ ] An unprivileged KVM device plugin route.

*Documentation (`dapr/docs`)*
- [ ] Building block overview and API reference.
- [ ] Component reference for `sandbox` components.
- [ ] Operations: `--max-body-size 16Mi`, the privileged driver container, `singleProcessOOMKill`, and the sidecar start order.
- [ ] The limitations above: lost sandboxes, full hosts, the template's scope, and the security model.
