# Home Lab Network Server — Project Notes

## Project Overview
**Goal:** Deploy a home lab environment for real-world infrastructure skills and cybersecurity learning.  
**Resume Description:** Home Lab Network Server — Ongoing Personal Infrastructure Project  
`Linux • Pi-hole • Unbound DNS • Plex • SMB/FTP • VPN • Docker`

---

## Asset Allocation

| Machine | OS | Purpose |
|---|---|---|
| Old laptop (high RAM, SSD) | Kali Linux | Home lab server + cybersecurity learning |
| Modern laptop | Debian (dual boot) | Daily driver, certifications, light study |

---

## Old Laptop — Setup Status

- **Username:** YOUR_USERNAME
- **Password:** reset successfully (May 2026)
- **OS:** Kali Linux (rolling release)
- **Status:** Password recovered via init=/bin/bash boot method

### Completed Steps
- [x] Booted into recovery shell via GRUB edit (init=/bin/bash)
- [x] Remounted filesystem as writable
- [x] Reset password for YOUR_USERNAME
- [x] Rebooted successfully
- [ ] System update — run on first boot:
  ```
  sudo apt update
  sudo apt full-upgrade -y
  sudo apt autoremove -y
  sudo apt autoclean
  sudo reboot
  ```

---

## Home Lab Stack — To Deploy

| Service | Purpose | Method |
|---|---|---|
| Pi-hole | Network-wide ad blocking | Docker |
| Unbound DNS | Local DNS caching/resolution | Docker |
| Plex | Media server | Docker |
| SMB/FTP | Local file transfer and backup | Docker |
| VPN | Secure remote access | Docker |
| Docker | Container management | Native install |

---

## Network Goals
- Internal DNS resolution
- VPN-based remote access
- Port forwarding for external connectivity
- Network segmentation experimentation
- Automated backups

---

## Why Old Laptop Over Cloud/VPS
- Pi-hole and Unbound need to sit on the real LAN to intercept DNS traffic properly
- Port forwarding and VPN config through a real router = actual CCNA-relevant experience
- Network segmentation on physical hardware is more meaningful than cloud abstraction
- High RAM + SSD is more than enough for these lightweight services

---

## Why Keep Kali (Not Switch to Debian)
- Already installed, no data loss risk from reinstall
- Docker runs fine on Kali
- Doubles as cybersecurity learning environment
- Kali is a rolling release — keep it updated regularly with `full-upgrade`

---

## Next Steps (Start Here Tomorrow)
1. Confirm system update completed
2. Install Docker
3. Deploy Pi-hole first (quickest win, immediate visible result)
4. Deploy Unbound and link to Pi-hole
5. Configure port forwarding on router
6. Deploy VPN
7. Deploy Plex + SMB/FTP
8. Experiment with network segmentation

---

## Notes
- Run laptop headless (lid closed, plugged in) — treat battery as dead
- Keep modern laptop workload light — motherboard already stressed
- This project directly supports Network+ and CCNA prep
- Document everything as you go — screenshots, config files, notes — for portfolio


[[homelab_deployment_guide]]