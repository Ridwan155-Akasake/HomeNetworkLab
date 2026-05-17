# Phase 4 — WireGuard VPN

**Status:** ✅ Complete  
**Goal:** Deploy a self-hosted VPN server for secure remote access to the home lab from anywhere in the world.

← [[03 - Phase 3 — Pi-hole + Unbound]] | Next → [[05 - Phase 5 — Plex + Samba]]

---

## How WireGuard Works

WireGuard creates an encrypted tunnel between a client (phone, laptop) and the server (Kali machine). When connected, the client gets a virtual IP address (`10.8.0.x`) and the router treats it as if it's physically on the home network.

```
Phone (anywhere in the world)
        ↓  UDP port 51820
        ↓  encrypted with Curve25519
Your router (YOUR_PUBLIC_IP)
        ↓  port forwarding rule
Kali machine (YOUR_SERVER_IP)
        ↓
Your entire home network
Pi-hole, Plex, Samba, everything
```

**Why WireGuard over OpenVPN:**
- Runs in the kernel — faster and lower latency
- ~4,000 lines of code vs ~400,000 for OpenVPN — much smaller attack surface
- Modern cryptography: Curve25519, ChaCha20, Poly1305
- Connects in milliseconds vs seconds

**wg-easy** is a Docker image that wraps WireGuard with a web UI for managing clients — adding peers, generating QR codes, revoking access.

---

## Port Forwarding

WireGuard requires a port forwarding rule on the router to be reachable from the internet.

**Eero router settings:**
- Protocol: UDP
- External port: 51820
- Internal IP: YOUR_SERVER_IP
- Internal port: 51820

Without this rule, packets from the internet hit the router and get dropped — nothing can reach WireGuard.

---

## Configuration

```yaml
  wg-easy:
    image: ghcr.io/wg-easy/wg-easy:latest
    container_name: wg-easy
    restart: unless-stopped
    environment:
      WG_HOST: YOUR_PUBLIC_IP
      PASSWORD_HASH: $$2a$$12$$...
      WG_PORT: 51820
      WG_DEFAULT_DNS: 172.20.0.100
      WG_ALLOWED_IPS: 0.0.0.0/0
      WG_PERSISTENT_KEEPALIVE: 25
    volumes:
      - ./wireguard:/etc/wireguard
      - /lib/modules:/lib/modules:ro
    ports:
      - "51820:51820/udp"
      - "51821:51821/tcp"
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    sysctls:
      - net.ipv4.ip_forward=1
      - net.ipv4.conf.all.src_valid_mark=1
```

**Key settings:**
- `WG_HOST` — your public IP, what clients connect to
- `WG_DEFAULT_DNS: 172.20.0.100` — routes DNS through Pi-hole even when away from home — ad blocking on mobile data
- `WG_ALLOWED_IPS: 0.0.0.0/0` — all traffic routed through tunnel (full tunnel mode)
- `/lib/modules:/lib/modules:ro` — gives container access to host kernel modules

---

## Clients Connected

| Client | VPN IP | Status |
|---|---|---|
| Phone (Android) | YOUR_VPN_CLIENT_1_IP | ✅ Active |
| Windows PC | YOUR_VPN_CLIENT_2_IP | ✅ Active |

---

## Challenges Faced

### Challenge 1 — iptables NAT table missing

**What happened:** wg-easy crashed on every start with:
```
iptables v1.8.11 (legacy): can't initialize iptables table 'nat': Table does not exist
modprobe: can't change directory to '/lib/modules': No such file or directory
```

**Why it happened:** WireGuard runs at the kernel level and needs kernel modules (`wireguard`, `iptable_nat`, `nf_nat`) to be loaded. The Docker container couldn't access `/lib/modules` on the host, so it couldn't load these modules itself.

**How it was fixed:**
1. Installed WireGuard natively on Kali: `sudo apt install wireguard wireguard-tools -y`
2. Loaded the modules: `sudo modprobe wireguard && sudo modprobe iptable_nat`
3. Mounted the modules directory into the container: `- /lib/modules:/lib/modules:ro`

---

### Challenge 2 — Password hash corruption from `$` signs

**What happened:** wg-easy showed "Unauthorized" on every login attempt despite the correct password being used.

**Why it happened:** Docker Compose treats `$` as the start of a variable substitution. A bcrypt hash like `$2a$12$abc...` contains multiple `$` signs. Compose was interpreting `$2a`, `$12`, etc. as environment variable names, replacing them with empty strings, and passing a corrupted hash to wg-easy.

The terminal even showed the warning:
```
The "jKXgYoaa0wEW6LIaQ" variable is not set. Defaulting to a blank string.
```

**How it was fixed:** Every `$` in the hash must be escaped as `$$` in the compose file:

```
# Hash from wgpw command:
$2a$12$jKXgYoaa0wEW6LIaQ/c0nu...

# In docker-compose.yml:
$$2a$$12$$jKXgYoaa0wEW6LIaQ/c0nu...
```

---

### Challenge 3 — Phone lost internet when VPN connected

**What happened:** Connecting WireGuard on the phone dropped internet access entirely.

**Why it happened:** `WG_ALLOWED_IPS: 0.0.0.0/0` routes all traffic through the tunnel. Internet traffic from the phone arrives at Kali but the iptables MASQUERADE rule only covered `172.20.0.0/24` (Docker network) — not `10.8.0.0/24` (WireGuard clients). Traffic arrived but had no rule to forward it out.

**How it was fixed:** Added a MASQUERADE rule for the WireGuard subnet:
```bash
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o wlan0 -j MASQUERADE
sudo apt install iptables-persistent -y
sudo netfilter-persistent save
```

---

### Challenge 4 — Windows couldn't reach home network with VPN active

**What happened:** With WireGuard active on Windows and `AllowedIPs: 0.0.0.0/0`, Windows couldn't reach `YOUR_SERVER_IP` for SMB and other services even when on the home WiFi.

**Why it happened:** `0.0.0.0/0` routes all traffic including local network traffic through the VPN tunnel. When on the same network as the server, this creates a routing loop — Windows tries to reach `YOUR_SERVER_IP` through the tunnel instead of directly over WiFi.

**How it was fixed:** Split tunneling — changed Allowed IPs on the Windows client to exclude the home network:
```
0.0.0.0/0, !YOUR_LAN_SUBNET
```

This routes all internet traffic through the VPN but lets local network traffic go directly over WiFi.

---

## Verification

```bash
# Check WireGuard status and connected peers
docker exec wg-easy wg show

# Verify port is listening
sudo ss -tulnp | grep 51820

# Check iptables NAT rules
docker exec wg-easy iptables -t nat -L POSTROUTING -v
```

**Successful `wg show` output shows:**
- Interface with public key and listening port
- Each peer with allowed IPs, latest handshake time, and transfer stats

**Real test:** Turn WiFi off on phone, connect WireGuard, open `http://YOUR_SERVER_IP/admin` — if Pi-hole loads over mobile data, VPN is working perfectly.

---

## Key Concepts for CCNA/Network+

- **VPN tunneling** — encapsulation, encryption, authentication
- **Port forwarding** — NAT traversal, UDP vs TCP
- **Split tunneling** — selective routing through VPN
- **iptables/NAT** — MASQUERADE, POSTROUTING chain
- **Public vs private IP** — why both are needed for VPN
- **UDP vs TCP for VPN** — why WireGuard uses UDP (lower overhead, no TCP-in-TCP problem)
- **Kernel modules** — how OS-level networking features are loaded

---

← [[03 - Phase 3 — Pi-hole + Unbound]] | Next → [[05 - Phase 5 — Plex + Samba]]
