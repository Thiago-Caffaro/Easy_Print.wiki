# Product Scope

## Problem

CUPS is an effective print server, but its administration interface is not optimized for simple, repeated use by people on a local network. Users need a focused workflow that exposes the useful options their selected printer actually supports and hides server administration.

## Goals for v1.0

- Provide a clear Portuguese-first printing workflow for trusted LAN or Tailscale users.
- Enumerate queues already configured in one CUPS server.
- Derive selectable print options from the selected queue at runtime.
- Accept PDF, PNG, and JPEG with strict validation and bounded size.
- Submit jobs, show active status, cancel supported jobs, and keep metadata-only history.
- Run as an AMD64 Linux Docker Compose application, with TrueNAS SCALE as a documented secondary deployment.
- Keep architecture small enough for one maintainer to understand and operate.

## Non-goals for v1.0

- Printer discovery or queue administration in the web application.
- Direct USB, mDNS, SNMP, or printer-driver access from the web container.
- Public-internet exposure, application accounts, multi-tenancy, quotas, or billing.
- Retaining uploaded documents or reconstructable document content.
- Office document conversion, scanning, direct IPP integration, or ARM64 images.
- Guaranteeing duplex, borderless printing, ink levels, trays, or any other feature that CUPS does not advertise for the selected queue.

## Primary actors

| Actor | Responsibility |
|---|---|
| Local user | Select a queue, upload a supported file, choose valid options, monitor or cancel their submitted job |
| Operator | Configure printers in CUPS, deploy containers, control network access, maintain drivers and backups |
| Easy Print | Validate requests, translate capabilities into UI controls, submit safe jobs, report state and sanitized errors |
| CUPS/Avahi | Discover devices, own queues and defaults, filter documents, spool and communicate with printers |

## Product principles

1. **Capability-driven:** unavailable features do not appear as selectable promises.
2. **CUPS remains authoritative:** local state never overrides current queue state.
3. **Safe by construction:** executables, options, paths, formats, and resource use are bounded.
4. **Metadata only:** usefulness of history does not justify retaining documents.
5. **Progressive enhancement:** core workflows remain server-rendered; HTMX improves responsiveness.
6. **Honest status:** distinguish accepted, processing, completed, canceled, unknown, and failed states.
7. **No speculative platform support:** compatibility is claimed only after recorded validation.

## Success criteria

A new operator can deploy the reference topology, connect it to an existing CUPS server, select a discovered queue, print a validated MVP document with supported options, monitor/cancel the job, and diagnose failures without entering the CUPS administration UI during normal use.

