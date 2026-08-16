# Easy Print Wiki

Easy Print is a printer-agnostic, self-hosted web interface for printer queues already configured in CUPS. It improves the daily printing experience without replacing CUPS, Avahi, printer drivers, or the spooler.

> **Project status:** planning and foundation. Pages in this Wiki describe the intended v1.0 contract unless they are explicitly marked as implemented.

## Start here

| If you want to... | Read |
| --- | --- |
| Understand the product boundary | [[Product Scope]] |
| Review runtime components and trust boundaries | [[Architecture]] |
| Implement use cases and entities | [[Domain Model]] and [[Code Structure]] |
| Integrate with printer queues | [[CUPS Integration]] |
| Implement metadata retention | [[Data and Retention]] |
| Review threat controls | [[Security Model]] |
| Run the project | [[Deployment]] |
| Monitor health and diagnose requests | [[Observability]] |
| Add or validate behavior | [[Testing Strategy]] |
| Diagnose failures | [[Troubleshooting]] |
| Pick up planned work | [[Roadmap]] and the [GitHub Project](https://github.com/Thiago-Caffaro/Easy_Print/projects) |

## Product contract in one paragraph

The browser uploads a PDF, PNG, or JPEG and selects a CUPS queue. Easy Print reads that queue's real capabilities, validates the request, submits it through safe CUPS client commands, deletes the temporary document after spool acceptance, and displays current jobs plus metadata-only history. The application does not configure printers, retain documents, expose a public service, or assume that any particular option is available.

## Sources of truth

1. Accepted architecture decision records in `docs/decisions/`.
2. The current implementation and automated tests.
3. This Wiki for cross-cutting design and operational guidance.
4. GitHub Issues for not-yet-implemented work and acceptance criteria.
5. The README for the public overview.

When these disagree, open an Issue and update the relevant documents in the same pull request as the behavior change.

## Working language

Code, commits, Issues, pull requests, and project documentation are written in English. The product interface is Portuguese-first (`pt-BR`) and translation-ready for English (`en`).
