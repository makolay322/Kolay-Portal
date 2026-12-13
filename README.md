> [!IMPORTANT]
> **This repository is archived.** Active development of **Kolay Portal** continues in **[makolay322/kolay-apps/apps/portal](https://github.com/makolay322/kolay-apps/tree/main/apps/portal)**.
> Install and update Kolay Portal through **[Kolay Hub](https://github.com/makolay322/kolay-apps/releases/download/hub-latest/Kolay-Hub.apk)** ([Hub releases](https://github.com/makolay322/kolay-apps/releases/tag/hub-latest) · [All Kolay Projects](https://github.com/makolay322/makolay322)).

<p align="center"><img src="docs/assets/banner.svg" alt="Kolay Portal" width="100%"></p>

# Kolay Portal *(Archived Repository)*

This repository holds the standalone history of **Kolay Portal**, a lightweight, zero-dependency fullscreen Android WebWrapper for a personal home server dashboard with integrated `ntfy` notifications.

## Current Home & Installation

- **Active source & documentation:** [kolay-apps/apps/portal](https://github.com/makolay322/kolay-apps/tree/main/apps/portal)
- **Recommended install/update path:** Install **[Kolay Hub](https://github.com/makolay322/kolay-apps/releases/download/hub-latest/Kolay-Hub.apk)** and install **Kolay Portal** from inside Hub. Hub verifies SHA-256, ECDSA P-256 signature, package ID (`app.kolay.panel`), increasing `versionCode`, and APK signing certificate before every update.
- **Latest active releases:** [kolay-apps `portal-latest`](https://github.com/makolay322/kolay-apps/releases/tag/portal-latest)
- **Archived standalone releases:** [Kolay-Portal Releases](https://github.com/makolay322/Kolay-Portal/releases) (historical only; no further updates here)

## Historical Summary

- Zero-dependency fullscreen Android WebWrapper (Android 7.0+ / API 24, plain `aapt2`/`javac` build) with automatic LAN/Tailscale candidate selection and remote fallback.
- Role-based Easy Setup (`/api/portal/kur`), `kolayportal1:` setup codes/QR/deep links, and hardware-backed `AndroidKeyStore` (`AES-256-GCM`) credential storage with zero embedded addresses or secrets.
- Notification handling and theme alignment have since been updated in the active [`kolay-apps/apps/portal`](https://github.com/makolay322/kolay-apps/tree/main/apps/portal) module.

## License

[MIT](LICENSE)

---

<p align="center"><img src="docs/assets/logo.svg" alt="Kolay Portal" width="84"><br><sub>Kolay Portal (Archived) · <a href="LICENSE">MIT License</a></sub></p>
