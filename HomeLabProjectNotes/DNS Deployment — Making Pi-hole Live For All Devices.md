# DNS Deployment — Making Pi-hole Live For All Devices

This guide covers how to extend your Pi-hole and Unbound stack to every device
on your home network, explains exactly how DNS reaches each device, and gives
step-by-step instructions for both the router-wide method and the per-device
manual method.

Related note: [[HOMELAB_DNS_EXPLAINED]]

---

## How DNS Gets to a Device — The Background

When a device connects to your WiFi, your router sends it a DHCP packet. DHCP
stands for Dynamic Host Configuration Protocol. It is the automatic negotiation
that happens in the background when any device joins a network. The router uses
it to hand the device four things:

```
1. IP address      → "Your address on this network is 192.168.4.X"
2. Subnet mask     → "Addresses in the range 192.168.4.0–7 are local"
3. Default gateway → "For everything outside that range, talk to YOUR_ROUTER_IP"
4. DNS server      → "To look up domain names, ask YOUR_ROUTER_IP"
```

By default, item 4 points to the router itself. The router then forwards DNS
queries to your ISP. This means your ISP sees every domain name every device
on your network looks up.

When you change item 4 to `YOUR_SERVER_IP` (your homelab), the device asks your
Pi-hole instead. Pi-hole blocks ads, forwards to Unbound, Unbound forwards to
Cloudflare over TLS. Your ISP sees nothing.

**The two ways to change item 4:**

| Method | What it changes | Effort | Covers new devices? |
|--------|----------------|--------|---------------------|
| Router DHCP setting | What the router tells every device | One change on the router | Yes, automatically |
| Per-device manual | What each device ignores DHCP and uses instead | Once per device | No, must be repeated |

---

## Method 1: Router-Wide via Eero App (Recommended)

This is one change that covers every device — phones, laptops, smart TVs, game
consoles, guests — automatically.

### Steps

1. Open the **Eero app** on your phone
2. Tap the **menu icon** (three lines, top left)
3. Tap **Settings**
4. Tap **Network Settings**
5. Tap **DNS**
6. Select **Custom**
7. Enter the following:
   - **Primary DNS:** `YOUR_SERVER_IP`
   - **Secondary DNS:** `8.8.8.8`
8. Save

### What Eero Does With This Setting

Eero does not push `YOUR_SERVER_IP` directly to your devices via DHCP. Instead,
Eero acts as a **DNS proxy**. Here is what actually happens:

```
Your phone asks Eero for DNS (Eero's IP, e.g. YOUR_ROUTER_IP)
  ↓
Eero forwards the query upstream to Pi-hole (YOUR_SERVER_IP:53)
  ↓
Pi-hole checks blocklist → forwards to Unbound (172.20.0.200:5335)
  ↓
Unbound → Cloudflare 1.1.1.1 over TLS (port 853, encrypted)
  ↓
Answer travels back the same chain
  ↓
Your phone gets the answer
```

Ad blocking and DNS privacy work for every device. The chain is intact.

### The Eero Limitation: Per-Device Visibility is Lost

Because Eero proxies all queries, Pi-hole sees every query as coming from
**Eero's IP address** (e.g. `YOUR_ROUTER_IP`), not from your phone or laptop
individually.

```
Pi-hole dashboard → Top Clients → YOUR_ROUTER_IP (100% of queries)
```

You cannot tell which device asked for what. This is a structural limitation
of how Eero works — it cannot be fixed without replacing Eero as the DHCP
server (an advanced topic for later).

For now this is fine. Ad blocking still works. You just lose the breakdown
of which device is querying which domains.

### The Secondary DNS Tradeoff (`8.8.8.8`)

You chose to include `8.8.8.8` (Google DNS) as a fallback. Here is what
this means in practice:

| Situation | What happens |
|-----------|-------------|
| Pi-hole is healthy | All queries go through Pi-hole. `8.8.8.8` is never used. |
| Pi-hole is down (Docker crashed, machine off) | Eero falls back to `8.8.8.8`. Devices keep working. Ad blocking stops. DNS is no longer private. |

If you leave out the secondary DNS entirely, a Pi-hole outage means your
entire network loses internet (devices cannot resolve any domain names).
The fallback trades a privacy guarantee for uptime. That is a reasonable
choice for a home network.

### How to Verify It Is Working (After Saving in Eero)

On your phone or another device, toggle WiFi off and on to get a fresh DHCP
lease. Then check your Pi-hole dashboard:

```
http://YOUR_SERVER_IP/admin
```

Within a few minutes of reconnecting devices you should see query activity
climbing in the dashboard. If the "Total Queries" counter is increasing,
Pi-hole is receiving traffic.

To test ad blocking specifically, open a browser and visit a site heavy with
ads (any news site). Compare it with Pi-hole blocked domains rising in the
dashboard.

---

