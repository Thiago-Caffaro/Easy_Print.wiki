# Architecture

## Context

```mermaid
flowchart LR
    User["User on trusted LAN or Tailscale"] -->|HTTP| Web["Easy Print web container"]
    Web -->|CUPS client protocol| Cups["CUPS and Avahi container"]
    Cups -->|USB or IPP| Printers["Configured printers"]
    Web -->|metadata only| Db[(SQLite)]
```

Easy Print is a client of one configured CUPS server. It is not a print-server implementation and must not gain printer administration responsibilities by accident.

## Reference containers

### Web

- PHP 8.5 and Slim 4 application.
- Server-rendered HTML/CSS, HTMX fragments, minimal JavaScript.
- CUPS client utilities only: `lp`, `lpstat`, `lpoptions`, and `cancel`.
- Private temporary upload directory and SQLite volume.
- No USB device mapping and no CUPS administrator credentials.

### CUPS/Avahi

- CUPS scheduler, print filters, printer applications/drivers, and Avahi.
- Owns USB/network device access, queue configuration, defaults, and spool.
- Exposes the CUPS endpoint only to the intended network boundary.

## Application layers

```mermaid
flowchart TB
    Http["HTTP actions and middleware"] --> App["Application use cases"]
    Views["Views and HTMX fragments"] --> Http
    App --> Domain["Domain rules and value objects"]
    App --> Ports["Infrastructure ports"]
    Adapters["CUPS, process, SQLite, filesystem, clock"] --> Ports
```

Dependencies point inward. Domain code does not import Slim, database APIs, operating-system process functions, or CUPS output formats.

## Main print sequence

```mermaid
sequenceDiagram
    actor U as User
    participant W as Web
    participant C as CUPS
    participant D as SQLite
    U->>W: Open print page
    W->>C: List queues and read selected capabilities
    C-->>W: Current queue state, defaults, supported values
    W-->>U: Capability-driven form
    U->>W: Submit file and options
    W->>W: CSRF, file, queue, option, and limit validation
    W->>C: lp with separated allowlisted arguments
    C-->>W: Accepted job identifier or error
    W->>W: Delete temporary file
    W->>D: Store metadata and sanitized result
    W-->>U: Job status page
```

## Trust boundaries

Untrusted inputs include browser fields, uploaded bytes, filenames, queue names, capability output, job identifiers, command output, environment variables, and reverse-proxy headers. Every transition across a boundary requires parsing, validation, a size/time limit, and safe error mapping.

## Failure behavior

- A CUPS outage disables submission but leaves the UI and retained history readable.
- A removed queue invalidates stale selections and forces a fresh choice.
- A capability change invalidates a stale form; the user receives an actionable refresh message.
- A timeout produces an unknown/failed operational result, never a fabricated job state.
- Cleanup is idempotent and retried independently from response rendering.

## Evolution rule

Direct IPP, scanning, additional formats, and ARM64 remain separate discovery work. Adopt them only when evidence shows a concrete benefit and an ADR records the changed boundary.

