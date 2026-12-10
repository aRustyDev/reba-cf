# Service flow map and lifecycle

All diagrams are proposed; no implementation or hosted evidence exists. [Admission](admission.md), [Graph](graph.md), [Control/recovery](control.md) and the embedded [evaluator](evaluator.md) define their respective contracts. [Source ledger](../sources.md) records pins and scope; all ownership remains open.

```mermaid
flowchart LR
 C[Authenticated HTTP client] -->|public HTTP| A[Admission Worker]
 D[Deja adapter] -->|authenticated scoped private binding| A
 A -->|scoped envelope| G[Private Graph DO]
 G --> E[Embedded bounded evaluator]
 E --> G
 G -->|result or complete frame| A
 A -->|release check| K[Independent Control DO]
 K --> A
 A -->|authorized result| C
 A -->|authorized result| D
 O[Independent operator] --> K
 K -->|fenced lifecycle| G
 G -. encrypted redo and head CAS .-> R[R2 recovery journal]
```

The serving deployment is a candidate; Workflow, Queue/K2, KV, D1 and native gRPC are deferred alternatives. They do not own committed history or authority. F-001–F-009 and C-001–C-006 map through the [seams](../seams.md), and W-001–W-020 retain the original work dependencies in the read-only historical source.

## Mutation, replay and old-token check

```mermaid
sequenceDiagram
 participant C as Client
 participant A as Admission
 participant G as Graph
 participant K as Control
 participant R as R2
 C->>A: Grant with scoped key
 A->>G: Verified versioned envelope
 G->>G: Stage invisible mutation and receipt
 G->>R: Encrypted redo then generation/ETag head CAS
 R-->>G: Sealed head
 G->>G: Finalize revision r1
 G-->>A: Receipt r1
 A->>K: Recheck caller scope and generations
 K-->>A: Release authorized
 A-->>C: Receipt r1 (may be lost)
 C->>A: Retry same key and body
 A->>G: Reauthenticate scoped retry
 G-->>A: Original receipt r1
 A->>K: Recheck release
 K-->>A: Authorized
 A-->>C: Original receipt r1
 C->>A: Revoke with new key
 A->>G: Stage, seal and finalize r2
 G-->>A: Revoke receipt r2
 A->>K: Recheck release
 K-->>A: Authorized
 A-->>C: Receipt r2
 C->>A: Check at least as fresh as old token r1
 A->>G: Validate retained token, select current safe head >= r1
 G-->>A: Deny at current head >= r2
 A->>K: Recheck release
 K-->>A: Authorized
 A-->>C: Deny and checked revision
```

A local PoC may instead acknowledge its local SQLite transaction and cannot claim the production journal's primary-loss guarantee. A matching retry returns the receipt only after renewed scope checks; different digest conflicts and foreign principal cannot retrieve it. Unknown seal or finalize remains fenced until reconciled.

## Watch and delivery fence

```mermaid
flowchart TD
 S[Authorized Watch request] --> V[Validate scope, cursor and retained revision]
 V --> H[Read next committed revision batch]
 H --> N[Select next frame in batch]
 N --> F[Recheck scope and generations for frame]
 F -->|authorized| D[Emit frame and advance frame position]
 F -->|fenced or revoked| X[Stop unsent frames and checkpoint]
 D --> B{More frames in batch?}
 B -->|yes| N
 B -->|no| Q[Independently recheck checkpoint release]
 Q -->|fenced or revoked| X
 Q -->|authorized| P[Emit full-revision checkpoint]
 P --> W{Window expired or disconnected?}
 W -->|no| H
 W -->|yes| Z[Resume after subscriber received and persisted checkpoint]
```

A fence after the final frame but before checkpoint release suppresses that checkpoint; resume strictly after the last complete checkpoint the subscriber received and persisted. Server release does not prove receipt; a lost checkpoint may replay whole or partial batches. Already authorized bytes may reach the client after the fence. An expired or foreign cursor requires rebootstrap; slow consumers and budget exhaustion must not look like complete results.

## Recovery, handover and state

```mermaid
stateDiagram-v2
 [*] --> Fenced: bootstrap
 Fenced --> Verifying: authenticated operator and keys
 Verifying --> Active: control/head identity and chain match
 Verifying --> Fenced: mismatch or ambiguity
 Active --> Staged: admitted mutation
 Staged --> Sealed: encrypted redo and conditional head CAS
 Staged --> Fenced: seal ambiguous or conflict
 Sealed --> Active: finalize before visible/ack
 Sealed --> Fenced: finalize failure
 Active --> Fenced: pause, revoke, loss or handover
 Fenced --> Replaying: verified sealed tail
 Replaying --> Verifying: restore and compare receipts
 Replaying --> Fenced: missing/corrupt tail
```

On handover, fence admission and unsent egress, read head generation and ETag together, CAS to the next generation before replacement, then independently read back control/head/graph identity before reopening. Old-generation seal must fail; missing or ambiguous results stay fenced. An orphan record is not success. Restore an independently recorded post-backup revoke and receipt before activation. See [Control](control.md#seal-and-handover).

## Deja check to effect

```mermaid
sequenceDiagram
 participant D as Deja protected write
 participant A as Admission
 participant G as Graph
 participant K as Control
 D->>A: Authenticated private binding and verified principal assertion
 A->>A: Derive tenant and operation scope and reject spoofed claims
 A->>G: Scoped current check
 G->>G: Select current safe head
 G-->>A: Decision and revision
 A->>K: Authorize result release
 K-->>A: Authorized
 A-->>D: Allow and provenance
 Note over D,G: Revocation can occur before Deja effect
 D->>D: Enforce agreed allow-to-effect deadline
 D->>D: Commit effect or fail closed
```

Deja owns its effect, Melange owns relationships and decision revision. Bilaterally accepted numeric check-to-effect and acknowledged-revoke-to-denial windows, including retries, caching and clock skew, remain open. A strict zero window requires separately qualified coordination. Conditional, stale, foreign and unavailable outcomes cannot authorize a protected write; independent Access and recovery remain available. Test a revoke between check and effect and measure both windows.

## Bootstrap and retirement

```mermaid
flowchart LR
 I[Independent operator and key custody] --> P[Provision isolated state and private bindings]
 P --> V[Verify control/head identity and keys]
 V --> S[Synthetic positive, negative, revoke and recovery checks]
 S --> E[Enable scoped public routes]
 E --> F[Fence admission and egress for rollback or teardown]
 F --> D[Drain and reconcile sealed writes]
 D --> R[Revoke credentials and preserve required evidence]
 R --> X[Remove resources and verify supported readback]
```

Every step is proposed. Account roles, limits, self-service availability, key custody, retention and deletion guarantees are open; unsupported provider-dependent operations must be narrowed or deferred, not assumed. Do not treat local deletion as evidence of provider-side disposal.
