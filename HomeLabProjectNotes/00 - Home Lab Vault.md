# 🖥️ Home Lab Network Server

> **Ongoing personal infrastructure project** — building a real-world server stack on physical hardware for cybersecurity learning, CCNA/Network+ preparation, and portfolio development.

---

## Stack

| Technology | Purpose |
|---|---|
| Kali Linux | Host OS (rolling release) |
| Docker | Container management |
| Pi-hole | Network-wide ad blocking |
| Unbound DNS | Private recursive DNS resolver |
| WireGuard VPN | Secure remote access |
| Plex | Media streaming server |
| Samba (SMB) | Network file sharing |
| Ntfy | Cross-device push notifications |
| SearXNG | Self-hosted private meta-search engine |
| Claude Code + MCP | AI assistant with local tool integrations |
| Nginx Proxy Manager | HTTPS reverse proxy *(planned)* |
| Syncthing | Automatic file sync & backup *(planned)* |

---

## Hardware

| Machine | OS | Role |
|---|---|---|
| Old laptop (high RAM, SSD + HDD) | Kali Linux | Home lab server — runs headless 24/7 |
| Modern laptop | Debian (dual boot) | Daily driver, certifications |
| Windows PC | Windows 11 | Management workstation |

**Server IP:** `YOUR_SERVER_IP` (reserved via Eero router DHCP)  
**Public IP:** `YOUR_PUBLIC_IP`  
**Username:** `YOUR_USERNAME`  
**SSH Port YOUR_SSH_PORT`

---

## Phase Map

```
Phase 1 → Phase 2 → Phase 3 → Phase 4 → Phase 5 → Phase 6   → Phase 7
System     Docker    DNS       VPN       Media     Network      AI Tools
Prep               Stack     Stack     Stack     Segmentation  & MCP
✅ Done    ✅ Done   ✅ Done   ✅ Done   ✅ Done   🔄 Current   ✅ Done
```

---

## Navigation

- [[01 - Phase 1 — System Prep]]
- [[02 - Phase 2 — Docker]]
- [[03 - Phase 3 — Pi-hole + Unbound]]
- [[04 - Phase 4 — WireGuard VPN]]
- [[05 - Phase 5 — Plex + Samba]]
- [[06 - Phase 6 — Network Segmentation]]
- [[07 - Future Phases]]
- [[08 - Port & Service Reference]]
- [[09 - AI Tools & Claude MCP]]
- [[10 - Phase 8 — Domain, Users & Audit Logging]]

---

## Service Access

| Service | URL | Port |
|---|---|---|
| Pi-hole admin | `http://YOUR_SERVER_IP/admin` | 80 |
| WireGuard UI | `http://YOUR_SERVER_IP:51821` | 51821 |
| Plex | `http://YOUR_SERVER_IP:32400/web` | 32400 |
| Ntfy | `http://YOUR_SERVER_IP:8080` | 8080 |
| SearXNG | `http://YOUR_SERVER_IP:4000` | 4000 |

---

## Overall Progress

- [x] Phase 1 — System prep
- [x] Phase 2 — Docker
- [x] Phase 3 — Pi-hole + Unbound
- [x] Phase 4 — WireGuard VPN
- [x] Phase 5 — Plex + Samba + Ntfy
- [ ] Phase 6 — Network segmentation *(in progress)*
- [x] Phase 7 — AI Tools & Claude Code MCP
- [ ] Phase 8 — Domain, users & audit logging *(planned)*
- [ ] Future — Syncthing, monitoring, cybersecurity lab

---

*This project directly supports Network+ and CCNA certification preparation. Document everything — configs, screenshots, diagrams — for portfolio use.*
