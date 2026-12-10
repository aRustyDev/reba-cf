# Admission Worker specification

Status: proposed, unimplemented; owner open. Public HTTP/JSON adapter for authenticated clients and the provisional Deja adapter. It holds no graph authority. See [flow map](flows.md), [seams](../seams.md) and [source ledger](../sources.md). Native gRPC is separately gated by W-019; HTTP success is not SDK or streaming proof.

## Entrypoints and contracts

| Proposed POST route | Operation / response | Feature and qualification |
| --- | --- | --- |
| `/v1/schema/write`, `/v1/schema/read` | Schema DSL write / read with writtenAt or readAt. | F-001; W-001, W-004 |
| `/v1/relationships/write` | Atomic CREATE, TOUCH, DELETE and preconditions; writtenAt and receipt. | F-003; W-005 |
| `/v1/permissions/check`, `/v1/permissions/checkbulk` | Point or bounded ordered bulk decisions, checkedAt and conditional missing context. | F-002/F-004; W-004/W-009 |
| `/v1/relationships/read`, `/v1/permissions/resources` | Filtered list or bounded lookup; revision-pinned frames/cursors. | F-005/F-006; W-010/W-011 |
| `/v1/watch` | Finite filtered committed changes and checkpoints. | F-007; W-016 and transport qualification |

Routes and fields are historical draft mappings awaiting [W-001 oracle](https://github.com/aRustyDev/reba-cf/issues/1). Unsupported operations stay disabled. Provisional target behavior rejects wrong paths with 404, wrong methods with 405, missing/invalid bearer with 401, valid wrong scope with 403, missing write key with 400, changed digest with 409, invalid/foreign/future tokens with typed 400 and expired tokens with typed 410. Resource exhaustion, conditional and dependency unavailable are distinct from deny and allow; exact upstream status/framing needs fixtures.

Authenticate bearer identity, require `X-Reba-Store` matching graph claims, authorize graph and RPC, bound payload and forward only a versioned private envelope: graph and dataset epoch, authenticated stable principal, operation and granted scope, credential and authority generations, request/correlation ID, payload and consistency or cursor; mutations include request key and canonical body digest. These values are trusted only when carried over the private binding from this Worker and revalidated by [Graph](graph.md); exact encoding, credentials and versions are open. Independent operator access uses [Control](control.md), not customer routes.

Graph responses, receipts and every Watch frame return through Admission. Before release, recheck caller scope and credential and authority generation against Control; a fence suppresses unsent output. Bytes authorized before the fence may arrive afterward. No customer-supplied identity or token alone grants graph access. Logs use scoped correlation and outcome/revision metadata without bearer secrets, relationship contents or raw tokens; retention and audit policy remain open.

## Retry, operation and lifecycle

A committed write with lost reply may be retried using the same scoped key and body; graph returns original receipt within retention, and admission reauthorizes. No durable queue of unadmitted requests is implied. Dependency unavailable or fenced returns retryable unavailable without a decision. For streaming, return a complete cursor only after the whole revision batch; failures after frames require explicit incomplete termination and resume from last complete cursor. Bootstrap with separately authenticated operator, scoped credential and private Graph/Control bindings; enable public traffic only after isolation, revoke and negative smoke checks. Fence/drain before rollback or teardown, revoke credentials and verify supported deletion/readback. No current binding, permission or hosted behavior is proven.
