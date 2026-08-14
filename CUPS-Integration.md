# CUPS Integration

## Responsibility boundary

Easy Print consumes queues already configured in CUPS. The web application must not call administrative commands such as `lpadmin`, change queue defaults, discover devices directly, or write the CUPS configuration/spool.

## Initial adapter strategy

Use CUPS client executables with a dedicated process runner:

| Operation | Initial command family |
|---|---|
| Connectivity/default destination | `lpstat` |
| Queue enumeration and state | `lpstat` |
| Queue-specific defaults/capabilities | `lpoptions -p <queue> -l` plus non-mutating queries |
| Job submission | `lp` |
| Current jobs | `lpstat` |
| Cancellation | `cancel` |

Exact invocations belong in one adapter and are covered by fixture-based integration tests. Direct IPP remains a separate spike; it is not an alternate path inside the MVP adapter.

## Process safety contract

- Resolve each executable from an operator-controlled allowlist.
- Pass executable and arguments as separate values; never concatenate a shell command.
- Use `--` before a file path when supported and reject ambiguous path forms.
- Validate queue names, job IDs, copy counts, page ranges, and options before execution.
- Allow only option keys supported by Easy Print and values advertised by the selected queue snapshot.
- Apply timeouts, output byte limits, and a minimal deterministic environment.
- Capture stdout, stderr, exit code, duration, timeout state, and correlation ID separately.
- Never log document bytes, full private paths, or uncontrolled command output.

## Parsing rules

CUPS client output is an external protocol even when it looks like human-readable text.

- Keep raw process results inside `Infrastructure/Cups`.
- Parse into typed DTOs before returning to application code.
- Use deterministic locale settings when possible and keep fixtures for every supported CUPS version/shape.
- Treat missing fields, extra whitespace, reordered lines, unknown reasons, and non-zero exits explicitly.
- Do not infer unsupported capabilities from printer model names.
- Preserve a bounded sanitized raw reason only for diagnostics.

## Capability model

The UI should recognize useful semantic groups when the driver/queue advertises them:

- media size, type, and source/tray;
- color or monochrome;
- resolution/quality and draft/normal/high equivalents;
- orientation;
- one-sided or duplex modes;
- copies and collation;
- page range;
- scaling, fit-to-page, pages per sheet;
- borderless/margin behavior when exposed;
- other safe enumerated job-template options.

Recognition does not equal support. A control is rendered only when the selected queue offers a valid value set. Unknown printer-specific options may first be exposed through a reviewed generic enumerated control; arbitrary free-form options are forbidden.

## Freshness and change

- Cache capability snapshots briefly to avoid repeated commands during one interaction.
- Include queue identity and a snapshot/version token in the form.
- Refresh before submission; reject or re-render if the selected values are no longer valid.
- Invalidate cached capabilities after queue removal, driver/default changes, or repeated parse failures.

## Submission result

`lp` acceptance is not physical completion. On a zero exit, parse and validate the CUPS job ID. If acceptance is likely but the identifier cannot be parsed, record an explicit indeterminate submission result and reconcile from CUPS rather than resubmitting automatically.

## References

- [OpenPrinting: command-line printing and options](https://openprinting.github.io/cups/doc/options.html)
- [OpenPrinting: `lp`](https://openprinting.github.io/cups/doc/man-lp.html)
- [OpenPrinting: `lpoptions`](https://openprinting.github.io/cups/doc/man-lpoptions.html)

