# Revised operation seams

This is a proposed deployment and logical decomposition, not a claim of deployed services. One graph Durable Object (DO) owns each independent graph's authority; graph-wide transactional state is not split across Workers. No cross-object atomicity is assumed.

```mermaid
flowchart LR
  Client[Authenticated client] -->|HTTP JSON| Ingress[Admission and routing Worker]
  Deja[Deja policy adapter: provisional] -->|scoped private binding| Ingress
  Ingress -->|verified graph and operation| Graph[Graph DO: SQLite authority and embedded evaluator]
  Graph -->|bounded immutable revision| Eval[Pure evaluator: TypeScript or Rust Wasm]
  Eval -->|decision| Graph
  Graph -->|result or frame| Ingress
  Ingress -->|release authorization| Control
  Control -->|scope and generation decision| Ingress
  Ingress -->|authorized result or frame| Client
  Ingress -->|authorized result or frame| Deja
  Operator[Independent operator access] --> Control[Operator lifecycle and recovery]
  Control -->|fenced authority| Graph
  Graph -. proposed encrypted redo .-> Recovery[R2: immutable redo and conditional head]
```

| Operation and source | Caller / boundary | Owner and authoritative outcome | Failure and unresolved question |
| --- | --- | --- | --- |
| Schema write/read F-001, C-001/002; source profile | Scoped caller → HTTP admission → graph | Graph commits schema version and revision atomically; evaluator compiles against selected revision. Reads return selected revision. | Reject invalid or unsupported DSL without modifying head. Exact compiler subset and diagnostics await W-001/W-002/W-004. |
| Tuple mutation F-003, C-002/003 | Authorized writer → private graph binding | Graph validates scope and preconditions, atomically records tuples, revision and idempotency digest/receipt; graph is sole writer. | Ambiguous reply retries return same receipt for matching authorized scope and body; conflict on changed body. Production acknowledgment durability requires separate recovery qualification W-013–W-015. |
| Point check F-002, bulk F-004, C-001/002/003 | Authorized reader → graph-selected snapshot → evaluator | Evaluator uses one schema and tuple revision, returns decision and checked revision. Bulk is bounded and shares revision. | No guessed allow when dependency, token, limits or evaluator fail. Conditional caveats and target error shapes need oracle evidence. |
| Relationship read F-005, lookup F-006 | Scoped reader → graph/evaluator | Graph selects retained revision; list/lookup returns bounded results and revision-bound cursor. Lookup and direct check have different semantics. | Cursor must bind graph, epoch, filter, ordering and revision; expiry and incomplete streams are explicit. Ordering and resource limits remain open. |
| Watch F-007 | Scoped subscriber → graph history | Graph supplies committed changes/checkpoints; resume strictly after the last complete checkpoint the subscriber received and persisted. Server release does not prove receipt; replay can duplicate whole or partial batches. | Disconnect, replay duplicates, backpressure and retention require W-015/W-016; transport is independently qualified. |
| Graph administration F-008, C-006 | Independently authenticated operator → separate lifecycle authority | Operator control fences admission, authority generation, pause/restore/transfer; graph remains data authority. | No stale authority or credential may emit an allow; recovery durability, cutover and rollback remain unproven. |
| Native client transport F-009 | Native client → separately qualified transport | No owner or implementation selected. W-019 evaluates public-beta path and streaming, entitlement and SDK interoperability. | Disable or defer absent proof; HTTP gateway success proves neither gRPC nor streaming. |

Admission verifies identity, graph and operation scopes before invoking a private binding, which rechecks scope. Proposed graph-bound opaque signed tokens carry dataset epoch and revision; foreign, malformed, future or expired tokens fail explicitly. Exact retained revisions may return historical allows. At-least-as-fresh requires a valid retained token and selects the current safe head at or above its revision; fully consistent and omitted/minimize-latency select safe head in this target profile. These safe-head and provenance choices are target differences, not presumed upstream behavior. Retention and revocation windows are not yet agreed.

C-001's historical Go/Wasm spike is superseded as a future language choice. Compare a bounded Rust/Wasm evaluator with a TypeScript host and the pinned native Go oracle using identical synthetic workloads; measure correctness, startup, CPU, memory and serialization. No performance or compatibility result is established.

Bootstrap, lifecycle and cleanup must not depend on the policy service it bootstraps: a separately authorized operator provisions isolated account resources and bindings, supplies scoped secrets, verifies a first synthetic operation, and can fence, roll back, revoke and remove resources with readback. Exact account tier, permissions, provider coverage, retention/deletion guarantees and independent recovery are unqualified. Where self-service cannot be proven, narrow or defer the affected capability; local deletion is not evidence of provider-side disposal.

Mutation requests require an idempotency key scoped to graph, logical dataset epoch, authenticated stable caller and RPC. Authenticate and authorize before receipt lookup. Store a digest of the canonical decoded body and original receipt atomically with the mutation; a matching retry within the proposed 24-hour retention returns that receipt, while changed content conflicts and a missing key returns 400. After expiry receipt absence does not prove failure; inspect current state. Recheck scope for receipt retrieval. Cursors bind graph, epoch, filter, ordering and revision, and incompatible reuse is rejected. These target-specific values remain proposals pending W-001 and implementation qualification.

