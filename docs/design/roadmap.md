# Phased implementation roadmap

Phase 11 proposal derived from the independently accepted task set at `b4a8e60df5f04b2083fc39ccc5107568b8a17832`. No code, benchmark, deployment or hosted qualification is implied; every implementation, verifier, security, operations and cleanup owner is open. [Task register](tasks.md) supplies per-role prerequisites and acceptance; [reconciled stages](stages/reconciled.md), [original issue links and permission map](permissions.md#work-item-permission-and-evidence-map), [runtime evidence](runtime-analysis.md) and [data flows](data-flows.md) retain source scope.

## Incremental quality loop

Apply each increment to the currently available stage; a later gate cannot substitute for missing earlier evidence.

| Increment | Observable outcome and prerequisite |
| --- | --- |
| Working | A synthetic scoped operation completes using its stage's actual producer and authority; start with T-S0/T-G0/T-E0 and local fixtures. |
| Observed | Record versioned inputs, revision, outputs, bounded traces and independent receipts, with secrets and raw graph payloads redacted. |
| Refined | Compare oracle and alternative runtime, repair semantic and boundary mismatches; distinguish explicit deny, conditional and operational error. |
| Assured | Exercise atomic failure, lost reply, restart, cursor and replay against the correct stage gate; record environmental scope and verifier. |
| Secured | Verify identity, graph and operation scope, generation fences, negative and cross-tenant cases, independent key custody and release checks. |
| Fine-tuned | Measure matched cold/warm latency, CPU, memory, serialization, SQL work, cost and bounded overload; accept thresholds only with an owner and dated evidence. |
| Extended | Add the next qualified feature or integration only after prior prerequisites; W-019/W-020 and Deja remain optional and separately qualified. |

## Feature tracks and original dependencies

| Track | Task and issue progression | Evidence and boundary |
| --- | --- | --- |
| Oracle, compiler and evaluation F-001/F-002, C-001/C-005 | T-S0/W-001 → T-E0/W-002; T-G0/W-003 runs independently after W-001; W-004 consumes both, then T-E1/T-G1 and T-Q1. | Native pinned Go produces fixtures only; TS versus bounded Rust/Wasm remains a measured choice. Original W-012 Wasm criterion requires a passing measured Rust/Wasm candidate or owner-approved amendment before TS-only serving satisfies that gate. |
| Graph mutations and ingress F-003/F-008, C-002–C-004 | W-004 → parallel W-005/W-006 → W-007 → W-008; T-A1/T-G1/T-C1 → T-Q1. | Scoped keys and receipts, independent Control release and current safe head; grant/revoke, restart, replay and foreign-denial evidence. |
| Bulk/list/lookup F-004–F-006 | W-008 → W-009 → W-012; independently W-008 → W-010 → W-011 → W-012. T-E2/T-G2/T-C2/T-A2 → T-Q2. | W-011 directly depends only on W-010; bulk shares a revision and list/lookup paginate within their pinned revision. Hosted shadow leaves existing authority live. |
| Recovery, Watch, cutover F-007/F-008, C-006 | W-012 → W-013 → W-015 → parallel W-014/W-016 → W-017 → W-018; T-A3/T-G3/T-E3/T-C3 → T-F3 → T-P3 → T-R3 → T-M3 → T-Q3. | Sealed redo and release, independent post-backup revoke witness, Watch frame/checkpoint fencing, one authority, reverse reconciliation and exact-canary load. |
| Conditional extensions F-009 / integration | W-019 and W-020 independently follow W-012 and do not gate W-018; T-N/T-H are optional. T-D is independently gated after T-Q1. | Native gRPC, hotspot scale and Deja require their own evidence; HTTP success and local oracle are not native transport or serving fallback. |

## PoC milestone: local correctness

**Work and exit.** T-S0 pins SpiceDB v1.57.1/authzed-go v1.11.0, toolchains and reproducible registered HTTP fixtures. T-G0 and T-E0 run after T-S0: prove SQLite atomic schema/tuple/revision and restart, and compare direct, inherited, excluded and conditional synthetic decisions for TS and bounded Rust/Wasm with the native oracle. A failed candidate stays failed. T-A0/T-C0 are explicitly deferred; fixture operator and local direct access are test-only. W-001–W-003 evidence feeds W-004 and does not prove hosted behavior.

**Fresh bootstrap and teardown.** Operator prepares a disposable local workspace, pinned build and fixture seeds, local state directory and independent evidence location; no hosted bindings, provider credentials or secrets are required. Configure bounded work and run schema/grant/check/revoke smoke with an independent witness. On failure stop, preserve diagnostics and restore/recreate disposable local state; after evidence and holds are secured remove local state and confirm its absence. T-S0 retains pinned oracle fixtures until their last regression consumer or a verified equivalent replacement.

## Prototype milestone: authenticated local slice

**Work and exit.** T-E1 and T-C1 supply readiness for T-G1 and T-A1, followed by T-Q1. Exercise W-004–W-008 through real local Admission, Graph and Control: valid schema and checks, canonical key `(graph, dataset epoch, principal, RPC, client key)` and body digest, authenticated same-key lost-reply replay, changed body conflict, foreign scope rejection, generation fence and restart. A retained old grant token after acknowledged revoke selects current safe head and denies; authorized exact historical read may allow. Evidence includes fixture/build identity and independent receipt.

**Fresh bootstrap and teardown.** Fixture operator starts isolated local state and independent fixture Control, configures local issuer, graph and bounded evaluator, then starts authenticated Admission with private bindings in dependency order; verify issuer and scope, successful check, cross-tenant denial and fence before testing. Stop and fence the local environment on integrity error and reconstruct disposable state after preserving receipts. T-A1 owns fixture issuer; T-G0 owns direct bypass: retire or confine each locally after T-Q1 and independent hosted identity qualification, revoke credentials and verify bypass inaccessible to serving paths.

## MVP milestone: isolated hosted shadow

**Work and exit.** T-E2/T-G2/T-C2/T-A2 qualify W-009–W-011 and T-Q2/W-012 runs paired TS/Rust shadow against existing live authority. Use five graphs of 100,000 synthetic tuples, hot graph 20 checks/s and 2 writes/s for 30 minutes; record exact build, cold isolate/object/cache proxies, warm p50/p95/p99, CPU, memory headroom, SQL work, overload recovery, cost and correlated Worker/DO/Wasm/SQL trace. Historical p95 100/250 ms and 25% headroom are proposals pending owner approval. No unexpected allow, silent partial success or lost acknowledged write on tested reset. W-012's original Wasm criterion remains explicit above; same-storage reset is not a replacement recovery drill.

**Fresh bootstrap and teardown.** An independent operator verifies account/tier, scoped deploy permissions, state backend, region, limits and key/secret inputs. Prefer pinned OpenTofu/Terraform when provider coverage is verified; otherwise document the actor and supported self-service API/dashboard step. Provision Control, Graph and Admission/private bindings in order, issue scoped short-lived staging identities and run positive, cross-tenant, revocation and scope smoke before load. Keep existing authority live. Roll back by fencing and draining only the shadow, reconciling any admitted work and verifying the live authority still serves and denies fresh revocation. T-Q2 owns temporary staging deployment and comparison harness: retire deployment after verified handoff and resource reconciliation, but retain or recreate pinned harness through W-017 and retain it through rollback window, holds and independent verification.

## Production qualification milestone: bounded canary

**Work and exit.** T-G3/T-C3/T-A3/T-E3 establish component readiness. T-F3/W-013 proves invisible intent → encrypted create-only redo → same-read expected-generation/ETag CAS → local finalize → separately authorized Admission release. T-P3/W-015 races queued and admitted work, pending results/frames, pause, credential revoke, stale wakeups and retained cursors/holds; admitted mutation reaches one sealed or terminal aborted outcome. T-R3/W-014/W-016 independently restores a post-backup revoke and original receipt and proves fresh denial; Watch authorizes each frame and separately the complete-revision checkpoint, with fence-gap replay from the last complete checkpoint the subscriber received and persisted; release is not receipt and lost checkpoints can duplicate whole or partial batches. Missing keys, corrupt/incomplete chains or ambiguous authority remain fenced. Proposed RPO zero acknowledged writes/RTO ≤60 minutes apply only to primary loss while journal, keys and Control survive, and are unmeasured.

T-M3/W-017 uses pinned upstream snapshot and relationship closure, schema/count/hash/decision comparison and independent verification; fence retiring route, CAS and verify control/head/object identity, reconcile intervening writes in both directions, retain reversal evidence and preserve one mutation authority. T-Q3/W-018 repeats the bounded workload on the exact canary build with sealing and egress authorization active, and records measured capacity, cost, alarms, exact cohort and operator decision to retain separately qualified serving source or fence. Verify authorized serving and fresh revocation denial on selected live route; local Go oracle cannot be serving fallback.

**Fresh bootstrap and teardown.** Independent operator, deployer, key custodian, sealer, recovery operator, witness, verifier and cleanup owner establish scoped account resources, protected key custody, state backend, private bindings and recovery journal using verified self-service; configure exact generation, epoch, limits and retention. Verify identity, keys, head/control match and synthetic negative, revoke and recovery smoke before enabling routes. For rollback fence only the retiring route, drain and reconcile sealed writes, verify a single authority and fresh denial before reopening. T-X preserves recovery and audit holds, revokes temporary credentials, independently reads back access and supported deletion and confirms live serving. Keep comparison harness through rollback window and evidence obligations; retire former authority only after verified handover/reversal record and approved retention.

## Cross-stage constraints and cleanup

Before each task assign implementation, evidence, independent verifier and cleanup owners; inventory/tag resources, scope and expiry, baseline shared state, configure rollback and holds. During work cap synthetic load, record admitted operations and independent receipts, and fence/reconcile on scope or integrity failure. Afterward stop producers, drain/reconcile, preserve live cursors, audit, legal and recovery holds, revoke temporary access and independently read back resources and credentials before allowed disposal. Local cleanup or empty logs are not evidence of provider-side deletion. If a provider API, self-service permission, independent recovery or disposal guarantee is unavailable, narrow or defer the affected capability; no Cloudflare Support intervention or quota exception is assumed.

Live Deja effects remain disabled until a qualified serving authority exists and bilateral owners accept versioned tenant/graph/resource/action mapping, authenticated workload plus independent principal, and measured check-to-effect and revoke-to-denial windows including retry, cache and skew. Deja owns the effect, fails closed for stale/conditional/foreign/unavailable results and retains independent Access; strict zero requires separate coordination. Rust is the only proposed Wasm language and native Go is the pinned comparator, not presumed serving authority. Account limits, token/receipt retention, exact runtime selection, key custody, Deja timing and all owners remain open. Evidence and operator ownership are stage-specific; no narrower result closes a broader gate.

<!-- OBS-v1 -->
## Worker observability acceptance

Require the Observed checkpoint for each working slice before refinement and at each stage exit. Schedule isolated hosted observation at first deployment and by Prototype exit for serving Workers. Keep pilot and release gates separate. See [Melange OBS-v1](observability.md#task-observe).
