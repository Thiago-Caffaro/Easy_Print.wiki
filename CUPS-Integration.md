# CUPS Integration

## Responsibility boundary

Easy Print consumes queues already configured in CUPS. The web application must not call administrative commands such as `lpadmin`, change queue defaults, discover devices directly, or write the CUPS configuration/spool.

## Initial adapter strategy

Use CUPS client executables with a dedicated process runner:

| Operation | Initial command family |
| --- | --- |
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

The normalized capability contract recognizes useful semantic groups only when the driver/queue advertises them:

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

Technical option/value identifiers, driver-provided labels, and stable translation categories remain separate. Defaults are explicit, and missing categories remain absent.

Recognition does not equal support. A control is rendered only when the selected queue offers a valid value set. Unknown printer-specific options remain bounded and diagnosable in the snapshot but are not rendered as controls. Supporting another option requires an explicit reviewed category; arbitrary free-form options are forbidden.

## Freshness and change

- Partition the short SQLite cache by configured CUPS server key and exact queue identifier.
- Validate cached JSON through the same domain invariants used for fresh CUPS output.
- Use a deterministic SHA-256 fingerprint over normalized identifiers, labels, choices, categories, and defaults.
- Include queue identity and a snapshot/version token in the form.
- Refresh after the bounded TTL; replace the entry when the advertised driver/capability fingerprint changes.
- Reject removed queues from current discovery and never reuse another queue's cache entry.
- Refresh before submission; reject or re-render if the selected values are no longer valid.

The command-line path does not expose a portable queue-configuration revision, so a same-name queue changed in place can remain stale only until the configured TTL expires. A direct IPP revision query remains a separate evidence-based future decision.

## Submission result

Before submission, the application maps only current validated values into a deterministic argument list:

- the queue must still exist in the latest snapshot;
- the submitted capability fingerprint must match the same queue's active snapshot;
- copies are decimal integers from 1 through 999;
- page ranges contain at most 100 positive page/range segments; and
- every option name/value must exactly match a known renderable advertised capability.

Unknown driver options and generic options without evidence are rejected. A removed queue or stale fingerprint returns a stable refresh signal; it never silently falls back to another queue or default.

`lp` acceptance is not physical completion. On a zero exit, parse and validate the CUPS job ID. If acceptance is likely but the identifier cannot be parsed, record an explicit indeterminate submission result and reconcile from CUPS rather than resubmitting automatically.

The adapter uses the bounded process runner and an argument list shaped as `[-E] -h <server> <validated arguments> -- <private path>`. With the process locale fixed to `C`, a successful one-file response must identify the exact expected queue and a positive numeric job ID. Raw stdout and stderr never cross the infrastructure boundary.

Timeouts and output-limit termination are also indeterminate because CUPS may have accepted the job before the client lost a reliable response. Non-zero exits are failed submissions. Neither state is retried automatically.

An opaque 32-to-128-character browser submission key is reserved transactionally with the local job. Repeating the key returns the same durable record without invoking `lp` again. This idempotency key complements CSRF protection; it is not authentication and grants no access.

## Active jobs

Active jobs use `lpstat -W not-completed -o`; the `-W` selector must precede `-o`. A second read-only `lpstat -p` call identifies the exact request currently processing on each queue. Easy Print bounds the result to 250 rows and normalizes jobs as pending, processing, or unknown. A failed secondary state query keeps the jobs visible as unknown, while an unavailable primary job query remains distinct from an available empty list.

The normal `lpstat` output does not expose the requested `job-name`. Easy Print uses validated local metadata for its own job titles and a neutral localized title for jobs submitted by other clients. It never guesses a title or displays the CUPS username.

The server-rendered fragment polls every three seconds while work is active, backs off to fifteen seconds after dependency errors, and stops automatic polling after an available empty result. HTMX is version-pinned and served locally rather than loaded from a CDN.

## References

- [OpenPrinting: command-line printing and options](https://openprinting.github.io/cups/doc/options.html)
- [OpenPrinting: `lp`](https://openprinting.github.io/cups/doc/man-lp.html)
- [OpenPrinting: `lpoptions`](https://openprinting.github.io/cups/doc/man-lpoptions.html)
