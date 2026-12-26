# Home Assistant App: Webhook Relay

Secure remote access and one-way webhook forwarding for Home Assistant without a public IP, static IP, or router port forwarding.

## Prerequisites

1. Create an account at [my.webhookrelay.com](https://my.webhookrelay.com).
2. Generate an access token key and secret pair at [my.webhookrelay.com/tokens](https://my.webhookrelay.com/tokens).

## Home Assistant Reverse Proxy Configuration

Modern Home Assistant requires trusting the local reverse proxy before accepting forwarded remote access requests. Add the following to your Home Assistant `configuration.yaml` and restart Home Assistant:

```yaml
http:
  use_x_forwarded_for: true
  trusted_proxies:
    - 127.0.0.1
    - ::1
    - 172.30.32.0/23
```

## Quick Start (Built-in Web UI)

1. Start the **Webhook Relay** app (you do not need to edit YAML first).
2. Click **Open Web UI** (or **Webhook Relay** in the Home Assistant sidebar).
3. Paste your **Access Token Key** and **Access Token Secret**, pick your **Tunnel Region**, and click **Test Credentials** to verify immediately.
4. Toggle on **Remote Access Tunnels** and/or **One-Way Webhook Forwarding**, then click **Save & Apply** — changes sync back to Home Assistant's configuration automatically and display your live public URLs with one-click copy buttons.

### Option 1: Managed HTTPS Remote Access (Fastest)

1. Open the **Configuration** tab of this app.
2. Enter your Webhook Relay **Access Token Key** and **Access Token Secret**.
3. Select your closest **Tunnel Region** (`eu`, `us-west`, `au`, or `sg`).
4. Turn on **Enable Remote Access Tunnels** (`tunnels_enabled: true`).
5. Under **Tunnels**, keep the default entry (`destination: http://127.0.0.1:8123`, `protocol: https`) and optionally set a custom `subdomain`.
6. Save and start the app, then open the **Log** tab to see your public `https://<host>` URL.

### Option 2: End-to-End TLS Pass-Through with DuckDNS

1. Create a subdomain at [duckdns.org](https://www.duckdns.org) and copy your DuckDNS token.
2. In **Configuration**:
   - Set `tunnels_enabled: true`.
   - Configure a tunnel with `protocol: tls`, `domain: your-name.duckdns.org`, `provider: duckdns`, and `destination: http://127.0.0.1:8123` (or `https://127.0.0.1:8123` if Home Assistant terminates TLS itself).
   - Under **DuckDNS Settings**, enter your `token` and set `accept_terms: true` to accept the [Let's Encrypt Terms of Service](https://community.letsencrypt.org/tos).
3. Save and start the app. Certificates are stored persistently in `/data/webhookrelaycerts` and renewed automatically.

### Option 3: Custom Domain with Cloudflare

1. Add your domain to Cloudflare.
2. In **Configuration**:
   - Set `tunnels_enabled: true`.
   - Configure a tunnel with `protocol: tls`, `domain: ha.yourdomain.com`, `provider: cloudflare`, and `destination: http://127.0.0.1:8123`.
   - Under **Cloudflare Settings**, enter your account `email` and `api_key`.
3. Save and start the app.

### Option 4: One-Way Webhook Forwarding Only

Use this mode if you want to receive webhooks from services like IFTTT, Zapier, GitHub, or OwnTracks without exposing your Home Assistant UI to the internet:

1. Enter your **Access Token Key** and **Access Token Secret**.
2. Set `tunnels_enabled: false` and `forwarding_enabled: true`.
3. Under **Forwarding**, keep or edit the bucket (`ha`) and local destination (`http://127.0.0.1:8123`).
4. Start the app and copy the public webhook URL printed in the **Log** tab.

## Configuration Options

| Option | Description |
| --- | --- |
| `key` | Webhook Relay access token key |
| `secret` | Webhook Relay access token secret |
| `region` | Tunnel region (`eu`, `us-west`, `au`, or `sg`) |
| `log_level` | Daemon log verbosity (`debug`, `info`, `warning`, `error`) |
| `tunnels_enabled` | Enable bidirectional tunnels for remote access |
| `forwarding_enabled` | Enable one-way webhook forwarding |
| `websocket_transport` | Use WebSockets instead of gRPC for webhook forwarding |
| `insecure` | Skip TLS verification for local self-signed HTTPS destinations |
| `forwarding` | List of `{bucket, destination}` forwarding rules |
| `tunnels` | List of tunnel definitions (`name`, `protocol`, `destination`, optional `subdomain`/`domain`/`provider`/`key_file`/`cert_file`/`auto_gen`) |
| `duck_dns` | DuckDNS `token` and Let's Encrypt `accept_terms` flag |
| `cloudflare` | Cloudflare `email` and `api_key` |

## Documentation & Support

- Full guide: [webhookrelay.com/docs/tutorials/edge/home-assistant](https://webhookrelay.com/docs/tutorials/edge/home-assistant/)
- Plans & pricing: [webhookrelay.com/pricing](https://webhookrelay.com/pricing)
- Issues & logs: [github.com/webhookrelay/home-assistant/issues](https://github.com/webhookrelay/home-assistant/issues) or `support@webhookrelay.com`
