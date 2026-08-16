# Observability

Easy Print provides bounded application logs and health responses without requiring a monitoring vendor, log database, or metrics service.

## Request correlation

Each request receives a server-generated 32-character hexadecimal correlation ID. The ID is returned in `X-Request-ID`, automatically included in application/adapter records during the request, and cleared afterward. Client-supplied IDs are ignored.

Operators use the ID plus an approximate time and operation to correlate a browser failure with container logs. Documents, request bodies, cookies, and raw CUPS output never belong in an incident report.

## Structured records

Application records are one JSON object per line on container standard error. They contain UTC timestamp, level, stable event, optional correlation ID, and a small context object.

Context is allowlisted and bounded. Unknown keys are redacted; complex values are summarized. Exception messages, traces, arguments, source paths, document names/content, credentials, tokens, CUPS hosts/queue identifiers, commands, and raw process output are excluded.

Core events cover completed/rejected/failed HTTP requests, CUPS queue-discovery outcome, and unavailable health components. Runtime or PHP-server diagnostics may be non-JSON and should be collected separately from Easy Print application events.

## Health semantics

| Endpoint | Meaning | Failure behavior |
| --- | --- | --- |
| `/health/live` | Process can answer without dependencies | Non-200 means restart/investigate the web container |
| `/health/ready` | Storage, migrated SQLite, and CUPS state | Local state failure is `503`; CUPS failure is HTTP `200` with `degraded` JSON |

The container checks only liveness. CUPS is external: an outage must be visible, but an orchestrator restart loop would not repair it. Readiness therefore distinguishes `available`, `unavailable`, `unauthorized`, `timed_out`, and `malformed_response` without returning host, queue, path, or exception details.

## Triage order

1. Check container state and liveness.
2. Inspect readiness for local-state versus CUPS degradation.
3. For local failure, inspect volume ownership/free space and migration startup.
4. For CUPS degradation, run the read-only CUPS check and inspect the CUPS/network/printer boundary.
5. Filter JSON records by correlation ID and compare stable events/statuses.

The exact JSON schema, commands, environment level, and polling guidance are version-coupled in the repository's [observability documentation](https://github.com/Thiago-Caffaro/Easy_Print/blob/main/docs/observability.md).
