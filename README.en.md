<div align="center">

<p>
  <img src="assets/brand/cfpilot-lockup.svg" alt="CFPilot" width="360">
</p>

# CFPilot · Cross-Platform UI Fork

**UI-refreshed fork of [xmwengxing/CFPilot](https://github.com/xmwengxing/CFPilot) featuring Nocturnal Marine (Dark) &amp; Soft Mist (Light) dual themes across all clients**

<sub>Cloudflare proxy micro-kernel · Local true-connect IP optimizer · Blind relay &amp; cloud monitor · +mesh private networking · Synced to upstream `v0.82.0`</sub>

<p>
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <strong>English</strong>
  &nbsp;·&nbsp;
  <a href="./README.ja.md">日本語</a>
  &nbsp;·&nbsp;
  <a href="./README.fr.md">Français</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Upstream-v0.82.0-1267b5?style=flat-square" alt="Upstream v0.82.0">
  <img src="https://img.shields.io/badge/Themes-Nocturnal%20Marine%20%7C%20Soft%20Mist-1f6feb?style=flat-square" alt="Dual Themes">
  <img src="https://img.shields.io/badge/Targets-Desktop%20%7C%20Android%20%7C%20%2Bmesh%20%7C%20Cloud-2782d5?style=flat-square" alt="Cross-Platform">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-AGPL--3.0--only-2EA44F?style=flat-square" alt="AGPL-3.0-only"></a>
</p>

</div>

---

> [!NOTE]
> **UI Fork Notice & Upstream Attribution**
>
> This repository is a **cross-platform UI-refreshed fork** of [@xmwengxing](https://github.com/xmwengxing)'s open-source project **[xmwengxing/CFPilot](https://github.com/xmwengxing/CFPilot)** (synced to upstream `v0.82.0`, released under `AGPL-3.0-only`).
>
> - **100% Upstream Core Preserved**: Proxy kernel, split deployment, local true-connect IP scanning, blind relay / cloud monitor, `+mesh` networking, and backend logic remain faithful to upstream.
> - **Unified Dual Themes (*Nocturnal Marine* Dark & *Soft Mist* Light)**:
>   - **Desktop (Windows / macOS / Linux)**: Left navigation rail, frameless smoked-glass cards, frosted pill controls (`packages/ui/src/index.html`, `packages/ui/src/mesh-topology.ts`, `packages/desktop/webui/adapter.js`), and macOS dynamic system-appearance backdrop (`shell_darwin.go`).
>   - **Android App**: Native DayNight cold-start splash screen, adaptive status bar, and mobile touch/layout refinements (`packages/android`, `packages/ui`).
>   - **Android `+mesh` Client**: Native card-grouped layout, rounded inputs, dynamic status pill, and full `values` / `values-night` DayNight support (`packages/android-mesh`).
>   - **Cloudflare Web Control Panel**: Unified dark/light glass theme with desktop & mobile responsive styling (`packages/worker-core/src/ui/panel.html`).
>   - Windows frameless white-flash fixes originally authored in this fork were adopted upstream in `v0.73.0`; `shell_windows.go` stays fully aligned with upstream.
> - For official releases or core-engine issues, please visit upstream: [xmwengxing/CFPilot](https://github.com/xmwengxing/CFPilot).

<details>
<summary><strong>Preview All Clients (Windows / macOS / Android / Android +mesh / Cloud Panel · Dark &amp; Light)</strong></summary>

#### Windows Desktop Client
| Dark (*Nocturnal Marine*) | Light (*Soft Mist*) |
| :---: | :---: |
| ![Windows Dark](docs/images/ui-preview-dark.png) | ![Windows Light](docs/images/ui-preview-light.png) |

#### macOS Desktop Client (WKWebView)
| Dark | Light |
| :---: | :---: |
| ![macOS Dark](docs/images/macos-preview-dark.png) | ![macOS Light](docs/images/macos-preview-light.png) |

#### Android Main Client
| Dark | Light |
| :---: | :---: |
| ![Android Dark](docs/images/android-preview-dark.png) | ![Android Light](docs/images/android-preview-light.png) |

#### Android +mesh Standalone Client (Native DayNight)
| Dark | Light |
| :---: | :---: |
| ![Android Mesh Dark](docs/images/android-mesh-preview-dark.png) | ![Android Mesh Light](docs/images/android-mesh-preview-light.png) |

#### Cloudflare Cloud Web Control Panel
| Dark | Light |
| :---: | :---: |
| ![Cloud Panel Dark](docs/images/panel-preview-dark.png) | ![Cloud Panel Light](docs/images/panel-preview-light.png) |

</details>

---

## Core Capabilities

- **All-in-One Split Architecture**: Combines a self-developed Cloudflare proxy micro-kernel (Control Plane on Pages; Data Plane on **Pages** or **Workers**), subscription generator, local true-connect IP scanner, blind relay / cloud monitor, and `+mesh` private networking.
- **Local True-Connect IP Scanner**: Verifies real TCP → TLS → WebSocket 101 handshakes and probe payloads locally (`cfpilot scan` / `cfpilot test --ip <IP>`), eliminating dead `-1 ms` preferred IPs.
- **Blind Relay, Cloud Monitor & `+mesh`**:
  - Zero-knowledge blind relay (Cloudflare Workers + Durable Objects) forwarding end-to-end encrypted packets (`Noise IKpsk2 + ChaCha20-Poly1305`) whenever UDP P2P hole-punching is blocked by symmetric NAT;
  - Read-only cloud monitor (Workers + D1) showing node heartbeat & latency;
  - One-click invite links across Windows, Linux, macOS, and Android `+mesh` (`VpnService`).

---

## Quick Deployment

```bash
# 1. Zero-install interactive deployment (Node.js 18+)
npx -y cfpilot@latest deploy

# 2. Or install CLI globally
npm i -g cfpilot
cfpilot              # Interactive menu
cfpilot scan         # Local true-connect IP optimization
cfpilot status       # Inspect deployed instances
cfpilot token --check
```

Desktop / Android / Docker binaries are available on [Upstream Releases](https://github.com/xmwengxing/CFPilot/releases), or build this UI-refreshed fork directly from source under `packages/`.

> [!IMPORTANT]
> Control Plane and Data Plane **must be deployed as separate projects** with a dedicated KV namespace. When using Workers for the Data Plane, bind a custom domain (`*.workers.dev` is typically unreachable directly). Full deployment walkthroughs, Docker guides, environment variables, and KV schemas are detailed in the primary Chinese manual ([README.md](./README.md)).

---

## Subscriptions & Client Compatibility

Control-panel subscription endpoints auto-detect client format by User-Agent (or via `?target=clash` / `?target=singbox` / `?target=base64`):

| Client / Core | VLESS-WS | Trojan-WS | VLESS-XHTTP | ECH |
| :--- | :---: | :---: | :---: | :---: |
| Xray-core | Supported | Supported | Supported (recent) | Supported (recent) |
| sing-box | Supported | Supported | Not supported | Supported (1.12+) |
| mihomo / Clash.Meta | Supported | Supported | Supported (1.19+) | Supported (`ech-opts`) |
| v2rayN / v2rayNG / Shadowrocket | Supported | Supported | Follows core | Follows core |

See the [Client Compatibility section in README.md](./README.md#客户端兼容性) for full details.

---

## Disclaimer & License

> [!WARNING]
> This project is intended solely for learning and network technology research. Users are solely responsible for complying with local laws and Cloudflare's Terms of Service.

Licensed under **[AGPL-3.0-only](./LICENSE)** — any redistributed modifications or hosted network services built from modified code must make corresponding source code available under AGPL-3.0.
