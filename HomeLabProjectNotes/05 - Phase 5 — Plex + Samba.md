# Phase 5 — Plex + Samba + Ntfy

**Status:** ✅ Complete  
**Goal:** Deploy a media server, network file sharing, and cross-device push notifications.

← [[04 - Phase 4 — WireGuard VPN]] | Next → [[06 - Phase 6 — Network Segmentation]]

---

## Architecture

```
Windows PC / Phone
      ↓  SMB port 445
   Samba share
   (/mnt/hdd/Videos)
      ↓  same folder
     Plex reads files
      ↓  port 32400
  Streams to any device
  (on network or over VPN)

Phone / Any device
      ↓  HTTP port 8080
     Ntfy topic
      ↓  push notification
  Instant delivery
```

---

## Hardware Setup — Dual Storage

The server has two drives:

| Drive | Type | Size | Mount | Use |
|---|---|---|---|---|
| `sdb` | SSD | 250GB | `/` | OS, Docker configs, containers |
| `sda` | HDD (NTFS) | ~500GB | `/mnt/hdd` | All media files |

Media stays on the HDD — no need to move files. Plex and Samba both point directly at `/mnt/hdd/Videos`.

### Permanent HDD Mount

The HDD was originally mounted at `/run/media/YOUR_USERNAME/New Volume` — a user-session mount that disappears on reboot. This was changed to a permanent system mount.

**UUID:** `YOUR_HDD_UUID`

Added to `/etc/fstab`:
```
UUID=YOUR_HDD_UUID /mnt/hdd ntfs-3g defaults,nofail,uid=1000,gid=1000 0 0
```

`nofail` is important — if the HDD isn't present at boot, the system still starts normally instead of hanging.

---

## Plex Media Server

```yaml
  plex:
    image: lscr.io/linuxserver/plex:latest
    container_name: plex
    restart: unless-stopped
    network_mode: host
    environment:
      PUID: 1000
      PGID: 1000
      TZ: "America/Chicago"
      VERSION: docker
      PLEX_CLAIM: "claim-xxxxxxxxxxxx"
    volumes:
      - ./plex/config:/config
      - /mnt/hdd/Videos:/media
```

**`network_mode: host`** — Plex uses host networking instead of the Docker bridge. This is required for Plex's local network discovery to work correctly — it needs to be directly on the host network to detect and be detected by devices.

**Libraries configured:**
- Movies → `/media`
- TV Shows → `/media`
- Anime → `/media/Anime`

Plex automatically scans all subfolders, matches filenames against its database, and pulls down posters, descriptions, episode info, and ratings. Even messy torrent-style filenames like `[Cleo]Darling_in_the_FranXX_-_01_(Dual Audio_10bit_720p_x265).mkv` are matched correctly.

**Access:**
```
http://YOUR_SERVER_IP:32400/web
```

Over VPN from anywhere:
- Connect WireGuard
- Open `http://YOUR_SERVER_IP:32400/web`
- Stream any media in the library

---

## Samba (SMB File Share)

```yaml
  samba:
    image: dperson/samba:latest
    container_name: samba
    restart: unless-stopped
    environment:
      TZ: "America/Chicago"
      USERID: 1000
      GROUPID: 1000
    command: >
      -u "YOUR_USERNAME;password"
      -s "media;/sharedfolder;yes;no;no;YOUR_USERNAME"
    volumes:
      - /mnt/hdd:/sharedfolder
    ports:
      - "445:445/tcp"
      - "137:137/udp"
      - "138:138/udp"
      - "139:139/tcp"
```

**SMB ports:**
- `445` — modern SMB (direct TCP, no NetBIOS)
- `137/138` — NetBIOS name service and datagram (legacy discovery)
- `139` — NetBIOS session service (legacy)

**Access from Windows:**
```
\\YOUR_SERVER_IP\media
```

**Access from Android (Solid Explorer):**
- Host: `YOUR_SERVER_IP`
- Share: `media`
- Username: `YOUR_USERNAME`

**Access from iPhone (Files app):**
```
smb://YOUR_SERVER_IP/media
```

**Over WireGuard VPN:** Connect VPN first, then access exactly the same addresses from anywhere.

---

## Ntfy — Push Notifications

