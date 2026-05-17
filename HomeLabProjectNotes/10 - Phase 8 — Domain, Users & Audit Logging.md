# Phase 8 — Domain, Users & Audit Logging

**Status:** ⬜ Planned  
**Goal:** Tie the homelab to a personal domain with HTTPS, introduce a real multi-user identity system across every service, and build a full audit trail — who logged in, when, what they changed, and from where.

← [[09 - AI Tools & Claude MCP]] | Next → [[07 - Future Phases]]

---

## Why This Phase

The first 7 phases built a working homelab. This phase makes it a *secure, multi-tenant infrastructure* — closer to how real enterprise environments work.

Right now:
- Services are accessible by raw IP and port — unprofessional, hard to share
- There is one shared admin-level password for everything
- No record of who accessed what or when
- SMB has no access tiers — every user gets the same access
- Ntfy has no user identity — you can't tell who sent what
- SSH logins are silent — nothing alerts when someone connects

After this phase:
- Every service is behind your personal domain with HTTPS
- Every person who uses the lab has their own account with appropriate permissions
- Every login, access, and significant change is logged and optionally sends you a notification
- You can review a timeline of who did what across all services

---

## Component Overview

```
Personal Domain (yourdomain.com)
        │
  Nginx Proxy Manager (HTTPS termination)
        │
  ┌─────┴──────────────────────────────────┐
  │                                        │
  ▼                                        ▼
Per-service user accounts          Central Audit Logger
  ├── SSH  (key-per-user)            ├── Login events → Ntfy alert
  ├── SMB  (user + access tier)      ├── SMB file changes → log
  ├── Ntfy (authenticated users)     ├── Service restarts → log
  └── Web UIs (via Nginx auth)       └── Dashboard / search
```

---

## 8.1 — Personal Domain & HTTPS

**Prerequisite for everything else** — HTTPS is required for proper browser security, Ntfy push notifications, and user authentication cookies.

### What to do

**Step 1 — Point your domain at the server**

If your domain registrar supports dynamic DNS, set an A record for your domain and subdomains pointing to your public IP (`YOUR_PUBLIC_IP`). If your IP changes, use **ddclient** to keep it updated automatically.

```yaml
  ddclient:
    image: lscr.io/linuxserver/ddclient:latest
    container_name: ddclient
    restart: unless-stopped
    environment:
      TZ: "America/Chicago"
    volumes:
      - ./ddclient/ddclient.conf:/config/ddclient.conf
```

**Step 2 — Deploy Nginx Proxy Manager**

```yaml
  nginx-proxy-manager:
    image: jc21/nginx-proxy-manager:latest
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
      - "80:80"      # HTTP (redirects to HTTPS)
      - "443:443"    # HTTPS
      - "81:81"      # NPM admin UI
    volumes:
      - ./nginx-proxy-manager/data:/data
      - ./nginx-proxy-manager/letsencrypt:/etc/letsencrypt
    networks:
      dns-net:
        ipv4_address: 172.20.0.90
```

> **Note:** Port 80 is currently used by Pi-hole. Pi-hole will need to move to a different port (e.g. 8081) or Nginx will handle routing for it.

**Step 3 — Forward router ports**

In Eero router settings: forward ports **80** and **443** to `YOUR_SERVER_IP`.

**Step 4 — Add proxy hosts in NPM admin UI** (`http://YOUR_SERVER_IP:81`)

| Subdomain | Backend | Port |
|---|---|---|
| `plex.yourdomain.com` | `YOUR_SERVER_IP` | 32400 |
| `ntfy.yourdomain.com` | `YOUR_SERVER_IP` | 8080 |
| `pihole.yourdomain.com` | `YOUR_SERVER_IP` | 8081 |
| `vpn.yourdomain.com` | `YOUR_SERVER_IP` | 51821 |
| `search.yourdomain.com` | `YOUR_SERVER_IP` | 4000 |

NPM handles Let's Encrypt SSL certificates automatically — free, auto-renewing every 90 days.

