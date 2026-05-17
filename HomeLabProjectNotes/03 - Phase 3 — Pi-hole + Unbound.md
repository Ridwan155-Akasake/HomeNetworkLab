# Phase 3 — Pi-hole + Unbound

**Status:** ✅ Complete  
**Goal:** Deploy network-wide ad blocking and a private recursive DNS resolver.

← [[02 - Phase 2 — Docker]] | Next → [[04 - Phase 4 — WireGuard VPN]]

---

## How the Stack Works

```
Your devices (phone, laptop, PC)
        ↓  port 53
   Pi-hole (172.20.0.100)
   Blocks ads & trackers
        ↓  port 5335
   Unbound (172.20.0.200)
   Resolves DNS privately
        ↓  port 443/853
   Root DNS servers
   (the actual source of truth)
```

**Pi-hole** intercepts every DNS query from every device on your network. It checks the domain against a blocklist of millions of known ad and tracking domains. If it matches — blocked. If not — forwarded to Unbound.

**Unbound** is a recursive resolver. Instead of asking Google or Cloudflare what `google.com` resolves to, Unbound walks the DNS tree itself — starting at the root servers, finding the authoritative nameservers, and getting the answer directly. No third party sees your queries.

---

## Docker Network

Both containers share a private internal Docker network:

```yaml
networks:
  dns-net:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/24
```

| Container | Internal IP | Port |
|---|---|---|
| Unbound | 172.20.0.200 | 5335 |
| Pi-hole | 172.20.0.100 | 53 (external), 80 (admin) |

Pi-hole is configured to forward all non-blocked queries to `172.20.0.200#5335` — Unbound's internal address.

---

## Configuration Files

### `~/homelab/unbound/unbound.conf`

```yaml
server:
  verbosity: 0
  interface: 0.0.0.0
  port: 5335
  do-ip4: yes
  do-ip6: no
  do-udp: yes
  do-tcp: yes
  access-control: 127.0.0.0/8 allow
  access-control: 172.20.0.0/24 allow
  access-control: 192.168.0.0/16 allow
  hide-identity: yes
  hide-version: yes
  harden-glue: yes
  harden-dnssec-stripped: yes
  use-caps-for-id: yes
  prefetch: yes
  num-threads: 1
  so-rcvbuf: 1m
  root-hints: "/etc/unbound/root.hints"
remote-control:
  control-enable: no
```

**Key settings explained:**
- `port: 5335` — avoids conflict with Pi-hole on port 53
- `hide-identity/version` — prevents software fingerprinting
- `harden-dnssec-stripped` — blocks attacks that strip DNSSEC validation
- `prefetch` — pre-caches popular domains before you request them
- `root-hints` — tells Unbound where the DNS root servers are

---

## Challenges Faced

### Challenge 1 — `mvance/unbound` image ignored custom config

**What happened:** Unbound kept listening on port 53 instead of 5335 despite the config file being correctly written. All `dig` queries to port 5335 returned `connection refused`.

**Why it happened:** The `mvance/unbound` Docker image runs its own startup script (`/unbound.sh`) that overrides any custom config file with hardcoded defaults. The volume mount was working correctly — the file was there — but the image ignored it entirely.

**How it was fixed:** Switched to `klutchell/unbound` which has a `custom.conf.d/` directory specifically designed for user overrides. The volume mount path changed accordingly:
```yaml
volumes:
  - ./unbound/unbound.conf:/etc/unbound/custom.conf.d/unbound.conf:ro
  - ./unbound/root.hints:/etc/unbound/root.hints:ro
```

---

### Challenge 2 — `root.hints` downloaded as HTML

**What happened:** `curl -o ~/homelab/unbound/root.hints https://www.internic.net/domain/named.root` saved an HTML error page instead of the DNS root hints data. Unbound rejected the malformed file and fell back to defaults.

**Why it happened:** The URL hit a redirect that curl followed to an error page. The file header showed `<?xml version="1.0"` instead of the expected `;` comment lines.

**How it was fixed:** Re-ran curl with the correct direct URL and verified the output starts with `;` characters:
```bash
curl -o ~/homelab/unbound/root.hints https://www.internic.net/domain/named.root
head -3 ~/homelab/unbound/root.hints
# Should show: ; This file holds the information on root name servers
```

---

### Challenge 3 — Missing `access-control` for Docker network

**What happened:** Even after fixing the image and root hints, `dig google.com @172.20.0.200 -p 5335` returned `timed out`.

**Why it happened:** The `unbound.conf` only allowed queries from `127.0.0.0/8` and `192.168.0.0/16`. Pi-hole sits at `172.20.0.100` — inside the Docker bridge network — which wasn't in the allow list. Unbound was silently dropping Pi-hole's queries.

**How it was fixed:** Added the Docker network range to the access-control list:
```yaml
access-control: 172.20.0.0/24 allow
```

---

### Challenge 4 — IP address changed between sessions

**What happened:** Kali's IP changed from `YOUR_SERVER_IP` to `192.168.4.86` after a reconnect, breaking all service configs that referenced the old IP.

**Why it happened:** The IP was assigned dynamically by DHCP. Without a reservation, the router hands out whatever IP is available at connection time.

**How it was fixed:** Used the Eero router app to permanently reserve `YOUR_SERVER_IP` for Kali's MAC address. Now the router always assigns the same IP regardless of reconnection order.

---

## Verification Commands

```bash
# Test Unbound directly
dig google.com @172.20.0.200 -p 5335

# Test Pi-hole
dig google.com @YOUR_SERVER_IP

# Check both containers are healthy
docker ps

# Watch Pi-hole logs
docker logs pihole

# Check Unbound logs
docker logs unbound
```

**Expected output from `dig google.com @172.20.0.200 -p 5335`:**
```
;; ANSWER SECTION:
google.com.    300    IN    A    142.250.x.x
;; SERVER: 172.20.0.200#5335
```

---

## Pi-hole Admin Dashboard

```
http://YOUR_SERVER_IP/admin
```

The dashboard shows every DNS query from every device on your network in real time. Blocked domains appear in red. After pointing your router's DNS to `YOUR_SERVER_IP`, you'll see queries from your phone, laptop, TV — everything — flowing through Pi-hole.

**Default blocklist:** 82,624 domains blocked out of the box (StevenBlack's hosts list).

---

## Key Concepts for CCNA/Network+

- **DNS resolution process** — recursive vs iterative queries
- **Port 53** — universal DNS port, UDP and TCP
- **Private vs public DNS** — why self-hosted resolution improves privacy
- **Docker bridge networking** — internal container communication
- **DNSSEC** — DNS Security Extensions, hardening concepts

---

← [[02 - Phase 2 — Docker]] | Next → [[04 - Phase 4 — WireGuard VPN]]
