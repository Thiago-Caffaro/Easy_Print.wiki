# Security Model

## Deployment assumption

v1.0 has no application login and is intended only for a trusted LAN or Tailscale network. It must not be exposed directly to the public internet. Network restriction is mandatory but does not remove application security requirements.

## Assets

- Uploaded documents during their short temporary lifetime.
- Ability to consume paper, ink, printer time, CPU, disk, and CUPS capacity.
- CUPS endpoint and queue/job metadata.
- SQLite operational history and logs.
- Container host, mounted devices, and deployment configuration.

## Threats and controls

| Threat | Required controls |
| --- | --- |
| Command/option injection | No shell, separated arguments, executable allowlist, semantic option allowlist, typed validation |
| Malicious upload | Request limits, signature/MIME/extension agreement, format parser limits, private random path, no execution |
| Path traversal | Ignore client paths, server-generated names, containment checks, private non-public storage |
| CSRF | Per-session CSRF tokens on every state-changing route; safe cookie attributes |
| Stored/reflected HTML injection | Context-aware escaping and safe localized templates |
| Resource exhaustion | Body/file/count/page limits, process timeouts, concurrency bounds, output limits, cleanup sweeper |
| Data leakage | Metadata-only history, sanitized errors, redaction, no document logging, short temporary lifetime |
| CUPS privilege expansion | Non-admin client access; no `lpadmin`; web container has no USB/spool/config mount |
| Proxy spoofing | Proxy overwrites forwarding headers; application does not consume them for trust decisions without a future explicit trusted-proxy model |
| Dependency/container compromise | Lock files, reviewable updates, vulnerability checks, non-root runtime, minimal image and capabilities |

## HTTP baseline

- Every `POST`, `PUT`, `PATCH`, and `DELETE` request passes global CSRF validation.
- Cookies are `HttpOnly`, `SameSite=Lax` or stricter, and `Secure` when TLS is used.
- Set a same-origin CSP plus restrictive content type, framing, referrer, permissions, opener/resource, cache, and MIME-sniffing headers.
- Apply matching request limits at the proxy, PHP parser, application, and format validator boundaries.
- Do not enable permissive CORS; cross-origin API use is not a v1 requirement.
- Generate one correlation ID per request, return it in `X-Request-ID`, and ignore client-supplied identifiers.
- Allowlist and bound structured log context; exceptions contribute class only, never message, stack, arguments, or path.

## Container baseline

- Web process runs as a non-root user with a read-only root filesystem when practical.
- Writable mounts are limited to SQLite, logs when not sent to stdout, and temporary uploads.
- Drop Linux capabilities and enable `no-new-privileges` where supported.
- Do not mount the Docker socket, CUPS administrator config, printer USB devices, or the CUPS spool into the web container.
- Pin deployable image versions/digests according to the release process.

## Reporting

Security findings use GitHub private vulnerability reporting as defined in `SECURITY.md`. Public Issues must not contain exploits, documents, private addresses, credentials, or unredacted logs.

## Release gate

Before v1.0, complete threat-model review, dependency audit, upload abuse tests, command-injection tests, authorization-by-topology documentation, container-permission review, and secret/log inspection.
