# Melange: initial architecture and seams

Status: phase 4 Worker specification proposal, 2026-12-09. The seeded repository at `142adc43d19aaa08552af5da4c7676b80022a288` contains no implementation or hosted proof. The phase 3 seams were accepted at `87319e5c5edd485fa2c441c7fc07e7fac578ae5e`; these phase 4 specifications await independent review and are not a reviewed deployment design. Owners of all open decisions are unassigned.

- [Source and evidence ledger](sources.md)
- [Operation seams and system design](seams.md)
- [Synthetic grant/check/revoke slice](slice.md)
- [Service flow map](workers/flows.md) and specifications for [Admission](workers/admission.md), [Graph](workers/graph.md), [Control and recovery](workers/control.md), and the [embedded evaluator](workers/evaluator.md)

The uncommitted draft snapshot is read-only historical planning evidence. Its estimates, handlers, hosted assertions and Go/Wasm spike are not proof of the target. Where it conflicts with this design, proposed Wasm uses Rust; native pinned Go remains an oracle. Existing F-001–F-009, C-001–C-006 and W-001–W-020 remain traceable in the source snapshot; this initial assessment does not alter their issue records or dependency graph.
