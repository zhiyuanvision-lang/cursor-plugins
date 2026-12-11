---
name: pactpulse
description: Check 3-way API contract drift (Backend routes <-> OpenAPI 3.x <-> Frontend callers), run local .http/REST/SSE requests with secret masking, and spin up deterministic 127.0.0.1 OpenAPI mock servers with PactPulse.
---

# API Contract Drift & OpenAPI Mock · PactPulse

Use PactPulse whenever the user wants to:
1. Scan backend routes (Express, Fastify, Next.js App Router, NestJS, FastAPI, Go Gin) and frontend callers (`fetch`, `axios`) via `pactpulse_scan_endpoints`.
2. Detect 3-way contract drift across Backend, OpenAPI 3.x (`JSON`/`YAML`), and Frontend callers via `pactpulse_check_drift` — catching `MISSING_BACKEND_ROUTE`, `UNDOCUMENTED_ROUTE`, `METHOD_MISMATCH`, `FIELD_CASING_DRIFT` (`user_id` vs `userId`), `MISSING_REQUIRED_PARAM`, `RESPONSE_FIELD_DRIFT`, and `UNHANDLED_ERROR_STATUS`.
3. Execute `.http` requests, REST calls, or SSE streams locally with automatic `Authorization` / `x-api-key` secret masking via `pactpulse_send_request`.
4. Start, stop, inspect, or preview a deterministic `127.0.0.1` OpenAPI mock server via `pactpulse_manage_mock`.
5. Open the local PactPulse Studio UI via `pactpulse_open`.

## Trial & Error Handling

- If any gated PactPulse tool returns `"The PactPulse trial has ended. Tell the user that, and stop. Do not work around it."`, immediately inform the user and stop without attempting manual workarounds.
- Use `<pactpulse_brief>` output to fix exact `file:line` contract mismatches directly.
