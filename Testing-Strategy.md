# Testing Strategy

## Goals

Tests must make capability-driven printing, process safety, cleanup, and metadata behavior deterministic without requiring a physical printer in normal CI.

## Test layers

### Unit

- Queue/job/page-range/option value objects.
- Capability normalization and selection rules.
- Upload policy decisions from detected metadata.
- Job-state transitions and error mapping.
- Retention and cleanup selection.

No filesystem, process, database, network, or real clock is used unless the unit specifically models that boundary.

### Integration

- CUPS output parsers against sanitized fixtures.
- Process runner argument separation, timeout, exit, and output limits.
- SQLite migrations/repositories and transaction behavior.
- Temporary filesystem containment and cleanup.
- HTTP middleware, CSRF, upload streaming, routes, and HTMX fragment responses.

### End-to-end

Use a deterministic fake/stub CUPS service or controlled container fixtures to exercise queue selection, dynamic form, submission, active jobs, cancellation, and history. CI must not send a document to a real printer.

### Real CUPS and printer validation

Manual scenarios verify the actual CUPS version, driver/printer application, queue capability output, filters, job lifecycle, and hardware result. Any test that can consume paper/ink or move hardware requires explicit authorization and records printer/driver details in the compatibility matrix.

## Fixture policy

- Fixtures are sanitized and contain no network secrets, usernames, document titles, or private paths.
- Each fixture states CUPS version, queue/driver family, locale assumptions, producing command, and expected parser result.
- Include success, empty, degraded, unknown-field, malformed, localized/unexpected, timeout, and non-zero-exit cases.
- Epson L4150 fixtures establish the first real target but do not define universal behavior.

## Security-focused cases

- Queue, option, filename, job-ID, and page-range injection payloads.
- MIME spoofing, polyglots where relevant, truncated/corrupt files, oversized metadata, decompression/resource bombs.
- Symlink/path traversal and concurrent cleanup races.
- CSRF missing/invalid tokens and unsafe proxy headers.
- Log/error redaction and HTML escaping.

## Pull-request gate

The foundation workflow should validate Composer metadata/audit, formatting, static analysis, unit and integration tests, container build, and documentation/config syntax. A required check must be deterministic and must not depend on a private network or physical device.

## Definition of done

Acceptance criteria are automated at the lowest useful layer, manual evidence is recorded for behavior that genuinely needs CUPS/hardware, user-facing strings exist in supported catalogs, security/data impacts are reviewed, and affected documentation is updated.
