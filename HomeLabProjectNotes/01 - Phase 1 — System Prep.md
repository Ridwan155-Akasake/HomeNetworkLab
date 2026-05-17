# Phase 1 — System Prep

**Status:** ✅ Complete  
**Goal:** Get Kali Linux stable, headless, and remotely accessible before deploying any services.

← [[00 - Home Lab Vault]] | Next → [[02 - Phase 2 — Docker]]

---

## Why This Phase Matters

Everything else in this project depends on a clean, stable foundation. Kali is a rolling release — running outdated packages before installing Docker or any service causes dependency conflicts, broken installs, and security gaps. SSH needs to be hardened before the machine is ever left unattended. And headless mode needs to be configured so closing the lid doesn't kill everything.

This phase is also where real sysadmin habits start — static IP, remote access, key-based authentication. These aren't just setup steps, they're the same practices used on every production server in the world.

---

## Steps Completed

### 1. Password Recovery

The old laptop's password was forgotten. Recovery was done via GRUB:

1. Rebooted and held **Shift** to enter GRUB menu
2. Edited the boot entry — appended `init=/bin/bash` to the kernel line
3. System booted into a root shell with no login required
4. Remounted filesystem as writable: `mount -o remount,rw /`
5. Reset password: `passwd YOUR_USERNAME`
6. Rebooted normally

**Why it worked:** `init=/bin/bash` replaces the normal init process with a bash shell, bypassing the login system entirely. The filesystem starts read-only in this mode — remounting writable is required before `passwd` can write the new hash to `/etc/shadow`.

---

### 2. Full System Update

```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt autoremove -y && sudo apt autoclean
sudo reboot
```

**Why `full-upgrade` not `upgrade`:** `upgrade` never removes packages. `full-upgrade` will remove conflicting packages if needed to complete an upgrade — essential on Kali's rolling release model where major updates can restructure dependencies.

---

### 3. Headless Lid Configuration

```bash
sudo nano /etc/systemd/logind.conf
# Set: HandleLidSwitch=ignore
sudo systemctl restart systemd-logind
```

**Verification:**
```bash
grep HandleLidSwitch /etc/systemd/logind.conf
systemctl show systemd-logind | grep -i lid
```

**Why:** The server runs with the lid closed 24/7 plugged into power. Without this change, closing the lid triggers suspend and kills all running services — SSH, Docker containers, everything.

---

### 4. Static IP via Router Reservation

Instead of setting a static IP on Kali directly, the IP was reserved at the router (Eero app) level.

**Assigned IP:** `YOUR_SERVER_IP`  
**Subnet:** `/22` (covers 192.168.4.0 — 192.168.7.255)  
**Method:** DHCP reservation — router always assigns the same IP to this device's MAC address

**Why router-side reservation is better than OS-side static IP:**
- No risk of gateway misconfiguration locking you out of SSH
- Works across reboots automatically
- Cleaner — device stays on DHCP, router handles consistency
- No conflict between OS network manager and manual config

> **Challenge:** Attempting to set a static IP via `nmcli` with the wrong gateway address broke network connectivity entirely. Rolling back to DHCP and relying on the router reservation fixed it immediately.

---

### 5. SSH Setup and Hardening

**Enable and start SSH:**
```bash
sudo systemctl enable ssh
sudo systemctl start ssh
```

**Harden `/etc/ssh/sshd_config`:**

| Setting | Value | Reason |
|---|---|---|
| `Port YOUR_SSH_PORT` | Move off default port 22 — eliminates automated bot scanning |
| `PermitRootLogin` | `no` | Block direct root login — forces attacker through regular user first |
| `PasswordAuthentication` | `no` | Keys only — passwords can be brute-forced, keys cannot |
| `MaxAuthTries` | `3` | Drop connection after 3 failed attempts |
| `LoginGraceTime` | `20` | 20 seconds to authenticate — too short for slow automated attacks |
| `AllowUsers` | `YOUR_USERNAME` | Whitelist only your user — reject all other usernames instantly |

**Set up SSH key authentication:**

On Kali:
```bash
ssh-keygen -t ed25519 -C "homelab"
cat ~/.ssh/id_ed25519.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
```

On Windows (PowerShell):
```powershell
ssh-keygen -t ed25519 -C "homelab-windows"
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh -p YOUR_SSH_PORT YOUR_USERNAME@YOUR_SERVER_IP "cat >> ~/.ssh/authorized_keys"
```

**Test from Windows:**
```powershell
ssh -p YOUR_SSH_PORT YOUR_USERNAME@YOUR_SERVER_IP
```

**Install fail2ban:**
```bash
sudo apt install fail2ban -y
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
```

**Why ed25519:** Modern elliptic curve algorithm. 256-bit key is mathematically stronger than RSA-4096 and faster to verify. The standard for new SSH key generation.

---

### 6. Install fail2ban

```bash
sudo apt install fail2ban -y
sudo systemctl enable fail2ban
sudo systemctl start fail2ban
sudo fail2ban-client status sshd
```

Automatically bans IPs that repeatedly fail SSH authentication. Works at the firewall level — banned IPs get dropped before they even reach the SSH daemon.

---

## Challenges Faced

### Static IP broke network connectivity

**What happened:** Tried to set a static IP using `nmcli` with `YOUR_ROUTER_IP` as the gateway — but the actual gateway was different. Kali lost internet connectivity immediately.

**Why it happened:** The gateway address in a static IP config must match your router's actual LAN IP. Eero routers don't always use the standard `192.168.1.1` — the network was `/22` which changes the expected gateway range.

**How it was fixed:** Reset `nmcli` back to automatic DHCP:
```bash
nmcli connection modify "wifi-name" ipv4.method auto ipv4.addresses "" ipv4.gateway "" ipv4.dns ""
nmcli connection down "wifi-name" && nmcli connection up "wifi-name"
```

Then used the Eero app to reserve the IP at the router level instead.

---

### SSH locked out after disabling passwords too early

**What happened:** `PasswordAuthentication no` was already set in `sshd_config` before SSH keys were copied over. Every SSH attempt returned `Permission denied (publickey)`.

**Why it happened:** The default Kali `sshd_config` had password auth disabled. Keys weren't authorized yet so there was no valid authentication method.

**How it was fixed:** Temporarily re-enabled password auth, set up keys properly, tested key login, then re-disabled passwords.

---

## Key Concepts for CCNA/Network+

- **Principle of least privilege** — `AllowUsers`, `PermitRootLogin no`
- **Authentication methods** — password vs public key cryptography
- **Attack surface reduction** — non-standard ports, fail2ban
- **DHCP vs static IP** — reservation vs manual configuration
- **Remote access protocols** — SSH, port 22/2222, TCP

---

← [[00 - Home Lab Vault]] | Next → [[02 - Phase 2 — Docker]]
