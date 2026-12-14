# `*`.codin.gg

**Software that outlives the hype cycle — minus the agency bloat.**

We build zero-dependency developer tooling, decentralized peer-to-peer primitives, and free public infrastructure engineered from first principles.

## Public Infrastructure & Endpoints

Stateless, zero-account network utilities and open datasets available for direct integration:

| Endpoint | Protocol | Status | Description |
| :--- | :--- | :--- | :--- |
| **[`drift.codin.gg`](https://drift.codin.gg)** | `HTTPS` | `Live` | Stateless sentence-per-line surveillance & Myers `O(ND)` diffs across 50 vendor ToS, AI policies, and pricing limits[cite: 3, 4] |
| **[`cron.codin.gg`](https://cron.codin.gg)** | `HTTPS` | `Live` | Git-governed `workflow_dispatch` scheduler for GitHub Actions with audited slot telemetry, SVG badges, & feeds |
| **[`status.codin.gg`](https://status.codin.gg)** | `HTTPS` | `Live` | Multi-protocol uptime monitor (`HTTPS`, `TLS`, `TCP`, `WebSocket`, `DNS`, `STUN`) and Atom/JSON incident syndicator |
| **[`finance.codin.gg`](https://finance.codin.gg)** | `HTTPS` | `Live` | Zero-DB cryptocurrency OHLCV datasets in JSON, CSV, and XML (`curl`, RSS, & Google Sheets friendly) |
| **`stun.codin.gg:3478`** | `STUN / UDP` | `Live` | Public RFC 5389 NAT traversal & reflex address discovery (`stun:stun.codin.gg:3478`) |
| **`turn.codin.gg:3478`** | `TURN / UDP·TCP` | `Live` | Ephemeral WebRTC relay endpoint (short-lived credentials issued via `ice.codin.gg`) |

<!--

| **[`ip.codin.gg`](https://ip.codin.gg)** | `HTTPS` | `Staging` | Minimalist client IP, ASN, and edge echo utility |
| **[`ice.codin.gg`](https://ice.codin.gg)** | `HTTPS` | `Staging` | Interactive browser trickle-ICE diagnostics & ephemeral TURN credential dispenser |
| **[`webrtc.codin.gg`](https://webrtc.codin.gg)** | `WSS / HTTPS` | `Staging` | Zero-log WebSocket room signaling broker for WebRTC SDP/ICE handshakes |
| **[`ping.codin.gg`](https://ping.codin.gg)** | `HTTPS` | `Staging` | Zero-database RFC 8292 VAPID blind Web Push wake-up pager |
| **[`byoc.codin.gg`](https://byoc.codin.gg)** | `HTTPS / P2P` | `WIP` | *Bring Your Own Chat* — zero-account, end-to-end peer-to-peer messaging PWA |

-->

## Engineering Tenets

- **Zero Runtime Dependencies:** Built directly on native Node.js, Web Streams, WebCrypto, and modern ECMAScript Modules (`type: "module"`). No framework churn, no transpilation tax, light `node_modules`.
- **Protocol Control:** Direct wire-level implementations (over heavy SDK wrappers) whether parsing raw binary frames, signing `ES256` VAPID tokens, or brokering P2P data channels.
- **Privacy by Architecture:** We don't protect user data with legalese; we design stateless relays and peer-to-peer topologies that never collect or persist user state in the first place.
- **Small & Auditable:** Deterministic micro-repositories you can read end-to-end in five minutes and self-host anywhere.

---

**[codin.gg](https://codin.gg)** · **[Bluesky (`@codin.gg`)](https://bsky.app/profile/codin.gg)** · **[`hey@codin.gg`](mailto:hey@codin.gg)**
