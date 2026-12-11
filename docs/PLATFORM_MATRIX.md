# Platform matrix and client runtime architecture

Every client in the UddiCode OTT suite speaks the same signed Device API contract while adapting playback, catalog storage, and JS compatibility to the real constraints of each TV or desktop OS.

## 1. Android and Android TV (`.apk`)

- **Shell and playback:** Capacitor 8 paired with native ExoPlayer for hardware-decoded live HLS/MPEG-TS, VOD, and series playback.
- **400,000-entry catalog engine:** Instead of holding parsed playlists in WebView heap memory, a native SQLite catalog indexes live channels, movies, and series directly on disk. Tested on 1 GB RAM Android TV boxes without OOM crashes.
- **Anti-block resolver:** Native Java resolver handles blocked DNS routes and failover domains cleanly before handing streams to ExoPlayer.

## 2. Samsung Smart TV (Tizen `.wgt`)

- **Legacy browser compatibility:** Compiled and transpiled down to Tizen 4.0 (Chrome 56) while running cleanly through Tizen 7.0.
- **Native playback:** Uses Samsung `AVPlay` rather than fragile `<video>` MSE fallbacks for stable MPEG-TS and HLS recovery.
- **Device identity:** Binds licenses and activations to the TV hardware identifier so devices keep a stable MAC and device key across restarts.

## 3. LG Smart TV (webOS `.ipk`)

- **Wide model reach:** Built and transpiled back to webOS 3.x (Chrome 38) so operators do not leave older hospitality and home TVs behind.
- **Playback resilience:** Uses the webOS native player with automatic stream-type detection and reconnect handling on flaky broadband connections.
- **Device identity:** Reads `LGUDID` hardware identity for deterministic activation against the Go backend.

## 4. Roku (`.zip` / `.pkg`)

- **True native build:** Written natively in BrightScript and SceneGraph rather than trying to force a web runtime onto Roku.
- **Big-list indexing:** Implements local indexing inside the Roku client so large live and VOD catalogs stay responsive on low-end Express sticks.
- **Shared backend contract:** Authenticates with the exact same signed Device API, trial status, lock screens, and multi-API failover rules as Android, Tizen, and webOS.

## 5. Windows 10/11 Desktop (`.msix`)

- **Packaging:** Microsoft Store ready `.msix` installer built on `.NET 10 WPF + WebView2`.
- **Hardware playback:** Delegates decoding to native hardware-accelerated `LibVLC` so HEVC, AC3, and high-bitrate live streams play reliably without browser codec limits.
- **Catalog and network layer:** Uses a native SQLite streaming catalog tested past 220,000 items, DNS-over-HTTPS (DoH) anti-block resolution, and hardware device binding.

## 6. Media Station X (MSX)

- **Fallback coverage:** Hosted full-screen MSX web plugin and relay that brings the same activation workflow to older or restricted Smart TVs outside the major app stores.

---

Licensing and package options: [uddicode-ott.pages.dev](https://uddicode-ott.pages.dev/)
