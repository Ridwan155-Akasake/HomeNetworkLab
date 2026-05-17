# 🏠 Home Lab Deployment Guide
*Kali Linux · Docker · Pi-hole · Unbound · VPN · Plex · SMB*

---

## Progress Tracker

| Phase                          | Status                              |
| ------------------------------ | ----------------------------------- |
| Phase 1 — System Prep          | `[✔]` Done                          |
| Phase 2 — Install Docker       | `[✔]` Done                          |
| Phase 3 — Pi-hole + Unbound    | `[✔]` Done (Eero-wide DNS deferred) |
| Phase 4 — VPN (WireGuard)      | `[✔]` Not started                   |
| Phase 5 — Plex + SMB/FTP       | `[✔]` Not started                   |
| Phase 6 — Network Segmentation | `[ ]` Not started                   |

---

## Phase 1 — System Prep
*Update Kali, configure headless mode*

> **Why first?** You're on a rolling release distro. Running old packages before installing Docker or any service can cause dependency conflicts, broken installs, or security gaps. Clean foundation = fewer headaches later.

### Steps

- [x] **Run full system update**
  Kali is rolling release — always update before adding anything new.
  ```bash
  sudo apt update && sudo apt full-upgrade -y
  sudo apt autoremove -y && sudo apt autoclean
  sudo reboot
  ```

- [x] **Configure lid-close behavior**
  You'll run this headless (lid closed). Tell the system not to sleep or hibernate when the lid shuts.
  ```bash
  sudo nano /etc/systemd/logind.conf
  # Set: HandleLidSwitch=ignore
  sudo systemctl restart systemd-logind
  ```

- [x] **Note your local IP address**
  You'll need this for Pi-hole, VPN config, and port forwarding. Write it down.
  ```bash
  ip a | grep 'inet ' | grep -v '127.0.0.1'
  ```
  > 📝 My IP: `__YOUR_SERVER_IP__`
  > my either net port mac address: 2:
    link/ether YOUR_MAC_ADDRESS brd ff:ff:ff:ff:ff:ff

- [x] **Enable SSH for remote access**
  So you can manage the lab from your modern laptop without needing a screen.
  ```bash
  sudo systemctl enable ssh
  sudo systemctl start ssh
  ssh YOUR_USERNAME@<your-ip>
  ```

[how to turn on Wake-on-LAN](WakeOnLAN)

---

## Phase 2 — Install Docker
*The engine that runs everything else*

> **Why Docker?** Every service in your stack (Pi-hole, Unbound, Plex, VPN) runs as a container. Containers are isolated, easy to restart, and won't mess up your base OS. One compose file = your whole lab, reproducible forever.

### Steps

- [x] **Install Docker Engine**
  Use the official Docker install script — Kali is Debian-based so this works cleanly.
  ```bash
  curl -fsSL https://get.docker.com | sudo sh
  ```

- [x] **Add your user to the docker group**
  So you don't need sudo every time you run a docker command.
  ```bash
  sudo usermod -aG docker YOUR_USERNAME
  newgrp docker
  ```

- [x] **Install Docker Compose**
  Compose lets you define all your containers in one YAML file and start them together.
  ```bash
  sudo apt install docker-compose-plugin -y
  docker compose version
  ```

- [x] **Verify Docker works**
  Run a test container. If you see 'Hello from Docker', you're good.
  ```bash
  docker run hello-world
  docker ps -a
  ```

---

## Phase 3 — Pi-hole + Unbound
*DNS ad-blocking with local caching resolver*

> **Why these two together?** Pi-hole blocks ads network-wide by acting as your DNS server. Unbound is a recursive resolver — instead of asking Google's DNS what 'google.com' is, your machine figures it out itself. More private, faster after warming up, and CCNA-relevant.

### Steps

- [x] **Create your project folder structure**
  Keep configs organized — one folder per service under `~/homelab`.
  ```bash
  mkdir -p ~/homelab/{pihole,unbound}
  cd ~/homelab
  ```

- [x] **Write the docker-compose.yml**
  This file defines both Pi-hole and Unbound as linked containers.
  > 💬 Ask Claude: *"Write my Pi-hole + Unbound docker-compose.yml for Kali Linux"*

