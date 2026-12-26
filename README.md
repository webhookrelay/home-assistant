# Webhook Relay Home Assistant Apps

Official Home Assistant app repository for [Webhook Relay](https://webhookrelay.com) — secure remote access tunnels and one-way webhook forwarding without a public IP or router port forwarding.

[![Open your Home Assistant instance and show the add app repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fwebhookrelay%2Fhome-assistant)

![Webhook Relay Ingress Web UI inside Home Assistant](docs/images/ha-ingress-ui.png)

## Installation

1. Click the **Add Repository to My Home Assistant** button above, or add this repository URL manually under **Settings → Apps → App Store → Repositories**:
   ```text
   https://github.com/webhookrelay/home-assistant
   ```
2. Install **Webhook Relay**, enable **Start on boot** and **Show in sidebar**, and click **Start**.

![Webhook Relay Home Assistant App Info](docs/images/ha-app-info.png)

3. Click **Open Web UI** (or **Webhook Relay** in the Home Assistant sidebar).
4. Generate an access token key & secret pair at [my.webhookrelay.com/tokens](https://my.webhookrelay.com/tokens), paste them into the Web UI, and click **Test Credentials**.
5. Toggle on **Remote Access Tunnels** and/or **One-Way Webhook Forwarding** and click **Save & Apply**.

All settings also stay synced with Home Assistant's native **Configuration** tab:

![Webhook Relay Home Assistant Native Configuration](docs/images/ha-app-config.png)

For full setup instructions (including `trusted_proxies`, DuckDNS, Cloudflare, and webhook forwarding), see [webhookrelay/DOCS.md](webhookrelay/DOCS.md) or the [Webhook Relay Home Assistant guide](https://webhookrelay.com/docs/tutorials/edge/home-assistant/).

## Apps Included

- **[Webhook Relay](webhookrelay/)** — Bidirectional HTTPS/TLS tunnels, one-way webhook forwarding, and built-in Ingress Web UI (`amd64`, `aarch64`).

## Support & Pricing

- Plans & pricing: [webhookrelay.com/pricing](https://webhookrelay.com/pricing) (includes a Free Starter tier for webhook forwarding and paid tiers for HTTPS/TLS tunnels)
- Issues: [github.com/webhookrelay/home-assistant/issues](https://github.com/webhookrelay/home-assistant/issues)
- Email: `support@webhookrelay.com`
