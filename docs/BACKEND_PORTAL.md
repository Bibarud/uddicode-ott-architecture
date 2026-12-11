# Self-hosted Go + HTMX + PostgreSQL portal

The UddiCode OTT backend runs as a compact Docker stack behind Caddy (automatic HTTPS) with PostgreSQL as the single source of truth. Operators host it on their own VPS with zero per-seat or per-device recurring vendor fees.

## Portal roles

1. **Admin portal:** Manage reseller tiers, global app versions, failover API domains, trial durations, lock messages, and device audit logs.
2. **Reseller portal:** Activate or extend customer devices by MAC and device key, assign DNS/provider login codes, and trigger automated provisioning through the Reseller API.
3. **Customer portal:** Self-service playlist management where authorized end users attach or update their own M3U or Xtream Codes credentials for their activated TV.

## Signed and encrypted Device API

Every TV and desktop client authenticates to the backend using a signed, encrypted payload tied to the device's fixed hardware ID:

- **Fixed MAC + device key pairing:** Customers read a short identifier off the TV screen; resellers or customers activate it without exposing raw playlist credentials on shared screens.
- **7-day trials and lock states:** New devices can enter an automatic 7-day trial window, transition to active status upon activation, or display a configurable lock screen when expired or suspended.
- **Provider/DNS login codes:** Operators can map short login codes to backend endpoints so users never type long URLs with a TV remote.

## Multi-API automatic failover

Regional ISP routing issues and temporary domain blocks can knock out naive single-host players. UddiCode OTT clients support up to **4 independent API domains** configured in rotation. If the active domain times out or returns a network block, the client automatically rotates to the next healthy endpoint without user intervention.

## In-app version enforcement and local profiles

- **Version gates:** Administrators set minimum required versions per platform (`.apk`, `.wgt`, `.ipk`, `.zip`, `.msix`) so outdated installs receive a clear upgrade prompt.
- **Local profiles and series continuity:** Each device supports up to 5 local user profiles with isolated favorites, watch history, and next-episode countdown autoplay.

---

Configure a white-label deployment at [uddicode-ott.pages.dev](https://uddicode-ott.pages.dev/) or email `uddipanbarman242@gmail.com`.
