# Reconciled stage plan

Phase 9 candidate at `6ddf19ab2f36003034e8794d296c6d0931200086`; independent [backward](backward.md) and [forward](forward.md) drafts remain separate historical inputs. No implementation or qualification is established. Owners are open. [Work/issue map](../permissions.md#work-item-permission-and-evidence-map), [service specs](../workers/flows.md), [source ledger](../sources.md) and [runtime gates](../runtime-analysis.md) remain authoritative within their stated scope.

## Reconciliation record

| Topic / source | Disposition and downstream effect |
| --- | --- |
| Both drafts and original issue index | Preserve W-001 → W-002/W-003 in parallel → W-004 → W-005/W-006 in parallel → W-007 → W-008; then W-008 → W-009 → W-012 and W-008 → W-010 → W-011 → W-012. W-011 directly depends only on W-010. W-012 → W-013 → W-015 → W-014/W-016 in parallel → W-017 → W-018. W-019 and W-020 independently follow W-012 and do not gate W-018. [Original issue links](../permissions.md#work-item-permission-and-evidence-map) remain unchanged. |
| PoC composition and qualification | Adopt forward's explicit disposable local Graph, fixture operator and direct test harness, plus backward's target prerequisites. W-001 produces pinned oracle fixtures; W-002 compares TS and bounded Rust/Wasm, W-003 proves local SQLite atomicity independently; W-004 consumes both. Retain fixture provenance through last regression. |
| Prototype scope | Adopt authenticated Admission/Graph/Control path and safe-head/provenance contract. Receipt key is graph, dataset epoch, authenticated principal, RPC and client key with canonical decoded-body digest. Reauthorize lost-reply replay; conflict on changed body. W-008 tests restart and post-revoke old-token denial. Remove serving bypass; fixture issuer remains local only and is retired or confined after independent credentials are qualified. |
| MVP feature dependencies | F-004/W-009 bulk, F-005/W-010 list and F-006/W-011 lookup preserve independent branches. W-012 isolated hosted shadow leaves existing serving authority live. Historical workload and latency/headroom are proposals; same-storage reset is not replacement recovery. |
| Shadow deployment versus comparison harness | Distinguish W-012 disposable staging deployment from pinned comparison harness. W-017 consumes retained or reproducibly recreated source/closure/schema/count/hash/decision comparisons and bidirectional reconciliation evidence; this evidence handoff adds no original issue edge. Retire staging deployment after verified handoff and resource reconciliation; retain harness until rollback window, retention obligations and independent verification close. |
| Production seal, Watch and handover | Adopt W-013 invisible intent → encrypted immutable redo → same-read generation/ETag head CAS → local finalize → Admission's separate Control release. Dataset epoch differs from authority generation. W-015 precedes independent post-backup revoke/receipt restoration W-014 and per-frame plus independently authorized full-revision checkpoint W-016. RPO/RTO remain conditional. W-017 verifies Control, serving object and sealed head, one authority and reverse reconciliation. W-018 repeats exact canary workload with sealing and egress checks active; measured capacity, cost and alarms inform cohort and operator decision. |
| Retirement and fallback | Fence only retiring route and its unsent egress, drain and reconcile, then independently verify authorized serving and fresh revocation denial through live route. Do not fence live authority as routine cleanup. Fallback requires separately qualified serving source; native local Go oracle is a test comparator, not serving fallback. |
| Open integration and runtime | Live Deja effects remain disabled pending qualified serving authority and bilateral identity, server-derived scope, versioned mapping and measured check-to-effect/revoke-to-denial windows; independent Access remains. Rust is the sole Wasm candidate, TS vs Rust selection remains evidence-gated; no performance result is inferred. W-019/W-020 stay optional. |

## Stage commitments and evidence

| Stage | Candidate composition and output | Next consumer and limitations |
| --- | --- | --- |
| PoC | Disposable local Graph SQLite, fixture operator and pure embedded evaluator candidates. Synthetic grant/check/revoke, pinned native Go oracle and registered JSON fixtures. W-002/W-003 run in parallel after W-001. | W-004 consumes both parity and atomicity evidence; no hosted, identity or recovery claim. |
| Prototype | Local authenticated HTTP Admission, Graph and independent Control release; scoped tokens, receipts and safe-head. Grant/revoke, lost reply, restart and foreign-scope denial through ingress. | W-008 produces bounded local evidence for W-009/W-010. Direct graph access is a fixture only, not a serving bypass. |
| MVP | Isolated hosted shadow, scoped bindings and five-graph workload; bulk, pinned list/lookup and explicit exhaustion. Existing authority remains live. | W-012 produces exact-build, reset, skew, redacted telemetry and cost evidence for W-013 and optional studies. No Deja or primary-loss recovery proof. |
| Production qualification | Scoped Admission, single graph authority, embedded evaluator and independent Control; sealed recovery, Watch and bounded canary. | W-014/W-016 support W-017; W-018 consumes verified transfer, reverse reconciliation, exact-build workload, cost, alarms and operator handoff. Missing keys, corrupt chains, ambiguous CAS or identity mismatch keep affected graph fenced. |

```mermaid
flowchart LR
 C[Authorized caller] --> L[Live serving route]
 L --> A[Selected serving authority]
 O[Local pinned Go oracle] -. comparison only .-> H[Pinned comparison harness]
 S[Isolated shadow deployment] -. test decisions .-> H
 H -. cutover and reversal evidence .-> V[Independent verifier]
 A --> R[Encrypted recovery journal]
 V --> K[Control handover]
 K -->|fence retiring route| Old[Former route]
 K -->|verify authorized serving and fresh denial| L
```

The diagram describes proposed boundaries, not deployment. The oracle is not a serving source. An independently qualified hosted fallback may serve only under its own contract and authority verification.

## Bootstrap, cleanup and unresolved gates

At each stage independently establish operator identity, state/key custody, scoped permissions, tagged disposable resources, smoke checks and rollback. Local PoC uses reproducible fixtures; hosted stages use qualified self-service IaC or documented operator steps, verified account limits and private bindings. Cap synthetic work, keep independent witness receipts, fence integrity failures and reconcile ambiguous mutations. Retire only the old route/environment, preserve recovery/audit/legal holds, revoke temporary access and independently read back supported deletion. Never assume provider-side disposal from local cleanup. Narrow or defer capability if self-service recovery or cleanup is unavailable; no Cloudflare Support or quota exception is a prerequisite. Exact provider permissions, retention, custody, ownership and deletion remain open.

Deja owners, issuer/assertion format, mapping, freshness windows and strict-zero coordination remain unassigned; see [bilateral gate](../slice.md#bilateral-deja-contract-gate). Evaluator selection and ABI parity require [paired evidence](../runtime-analysis.md#paired-evidence-gates). Recovery RPO zero and RTO ≤60 minutes apply only to the proposed primary-loss model with journal, keys and Control surviving, and are unmeasured. W-019 transport and W-020 hotspot limits are separate qualification decisions.
