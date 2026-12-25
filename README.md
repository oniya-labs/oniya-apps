# Oniya Apps

Official public app registry and manifests for **[Oniya Browser](https://github.com/oniya-labs/oniya-browser)** (`v0.2.5+`).

All apps run natively using **Oniya UI + Rust** — zero Chromium/Chrome extensions.

## Registry

Oniya Browser fetches [`registry.json`](https://raw.githubusercontent.com/oniya-labs/oniya-apps/main/registry.json) to list available apps and downloads each app's manifest from `apps/<id>/manifest.json` on install.

| App | Category | Version | Description |
| :--- | :--- | :--- | :--- |
| `screenshot` | Tools | `0.2.5` | Capture region, visible, or full page to PNG. |
| `cookies` | Privacy | `0.2.5` | Inspect and clear live session cookies. |
| `history` | Privacy | `0.2.5` | Opt-in visited pages log (off by default). |
| `player_mini` | Media | `0.2.5` | Pop active video into an always-on-top mini player. |
| `dns_doh` | Network | `0.2.5` | Encrypt DNS queries (Cloudflare, Quad9, AdGuard, Custom). |
| `vpn_proxy` | Network | `0.2.5` | Route browser traffic via local SOCKS5 / HTTP / WARP tunnel. |

## License

MIT
