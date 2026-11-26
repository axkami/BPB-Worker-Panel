# BPB-Worker-Panel

> **Unified Subscription Management Panel for VLESS, Trojan & Warp**

A comprehensive GUI panel for managing complex proxy configurations. Offers full control over DNS, IP routing, fragmentation settings, and Warp connectivity for cross-platform clients.

## 🛡️ Security & Infrastructure

- **Fragmented Transport** — Obfuscate traffic signatures using fragment settings to bypass deep packet inspection.
- **Dynamic Routing** — Securely route sensitive traffic through custom DNS resolvers (Cloudflare/RethinkDNS).
- **Hardened Workers** — Implements least-privilege configuration for Worker execution.
- **Zero-Trust Client** — All processing happens within the client-side/worker boundary.

## 🚀 Key Features

- **Multi-Protocol:** Support for VLESS, Trojan, and Warp (WireGuard) protocols.
- **Fragment & Warp+:** Native support for fragmenting packets and using Warp/Warp Pro.
- **Routing Engine:** Complete DNS and routing control for Mihomo/Clash/Sing-box.
- **Clean IP Rotation:** Integrated mechanism for switching IPs to maintain high performance.

## 📦 Quick Start

1. Deploy the Worker script to Cloudflare.
2. Access the panel via your custom domain.
3. Configure your protocol parameters (VLESS/Trojan).
4. Apply Fragment and Warp settings based on your network environment.
5. Export subscription links for Sing-box or Clash.

## 🔒 Hardened Config Checklist

- [x] TLS/SSL Termination at the Edge
- [x] Fragment Settings (Bypass DPI)
- [x] Custom DNS via RethinkDNS
- [x] Warp+ Integration for Speed

## ⚙️ Tech Stack

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Sing-box](https://img.shields.io/badge/Singbox-FF6B6B?style=for-the-badge&logo=singbox&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

---

*Maintained by [@axkami](https://github.com/axkami) | Hardened implementation*
