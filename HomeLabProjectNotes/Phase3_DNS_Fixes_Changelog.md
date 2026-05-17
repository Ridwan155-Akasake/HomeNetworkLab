# Phase 3 — DNS Stack Fixes Changelog

This document records every change made to the Pi-hole + Unbound stack after
initial deployment, in the order they were made. For each change: what the
problem was, what file was changed, exactly what changed, and why it fixed it.

Related notes:
- [[HOMELAB_DNS_EXPLAINED]] — full explanation of every bug and fix with deep detail
- [[homelab_deployment_guide]] — the phase/step tracker

---

## Session 1 — Initial Deployment Issues

### Change 1 — Unbound Health Check Override

**Problem:**
Unbound container showed `(unhealthy)` in `docker compose ps` even though DNS
was resolving correctly. The `mvance/unbound` image has a built-in health check:
```sh
drill @127.0.0.1 cloudflare.com   # queries port 53 by default
```
Unbound listens on port **5335**, not 53. The health check knocked on the wrong
port every 30 seconds and always failed.

**File changed:** `~/homelab/docker-compose.yml`

```yaml
# Added under the unbound service:
healthcheck:
  test: ["CMD", "drill", "@127.0.0.1", "-p", "5335", "cloudflare.com"]
  interval: 30s
  timeout: 30s
  start_period: 10s
  retries: 3
```

**Why this fixes it:**
The `healthcheck:` block in `docker-compose.yml` overrides the image's built-in
check. `-p 5335` tests the correct port. Unbound is listening there, so the test
passes and the container correctly reports `(healthy)`.

**Result:** Both containers healthy. Unbound status accurate.

---

### Change 2 — Homelab Machine DNS Pointed to Pi-hole

**Problem:**
`cat /etc/resolv.conf` showed `nameserver YOUR_ROUTER_IP` (the router). The homelab
machine was completely bypassing its own Pi-hole for all DNS queries. This happened
because NetworkManager was accepting the DNS server address pushed by the router
via DHCP, which defaults to the router itself.

**Command run:**
```bash
nmcli connection modify "BatCat0172" ipv4.dns "127.0.0.1" ipv4.ignore-auto-dns yes
nmcli connection up "BatCat0172"
```

**Why `127.0.0.1` not `YOUR_SERVER_IP`:**
Querying `YOUR_SERVER_IP` from the same machine fails due to Docker's hairpin NAT
limitation. `127.0.0.1` goes through Docker's proxy and works correctly. See
[[HOMELAB_DNS_EXPLAINED]] Bug 3 for the full explanation.

**Why this survives reboots:**
NetworkManager stores the connection profile on disk. The `ipv4.ignore-auto-dns yes`
flag means it will always ignore the router's DHCP DNS and use `127.0.0.1` instead,
even after reboots or WiFi reconnects.

**Verified:**
```
/etc/resolv.conf → nameserver 127.0.0.1  ✓
dig google.com → 142.251.210.110  ✓
dig ads.doubleclick.net → SOA block response  ✓
```

---

## Session 2 — LAN Device Access Issues

### Change 3 — Pi-hole `listeningMode` Changed to `ALL`

**Problem:**
Pi-hole logs showed:
```
WARNING: dnsmasq: ignoring query from non-local network 192.168.4.23
```
The phone (at `192.168.4.23`) had its DNS manually set to `YOUR_SERVER_IP` and was
sending queries that Pi-hole silently dropped.

**Root cause:**
When Docker forwards an external packet to a container via iptables DNAT, it
rewrites the destination IP but preserves the source IP. Pi-hole received queries
from `192.168.4.23` (phone) and `YOUR_SERVER_IP` (homelab machine test commands)
with their real source IPs intact.

Pi-hole v6 defaults to `listeningMode = "LOCAL"` in `pihole.toml`, which tells
dnsmasq to only answer queries from directly connected networks. The Pi-hole
container is only connected to `172.20.0.0/24`. The home LAN `YOUR_LAN_SUBNET`
is not directly connected — so all LAN queries were rejected.

**What was tried first (did NOT work):**
Added `DNSMASQ_LISTENING: "all"` to `docker-compose.yml` environment. This is a
Pi-hole **v5** environment variable. Pi-hole v6 ignores it. The env var was
removed after this was discovered.

**File changed:** `~/homelab/pihole/etc-pihole/pihole.toml`

```toml
# Before
listeningMode = "LOCAL"

# After
listeningMode = "ALL"
```

**Command run:** `docker restart pihole`

**Why `ALL` is safe here:**
Pi-hole is behind your home router. Port 53 is not forwarded from the internet to
your homelab. Only devices on your home WiFi can reach `YOUR_SERVER_IP:53`, so
accepting queries from all IPs does not expose Pi-hole to the public internet.