---

## 8.2 — SSH Multi-User with Login Logging

**Goal:** Each person who SSH's in has their own account. Every login fires a notification and gets logged.

### User setup

Create a system account for each person who needs SSH access:

```bash
# Create a new user
sudo adduser username

# Give them SSH key access (no password SSH)
sudo mkdir -p /home/username/.ssh
sudo nano /home/username/.ssh/authorized_keys
# Paste their public key

sudo chown -R username:username /home/username/.ssh
sudo chmod 700 /home/username/.ssh
sudo chmod 600 /home/username/.ssh/authorized_keys
```

**Restrict sudo access:** Only your main account (`YOUR_USERNAME`) should have sudo. Other users get a shell but no system-level access.

### Login alerting via PAM + ntfy

PAM (Pluggable Authentication Modules) runs a script on every SSH login. Hook into it to fire a notification.

Create `/etc/ssh/login-notify.sh`:

```bash
#!/bin/bash
USER="$PAM_USER"
HOST="$(hostname)"
IP="$PAM_RHOST"
DATE="$(date '+%Y-%m-%d %H:%M:%S')"
TYPE="$PAM_TYPE"

if [ "$TYPE" = "open_session" ]; then
  curl -s -d "🔐 SSH Login: $USER @ $HOST from $IP at $DATE" \
    http://YOUR_SERVER_IP:8080/homelab-alerts
fi
```

Add to `/etc/pam.d/sshd`:

```
session optional pam_exec.so /etc/ssh/login-notify.sh
```

This runs the script every time an SSH session opens — no polling, no cron, instant.

### Login log file

All SSH logins are already in `/var/log/auth.log`. To extract a clean login history:

```bash
# All successful logins with timestamp and user
grep "Accepted" /var/log/auth.log | awk '{print $1, $2, $3, $9, "from", $11}'

# Logins in the last 24 hours
last | head -30
```

---

## 8.3 — SMB Multi-User & Audit Logging

**Goal:** Each SMB user has their own credentials and access tier. Every file access, modification, and deletion is logged.

### Multi-user Samba config

Replace the single shared user with named accounts:

```bash
# Add SMB users (must already be Linux system users)
sudo smbpasswd -a username
sudo smbpasswd -e username   # enable the account
```

In `docker-compose.yml`, update the Samba command section:

```yaml
command: >
  -u "YOUR_USERNAME;adminpassword"
  -u "familymember;theirpassword"
  -u "guest;guestpassword"
  -s "media;/sharedfolder;yes;no;no;YOUR_USERNAME"
  -s "family;/sharedfolder/Family;yes;no;no;YOUR_USERNAME,familymember"
  -s "readonly;/sharedfolder/Media;yes;yes;yes;all"
```

**Access tiers:**

| User | Share | Access |
|---|---|---|
| `YOUR_USERNAME` | All shares | Read + Write (admin) |
| `familymember` | `family` share | Read + Write |
| `guest` | `readonly` share | Read only |

### Samba audit logging (VFS module)

Add to Samba config to log all file operations:

```ini
[global]
  vfs objects = full_audit
  full_audit:prefix = %u|%I|%S
  full_audit:success = open read write rename unlink mkdir rmdir
  full_audit:failure = all
  full_audit:facility = local7
  full_audit:priority = NOTICE
```

This logs every file open, read, write, rename, delete to syslog. You'll see entries like:

```
YOUR_USERNAME|192.168.4.50|media|write|Documents/report.pdf
guest|192.168.4.75|readonly|open|Movies/film.mkv
```

Pipe these to a log file for review:

```bash
# View today's SMB activity
grep "smbd_audit" /var/log/syslog | grep "$(date +%b %e)"
```

---

## 8.4 — Ntfy User Authentication

**Goal:** Ntfy messages show who sent them. Unauthorized clients can't post to your topics.

Ntfy v2 supports full user accounts. Configure via `~/homelab/ntfy/etc/server.yml`:

