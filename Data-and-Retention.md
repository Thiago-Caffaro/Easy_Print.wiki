# Data and Retention

## Principle

Easy Print stores only data required to operate and diagnose the service. Uploaded document content is temporary transport data, not application history.

## SQLite ownership

SQLite is owned only by the web container and lives on a private persistent volume. Use migrations, foreign-key enforcement, transactions, bound parameters, WAL only when justified by the mounted filesystem, and documented backup/restore commands.

## Minimum records

### `print_jobs`

| Field | Purpose |
| --- | --- |
| `id` | Local opaque identifier |
| `correlation_id` | Links HTTP, command, job, and logs |
| `cups_server_key` | Non-secret configured server identity |
| `queue_name` | Validated destination at submission time |
| `cups_job_id` | Nullable until accepted/parsed |
| `original_name` | Optional bounded sanitized display name |
| `detected_media_type` | PDF, PNG, or JPEG |
| `byte_size` | Resource/accounting metadata |
| `copies` | Validated copy count |
| `page_range` | Normalized value or null |
| `options_json` | Canonical selected option keys/values, excluding secrets |
| `state` | Normalized observed state |
| `submitted_at`, `updated_at`, `finished_at` | Lifecycle timestamps |

### `job_events`

Append-only lifecycle observations: local job ID, normalized event/state, safe reason code, source, and timestamp. Use events only if they materially improve reconciliation and troubleshooting; otherwise a current-state record plus structured logs is sufficient.

### `operational_errors`

Stable code, operation, correlation ID, safe context, bounded diagnostic text, and timestamps. It must not contain uploaded content, credentials, cookies, full request bodies, or network tokens.

### `settings`

Only application-owned non-secret settings that genuinely need runtime persistence. Deployment configuration remains environment/file based. Printer defaults remain in CUPS.

### `capability_snapshots`

Disposable, short-lived metadata cache keyed by configured CUPS server and opaque queue identifier. It stores normalized option identifiers, bounded driver labels, choices, defaults, categories, fingerprint, and expiry timestamps. It contains no document data, is safe to omit from backups, and is replaced after expiry when CUPS advertises changed capabilities.

### `print_submission_keys`

Maps one opaque browser idempotency key to one local print job. The mapping is inserted in the same transaction as the job metadata and is cascade-deleted with that job after retention. It is not a credential, CSRF token, document identifier, or source for reprinting.

## Temporary-file lifecycle

1. Stream into a private directory with a random server-generated name.
2. Enforce request and file-size limits while streaming.
3. Validate signature, detected MIME, extension policy, and format structure.
4. Submit the validated path to CUPS.
5. Delete immediately after spool acceptance, a terminal submission failure, an indeterminate attempt, or a duplicate request.
6. Run an idempotent age-based sweeper for crashes and abandoned requests.

Store neither thumbnails nor converted persistent copies in v1.0.

## Retention policy

Default retention values must be configurable, documented, bounded, and conservative. Cleanup is based on recorded timestamps and uses transactions/batches. Operators can shorten history retention without affecting CUPS jobs. A future export feature must never include document content.

## Backups

Back up only SQLite and operator configuration. Temporary uploads and CUPS spool data are excluded from the Easy Print backup. Restore verification must include schema version, database integrity, permissions, and application health.
