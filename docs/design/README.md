# Melange: initial architecture and seams

Status: phase 12 decision register proposal, 2026-12-09. The seeded repository at `142adc43d19aaa08552af5da4c7676b80022a288` contains no implementation or hosted proof. The phase 3 seams were accepted at `87319e5c5edd485fa2c441c7fc07e7fac578ae5e`; phase 4 specifications were accepted at `f9c6a63c1738f0611d32e77d1b31e305617642ac`. The phase 5 inventories were accepted at `1881e221267996c95088e35b92d54591f3faffe0`; phase 6 runtime analysis was accepted at `7f98a8c07dbf31cb28958623f92b6829da0ba8a8`. The independently reviewed stage drafts are reconciled at phase 9; the reconciliation was accepted at `78f0c293b4931032e6cd7663ed2bc9b6a92fda5f`. The task set was accepted at `b4a8e60df5f04b2083fc39ccc5107568b8a17832`; the phase 11 roadmap remains a proposal and is not evidence of deployment. The phase 12 decision register passed independent review at `0f0fcd1294acbee14ca469a5598a4ee428819817`; that verdict does not establish implementation or hosted proof. Owners of all open decisions are unassigned.

- [Source and evidence ledger](sources.md)
- [Operation seams and system design](seams.md)
- [Synthetic grant/check/revoke slice](slice.md)
- [Data flows and handling](data-flows.md) and [permissions, work gates and cleanup](permissions.md)
- [Runtime comparison and qualification](runtime-analysis.md)
- [Worker-stage task register](tasks.md), [phased implementation roadmap](roadmap.md), and [architecture decision register](decisions.md)
- [Reconciled stage plan](stages/reconciled.md), with independent [backward](stages/backward.md) and [forward](stages/forward.md) drafts
- [Service flow map](workers/flows.md) and specifications for [Admission](workers/admission.md), [Graph](workers/graph.md), [Control and recovery](workers/control.md), and the [embedded evaluator](workers/evaluator.md)

The uncommitted draft snapshot is read-only historical planning evidence. Its estimates, handlers, hosted assertions and Go/Wasm spike are not proof of the target. Where it conflicts with this design, proposed Wasm uses Rust; native pinned Go remains an oracle. Existing F-001–F-009, C-001–C-006 and W-001–W-020 remain traceable in the source snapshot; this initial assessment does not alter their issue records or dependency graph.
