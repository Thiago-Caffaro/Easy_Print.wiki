# Deployment

## Support matrix for v1.0

| Environment | Status |
|---|---|
| AMD64 Linux with Docker Engine and Compose | Primary supported target |
| TrueNAS SCALE apps/custom Compose | Secondary documented target |
| ARM64 | Not supported in v1.0; tracked as future validation |
| Public internet | Unsupported |

## Reference topology

```yaml
services:
  web:
    # Easy Print image, CUPS client utilities, private app volumes
    depends_on:
      cups:
        condition: service_healthy
  cups:
    # CUPS, Avahi, drivers/printer applications, device/network access
```

This is illustrative, not the final Compose file. The delivered configuration must pin compatible images, define health checks, use explicit networks and mounts, and document operator-owned values.

## Required configuration classes

- CUPS server host/port and optional encryption mode.
- Application base URL and trusted reverse-proxy addresses.
- Upload byte limit, request limit, allowed MVP media types, and temporary-file lifetime.
- Process timeouts and output limits.
- Database path and metadata retention.
- UI default locale and enabled locales.
- Logging level/format.

Configuration is validated once at startup. Secrets, if introduced by future topology, use files or Docker secrets rather than committed environment files.

## Networking

- Place `web` and `cups` on a private Compose network.
- Publish the web port only on the intended LAN interface or behind a reverse proxy/Tailscale.
- Publish CUPS port 631 only when operator administration or external clients require it.
- Avahi usually requires host-network or carefully configured mDNS access; document platform-specific tradeoffs for the CUPS container, not the web container.

## Volumes

| Owner | Persistent | Content |
|---|---:|---|
| Web | Yes | SQLite database; optional application configuration |
| Web | No/private | Temporary documents |
| CUPS | Yes | CUPS configuration, queues, and spool as required by its image |
| Web | Never | CUPS spool or printer devices |

## Startup and health

- Container liveness answers whether the web process can serve requests.
- Readiness answers whether configuration and SQLite are usable; CUPS reachability is reported separately so history remains available during a print-server outage.
- Startup migrations must be explicit, atomic, and observable.
- Dependency readiness uses bounded retries rather than indefinite startup blocking.

## Upgrade and rollback

Release notes identify schema, configuration, image, driver, and CUPS compatibility changes. Before an upgrade, back up SQLite and operator configuration. Rollback instructions must state whether the prior application version supports the migrated schema.

## TrueNAS SCALE notes

The secondary guide must map the same service boundaries to datasets, permissions, network mode, USB device exposure for CUPS, and update behavior. It must not require the web container to inherit broader TrueNAS or device privileges.