```yaml
auth-file: /var/lib/ntfy/auth.db
auth-default-access: deny-all
```

Then create users with the ntfy CLI:

```bash
# Inside the ntfy container
docker exec -it ntfy ntfy user add YOUR_USERNAME
docker exec -it ntfy ntfy user add familymember

# Set access permissions per topic
docker exec -it ntfy ntfy access YOUR_USERNAME homelab rw
docker exec -it ntfy ntfy access familymember homelab-alerts ro
```

Sending a message now requires authentication — and the user is identified in the log:

```bash
curl -u YOUR_USERNAME:password \
  -d "Server restart complete" \
  https://ntfy.yourdomain.com/homelab
```

Messages in the Ntfy UI and logs will show the sender's username.

---

## 8.5 — Central Audit Log

**Goal:** One place to see all events across all services — SSH logins, SMB access, service restarts, significant changes.

### Simple approach — unified log file

Create `/var/log/homelab-audit.log`. Write to it from every event source:

```bash
#!/bin/bash
# /usr/local/bin/audit-log
echo "$(date '+%Y-%m-%d %H:%M:%S') | $1 | $2 | $3" >> /var/log/homelab-audit.log
```

Call it from:
- The PAM SSH hook: `audit-log SSH LOGIN "$PAM_USER" "$PAM_RHOST"`
- Samba VFS (via syslog redirection)
- Docker event watcher (see below)

### Docker event watcher

```bash
# Watch for container stops/crashes and log them
docker events --filter type=container \
  --filter event=stop \
  --filter event=die \
  --format '{{.Time}} | DOCKER | {{.Actor.Attributes.name}} | {{.Status}}' \
  >> /var/log/homelab-audit.log &
```

Make this a systemd service so it runs on boot.

### Viewing the audit log

```bash
# All events today
grep "$(date +%Y-%m-%d)" /var/log/homelab-audit.log

# All SSH events
grep "SSH" /var/log/homelab-audit.log

# All events from a specific user
grep "YOUR_USERNAME" /var/log/homelab-audit.log

# Last 50 events
tail -50 /var/log/homelab-audit.log
```

### Future upgrade path

Once Phase 10 (Monitoring) is done, pipe the audit log into **Loki + Grafana** for a proper searchable dashboard with time filters and alerting rules.

---

## Implementation Order

Work through these in order — each builds on the previous:

- [ ] 1. Register/configure personal domain, point A record at `YOUR_PUBLIC_IP`
- [ ] 2. Set up ddclient for dynamic DNS (if IP is not static)
- [ ] 3. Move Pi-hole admin to port 8081 (free port 80 for Nginx)
- [ ] 4. Deploy Nginx Proxy Manager, get SSL certificates, set up subdomains
- [ ] 5. Set up Ntfy user accounts and authentication
- [ ] 6. Set up SMB multi-user accounts and access tiers
- [ ] 7. Enable Samba VFS audit logging
- [ ] 8. Set up SSH login notification script (PAM hook)
- [ ] 9. Create central audit log service (systemd unit)
- [ ] 10. Test: log in as each user, verify events appear in log and ntfy

---

## Key Concepts for CCNA/Network+

- **Reverse proxy** — how Nginx sits in front of services and routes by hostname
- **TLS/SSL** — certificate chains, Let's Encrypt, ACME protocol, auto-renewal
- **DNS A records and TTL** — how domains resolve to IPs, propagation delay
- **Dynamic DNS** — keeping DNS in sync with a changing public IP
- **PAM (Pluggable Authentication Modules)** — Linux authentication hooks, used by SSH, sudo, login
- **SMB ACLs** — share-level and file-level permissions, read vs write vs admin
- **VFS (Virtual Filesystem)** — how Samba intercepts file operations for logging
- **Syslog** — centralized system logging, facilities and priorities
- **Principle of least privilege** — each user gets only the access they need
- **Audit trails** — non-repudiation, forensic timelines, compliance logging

---

← [[09 - AI Tools & Claude MCP]] | Next → [[07 - Future Phases]]
