# Home Lab Network Server

> A self-hosted infrastructure project built on a headless Kali Linux server — for cybersecurity learning, CCNA/Network+ preparation, and portfolio development.

---

## What This Is

A full homelab stack running on a repurposed laptop, documented phase by phase from bare-metal setup to multi-user identity and audit logging. Every design decision, troubleshooting step, and config is documented in the Obsidian vault under `HomeLabProjectNotes/`.

This repo is meant to be a **learning reference and template** — not a copy-paste setup. You will need to fill in your own values (see [Setup](#setup)).

---

## Stack

| Service | Purpose | Status |
|---|---|---|
| Kali Linux | Host OS (rolling release) | ✅ Running |
| Docker | Container management | ✅ Running |
| Pi-hole | Network-wide ad blocking | ✅ Running |
| Unbound DNS | Private recursive DNS resolver | ✅ Running |
| WireGuard VPN | Secure remote access (wg-easy) | ✅ Running |
| Plex | Media streaming server | ✅ Running |
| Samba (SMB) | Network file sharing | ✅ Running |
| Ntfy | Cross-device push notifications | ✅ Running |
| SearXNG | Self-hosted private search engine | ✅ Running |
| Claude Code + MCP | AI assistant with local tool integrations | ✅ Running |
| Nginx Proxy Manager | HTTPS reverse proxy | ⬜ Planned |
| Syncthing | Automatic file sync & backup | ✅ Running |

---

## Project Phases

| Phase | Topic                                                        | Status         |
| ----- | ------------------------------------------------------------ | -------------- |
| 1     | System Prep — Kali headless, SSH hardening                   | ✅ Complete     |
| 2     | Docker — Compose stack, networking                           | ✅ Complete     |
| 3     | Pi-hole + Unbound — Private DNS                              | ✅ Complete     |
| 4     | WireGuard VPN — Remote access                                | ✅ Complete     |
| 5     | Plex + Samba + Ntfy — Media & notifications                  | ✅ Complete     |
| 6     | Network Segmentation — VLANs, UFW, Docker networks           | 🔄 In Progress |
| 7     | AI Tools & Claude Code MCP — Self-hosted AI tooling          | ✅ Complete     |
| 8     | Domain, Users & Audit Logging — Identity, HTTPS, access logs | ⬜ Planned      |
| 9     | Syncthing — Automatic file sync                              | ✅ Complete     |
| 10+   | Monitoring, Cybersecurity Lab, Backups                       | ⬜ Planned      |

Full notes for each phase are in [`HomeLabProjectNotes/`](./HomeLabProjectNotes/).

---

## Setup

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/homelab.git
cd homelab
```

### 2. Configure your environment

```bash
cp .env.example .env
nano .env   # fill in all YOUR_* values
```

See `.env.example` for a full list of required values and where to get each one.

### 3. Configure the compose file

```bash
cp docker-compose.example.yml docker-compose.yml
# Edit docker-compose.yml if you need to customise anything beyond env vars
```

### 4. Set up configs

Some services need config files that aren't tracked:

| Service | Config file | Notes |
|---|---|---|
| Unbound | `unbound/unbound.conf` | See Phase 3 notes |
| SearXNG | `searxng/settings.yml` | See Phase 7 notes |
| Ntfy | `ntfy/etc/server.yml` | Optional — needed for auth in Phase 8 |

### 5. Start the stack

```bash
docker compose up -d
```

---

## Placeholder Reference

All sensitive values in the notes have been replaced with these placeholders:

| Placeholder | What to replace it with |
|---|---|
| `YOUR_SERVER_IP` | Your server's LAN IP (e.g. `192.168.1.100`) |
| `YOUR_PUBLIC_IP` | Your home public IP |
| `YOUR_ROUTER_IP` | Your router/gateway IP |
| `YOUR_LAN_SUBNET` | Your home subnet in CIDR (e.g. `192.168.1.0/24`) |
| `YOUR_USERNAME` | Your Linux admin username |
| `YOUR_SSH_PORT` | Your SSH port (default 22, or a custom port) |
| `YOUR_HDD_UUID` | UUID of your media drive (`sudo blkid`) |
| `YOUR_MAC_ADDRESS` | MAC address of your server's ethernet port (`ip link show`) |
| `YOUR_VPN_CLIENT_1_IP` | WireGuard tunnel IP for first device |
| `YOUR_VPN_CLIENT_2_IP` | WireGuard tunnel IP for second device |

---

## Security Notes

- **Never commit `.env`** — it's in `.gitignore` and contains real passwords
- **Never commit `docker-compose.yml`** — use `docker-compose.example.yml` as the template
- **Never commit `wireguard/`** — contains WireGuard private keys
- **Never commit `creds.md` or `creds.txt`** — store credentials in a password manager instead
- All notes in `HomeLabProjectNotes/` have been scrubbed of real IPs, MACs, UUIDs, and credentials
- The Docker internal network (`172.20.0.0/24`) is not routable from outside — those IPs are safe to document

---

## Notes & Documentation

All documentation lives in [`HomeLabProjectNotes/`](./HomeLabProjectNotes/) as an [Obsidian](https://obsidian.md/) vault.

Start at [`00 - Home Lab Vault.md`](./HomeLabProjectNotes/00%20-%20Home%20Lab%20Vault.md).

Each phase note includes:
- Architecture diagrams
- Full Docker Compose configs
- Step-by-step instructions
- Real challenges encountered and how they were fixed
- Key concepts for CCNA/Network+ certification

---

## Hardware

| Machine | Role |
|---|---|
| Old laptop (high RAM, dual storage) | Homelab server — headless 24/7 |
| Daily driver laptop | Development and management |
| Windows PC | Management workstation |

---

## License

[MIT](./LICENSE) — use this freely as a reference or starting point for your own homelab.

---

*This project directly supports Network+ and CCNA certification preparation.*