## Candidate deployment and alternatives

The initial serving candidate is one admission Worker, private graph DO instances with a bounded pure evaluator embedded at one immutable revision, and a separately authenticated control DO for routing, credential generation and lifecycle. The graph transaction owns schema, tuples, revisions, staged intent, receipts and ordered history. Control, graph, R2 and Deja D1 have separate transaction boundaries. Routing is a proposal and service bindings carry scoped caller context, never an unverified graph claim. Admission and graph both enforce scope; independent operator credentials can restore or fence the system without policy evaluation.

A separately deployed evaluator might isolate CPU and releases, but introduces revision serialization, copies, deployment skew and another failure boundary; measure it before splitting. D1 sessions are an alternative storage design, not evidence of an equivalent single-graph transaction and consistency contract. A graph DO is a candidate atomic authority, not proof of account-scale capacity or disaster recovery. Bound graph traversal, concurrency and Watch; qualify graph size, hotspots and budget failure. Compare retained-snapshot and transaction semantics before choosing a different authority.

Queues and K2 may carry derived fan-out or wake-ups, never mutation commit or Watch authority. Their delivery and ordering do not establish cross-store exactly-once processing. Workflows may orchestrate idempotent fenced recovery, not own the commit; KV can cache only reconstructible data tagged with graph, epoch and revision. A cache miss or stale entry cannot downgrade requested freshness. See [provider evidence](sources.md#provider-evidence) for the dated inputs and qualification limits.

At result or Watch-frame release, recheck caller scope and the relevant authority and credential generation. A frame already authorized and emitted before a fence may arrive afterwards; strict drain is a separate end-to-end guarantee, requiring a defined fence, delivery boundary and proof. Bulk decisions share one selected revision. Typed conditional, invalid-token, expired, unavailable and budget outcomes are distinct from allow and deny; never turn an evaluator failure into an allow.

## Proposed recovery protocol

Production recovery is a conditional design for W-013–W-015, not a property of the local transaction. With a current control generation, stage one mutation and its original idempotency key, digest and receipt invisibly in the graph. Encrypt an immutable redo record with an authenticated chain, then conditionally advance a generation-bound R2 head. Only after that succeeds may the graph finalize the revision, make it visible and acknowledge the write. No atomic transaction spans those stores. Secret/key ownership, key rotation, R2 permissions, conditional writes and durability assumptions require qualification.

For handover, first fence new admission and unsent result/frame release, and serialize the transition through independent control. Read the R2 head, verify its expected old generation and capture its ETag from that same read; conditionally advance the head to the new generation with that ETag before replacing or activating a graph. This prevents an old graph from sealing a staged redo against the old head after the switch. Independently read back and compare control generation, serving graph identity and sealed-head identity before activating the replacement. A CAS conflict, missing or ambiguous response, or any control/head mismatch holds admission and egress fenced until reconciled; do not infer success from an orphan record.

On ambiguous failure, keep the graph fenced while reconciling graph state, control generation and sealed head. A sealed but unfinalized head is replayed idempotently before reopening; an orphan redo is not an acknowledged success. Missing, corrupt, incomplete or mismatched chains and stale generations remain fenced. Recovery must preserve revision, request identity and original receipt, and independently verify a post-backup revoke and receipt after replacing a lost primary. Same-object point-in-time recovery is not evidence of independent replacement. The historical proposed zero acknowledged-write loss and 60-minute recovery target apply only within its bounded survivor fault model; neither is measured or accepted here.

## Evaluator qualification

Compare a bounded Rust/Wasm evaluator hosted in TypeScript with a TypeScript evaluator against the pinned native Go oracle. Use matching schema, graph, caveat and error fixtures; measure parity, ABI serialization, cold/warm startup, CPU, latency and memory in paired local and hosted runs. The native Go process is an oracle, not a proposed Wasm runtime. Wasm size, host limits, schema support and deployment skew remain open; do not infer performance or compatibility before W-001 and the comparison are run.

## Independent bootstrap and retirement

A separately authenticated operator establishes account/tier and state backend, provisions isolated graph/control resources and private bindings, supplies scoped secrets, then runs synthetic smoke checks before enabling traffic. For rollback, fence admission, resolve in-flight writes and delivery, revoke scoped credentials, restore a verified authority and test fresh denial. For teardown, drain and reconcile, revoke access, remove temporary resources and independently read back supported deletion state. Exact actor permissions, provider APIs, quotas, secret recovery and deletion guarantees require account-specific self-service qualification. Where provider-only intervention is necessary, defer or narrow that capability; no Support dependency or provider-side disposal is assumed.

<!-- OBS-v1 -->
## Worker observability acceptance

Each active role inherits the stage-specific signal contract and operation proof. Embedded work uses the serving host. Preserve explicitly disabled roles and document their activation gate. See [Melange OBS-v1](observability.md#task-observe).
