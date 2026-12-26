# Webhook Relay Home Assistant Apps

Official Home Assistant app repository for [Webhook Relay](https://webhookrelay.com) — secure remote access tunnels and one-way webhook forwarding without a public IP or router port forwarding.

[![Open your Home Assistant instance and show the add app repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fwebhookrelay%2Fhome-assistant)

## Installation

1. Click the **Add Repository to My Home Assistant** button above, or add this repository URL manually under **Settings → Apps → App Store → Repositories**:
   ```text
   https://github.com/webhookrelay/home-assistant
   ```
2. Install the **Webhook Relay** app.
3. Generate an access token key & secret pair at [my.webhookrelay.com/tokens](https://my.webhookrelay.com/tokens).
4. Configure your credentials and enable either **Remote Access Tunnels** or **Webhook Forwarding** (or both) in the **Configuration** tab.
5. Start the app and check the **Log** tab for your public endpoint URL.

For full setup instructions (including `trusted_proxies`, DuckDNS, Cloudflare, and webhook forwarding), see [webhookrelay/DOCS.md](webhookrelay/DOCS.md) or the [Webhook Relay Home Assistant guide](https://webhookrelay.com/docs/tutorials/edge/home-assistant/).

## Apps Included

- **[Webhook Relay](webhookrelay/)** — Bidirectional HTTPS/TLS tunnels and one-way webhook forwarding (`amd64`, `aarch64`).

## Support & Pricing

- Plans & pricing: [webhookrelay.com/pricing](https://webhookrelay.com/pricing) (includes a Free Starter tier for webhook forwarding and paid tiers for HTTPS/TLS tunnels)
- Issues: [github.com/webhookrelay/home-assistant/issues](https://github.com/webhookrelay/home-assistant/issues)
- Email: `support@webhookrelay.com`