- [x] **Configure Unbound**
  Unbound needs a config file telling it to act as a recursive resolver for Pi-hole.
  > 💬 Ask Claude: *"Generate my Unbound config file for use with Pi-hole"*
  > ⚠️ Note: The `mvance/unbound` image ships its own `forward-records.conf` that
  > makes Unbound forward to Cloudflare over DoT instead of true recursive resolution.
  > Your `root.hints` file is mounted but unused. This is fine — DoT is private and fast.

- [x] **Start and verify**
  Bring up the stack and confirm both containers are running.
  ```bash
  cd ~/homelab
  docker compose up -d
  docker ps
  # Open Pi-hole admin: http://<your-ip>/admin
  ```
  > ⚠️ **Pi-hole v6 gotchas found during deployment — fix immediately after first start:**
  >
  > **1. Check and fix the upstream DNS** — Pi-hole v6 defaults to Google/Quad9/Cloudflare
  > instead of your Unbound. Edit `~/homelab/pihole/etc-pihole/pihole.toml`:
  > ```toml
  > upstreams = [ "172.20.0.200#5335" ]
  > ```
  >
  > **2. Fix the listening mode** — Pi-hole v6 defaults to `LOCAL` which blocks all
  > LAN devices. Edit `~/homelab/pihole/etc-pihole/pihole.toml`:
  > ```toml
  > listeningMode = "ALL"
  > ```
  > Then `docker restart pihole`.
  >
  > **3. Fix the Unbound health check** — The image's built-in check tests port 53
  > but Unbound runs on 5335. Add to `docker-compose.yml` under the unbound service:
  > ```yaml
  > healthcheck:
  >   test: ["CMD", "drill", "@127.0.0.1", "-p", "5335", "cloudflare.com"]
  >   interval: 30s
  >   timeout: 30s
  >   start_period: 10s
  >   retries: 3
  > ```
  >
  > **4. Point this machine's own DNS to Pi-hole** — the router's DHCP will point
  > the homelab machine to itself (the router) by default. Override it:
  > ```bash
  > nmcli connection modify "BatCat0172" ipv4.dns "127.0.0.1" ipv4.ignore-auto-dns yes
  > nmcli connection up "BatCat0172"
  > ```
  > Use `127.0.0.1` (not `YOUR_SERVER_IP`) — querying your own external IP fails due
  > to Docker's hairpin NAT. See [[HOMELAB_DNS_EXPLAINED]] Bug 3.
  >
  > Full details and explanation: [[Phase3_DNS_Fixes_Changelog]]

- [~] **Point your router's DNS to Pi-hole** — DEFERRED
  Using the Eero app, set custom DNS so all LAN devices use Pi-hole automatically.
  ```
  Eero app → Settings → Network Settings → DNS → Custom
    Primary DNS:   YOUR_SERVER_IP
    Secondary DNS: 8.8.8.8
  ```
  > ⚠️ Eero acts as a DNS proxy — it forwards queries to Pi-hole on behalf of devices.
  > This means Pi-hole will show all queries as coming from Eero's IP, not individual
  > devices. Ad blocking still works — you just lose per-device breakdown in the dashboard.
  >
  > After saving, toggle WiFi on a device to renew its DHCP lease and pick up the change.
  > Verify by opening `http://YOUR_SERVER_IP/admin` — query count should climb.
  >
  > Full guide: [[DNS Deployment — Making Pi-hole Live For All Devices]]

---

## Phase 4 — VPN (WireGuard)
*Secure remote access from anywhere*

> **Why WireGuard?** It's the modern VPN protocol — faster and simpler than OpenVPN. wg-easy is a Docker image that gives you a web UI to manage clients. You'll also do real port forwarding here, which is direct CCNA prep.

### Steps

- [x] **Find your public IP**
  WireGuard needs to know your router's public IP so clients can connect from outside.
  ```bash
  curl ifconfig.me
  ```
  > 📝 My public IP: `___YOUR_PUBLIC_IP____`

- [x] **Deploy WireGuard with wg-easy**
  wg-easy is a Docker image with a built-in web UI for managing VPN clients.
  > 💬 Ask Claude: *"Write my WireGuard wg-easy docker-compose.yml for my home lab"*

- [x] **Set up port forwarding on your router**
  WireGuard uses UDP port 51820. Forward this on your router to your Kali machine's local IP.
  ```
  Router admin → Port Forwarding:
  Protocol: UDP
  External port: 51820
  Internal IP: <your-kali-ip>
  Internal port: 51820
  ```

