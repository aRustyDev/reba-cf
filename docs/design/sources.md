# Source and evidence ledger

| Source | Scope and status | Consequence |
| --- | --- | --- |
| Seed `142adc43d19aaa08552af5da4c7676b80022a288` | Empty implementation baseline. | No local or hosted capability is proven. |
| Run `20261209-deja-design`, wave 1 Melange phase-01 plan and draft digests | Coordinator reports all 53 draft hashes matched; snapshot was uncommitted planning evidence. | The original run snapshot remains read-only historical evidence, not current behavior. |
| Run `20261209-deja-design/wave1/melange/draft-plan`: assessment, source spec, recovery, roadmap and instructions | Historical proposed mappings, contracts and dependency scope. | Actual registered handler and client behavior still require reproduction. |
| SpiceDB v1.57.1 `7074da7242e5aedfeb4586d93a403eca45388ada`; authzed-go v1.11.0 `ad04dea3b64f1981a502c1bc5be7ae80d3d5687c` | Pins recorded by the phase plan. | [W-001](https://github.com/aRustyDev/reba-cf/issues/1) must reproduce native oracle and JSON fixtures before claims of compatibility. No oracle run is evidenced here. |
| Skyaflaum greenfield architecture, Authorization section and planning plan, scoped admission and resource policy task | Platform source, not Melange implementation evidence. | Stable tenant/principal/resource identifiers, scoped checks and revocation freshness; hosted SpiceDB remains a possible fallback. |
| Deja microservices design, Melange section, and worker tasks T-CONTRACT | Cross-project integration is provisional: independent Access admission remains available, while policy mapping and freshness require joint qualification. | No end-to-end Deja/Melange test is claimed. Tenant-to-graph mapping, resource identifiers, failure handling and freshness window need owners and agreement. |
| [Cloudflare TCP sockets](https://developers.cloudflare.com/workers/runtime-apis/tcp-sockets/) and [Spectrum Workers](https://developers.cloudflare.com/spectrum/), [Containers](https://developers.cloudflare.com/containers/) | Provider information; the phase plan identifies Spectrum → Worker raw TCP → Container as public beta. Account entitlement, supported protocol behavior, lifecycle and limits require current account-specific qualification. | Native gRPC is separate [W-019](https://github.com/aRustyDev/reba-cf/issues/14); historical private-beta wording is not a present guarantee. HTTP/JSON does not establish native gRPC or Watch compatibility. |

The snapshot's original issues and blockers retain the upstream links. Historical client and route descriptions are hypotheses until W-001 records reproducible versions, environment, fixtures and results. Official provider claims and dated exact capability evidence will be checked during decomposition, not inferred from this initial sketch.

## Provider evidence

The phase 2 analysis checked the following official documentation on 2026-12-09. These sources describe platform interfaces, not an account entitlement, tested deployment, cross-service transaction or recovery guarantee.

| Candidate | Evidence and scope | Qualification needed |
| --- | --- | --- |
| Graph authority | [DO SQLite storage](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/); compare [D1 sessions and replication](https://developers.cloudflare.com/d1/best-practices/read-replication/). | Validate transaction boundaries, retained revisions, scale and failure behavior under the intended workload; D1 sessions alone do not prove equivalent semantics. |
| Redo and fencing | [R2 consistency](https://developers.cloudflare.com/r2/reference/consistency/) and [conditional operations](https://developers.cloudflare.com/r2/api/s3/conditional-operations/). | Verify encrypted chain, conditional head, ambiguous responses, key recovery and independent primary-loss restoration in the actual account. |
| Derived delivery | [Queues delivery guarantees](https://developers.cloudflare.com/queues/reference/delivery-guarantees/) and [K2 limits](https://developers.cloudflare.com/k2/platform/limits/). | Neither is commit authority; test duplicate delivery, ordering assumptions and current account limits before using either. |
| Runtime | [Workers WebAssembly](https://developers.cloudflare.com/workers/runtime-apis/webassembly/). | Measure bounded Rust/Wasm against TypeScript and native oracle, including ABI and runtime limits. |
| Native gRPC | [Inbound bidirectional gRPC example](https://developers.cloudflare.com/workers/examples/bidirectional-grpc/). | The public-beta Spectrum → Worker raw TCP → Container path is separate from HTTP/JSON. W-019 must qualify account availability, protocol, streaming, client interoperability, resource lifecycle and limits; do not infer support from the example alone. |

Workflow orchestration and revision-qualified KV caching remain candidate roles; their exact platform guarantees, costs, scopes and operational limits require dated verification during the relevant stage. The analysis also does not establish independent deletion, recovery or quota availability.
