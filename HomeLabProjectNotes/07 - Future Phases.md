# Future Phases

**Status:** ⬜ Planned  
**Goal:** Expand the home lab with HTTPS, monitoring, automation, and advanced cybersecurity tooling.

← [[09 - AI Tools & Claude MCP]] | [[00 - Home Lab Vault]]

> **Phase 7 (AI Tools & Claude Code MCP)** is already complete — see [[09 - AI Tools & Claude MCP]].  
> Future phases begin at Phase 8.

---

## Phase 8 — Domain, Users & Audit Logging

**Priority: High** — the next planned phase. Full planning note: [[10 - Phase 8 — Domain, Users & Audit Logging]]

### What it covers

This phase was expanded from the original HTTPS-only plan into a full identity and audit layer:

- **Personal domain + Nginx Proxy Manager** — every service gets a clean HTTPS subdomain
- **SSH multi-user** — each person has their own account; logins fire an Ntfy alert
- **SMB multi-user + audit** — access tiers per user, every file operation logged
- **Ntfy user auth** — messages show who sent them; unauthorised clients blocked
- **Central audit log** — unified timeline of logins, file changes, service events

### Why it matters

- HTTPS is required for Ntfy push notifications and proper browser security
- A shared admin password is a single point of failure
- Without logging, there is no way to know who accessed what or when
- Directly prepares for the Cybersecurity Lab phase — you can't defend what you can't see

→ See [[10 - Phase 8 — Domain, Users & Audit Logging]] for the full step-by-step plan.

---

## Phase 9 — Syncthing

**Priority: Medium** — automatic file sync and backup between all devices.

### What it does

Syncthing continuously syncs folders between devices peer-to-peer. No cloud, no subscription. Any file added on one device appears on all others within seconds.

### Use cases for this lab

- Phone photos automatically backed up to HDD on Kali
- Documents synced between Windows laptop and Debian laptop
- New media downloaded on Windows automatically appears in Plex library
- HDD acts as central backup for all devices

### Planned setup

```yaml
  syncthing:
    image: lscr.io/linuxserver/syncthing:latest
    container_name: syncthing
    restart: unless-stopped
    environment:
      PUID: 1000
      PGID: 1000
      TZ: "America/Chicago"
    volumes:
      - ./syncthing/config:/config
      - /mnt/hdd:/data
    ports:
      - "8384:8384"
      - "22000:22000/tcp"
      - "22000:22000/udp"
      - "21027:21027/udp"
```

Install Syncthing on Windows, phone, and Debian laptop. Point all of them at the Kali instance as the central node.

---

## Phase 10 — Monitoring Stack

**Priority: Medium** — visibility into what's happening across the entire lab.

### Tools

**Uptime Kuma** — self-hosted status page. Monitors all services and sends alerts via Ntfy when something goes down.

```yaml
  uptime-kuma:
    image: louislam/uptime-kuma:latest
    container_name: uptime-kuma
    restart: unless-stopped
    volumes:
      - ./uptime-kuma:/app/data
    ports:
      - "3001:3001"
```

**Grafana + Prometheus** — metrics collection and dashboards. Track CPU, RAM, disk, network, Docker container stats over time.

**Netdata** — lightweight real-time system monitoring. Easier to set up than Grafana for a home lab.

### What to monitor

- All Docker container uptime
- Kali system resources (CPU, RAM, disk)
- WireGuard VPN connections
- Pi-hole query volume and block rate
- HDD health (S.M.A.R.T. data)
- Network throughput

---

## Phase 11 — Wake-on-LAN

**Priority: Medium** — power on Kali remotely when it's shut down.

### What's needed

1. Plug Kali into router via ethernet (WiFi doesn't support WoL reliably)
2. Enable Wake-on-LAN in BIOS/UEFI settings
3. Enable on the ethernet interface: `sudo ethtool -s eth0 wol g`
4. Make it persistent via systemd service
5. Send magic packets from Windows or phone to power on

### Once on ethernet

Moving to ethernet also improves:
- SMB file transfer speeds (wireless is a bottleneck for large media files)
- Pi-hole reliability (wired connection more stable for DNS)
- WireGuard performance
- Macvlan networking (required for proper macvlan support)

---

## Phase 12 — Cybersecurity Lab

**Priority: Long term** — Kali doubles as a cybersecurity learning environment.

### Tools to deploy

**Metasploit** — penetration testing framework, already available on Kali  
**Wireshark** — packet capture and analysis  
**Burp Suite** — web application security testing  
**OpenVAS** — vulnerability scanning  
**Vulnerable VMs** — deploy intentionally vulnerable machines (DVWA, Metasploitable) in isolated Docker networks to practice against

### Learning path

1. Set up an isolated Docker network for practice targets
2. Deploy DVWA (Damn Vulnerable Web Application) in the isolated network
3. Practice web vulnerabilities — SQL injection, XSS, CSRF
4. Deploy Metasploitable for network exploitation practice
5. Use Wireshark to capture and analyse traffic from your own lab services
6. Run OpenVAS scans against your own infrastructure to find weaknesses

### Why this matters

You already have Kali installed. Every service you've deployed — DNS, VPN, file sharing, media streaming — is something that exists in the real world and gets attacked. Understanding how they work from the inside makes you a better defender and a better attacker (in controlled environments).

---

## Phase 13 — Automated Backups

**Priority: Medium** — protect all configs and data.

### What to back up

- `~/homelab/docker-compose.yml` — the entire stack definition
- `~/homelab/*/` — all config volumes
- `/mnt/hdd/` — media (large, back up selectively)
- `/etc/fstab`, `/etc/ssh/sshd_config` — system configs

### Tools

**Restic** — fast, encrypted, deduplicated backup tool. Can back up to a local drive, network share, or cloud (Backblaze B2, S3).

**BorgBackup** — similar to Restic, excellent compression.

**Cron jobs** — schedule automated backups at 3am daily.

```bash
# Example cron job for homelab config backup
0 3 * * * restic -r /mnt/backup/homelab backup ~/homelab
```

---

## Resume / Portfolio Additions

As each phase completes, update the resume description:

```
Home Lab Network Server — Ongoing Personal Infrastructure Project
Linux • Docker • Pi-hole • Unbound DNS • WireGuard VPN • Plex • 
SMB/Samba • SearXNG • Claude Code MCP • Nginx Reverse Proxy • 
Syncthing • Monitoring Stack
```

**Portfolio talking points:**
- Deployed and hardened SSH on a headless Linux server
- Built a private DNS stack with network-wide ad blocking (82,000+ domains)
- Configured WireGuard VPN with port forwarding through a real consumer router
- Set up HTTPS with automatic SSL certificate management
- Implemented network segmentation across Docker bridge networks
- Practiced UFW firewall rules and iptables NAT configuration

---

← [[09 - AI Tools & Claude MCP]] | [[00 - Home Lab Vault]]