- [x] **Create your first VPN client**
  Open the wg-easy web UI, create a client, and download the config or scan the QR code on your phone.
  ```
  Open: http://<your-ip>:51821
  Create client → download .conf or scan QR
  ```

---

## Phase 5 — Plex + SMB/FTP
*Media server and file sharing*

> **Why these together?** SMB gives you a network share where you put your media files. Plex reads from that share and streams to any device. You set it up once and it just works — forever.

### Steps

- [x] **Deploy Plex Media Server**
  Plex runs in Docker and streams your media to any device on your network (or over VPN).
  > 💬 Ask Claude: *"Write my Plex docker-compose.yml — media will be in /home/YOUR_USERNAME/media"*

- [x] **Deploy Samba (SMB) file share**
  Creates a network share you can browse from Windows, Mac, or Linux like a local drive.
  > 💬 Ask Claude: *"Write my Samba SMB docker-compose.yml and config for file sharing"*

- [x] **Mount the share and add media**
  From your modern laptop, mount the SMB share and drag your media files in.
  ```bash
  # On Debian laptop:
  sudo mount -t cifs //<kali-ip>/media ~/media \
    -o user=YOUR_USERNAME
  ```

- [x] **Complete Plex setup**
  Open the Plex web UI, add your media library, and let it scan.
  ```
  Open: http://<your-ip>:32400/web
  Add library → point to /media
  ```

---

## Phase 6 — Network Segmentation
*CCNA-level experimentation*

> **Why this last?** This is the advanced stuff — experimenting with VLANs, firewall rules, and network isolation. No single right answer here, just exploration. Great portfolio material and directly relevant to CCNA.

### Steps

- [ ] **Learn Docker networking modes**
  Before VLANs, understand how Docker networks work — bridge, host, and macvlan modes.
  ```bash
  docker network ls
  docker network inspect bridge
  ```

- [ ] **Set up a macvlan network for Pi-hole**
  Macvlan gives Pi-hole its own IP on your LAN — more realistic network topology.
  > 💬 Ask Claude: *"Walk me through setting up a Docker macvlan network for Pi-hole"*

- [ ] **Experiment with UFW firewall rules**
  UFW is iptables made simple. Practice writing rules that allow/block traffic between services.
  ```bash
  sudo apt install ufw -y
  sudo ufw status verbose
  sudo ufw allow 22/tcp
  ```

- [ ] **Document everything for your portfolio**
  Screenshots of Pi-hole dashboards, your docker-compose files, network diagrams, firewall rules — all portfolio gold.
  ```bash
  mkdir -p ~/homelab/docs/{configs,screenshots}
  # Add: network-diagram.md, configs/, screenshots/
  ```

---

## Notes & Reference

### Key Info
| Item           | Value                                       |
| -------------- | ------------------------------------------- |
| Username       | `YOUR_USERNAME`                                |
| Local IP       | `YOUR_SERVER_IP` (reserved via Eero app)      |
| Public IP      | `YOUR_PUBLIC_IP`                             |
| Router         | Eero (managed via Eero app, not browser)    |
| Pi-hole Admin  | `http://YOUR_SERVER_IP/admin`                 |
| Pi-hole config | `~/homelab/pihole/etc-pihole/pihole.toml`   |
| wg-easy UI     | `http://YOUR_SERVER_IP:51821` *(Phase 4)*     |
| Plex UI        | `http://YOUR_SERVER_IP:32400/web` *(Phase 5)* |

### Services at a Glance
| Service | Purpose | Port |
|---|---|---|
| Pi-hole | Network-wide ad blocking | 80 (admin) |
| Unbound | Local DNS caching/resolution | 5335 |
| WireGuard | VPN remote access | 51820 (UDP) |
| wg-easy | VPN web UI | 51821 |
| Plex | Media server | 32400 |
| Samba | File sharing (SMB) | 445 |

### Why Kali Over Debian for the Server?
- Already installed, no data loss risk
- Docker runs fine on Kali
- Doubles as cybersecurity learning environment
- Rolling release — keep updated with `full-upgrade`

### Why Physical Over Cloud/VPS?
- Pi-hole + Unbound need to sit on the real LAN
- Port forwarding through a real router = actual CCNA experience
- Network segmentation on physical hardware is more meaningful
- High RAM + SSD is plenty for these lightweight services

---

*This project directly supports Network+ and CCNA prep. Document everything — screenshots, config files, notes — for your portfolio.*

[[creds]]

