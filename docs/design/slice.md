# First synthetic slice

This proposed local flow exercises [W-008](https://github.com/aRustyDev/reba-cf/issues/8), after its original prerequisites W-001 → W-002/W-003 → W-004 → W-005/W-006 → W-007. No steps have been executed at the seed.

```mermaid
sequenceDiagram
  participant C as Scoped synthetic client
  participant A as Admission
  participant G as Graph DO
  participant E as Evaluator
  C->>A: Write schema and grant with request keys
  A->>G: Verify graph and operation scope
  G-->>C: Commit and return grant revision r1
  C->>A: Check at least as fresh as r1
  A->>G: Select one retained revision
  G->>E: Evaluate schema and tuples at revision
  E-->>C: Allow and checked revision
  C->>A: Revoke with request key
  A->>G: Atomically commit deletion and receipt
  G-->>C: Revocation revision r2
  C->>A: Check at least as fresh as r2
  A->>G: Select revision >= r2
  G->>E: Evaluate at selected revision
  E-->>C: Deny and checked revision
```

Use synthetic tenants A and B, a document, and a viewer relationship. Establish scoped operator identity and graph A, install a valid schema, grant A's viewer, and prove allow at or after r1. Revoke and prove deny at or after r2. An exact retained r1 may still allow and must never substitute for a current authorization decision. A foreign tenant credential, graph token or cursor must not reveal a decision or receipt.

Restart between writes and checks and verify revision/state persistence. Drop a committed mutation reply, retry the same authenticated key and body, and verify the same receipt without another revision; changed body conflicts. Reject invalid schema and failed preconditions without partial state. Record revision, build, flags, environment, inputs, oracle version and outputs. These are acceptance scenarios, not results. An isolated local run cannot establish hosted limits or recovery after loss of the primary.

The provisional Deja adapter must agree on tenant-to-graph and board/resource IDs, permission vocabulary, policy failure behavior, and a measurable revoke-to-denial window before enabling integration. Deja retains independent Access admission; an unavailable required policy decision must not admit a protected write. Use a separately qualified hosted SpiceDB adapter if Melange is not ready. Owners and exact contract version remain open.
