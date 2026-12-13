# UddiCode OTT: 6-Platform White-Label IPTV/OTT Player Architecture

Technical architecture and platform specification for **UddiCode OTT**, a production multi-screen white-label media player suite and self-hosted Go/PostgreSQL management portal built for telecom operators, hospitality integrators, regional ISPs, and OTT agencies.

Live showcase, 64-second narrated walkthrough video, and interactive 3-year TCO calculator: [uddicode-ott.pages.dev](https://uddicode-ott.pages.dev/#demo)
Interactive 3-year ownership savings calculator: [uddicode-ott.pages.dev/#tco](https://uddicode-ott.pages.dev/#tco)
Direct licensing and OEM inquiries: `uddipanbarman242@gmail.com`

> **Software scope notice:** UddiCode OTT ships strictly as empty white-label media player software. Zero channels, playlists, EPG feeds, or media streams are included or sold. Operators and end users connect their own licensed M3U playlists or Xtream Codes endpoints.

![Anonymized Smart TV live playback interface](assets/ott-tv-ui.png)

## Why this architecture exists

Shipping a single Android APK is straightforward. Shipping consistent playback, hardware device binding, and large-catalog navigation across aging living-room hardware is where custom agency quotes climb to $25,000 to $50,000 and drag on for 6 months.

In real deployments, operators run into the same four bottlenecks:
1. Low-memory Android TV sticks (1 GB RAM) crash when a JavaScript runtime tries to parse a 300,000+ item M3U or Xtream catalog in memory.
2. Older Samsung Tizen (4.0, Chrome 56) and LG webOS (3.x, Chrome 38) TVs reject modern ES syntax and require native media pipelines (`AVPlay` and `webOS` native playback) plus hardware device IDs (`LGUDID` and Tizen product/DUID bindings).
3. Roku does not run HTML/JS wrappers. It requires a native BrightScript and SceneGraph application with its own local big-list indexing.
4. Operators lose hours every week to DNS blocking, manual MAC activations, and version drift across stores.

UddiCode OTT solves all six client targets and the management backend as one unified white-label codebase.

## Platform matrix

| Target | Package | Runtime and playback engine | Device identity and key capability |
| :--- | :--- | :--- | :--- |
| Android & Android TV | `.apk` | Capacitor 8 + native ExoPlayer | Native SQLite catalog tested on 400,000 entries on 1 GB RAM TVs + Java anti-block resolver |
| Samsung Smart TV | `.wgt` | Transpiled web shell + Tizen AVPlay | Hardware TV device ID, compatible from Tizen 4.0 (Chrome 56) through Tizen 7.0 |
| LG Smart TV | `.ipk` | Transpiled web shell + webOS native player | Hardware `LGUDID` binding, stream-type detection and reconnects, webOS 3.x (Chrome 38) and newer |
| Roku | `.zip` / `.pkg` | Native BrightScript and SceneGraph | Rebuilt natively for Roku with local big-list indexing and identical signed device API |
| Windows 10/11 Desktop | `.msix` | .NET 10 WPF + WebView2 over hardware LibVLC | Microsoft Store ready, native SQLite streaming catalog (220,000+ items), DoH anti-block, hardware ID |
| Legacy Smart TVs | Hosted MSX | Media Station X web plugin + relay | Covers older or non-store Smart TV models without per-model store review delays |

Read the full per-platform notes in [docs/PLATFORM_MATRIX.md](docs/PLATFORM_MATRIX.md).

## Self-hosted backend portal

The management plane runs on **Go + HTMX + PostgreSQL** packaged with Docker and Caddy for automatic TLS. No external SaaS runtime or per-device monthly tax sits between the operator and their fleet.

- **Three isolated roles:** Admin, Reseller, and Customer portals with role-scoped controls and reseller credit/activation management.
- **Signed and encrypted Device API:** Fixed MAC and device-key activation, 7-day trials, lock screens, and provider/DNS login codes.
- **Automatic multi-API failover:** Clients rotate across up to 4 configured backend domains if an ISP blocks or degrades a primary host.
- **Remote version enforcement:** Push minimum version checks and update prompts per platform from the admin console.
- **Viewer experience across devices:** Up to 5 local user profiles per device and automatic next-episode countdown playback.

Read the backend design notes in [docs/BACKEND_PORTAL.md](docs/BACKEND_PORTAL.md).

## Commercial licensing (one-time, zero recurring per-device fees)

Custom multi-platform OTT agencies routinely quote $25,000 to $50,000 for these six platforms and a backend portal. UddiCode OTT is licensed ready to rebrand and deploy in days:

- **48-hour branded kickoff ($490):** Branded initial deliverable and deployment kickoff credited toward your chosen package.
- **Starter bundle ($1,490 one-time):** Rebranded core platforms plus self-hosted Go/PostgreSQL portal deployment.
- **Complete 6-platform suite + portal ($3,900 one-time):** All 6 targets (Android/TV, Samsung Tizen, LG webOS, native Roku BrightScript, Windows MSIX, Media Station X) plus the full Go/HTMX/PostgreSQL Admin, Reseller, and Device Activation Portal.

Configure a package or request an anonymized demo build at [uddicode-ott.pages.dev](https://uddicode-ott.pages.dev/) or email `uddipanbarman242@gmail.com`.

## Repository contents

- [docs/PLATFORM_MATRIX.md](docs/PLATFORM_MATRIX.md) - Per-platform runtime, playback, and memory architecture
- [docs/BACKEND_PORTAL.md](docs/BACKEND_PORTAL.md) - Go + HTMX + PostgreSQL portal, signed Device API, and multi-domain failover
- `assets/ott-tv-ui.png` - Anonymized Smart TV interface preview

This repository contains public architecture documentation and specifications. Commercial source code and rebranded builds are delivered directly under a one-time commercial license via [uddicode-ott.pages.dev](https://uddicode-ott.pages.dev/).
