<!-- https://contributors.home-assistant.io/apps/guides/presentation/#changelog -->
## 3.0.0

- Added built-in Home Assistant **Ingress Web UI** (`Open Web UI` / sidebar panel) to enter and verify Access Token Key & Secret, configure tunnels & webhook forwarding, copy live URLs, and view activity logs with live hot-reload.
- Migrated to the modern Home Assistant Apps specification (`repository.yaml`, `config.yaml`, `DOCS.md`, `CHANGELOG.md`, `translations/en.yaml`).
- Updated container base image to Alpine 3.21 and `webhookrelayd` to `1.40.0` with OCI + `io.hass.type=app` labels and Docker `HEALTHCHECK`.
- Published multi-architecture images (`amd64`, `aarch64`) to `ghcr.io/webhookrelay/home-assistant`.
- Dropped deprecated 32-bit `armhf` architecture per Home Assistant 2025.12+.
- Masked sensitive options (`secret`, `duck_dns.token`, `cloudflare.api_key`) using the `password` schema type and added UI dropdowns for `region`, `log_level`, `protocol`, and `provider`.
- Added `log_level`, `websocket_transport`, and `insecure` configuration options.
- Fixed forwarding-only mode, graceful `SIGTERM` shutdown, `eu` region handling, and auto-generated tunnel URL stability across restarts (in `webhookrelayd`).

## 2.4.3

- Base image updated.

## 2.4.2

- Updated slug to `webhookrelay`.

## 2.4.1

- Maintenance version bump.

## 2.4.0

- Added multi-region tunnel support (`us-west`, `au`).
