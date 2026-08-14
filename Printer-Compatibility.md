# Printer Compatibility

Easy Print is printer-agnostic, but compatibility claims are evidence-based. CUPS queue configuration and advertised capabilities determine what the interface can offer.

## Matrix

| Printer | Connection | CUPS | Driver / printer application | Validated formats | Validated options | Status |
|---|---|---|---|---|---|---|
| Epson L4150 Series | USB through CUPS | To be recorded | To be recorded | Planned: PDF, PNG, JPEG | To be discovered from queue | Initial MVP target |

This row is intentionally incomplete until sanitized fixtures and controlled real-printer tests are captured.

## Evidence required for a compatibility entry

- Printer make/model and firmware when available.
- USB or network connection path.
- Host distribution/architecture and CUPS version.
- Driver, PPD, printer application, or IPP Everywhere identity.
- Sanitized queue/capability fixtures.
- File formats submitted.
- Options actually selected and observed.
- Job submission/status/cancellation result.
- Known limitations and date/revision of validation.

## Interpretation

“Compatible” means Easy Print correctly represented the queue capabilities and completed the recorded scenarios. It does not guarantee every printer function, supply telemetry, borderless mode, scanner feature, or all driver versions.