```yaml
  ntfy:
    image: binwiederhier/ntfy:latest
    container_name: ntfy
    restart: unless-stopped
    command: serve
    environment:
      TZ: "America/Chicago"
    volumes:
      - ./ntfy/cache:/var/cache/ntfy
      - ./ntfy/etc:/etc/ntfy
    ports:
      - "8080:80"
```

**How to use:**

Subscribe on phone — install ntfy app, subscribe to topic `homelab`.

Send from Kali terminal:
```bash
curl -d "Backup completed successfully" http://YOUR_SERVER_IP:8080/homelab
```

Send from Windows PowerShell:
```powershell
Invoke-RestMethod -Method Post -Uri "http://YOUR_SERVER_IP:8080/homelab" -Body "Hello from Windows"
```

**Use cases:**
- Cross-device clipboard — paste text on one device, receive it on another instantly
- Server alerts — notify when a container crashes or restarts
- Download completion alerts
- VPN connection notifications
- Any automated event from scripts or cron jobs

**Future:** Upgrading to HTTPS will enable proper push notifications through the ntfy app (currently requires HTTP polling without HTTPS).

---

## Challenges Faced

### Challenge 1 — `lscr.io/linuxserver/samba` access denied

**What happened:** `docker compose up -d samba` returned `error from registry: denied`.

**Why it happened:** The linuxserver.io registry was blocking pulls from the network configuration — possibly a rate limit or geo-restriction.

**How it was fixed:** Switched to `dperson/samba` which uses Docker Hub and pulled successfully.

---

### Challenge 2 — Plex volume mount not applying after restart

**What happened:** After adding `/mnt/hdd/Videos:/media` to the Plex volumes, `docker exec plex ls /media` returned empty.

**Why it happened:** `docker compose restart` does not re-apply volume changes from the compose file. It only restarts the existing container with its current configuration.

**How it was fixed:** Used `docker compose down plex` followed by `docker compose up -d plex` — this destroys and recreates the container, picking up all config changes.

---

### Challenge 3 — Volume path case sensitivity

**What happened:** Plex container started but `/media` was empty. The compose file had `/mnt/hdd/videos` (lowercase v).

**Why it happened:** Linux filesystems are case-sensitive. The actual folder is `Videos` with a capital V. Docker couldn't find the path and mounted an empty directory silently.

**How it was fixed:** Corrected the path to `/mnt/hdd/Videos` with capital V.

---

### Challenge 4 — HDD conflicting mount points

**What happened:** Running `sudo mount -a` after adding the fstab entry returned:
```
Mount is denied because the NTFS volume is already exclusively opened.
```

**Why it happened:** The HDD was already mounted at `/run/media/YOUR_USERNAME/New Volume` by the desktop session. NTFS allows only one mount at a time.

**How it was fixed:**
```bash
sudo umount "/run/media/YOUR_USERNAME/New Volume"
sudo systemctl daemon-reload
sudo mount -a
```

---

### Challenge 5 — Windows couldn't connect to SMB after password change

**What happened:** After changing the Samba password, Windows showed "Windows can't find \\YOUR_SERVER_IP\media" despite Samba running correctly.

**Why it happened:** Two separate issues:
1. Windows cached the old SMB credentials and kept trying them
2. WireGuard VPN was active with `AllowedIPs: 0.0.0.0/0`, routing local network traffic through the tunnel and causing a routing conflict

**How it was fixed:**
1. Cleared cached credentials in Windows Credential Manager
2. Disabled WireGuard VPN when on home network (or set split tunnel to exclude `YOUR_LAN_SUBNET`)
3. Reconnected to `\\YOUR_SERVER_IP\media` with fresh credentials

---

## Key Concepts for CCNA/Network+

- **SMB protocol** — Server Message Block, Windows file sharing, ports 445/139
- **NetBIOS** — legacy name resolution, ports 137/138
- **NAS concepts** — network attached storage, shared volumes
- **Streaming protocols** — how Plex transcodes and delivers media
- **NTFS on Linux** — ntfs-3g driver, cross-platform filesystem compatibility
- **fstab** — persistent mount configuration, boot-time mounting
- **Push notifications** — HTTP webhooks, pub/sub patterns

---

← [[04 - Phase 4 — WireGuard VPN]] | Next → [[06 - Phase 6 — Network Segmentation]]
