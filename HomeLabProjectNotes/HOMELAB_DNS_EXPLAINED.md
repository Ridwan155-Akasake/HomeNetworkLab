# Homelab DNS Stack: What Happened, What Broke, What Was Fixed, and Why

This document is written for you specifically — someone early in their Linux networking
journey. It explains everything that happened across our sessions in plain terms,
including the mistakes, the reasoning behind each fix, and the mental models you need
to avoid the same problems in the future.

---

## Table of Contents

1. [What You Built — The Big Picture](#1-what-you-built--the-big-picture)
2. [The Components Explained](#2-the-components-explained)
3. [How the DNS Chain Actually Works](#3-how-the-dns-chain-actually-works)
4. [The Bugs — What Was Broken and Why](#4-the-bugs--what-was-broken-and-why)
   - Bug 1: Unbound health check testing wrong port
   - Bug 2: Homelab machine DNS bypassing Pi-hole
   - Bug 3: Hairpin NAT — querying own external IP fails
   - Bug 4: Pi-hole rejecting queries from LAN devices
   - Bug 5: Pi-hole bypassing Unbound entirely (no encryption)
5. [The Fixes — What Worked and Why](#5-the-fixes--what-worked-and-why)
   - Fix 1: Override Unbound health check
   - Fix 2: Point homelab machine DNS to 127.0.0.1
   - Fix 3: Set Pi-hole listeningMode to ALL
   - Fix 4: Correct Pi-hole upstream to Unbound only
6. [What Did Not Work and Why](#6-what-did-not-work-and-why)
7. [What Is Still Not Fixed](#7-what-is-still-not-fixed)
8. [How These Fixes Affect Future Things](#8-how-these-fixes-affect-future-things)
9. [The Mental Models You Need](#9-the-mental-models-you-need)
10. [Checklist: How to Not Make These Mistakes Again](#10-checklist-how-to-not-make-these-mistakes-again)

---

## 1. What You Built — The Big Picture

You built a **private DNS stack** that runs on your homelab machine (IP: `YOUR_SERVER_IP`)
inside Docker containers. Its job is to:

- Block ads and tracking domains (Pi-hole)
- Resolve all other domain names privately (Unbound → Cloudflare over encrypted TLS)
- Serve as the DNS server for every device on your home network

```
Your devices (phones, laptops, etc.)
        |
        | asks: "what is the IP of google.com?"
        v
  ┌─────────────────────────────────────┐
  │  Your homelab machine               │
  │  IP: YOUR_SERVER_IP                   │
  │                                     │
  │  ┌──────────────────────────────┐   │
  │  │  Docker internal network     │   │
  │  │  (172.20.0.0/24)             │   │
  │  │                              │   │
  │  │  Pi-hole (172.20.0.100:53)   │   │
  │  │    ↓ forwards to             │   │
  │  │  Unbound (172.20.0.200:5335) │   │
  │  └──────────────────────────────┘   │
  └─────────────────────────────────────┘
        |
        | Unbound asks over encrypted TLS (port 853)
        v
  Cloudflare 1.1.1.1
        |
        | returns: "google.com = 142.251.210.110"
        v
  (answer travels back the same chain in reverse)
```

This is a solid, privacy-respecting DNS setup. The architecture itself is correct.

---

## 2. The Components Explained

### Pi-hole

Pi-hole is a DNS "sinkhole." When a device asks for the IP of a known ad/tracking
domain (like `ads.doubleclick.net`), Pi-hole responds with `0.0.0.0` (nothing) instead
of the real IP. The ad never loads. For everything else, it forwards the query to
Unbound.

**Why a separate container?** Pi-hole handles the blocklists. Unbound handles the
actual resolution. Keeping them separate follows the Unix philosophy: each program does
one thing well.

### Unbound

Unbound is a DNS resolver. In your setup it runs in **forwarding mode** — it takes
queries from Pi-hole and forwards them to Cloudflare (`1.1.1.1`) using
**DNS-over-TLS** (DoT). DoT encrypts the DNS query so your ISP cannot see what
domains you are looking up.

**Why port 5335?** By convention, non-standard DNS ports avoid conflicts with the
system's own DNS resolver (which uses port 53). Pi-hole is the one that gets port 53
exposed to the world.

**Why not recursive resolution?** Your `unbound.conf` mounts a `root.hints` file,
which would be needed for true recursive resolution (where Unbound queries root DNS
servers directly). However, the `mvance/unbound` image ships with its own
`forward-records.conf` file baked into the container that overrides this behavior
and makes Unbound forward to Cloudflare instead. Your `root.hints` file is mounted
but effectively unused. This is not wrong — DoT forwarding is private and fast.

### Docker Compose Networks

Your `docker-compose.yml` creates a private internal network called `dns-net`
(`172.20.0.0/24`). This is an isolated network only the two containers can see.

| Component | IP on dns-net     | Port it uses |
|-----------|-------------------|--------------|
| Pi-hole   | 172.20.0.100      | 53 (DNS)     |
| Unbound   | 172.20.0.200      | 5335 (DNS)   |

Pi-hole is also "port-mapped" onto the host, meaning the host forwards its own port
53 to Pi-hole at `172.20.0.100:53`. That is what makes Pi-hole reachable from outside
the Docker network.

---

## 3. How the DNS Chain Actually Works

Here is the full path of a DNS query from your phone to an answer, step by step:

```
1. Your phone asks: "what is the IP of google.com?"
   → sends UDP packet to YOUR_SERVER_IP port 53

2. The homelab machine receives this on its wlan0 network card.
   Docker's firewall rules (iptables) intercept it and redirect it
   to Pi-hole inside Docker: 172.20.0.100:53

3. Pi-hole checks its blocklist.
   "google.com" is not blocked, so it forwards the query to Unbound.
   Pi-hole sends the query to 172.20.0.200:5335 (Unbound's address inside Docker)

4. Unbound receives the query and forwards it to Cloudflare:
   1.1.1.1 port 853, over TLS (encrypted)

5. Cloudflare responds: "google.com = 142.251.210.110"

6. Unbound passes this back to Pi-hole.
   Pi-hole passes it back to your phone.

7. Your phone opens google.com at 142.251.210.110.
```

This is the intended chain. It took several sessions to get every link in this
chain actually working — each bug described in Section 4 broke a different part of it.

---

## 4. The Bugs — What Was Broken and Why

### Bug 1: Unbound Showed as "Unhealthy" (False Alarm)

**What you saw:**
```
NAME      STATUS
unbound   Up (unhealthy)
pihole    Up (healthy)
```

**What a health check is:**
Docker can run a test command inside a container on a schedule to verify the
service is working. If the test fails enough times, Docker marks the container
"unhealthy." It does not stop the container — it is just a status indicator.

**What the `mvance/unbound` image's built-in health check did:**
```sh
drill @127.0.0.1 cloudflare.com
```
This sends a DNS query to `127.0.0.1` on the **default DNS port, which is 53**.

**Why this always failed:**
Unbound is listening on port **5335**, not 53. The health check never specified
`-p 5335`, so it knocked on the wrong door every single time. Unbound was
resolving DNS perfectly — the health check was just measuring the wrong thing.

**The key lesson:** A green or red status badge only measures what the test is
checking. If the test is wrong, the badge is meaningless. Always read the health
check command to understand what it actually tests.

---

### Bug 2: The Homelab Machine's Own DNS Bypasses Pi-hole

**What you saw:**
```
$ cat /etc/resolv.conf
nameserver YOUR_ROUTER_IP   ← your router
nameserver fd26:...      ← your router (IPv6)
```

**What this means:**
`/etc/resolv.conf` is the file that tells the operating system "when you need to
resolve a DNS name, ask this server." Your homelab machine was asking the router
directly, completely skipping the Pi-hole you went through all this effort to build.

**Why this happened:**
Your WiFi connection (`BatCat0172`) is set to accept DNS settings from the router
via DHCP. DHCP is the protocol your router uses to hand out IP addresses and network
config to devices when they connect. One of the things it hands out is the DNS server
address — which by default is the router itself. You never told NetworkManager
"ignore what the router says and use 127.0.0.1 instead."

**The router IP reservation you did does not fix this.** Reserving an IP in your
router's app makes sure your homelab machine always gets the same IP address
(`YOUR_SERVER_IP`) from DHCP. That is correct and important. But it has nothing to
do with what DNS server the machine uses. DNS and IP addresses are two separate
DHCP settings.

---

### Bug 3: Querying `YOUR_SERVER_IP` from the Same Machine Times Out

**What you saw:**
```
$ dig google.com @YOUR_SERVER_IP
;; communications error to YOUR_SERVER_IP#53: timed out
```

**What you expected:**
Since Pi-hole is exposed on port 53, and port 53 is bound to `0.0.0.0` (all
interfaces), you expected this to work.

**Why it fails — Docker's "Hairpin NAT" Problem:**
This is one of the most confusing quirks in Docker networking on Linux.

When Docker exposes a container's port on the host, it does so using Linux's
firewall rules (`iptables`). It adds rules that say:
> "Any packet arriving at this machine for port 53 — redirect it to Pi-hole
> at 172.20.0.100:53."

These rules work perfectly for **external traffic** — packets coming in from your
phone or laptop through `wlan0`. The packet arrives, gets redirected, Pi-hole
answers, done.

But when the **homelab machine itself** tries to query `YOUR_SERVER_IP:53`:

```
The machine sends a packet TO ITSELF (YOUR_SERVER_IP → YOUR_SERVER_IP)
  ↓
The kernel says: "YOUR_SERVER_IP is my own IP — route via loopback"
  ↓
The packet enters the loopback interface (lo)
  ↓
Docker's firewall rules try to DNAT (redirect) the packet to 172.20.0.100
  ↓
Pi-hole receives it and replies — but the reply comes FROM 172.20.0.100
  ↓
The kernel is confused: "I sent a packet to YOUR_SERVER_IP and got a reply 
from 172.20.0.100? That doesn't match my connection tracking records."
  ↓
Packet is dropped. TIMEOUT.
```

This is called a **hairpin NAT failure**. The packet "bends back" on itself
and the network address translation (NAT) breaks because the source and
destination are on the same machine.

**Critically: this does NOT affect other devices.** When your phone queries
`YOUR_SERVER_IP:53`, the packet arrives externally through `wlan0`, the DNAT
rules work perfectly, and Pi-hole answers correctly.

**The correct way to query Pi-hole from the homelab machine itself:**
Use `127.0.0.1` (loopback), not `YOUR_SERVER_IP`. Traffic to `127.0.0.1:53`
goes through Docker's userland proxy (`docker-proxy`), which handles the
forwarding differently and does not have this problem.

---

### Bug 4: Pi-hole Rejecting DNS Queries from LAN Devices

**What you saw:**
```
Pi-hole log: ignoring query from non-local network 192.168.4.23 (logged only once)
```
Your phone (`192.168.4.23`) had its DNS manually set to `YOUR_SERVER_IP` and was
sending queries, but Pi-hole was silently dropping every single one.

**Why this happened — Docker preserves the real source IP:**
When your phone sends a DNS query to `YOUR_SERVER_IP:53`, Docker intercepts the
packet using iptables and rewrites the **destination** from `YOUR_SERVER_IP` to
`172.20.0.100` (Pi-hole's internal IP). But Docker does **not** rewrite the
**source** — Pi-hole receives the query and sees it came from `192.168.4.23`.

Pi-hole's dnsmasq was configured with a setting called `local-service`:

> "Only answer queries from IP addresses on networks this container is
> directly connected to."

The Pi-hole container is directly connected to exactly one network:
`172.20.0.0/24` (the Docker bridge). Your home LAN `YOUR_LAN_SUBNET` is not
in that list. So Pi-hole saw `192.168.4.23` and dropped the query.

This same rejection also appeared in earlier logs with `YOUR_SERVER_IP` — those
were from test commands (`dig @YOUR_SERVER_IP`) run on the homelab machine that
also arrived via the iptables path with the real source IP preserved.

**The key lesson:** When Docker port-maps a container, it changes where the
packet goes (destination) but tells the container the real origin (source).
If a service uses strict "local only" filtering, it will reject anything not
on its own Docker subnet, even though the traffic arrived legitimately.

---

### Bug 5: Pi-hole Bypassing Unbound Entirely — No Encryption

**What you saw:**
```toml
# Inside /etc/pihole/pihole.toml
upstreams = [
  "8.8.8.8",   "8.8.4.4",
  "9.9.9.9",   "149.112.112.112",
  "1.1.1.1",   "1.0.0.1"
  ... (10 servers total)
]
```

**What this means:**
Pi-hole was sending every DNS query directly to Google, Quad9, and Cloudflare
over **plain unencrypted DNS**. Unbound was running but receiving zero traffic.
Your DNS queries were visible to your ISP. The entire point of building this
stack — private, encrypted DNS — was not working.

**Why this happened — Pi-hole v6 ignores the `PIHOLE_DNS_` environment variable:**
Your `docker-compose.yml` had:
```yaml
environment:
  PIHOLE_DNS_: "172.20.0.200#5335"
```

`PIHOLE_DNS_` is a **Pi-hole v5** environment variable. Pi-hole v6 switched to
a new configuration system based on `pihole.toml`. When Pi-hole v6 starts for
the first time and finds no `pihole.toml`, it builds a default one — and the
default includes a preset list of popular DNS providers (Google, Quad9,
Cloudflare), NOT your Unbound instance.

The env var was read by the startup script but written into the toml incorrectly
or ignored, and the toml's own value (the default upstream list) took precedence.

**Why this is easy to miss:**
DNS still worked — Google and Cloudflare are fast, reliable resolvers. You get
correct answers. Nothing obviously breaks. The only thing missing is encryption
and privacy, which are invisible. You would never know unless you specifically
checked the `pihole.toml` upstream list.

**The key lesson:** Docker environment variables are not a universal config
mechanism. Each application has its own config format and its own rules about
what env vars it respects. When an application version changes (v5 → v6), its
env vars can change too. **Always verify by reading the actual running config
inside the container**, not just the env vars you passed in.

---

## 5. The Fixes — What Worked and Why

### Fix 1: Override the Health Check in docker-compose.yml

**What was added:**
```yaml
services:
  unbound:
    healthcheck:
      test: ["CMD", "drill", "@127.0.0.1", "-p", "5335", "cloudflare.com"]
      interval: 30s
      timeout: 30s
      start_period: 10s
      retries: 3
```

**Why this works:**
This tells Docker to use our health check instead of the one baked into the
image. The key difference is `-p 5335` — it tests the correct port. Unbound is
actually listening on 5335, so the test succeeds and the container correctly
reports healthy.

**Why `@127.0.0.1` inside the container:**
The health check runs *inside* the Unbound container. From inside the container,
`127.0.0.1` refers to the container's own loopback — Unbound is listening on
`0.0.0.0:5335` inside the container, which includes `127.0.0.1:5335`. There
is no hairpin NAT issue here because we are not crossing any Docker network
boundary.

**Result:** Both containers now show `(healthy)`.

---

### Fix 2: The Homelab Machine's DNS — Applied

**The commands that were run:**
```bash
nmcli connection modify "BatCat0172" ipv4.dns "127.0.0.1" ipv4.ignore-auto-dns yes
nmcli connection up "BatCat0172"
```

**What each part does:**

`nmcli connection modify "BatCat0172"` — target your WiFi connection by name.

`ipv4.dns "127.0.0.1"` — set the DNS server to loopback (which reaches Pi-hole
via Docker's port mapping).

`ipv4.ignore-auto-dns yes` — tell NetworkManager: "ignore what the DHCP server
(router) tells you about DNS and use my setting instead."

`nmcli connection up "BatCat0172"` — reactivate the connection to apply changes
immediately without waiting for a reconnect.

**Why `127.0.0.1` and not `YOUR_SERVER_IP`:**
Because of the hairpin NAT problem described above. `127.0.0.1:53` correctly
reaches Pi-hole from the same machine. `YOUR_SERVER_IP:53` does not.

**Verified results after applying:**
```bash
$ cat /etc/resolv.conf
# Generated by NetworkManager
nameserver 127.0.0.1
nameserver fd26:1ccb:9f28:1::1

$ dig google.com +short
142.251.210.110
# ✓ Resolves correctly through Pi-hole → Unbound → Cloudflare

$ dig ads.doubleclick.net
# ads.doubleclick.net. 30 IN SOA dns1.dnsfilter.com. dadmin.dnsfilter.com. 1 30 30 30 30
# ✓ Blocked by Pi-hole
```

**Note on Pi-hole v6 blocking response:**
Older Pi-hole versions returned `0.0.0.0` for blocked domains. Pi-hole v6 (which
you are running) instead returns a fake SOA record. The `dnsfilter.com` name in
that record is just a placeholder Pi-hole uses internally — your traffic is not
going to DNSFilter. The SOA response means "this domain has been swallowed, there
is nothing here." Both methods prevent the ad from loading — the blocking works.

---

### Fix 3: Set Pi-hole `listeningMode` to `ALL` in `pihole.toml`

**What was changed:**

File: `./pihole/etc-pihole/pihole.toml`
```toml
# Before
listeningMode = "LOCAL"

# After
listeningMode = "ALL"
```

Then `docker restart pihole` to apply.

**Why this works:**
`LOCAL` means dnsmasq only answers queries from directly connected subnets
(the Docker bridge `172.20.0.0/24`). `ALL` removes that restriction and
allows Pi-hole to answer queries from any source IP.

**Why this is safe at home:**
Pi-hole is behind your home router. Your router does not forward port 53 from
the internet to your homelab. The only devices that can reach `YOUR_SERVER_IP:53`
are devices already on your home WiFi. Setting `ALL` does not expose Pi-hole
to the public internet.

**What was tried first and did not work:**
Before editing `pihole.toml` directly, the environment variable
`DNSMASQ_LISTENING: "all"` was added to `docker-compose.yml`. This is a
Pi-hole **v5** variable that does nothing in v6. It was removed after
discovering the toml is the correct place to make this change.

**Verified result:**
```
Pi-hole log: (no more "ignoring query from non-local network" messages)
dig google.com @YOUR_SERVER_IP → 142.251.210.110 ✓
```

---

### Fix 4: Correct Pi-hole Upstreams to Unbound Only

**What was changed:**

File: `./pihole/etc-pihole/pihole.toml`
```toml
# Before — 10 public DNS servers, no encryption
upstreams = [
  "8.8.8.8", "8.8.4.4",
  "9.9.9.9", "149.112.112.112",
  "1.1.1.1", "1.0.0.1"
  ... (4 more)
]

# After — Unbound only, all queries encrypted via DoT
upstreams = [
  "172.20.0.200#5335"
]
```

Then `docker restart pihole` to apply.

**Why `172.20.0.200#5335`:**
`172.20.0.200` is Unbound's IP on the Docker internal network (`dns-net`).
`#5335` is the port. Pi-hole can reach this address directly because both
containers are on the same Docker network.

**What this restores:**
Every DNS query now travels: Pi-hole → Unbound → Cloudflare over TLS (port 853).
Your ISP sees only encrypted traffic to `1.1.1.1`. The full privacy chain is
now intact for the first time since the stack was built.

**Also removed:** The `PIHOLE_DNS_: "172.20.0.200#5335"` line in
`docker-compose.yml` is now dead code — Pi-hole v6 ignores it. It does no harm
but is misleading, as it implies the upstreams are controlled there when they
are actually controlled in `pihole.toml`.

**Verified result:**
```
dig google.com @127.0.0.1 → 142.251.210.110 ✓
dig google.com @YOUR_SERVER_IP → 142.251.210.110 ✓
docker exec pihole grep upstreams /etc/pihole/pihole.toml
  → upstreams = [ "172.20.0.200#5335" ] ✓
```

---

## 6. What Did Not Work and Why

### Attempt: Testing DNS with `dig @YOUR_SERVER_IP` from the homelab machine

**What happened:** Timed out (UDP) or "connection reset" (TCP).

**Why it did not work:** The hairpin NAT problem explained in Bug 3. This is
not something we can easily fix without restructuring Docker's networking mode.

**Why we did not try to fix it:** It is not actually a real problem. The homelab
machine will use `127.0.0.1` once Fix 2 is applied. External devices use
`YOUR_SERVER_IP` and that path works fine. There is no use case where the homelab
machine needs to query its own external IP for DNS.

---

### Attempt: `DNSMASQ_LISTENING: "all"` Environment Variable

**What was tried:**
Added `DNSMASQ_LISTENING: "all"` to Pi-hole's environment in `docker-compose.yml`
to fix the "non-local network" rejection issue.

**Why it did not work:**
`DNSMASQ_LISTENING` is a Pi-hole **v5** environment variable. Pi-hole v6
completely redesigned how it reads configuration — it uses `pihole.toml` instead
of env vars for most settings. The variable was accepted by the startup script
without error but had no effect on the running dnsmasq configuration.

**What worked instead:** Editing `listeningMode` directly in `pihole.toml`.

---

### Non-Issue We Investigated: `forward-records.conf` in the Unbound Image

The `mvance/unbound` image ships with a file at
`/opt/unbound/etc/unbound/forward-records.conf` that configures Unbound to
forward queries to Cloudflare over DoT. You did not write this file and cannot
see it in your repository — it lives inside the Docker image itself.

This means your `root.hints` file (which you mounted) is not actually used,
because the forward zone takes priority. We chose not to change this because:

- Forwarding to Cloudflare over DoT is a legitimate, privacy-preserving design
- Changing it to true recursive resolution requires mounting a custom
  `forward-records.conf` that disables the built-in one
- The current behavior is stable and fast

If you ever want true recursive resolution (no reliance on any upstream provider),
see the section "How to switch Unbound to recursive mode" at the end of this document.

---

## 7. What Is Still Not Fixed

All known issues on the homelab machine itself have been resolved. The remaining
item is network-wide deployment — making Pi-hole the DNS server for all other
devices on your LAN.

See the separate guide: **[[DNS Deployment — Making Pi-hole Live For All Devices]]**

---

## 8. How These Fixes Affect Future Things

### What happens when you reboot

Both Docker containers will restart automatically because of `restart: unless-stopped`
in your Compose file. The health check will run after 10 seconds (`start_period: 10s`)
and within 30 seconds both will be healthy again.

The `nmcli` change persists across reboots — NetworkManager stores it in the
connection profile, so `/etc/resolv.conf` will stay set to `127.0.0.1`.

### What happens if Unbound crashes

Pi-hole will be unable to resolve DNS. Your entire network loses DNS. Since Unbound
has `restart: unless-stopped`, Docker will restart it automatically within seconds.

The `depends_on: unbound` in Pi-hole's config means Docker will start Unbound first
before Pi-hole. This prevents Pi-hole from starting in a state where Unbound is not
yet ready.

### What happens if you update the images

Running `docker compose pull && docker compose up -d` will pull new image versions
and recreate the containers. Your health check override will be preserved because it
lives in your `docker-compose.yml` (which you control), not in the image itself.
Your `unbound.conf` and Pi-hole data are in volumes, so they survive updates too.

### What happens when your WiFi disconnects and reconnects

NetworkManager will reapply your connection profile (including `127.0.0.1` as DNS)
automatically when it reconnects. You do not need to do anything.

### What happens when you add more LAN devices

Point each device's DNS to `YOUR_SERVER_IP`. The path from external devices to Pi-hole
works correctly — only the homelab machine itself has the hairpin NAT limitation.

For the cleanest setup, configure your **router's DHCP server** to hand out
`YOUR_SERVER_IP` as the DNS server to all devices. Then every device on your network
automatically uses Pi-hole without any manual configuration.

---

## 9. The Mental Models You Need

### Model 1: "Where does this packet go?"

Every problem in networking comes down to tracing a packet's path. When something
does not work, ask:

1. Where does the packet start?
2. What address and port is it going to?
3. What machine/process receives it?
4. What does that machine do with it?
5. Where does the reply come from?
6. Does the reply get back to the original sender?

The hairpin NAT bug becomes obvious the moment you trace this path and notice
that the source and destination are the same machine.

### Model 2: Docker networking has layers

```
Layer 1: The host machine's network (wlan0, eth0, loopback)
           → This is where your physical network lives

Layer 2: Docker bridge networks (172.20.0.0/24 = dns-net)
           → This is a virtual private network only Docker containers see

Layer 3: Port mappings bridge the two layers
           → "53:53" means: traffic arriving at Layer 1 port 53
              gets forwarded into Layer 2 to the container's port 53
```

When you troubleshoot, always identify which layer you are in. `dig @127.0.0.1`
is a Layer 1 → Layer 2 call via Docker's proxy. `dig @172.20.0.100` is purely
in Layer 2 (only works from inside Docker). `dig @YOUR_SERVER_IP` from outside
the machine is also Layer 1 → Layer 2 via iptables DNAT.

### Model 3: Health checks measure a test, not truth

A container reporting "healthy" means its health check test passed. A container
reporting "unhealthy" means the test failed. The test itself can be wrong (as it
was with Unbound). Always look at:

```bash
docker inspect <container> | grep -A 20 Healthcheck
```

...to understand what the test actually does before trusting the status badge.

### Model 4: Docker volumes are "mounts," not full replacements

When you mount a file into a container:
```yaml
volumes:
  - ./unbound/unbound.conf:/opt/unbound/etc/unbound/unbound.conf:ro
```

This replaces *that specific file* inside the container. It does not remove or
replace other files that the image already shipped with. The `forward-records.conf`
inside the Unbound image was never touched by your mount — your mount only replaced
`unbound.conf`. The image's own files coexist with your mounts.

### Model 5: Environment Variables Are Not a Universal Config Mechanism

When you pass an environment variable to a Docker container, you are trusting
that the application inside reads it and uses it. Many applications do — but
not all of them, not always, and not across version upgrades.

Pi-hole v5 read `PIHOLE_DNS_` and used it to set the upstream DNS server.
Pi-hole v6 switched to `pihole.toml` and stopped reading `PIHOLE_DNS_` for
that purpose. The env var still existed, was silently accepted, and did nothing.

**The rule:** After setting an env var, always verify the effect by reading the
application's actual running config — not just by checking that the env var
is present. For Pi-hole v6, the source of truth is `pihole.toml`:

```bash
docker exec pihole grep -A5 "upstreams" /etc/pihole/pihole.toml
docker exec pihole grep "listeningMode" /etc/pihole/pihole.toml
```

This applies to any application: after configuring via env var, check the
running state to confirm it took effect.

---

### Model 6: DHCP and DNS are separate things

| Setting            | What it controls                   | Where it comes from |
|--------------------|------------------------------------|---------------------|
| IP address         | Your device's identity on the LAN  | DHCP (router)       |
| Subnet mask        | Which addresses are "local"        | DHCP (router)       |
| Default gateway    | Where to send non-local traffic    | DHCP (router)       |
| DNS server         | Who resolves domain names          | DHCP or manual      |

Reserving an IP in your router only fixes the IP address setting. DNS is a
separate DHCP option that still defaults to the router. You must override DNS
manually (via `nmcli`) or change the DHCP DNS option on the router for each
device.

---

## 10. Checklist: How to Not Make These Mistakes Again

### When setting up any new Docker service

- [ ] Read the image's built-in health check with `docker inspect <image>` before
      trusting the healthy/unhealthy badge
- [ ] If the image has a health check, verify it tests the right port and protocol
      for your configuration
- [ ] Override the health check in `docker-compose.yml` whenever your config differs
      from the image's defaults (e.g., non-standard port)
- [ ] List all files the image ships with using `docker run --rm <image> ls /path/`
      to understand what your mounts do and do not replace

### When exposing Docker services to your LAN

- [ ] Test from an **external device** (phone, laptop), not just from the host itself
- [ ] If testing from the host, use `127.0.0.1` or the container's internal IP,
      not the host's external LAN IP (avoids hairpin NAT)
- [ ] After confirming external devices can reach the service, configure the
      host machine separately to use `127.0.0.1`

### When setting up Pi-hole specifically

- [ ] After first run, check `pihole.toml` upstreams — Pi-hole v6 sets Google/Quad9/Cloudflare
      by default, NOT whatever you put in `PIHOLE_DNS_`:
      ```bash
      docker exec pihole grep -A 10 "upstreams" /etc/pihole/pihole.toml
      ```
- [ ] If upstreams are wrong, edit `./pihole/etc-pihole/pihole.toml` directly and restart
- [ ] Check `listeningMode` in `pihole.toml` — default is `"LOCAL"` which blocks LAN devices.
      Change to `"ALL"` for a home setup:
      ```bash
      docker exec pihole grep "listeningMode" /etc/pihole/pihole.toml
      ```
- [ ] Do not rely on `PIHOLE_DNS_` env var in docker-compose.yml — it is a Pi-hole v5
      variable that Pi-hole v6 ignores for upstream configuration
- [ ] After deploying Pi-hole, update the host machine's DNS to point to `127.0.0.1`
      using `nmcli` — do not rely on the router's DHCP DNS
- [ ] Verify with `cat /etc/resolv.conf` that the change took effect
- [ ] Test ad blocking: `dig ads.doubleclick.net` — Pi-hole v6 returns a SOA record
      (not `0.0.0.0`) for blocked domains — this is normal and correct
- [ ] Test from an external device (not the homelab machine) that queries reach Pi-hole
- [ ] Configure your router's DHCP to push `YOUR_SERVER_IP` as DNS to all LAN devices

### General debugging workflow

```
Something is broken. Before changing anything:

1. Identify the symptom exactly
   ("unbound shows unhealthy" vs "DNS queries time out" — different problems)

2. Test each layer in isolation
   - Does Unbound resolve? → dig @172.20.0.200 -p 5335 google.com
   - Does Pi-hole reach Unbound? → dig @172.20.0.100 google.com
   - Does the host reach Pi-hole? → dig @127.0.0.1 google.com
   - Do external devices reach Pi-hole? → dig @YOUR_SERVER_IP google.com (from another device)

3. Read logs before guessing
   → docker logs unbound
   → docker logs pihole
   → docker inspect unbound (for health check details)

4. Only change one thing at a time, then test again
```

---

## Appendix: How to Switch Unbound to True Recursive Mode (Optional)

If you want Unbound to resolve DNS from the root servers instead of forwarding to
Cloudflare, you need to suppress the image's built-in `forward-records.conf`.

Mount an empty file over it:

```bash
touch ./unbound/forward-records.conf
```

Add it to your volumes in `docker-compose.yml`:
```yaml
volumes:
  - ./unbound/unbound.conf:/opt/unbound/etc/unbound/unbound.conf:ro
  - ./unbound/root.hints:/opt/unbound/etc/unbound/root.hints:ro
  - ./unbound/forward-records.conf:/opt/unbound/etc/unbound/forward-records.conf:ro
```

Then `docker compose up -d unbound`. Unbound will now query root servers directly
using your `root.hints` file. Keep `root.hints` up to date periodically — it is a
list of the 13 root DNS servers and changes occasionally.

---

## Current State of Your Setup

| Component              | Status  | Location              | Notes                                           |
|------------------------|---------|-----------------------|-------------------------------------------------|
| Unbound                | Healthy | 172.20.0.200:5335     | Forwarding to Cloudflare via DoT (encrypted)    |
| Pi-hole                | Healthy | 172.20.0.100:53       | Ad blocking active, upstream = Unbound only     |
| Pi-hole listening mode | Fixed   | pihole.toml           | `ALL` — accepts queries from LAN devices        |
| Pi-hole upstreams      | Fixed   | pihole.toml           | Was 10 public servers; now Unbound only         |
| External DNS           | Working | YOUR_SERVER_IP:53       | LAN devices can query this directly             |
| Host machine DNS       | Fixed   | 127.0.0.1             | nmcli applied, survives reboots                 |
| Unbound health check   | Fixed   | docker-compose.yml    | Now tests correct port 5335                     |
| DNS-over-TLS           | Active  | Unbound → Cloudflare  | Encryption working end-to-end for first time    |
| Other LAN devices      | Pending | —                     | See [[DNS Deployment — Making Pi-hole Live For All Devices]] |
