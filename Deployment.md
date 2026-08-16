# Deployment

## Support matrix for v1.0

| Environment | Status |
| --- | --- |
| AMD64 Linux with Docker Engine and Compose | Primary supported target |
| TrueNAS SCALE apps/custom Compose | Secondary documented target |
| ARM64 | Not supported in v1.0; tracked as future validation |
| Public internet | Unsupported |

## Reference topology

```text
Private browser path
        |
        v
127.0.0.1:8080 or one reviewed private interface
        |
        v
Easy Print web ---- private Compose network ---- CUPS/Avahi ---- printer
```

The repository now contains the executable Compose reference, health checks, named volumes, a private backend network, and separate web/CUPS images. The web container has CUPS client utilities but no USB device, CUPS spool, or CUPS administrator configuration.

Exact commands, environment variables, and proxy fragments are version-coupled and live in the repository:

- [Docker Compose topology](https://github.com/Thiago-Caffaro/Easy_Print/blob/main/docs/docker-compose.md)
- [Private network deployment](https://github.com/Thiago-Caffaro/Easy_Print/blob/main/docs/network-deployment.md)
- [Runtime configuration](https://github.com/Thiago-Caffaro/Easy_Print/blob/main/docs/configuration.md)
- [HTTP security](https://github.com/Thiago-Caffaro/Easy_Print/blob/main/docs/http-security.md)

## Required configuration classes

- CUPS server host/port and optional encryption mode.
- Application base path and secure-cookie mode.
- Upload byte limit, request limit, allowed MVP media types, and temporary-file lifetime.
- Process timeouts and output limits.
- Database path and metadata retention.
- UI default locale and enabled locales.
- Host bind addresses and published ports, owned by Compose rather than PHP.

Configuration is validated once at startup. Secrets, if introduced by future topology, use files or Docker secrets rather than committed environment files.

## Networking

- Place `web` and `cups` on a private Compose network.
- Keep both published ports on `127.0.0.1` by default.
- Publish the web port only through one reviewed LAN, HTTPS reverse-proxy, or Tailscale pattern.
- Keep CUPS port 631 on loopback; normal Easy Print users never need it.
- Avahi usually requires host-network or carefully configured mDNS access; document platform-specific tradeoffs for the CUPS container, not the web container.

### Tailscale Serve

Tailscale Serve is the preferred simple remote-access path. Easy Print remains on `127.0.0.1:8080`, `COOKIE_SECURE=true` enables HTTPS-only cookies in the browser, and the host publishes the service inside its tailnet:

```bash
tailscale serve --bg 8080
tailscale serve status
```

Restrict TCP 443 on the tagged print host with a reviewed Tailscale grant. Easy Print does not convert Tailscale identity headers into an application login. Tailscale Funnel is public and is not supported.

### HTTPS reverse proxy

Keep the upstream on loopback and terminate TLS at a maintained proxy. The repository's Nginx fragment aligns edge body/header limits with PHP and application defaults, buffers requests, bounds timeouts, and overwrites forwarding headers. Enable HSTS only after the selected hostname is permanently HTTPS-only.

### Direct trusted LAN

Bind to one exact host LAN address and firewall TCP 8080 to the intended segment. Direct HTTP requires `COOKIE_SECURE=false` and is appropriate only when every peer on that segment is trusted to use the printer. Do not bind `0.0.0.0` as a convenience shortcut.

All three patterns are private authorization boundaries. v1.0 has no login, so a peer that can connect can use the application.

## CUPS administration

Easy Print consumes queues; it does not administer them. If an operator needs the CUPS web interface, prefer a temporary authenticated SSH tunnel to host loopback rather than permanent LAN/tailnet publication of port 631. CUPS authorization and administrative policy remain separate from Easy Print.

## Volumes

| Owner | Persistent | Content |
| --- | ---: | --- |
| Web | Yes | SQLite database; optional application configuration |
| Web | No/private | Temporary documents |
| CUPS | Yes | CUPS configuration, queues, and spool as required by its image |
| Web | Never | CUPS spool or printer devices |

## Startup and health

- `/health/live` checks only whether the PHP/Slim process can serve requests; it is the container health check.
- `/health/ready` checks writable private storage, migrated SQLite, and read-only CUPS discovery.
- Storage/database failure returns `503`; CUPS failure remains an explicit degraded state because restarting the web container cannot repair it.
- Startup migrations must be explicit, atomic, and observable.
- Dependency readiness uses bounded retries rather than indefinite startup blocking.

See [[Observability]] for the response and incident-triage contract.

## Access verification

After every network-boundary change:

1. validate and start the Compose model;
2. verify the intended browser path and security headers;
3. confirm HTTPS cookies carry `Secure`;
4. confirm a missing CSRF token returns a generic `403`;
5. confirm proxy and application request limits return `413`;
6. test one denied network source as well as one allowed source;
7. confirm routine clients cannot reach port 631; and
8. run the read-only CUPS check from the web container.

Record the chosen pattern, hostname, firewall/grant owner, certificate renewal path, and last verification date in a private operator runbook. Do not place real network identities or credentials in this public Wiki.

## Upgrade and rollback

Release notes identify schema, configuration, image, driver, and CUPS compatibility changes. Before an upgrade, back up SQLite and operator configuration. Rollback instructions must state whether the prior application version supports the migrated schema.

## TrueNAS SCALE notes

The secondary guide must map the same service boundaries to datasets, permissions, network mode, USB device exposure for CUPS, and update behavior. It must not require the web container to inherit broader TrueNAS or device privileges.