## Method 2: Per-Device Manual Configuration

Use this if your router does not support custom DNS, or if you want one
specific device to use Pi-hole while others do not.

The address to use on every device is `YOUR_SERVER_IP`. This works for all
external devices because their traffic arrives at your homelab machine
from outside — Docker's routing handles it correctly. The hairpin NAT
problem only applies when the homelab machine queries its own external IP,
which no other device ever does.

**Note:** The homelab machine itself uses `127.0.0.1`, not `YOUR_SERVER_IP`.
That is because of the hairpin NAT problem — see [[HOMELAB_DNS_EXPLAINED]].
Every other device uses `YOUR_SERVER_IP`.

---

### iPhone / iPad

1. Settings → Wi-Fi
2. Tap the **(i)** icon next to your network
3. Scroll to **DNS**
4. Tap **Configure DNS**
5. Switch from **Automatic** to **Manual**
6. Delete the existing entries
7. Tap **Add Server** → enter `YOUR_SERVER_IP`
8. Tap **Add Server** → enter `8.8.8.8` (optional fallback)
9. Tap **Save**

To verify: open Safari and visit a site. Then check your Pi-hole dashboard
for a new query from your phone's IP.

---

### Android

Steps vary slightly by manufacturer but the path is generally:

1. Settings → Network & internet → Wi-Fi
2. Long-press your network → **Modify network** (or tap the gear icon)
3. Expand **Advanced options**
4. Change **IP settings** from DHCP to **Static**
   - Fill in your current IP, gateway (`YOUR_ROUTER_IP`), and subnet mask (`255.255.252.0`)
5. Change **DNS 1** to `YOUR_SERVER_IP`
6. Change **DNS 2** to `8.8.8.8`
7. Save

Alternatively, on Android 9+:
1. Settings → Network & internet → **Private DNS**
2. This sets DNS-over-TLS, which is a different mechanism — skip this for Pi-hole

---

### Windows 11

1. Settings → Network & internet → Wi-Fi → your network → **Hardware properties**
2. Next to **DNS server assignment**, click **Edit**
3. Switch to **Manual**
4. Toggle **IPv4** on
5. **Preferred DNS:** `YOUR_SERVER_IP`
6. **Alternate DNS:** `8.8.8.8`
7. Save

To verify, open Command Prompt and run:
```
nslookup google.com
```
The `Server` line should show `YOUR_SERVER_IP`.

---

### macOS

1. System Settings → Network → Wi-Fi → **Details**
2. Click the **DNS** tab
3. Click **+** and add `YOUR_SERVER_IP`
4. Click **+** and add `8.8.8.8`
5. Click OK → Apply

To verify, open Terminal and run:
```bash
dig google.com
# Look for: SERVER: YOUR_SERVER_IP#53
```

---

### Linux (non-homelab machines)

Same `nmcli` approach as the homelab machine, but use `YOUR_SERVER_IP` instead
of `127.0.0.1` because you are not on the machine running Pi-hole:

```bash
# Replace "YourConnectionName" with the name shown by: nmcli connection show --active
nmcli connection modify "YourConnectionName" ipv4.dns "YOUR_SERVER_IP" ipv4.ignore-auto-dns yes
nmcli connection up "YourConnectionName"
```

Verify:
```bash
cat /etc/resolv.conf
# Should show: nameserver YOUR_SERVER_IP

dig google.com
# SERVER: YOUR_SERVER_IP#53
```

---

## Verifying the Full Chain Is Working

Run these tests from any device after configuring DNS:

```bash
# 1. Basic resolution — should return an IP address
dig google.com

# 2. Confirm which server answered — should show YOUR_SERVER_IP (or Eero's IP if using router method)
dig google.com | grep SERVER

# 3. Ad domain — Pi-hole should block this (returns no real IP)
dig ads.doubleclick.net

# 4. Check Pi-hole dashboard for live traffic
# Open browser → http://YOUR_SERVER_IP/admin
```

---

## What Happens When the Homelab Machine Is Off

If your homelab machine is powered down or Docker is not running:

- Port 53 on `YOUR_SERVER_IP` is closed
- DNS queries from all devices time out
- If you configured `8.8.8.8` as secondary (via Eero or per-device), devices
  fall back to Google DNS automatically and keep working — without ad blocking

To make Pi-hole resilient, make sure Docker starts automatically on boot:

```bash
sudo systemctl enable docker
```

And confirm your containers restart automatically — they should already have
`restart: unless-stopped` in your `docker-compose.yml`.

---

## Summary: Which Method to Use

```
Running Eero?
  → Use Method 1 (Eero app custom DNS)
  → One change, all devices covered, guests included
  → Accept that Pi-hole shows Eero's IP instead of per-device breakdown

Can't change router DNS / want specific devices only?
  → Use Method 2 (per-device)
  → More work, but precise control over which devices use Pi-hole
```
