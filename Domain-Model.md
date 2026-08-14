# Domain Model

The domain is deliberately small. Types exist to enforce printer capability, submission, retention, and error invariants rather than mirror every CUPS field.

## Core concepts

### Queue

Represents a queue reported by the configured CUPS server.

- Stable key: validated CUPS destination name.
- Display data: human-readable name/description when available.
- Current state: accepting, processing, stopped, unavailable, or unknown.
- State reasons: normalized and safe for user display.
- Defaults and capabilities: obtained from CUPS, never invented locally.

Queue identity is scoped to the configured CUPS server. A queue disappearing is normal operational change, not database corruption.

### Capability snapshot

An immutable, short-lived snapshot containing the selected queue, observed time, defaults, supported option keys, allowed values, and display metadata. It supplies both the form and server-side validation.

Invariants:

- One advertised default per option, when CUPS provides one.
- Submitted values must belong to the same current snapshot used for validation.
- Unknown keys and values are rejected.
- Unsupported features are absent or disabled, not emulated.

### Upload

A private temporary file with server-generated name, detected media type, byte size, optional page/image metadata, creation time, and cleanup state. The original filename may be used only as bounded display metadata after sanitization.

### Print request

Contains queue ID, validated temporary-file reference, copies, optional page range, and capability-backed options. It cannot be constructed from raw request strings.

### CUPS job reference

The validated identifier returned after accepted submission. The reference includes queue, CUPS job ID, local correlation ID, accepted time, and the submitted metadata summary.

### Job state

Normalized values are `pending`, `processing`, `held`, `completed`, `canceled`, `failed`, and `unknown`. Raw CUPS values/reasons may be retained in bounded sanitized diagnostic fields.

### History record

An append-oriented metadata record for a submission attempt. It never contains file bytes, paths that outlive cleanup, thumbnails, page text, or command lines with untrusted raw values.

### Operational error

A stable application code, localized user message key, correlation ID, operation, safe context, observed time, and optional bounded diagnostic detail. User copy and logs are derived separately.

## Use cases

- Check CUPS health.
- List queues.
- Select a queue and load its capabilities.
- Validate and submit a print request.
- List current jobs.
- Reconcile a known job into history.
- Cancel an eligible job.
- List/filter metadata history.
- Clean stale temporary uploads.

## Important invariants

1. No submission occurs without a fresh queue/capability check.
2. No user value becomes a shell fragment.
3. A successful CUPS acceptance yields a captured job ID or an explicit parse failure.
4. Temporary document deletion does not depend on the browser staying connected.
5. History describes what was observed; it does not claim printer-side completion without evidence.