**Verified:**
```
Pi-hole logs → no more "ignoring query from non-local network" messages
dig google.com @YOUR_SERVER_IP → 142.251.210.110  ✓
```

---

### Change 4 — Pi-hole Upstreams Corrected to Unbound Only

**Problem (discovered during session 2):**
While fixing the listeningMode issue, the `pihole.toml` upstream list was found
to contain 10 public DNS servers:
```
8.8.8.8, 8.8.4.4 (Google)
9.9.9.9, 149.112.112.112, 9.9.9.10, 149.112.112.10, 9.9.9.11, 149.112.112.11 (Quad9)
1.1.1.1, 1.0.0.1 (Cloudflare)
```
Pi-hole was sending every query directly to these servers over **plain unencrypted
DNS**. Unbound was running but receiving zero traffic. DNS-over-TLS was not
working at all.

**Root cause:**
The `docker-compose.yml` had `PIHOLE_DNS_: "172.20.0.200#5335"` in the Pi-hole
environment. This is a **Pi-hole v5** environment variable. Pi-hole v6 switched to
`pihole.toml` for configuration. When Pi-hole v6 starts fresh, it builds a default
`pihole.toml` with a preset upstream list of popular public DNS providers — it does
not read `PIHOLE_DNS_` to set upstreams.

The `PIHOLE_DNS_` env var remains in `docker-compose.yml` as dead code (it does
no harm but also does nothing useful in v6).

**File changed:** `~/homelab/pihole/etc-pihole/pihole.toml`

```toml
# Before — 10 public DNS servers, unencrypted
upstreams = [
  "8.8.8.8", "8.8.4.4",
  "9.9.9.9", "149.112.112.112",
  "9.9.9.10", "149.112.112.10",
  "9.9.9.11", "149.112.112.11",
  "1.1.1.1", "1.0.0.1"
]

# After — Unbound only, all queries encrypted via DoT
upstreams = [
  "172.20.0.200#5335"
]
```

**Command run:** `docker restart pihole`

**Why `172.20.0.200#5335`:**
`172.20.0.200` is Unbound's IP on the Docker internal `dns-net` network.
`#5335` is Unbound's port. Pi-hole can reach this address directly because
both containers share the same Docker network. Unbound then forwards every
query to Cloudflare `1.1.1.1` over TLS on port 853 — encrypted.

**What this restores:**
The full privacy chain is now active for the first time since deployment:
```
Device → Pi-hole → Unbound → Cloudflare 1.1.1.1 (TLS port 853)
```

**Verified:**
```
docker exec pihole grep -A3 "upstreams" /etc/pihole/pihole.toml
→ upstreams = [ "172.20.0.200#5335" ]  ✓

dig google.com @127.0.0.1 → 142.251.210.110  ✓
dig google.com @YOUR_SERVER_IP → 142.251.210.110  ✓
```

---

## Current File State After All Changes

### `~/homelab/docker-compose.yml`
Key additions/changes:
- Unbound `healthcheck` block added (tests port 5335, overrides image default)
- `DNSMASQ_LISTENING` env var added then removed (Pi-hole v5 artifact, does nothing in v6)

### `~/homelab/pihole/etc-pihole/pihole.toml`
Key changes (this file lives in the Pi-hole volume, survives container rebuilds):
- `listeningMode` changed from `"LOCAL"` to `"ALL"`
- `upstreams` changed from 10 public servers to `["172.20.0.200#5335"]`

### Host OS (`/etc/resolv.conf` — managed by NetworkManager)
- DNS changed from `YOUR_ROUTER_IP` (router) to `127.0.0.1` (Pi-hole via Docker)
- Set via `nmcli`, persists across reboots

---

## Quick Verification Commands

Run these any time you want to confirm the stack is healthy:

```bash
# 1. Container status
docker compose ps
# Both should show (healthy)

# 2. Confirm upstream is Unbound only
docker exec pihole grep -A 5 "upstreams" /etc/pihole/pihole.toml

# 3. Confirm listening mode is ALL
docker exec pihole grep "listeningMode" /etc/pihole/pihole.toml

# 4. Confirm host machine DNS
cat /etc/resolv.conf
# Should show: nameserver 127.0.0.1

# 5. Test resolution
dig google.com +short

# 6. Test ad blocking
dig ads.doubleclick.net
# Pi-hole v6 returns a SOA record for blocked domains — this is correct

# 7. Check for rejection errors
docker logs pihole 2>&1 | grep "non-local"
# Should return nothing after the listeningMode fix
```
