# Roadmap

Easy Print uses continuous Kanban without dates, forecasts, or iterations. GitHub Issues hold executable acceptance criteria; this page explains outcome order.

## Workflow

`Backlog` → `Ready` → `In progress` → `In review` → `Done`

- **Backlog:** valid scope, not yet refined for immediate work.
- **Ready:** dependencies understood and acceptance criteria testable.
- **In progress:** actively owned; work-in-progress remains intentionally low.
- **In review:** implementation and evidence are available for review.
- **Done:** acceptance criteria, validation, and documentation are complete.

## Phases

### Foundation

Quality toolchain/CI, PHP 8.5 + Slim scaffold, Docker topology, configuration validation, SQLite migration base, localization foundation, safe process runner, and sanitized Epson/CUPS fixtures.

### MVP Printing

CUPS connectivity, queue selection, dynamic capabilities, PDF/PNG/JPEG validation, safe job submission, live jobs/status, cancellation, metadata history, localized errors, deterministic end-to-end tests, and Epson L4150 validation.

### Operational Hardening

CSRF and security headers, resource bounds, temporary cleanup, outage/change handling, container hardening, observability/health, reverse-proxy/LAN/Tailscale guidance, and SQLite recovery.

### v1.0 Readiness

English catalog, accessibility/responsive review, compatibility matrix, security/readiness review, release packaging/versioning/changelog, and real screenshots.

### Future Exploration

Evidence-gathering spikes for direct IPP, additional document formats, scanner integration, and ARM64. A spike does not commit the project to implementation.

## Project fields

| Field | Values |
|---|---|
| Status | Backlog, Ready, In progress, In review, Done |
| Priority | P0, P1, P2, P3 |
| Area | Foundation, Web, CUPS, Jobs, Uploads, Data, Deploy, Docs, Localization, Scanner |
| Size | XS, S, M, L |
| Phase | Foundation, MVP, Hardening, v1.0, Future |

No target dates are used. Priority expresses impact/sequence; size is a coarse review aid, not an estimate.

## Links

- [GitHub Project](https://github.com/Thiago-Caffaro/Easy_Print/projects)
- [Open Issues](https://github.com/Thiago-Caffaro/Easy_Print/issues)
- [Milestones](https://github.com/Thiago-Caffaro/Easy_Print/milestones)

