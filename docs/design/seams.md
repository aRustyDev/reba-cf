# Initial operation seams

This is a proposed logical decomposition, not a commitment to independent deployables. One graph Durable Object (DO) owns each independent graph's authority; graph-wide transactional state is not split across Workers. No cross-object atomicity is assumed.

```mermaid
flowchart LR
  Client[Authenticated client] -->|HTTP JSON| Ingress[Admission and routing Worker]
  Deja[Deja policy adapter: provisional] -->|scoped private binding| Ingress
  Ingress -->|verified graph and operation| Graph[Graph DO: SQLite authority]
  Graph -->|revision-pinned reads| Eval[Evaluator: TypeScript host and candidate Rust Wasm]
  Operator[Independent operator access] --> Control[Operator lifecycle and recovery]
  Control -->|fenced authority| Graph
  Graph -. future sealed recovery .-> Recovery[Separate recovery storage]
```

| Operation and source | Caller / boundary | Owner and authoritative outcome | Failure and unresolved question |
| --- | --- | --- | --- |
| Schema write/read F-001, C-001/002; source profile | Scoped caller → HTTP admission → graph | Graph commits schema version and revision atomically; evaluator compiles against selected revision. Reads return selected revision. | Reject invalid or unsupported DSL without modifying head. Exact compiler subset and diagnostics await W-001/W-002/W-004. |
| Tuple mutation F-003, C-002/003 | Authorized writer → private graph binding | Graph validates scope and preconditions, atomically records tuples, revision and idempotency digest/receipt; graph is sole writer. | Ambiguous reply retries return same receipt for matching authorized scope and body; conflict on changed body. Production acknowledgment durability requires separate recovery qualification W-013–W-015. |
| Point check F-002, bulk F-004, C-001/002/003 | Authorized reader → graph-selected snapshot → evaluator | Evaluator uses one schema and tuple revision, returns decision and checked revision. Bulk is bounded and shares revision. | No guessed allow when dependency, token, limits or evaluator fail. Conditional caveats and target error shapes need oracle evidence. |
| Relationship read F-005, lookup F-006 | Scoped reader → graph/evaluator | Graph selects retained revision; list/lookup returns bounded results and revision-bound cursor. Lookup and direct check have different semantics. | Cursor must bind graph, epoch, filter and revision; expiry and incomplete streams are explicit. Ordering and resource limits remain open. |
| Watch F-007 | Scoped subscriber → graph history | Graph supplies committed changes/checkpoints; replay uses complete retained cursor boundaries. | Disconnect, replay duplicates, backpressure and retention require W-015/W-016; transport is independently qualified. |
| Graph administration F-008, C-006 | Independently authenticated operator → separate lifecycle authority | Operator control fences admission, authority generation, pause/restore/transfer; graph remains data authority. | No stale authority or credential may emit an allow; recovery durability, cutover and rollback remain unproven. |
| Native client transport F-009 | Native client → separately qualified transport | No owner or implementation selected. W-019 evaluates public-beta path and streaming, entitlement and SDK interoperability. | Disable or defer absent proof; HTTP gateway success proves neither gRPC nor streaming. |

Admission verifies identity, graph and operation scopes before invoking a private binding, which rechecks scope. Proposed graph-bound opaque signed tokens carry dataset epoch and revision; foreign, malformed, future or expired tokens fail explicitly. Exact retained revisions may return historical allows. At-least-as-fresh selects a revision no older than its token; fully consistent and omitted/minimize-latency select safe head in this target profile. These safe-head and provenance choices are target differences, not presumed upstream behavior. Retention and revocation windows are not yet agreed.

C-001's historical Go/Wasm spike is superseded as a future language choice. Compare a bounded Rust/Wasm evaluator with a TypeScript host and the pinned native Go oracle using identical synthetic workloads; measure correctness, startup, CPU, memory and serialization. No performance or compatibility result is established.

Bootstrap, lifecycle and cleanup must not depend on the policy service it bootstraps: a separately authorized operator provisions isolated account resources and bindings, supplies scoped secrets, verifies a first synthetic operation, and can fence, roll back, revoke and remove resources with readback. Exact account tier, permissions, provider coverage, retention/deletion guarantees and independent recovery are unqualified. Where self-service cannot be proven, narrow or defer the affected capability; local deletion is not evidence of provider-side disposal.
