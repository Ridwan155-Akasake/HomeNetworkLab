**Part 1 — SSH on boot (do this now)**

SSH should already start on boot from Phase 1, but let's confirm:

```bash
sudo systemctl enable ssh
sudo systemctl status ssh
```

Look for `enabled` and `active (running)`. If it says enabled you're done — SSH will always start automatically when Kali boots.

---

**Part 2 — Wake-on-LAN (set up now, works once you plug in ethernet)**

First find your ethernet interface name and MAC address:
```bash
ip link show
```
Look for an interface starting with `e` — something like `eth0` or `enp3s0`. Note the MAC address next to `link/ether`, it looks like `aa:bb:cc:dd:ee:ff`.  

my ether port mac addess:  ==`YOUR_MAC_ADDRESS`==

Then install the WoL tool:
```bash
sudo apt install ethtool -y
```
Check if your ethernet card supports Wake-on-LAN:
```bash
sudo ethtool eth0
```
Replace `eth0` with your actual interface name. Look for:
```bash
Wake-on: g
```
`g` means it supports magic packet wake-up. If it shows `d` (disabled) enable it:
```bash
sudo ethtool -s eth0 wol g
```
Make it permanent across reboots:
```bash
sudo nano /etc/systemd/system/wol.service
```
Past this in: 
```bash
[Unit]
Description=Enable Wake-on-LAN
After=network.target

[Service]
Type=oneshot
ExecStart=/sbin/ethtool -s eth0 wol g
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```
Replace `eth0` with your actual interface name. Save and enable it:
```bash
sudo systemctl enable wol
sudo systemctl start wol
```
---
**Part 3 — Waking the machine from Windows**

Install a free WoL tool on Windows called `wolcmd` or just use PowerShell directly. First note your Kali machine's MAC address from earlier, then on Windows:
```bash
# Install wakeonlan tool via winget
winget install -e --id wirelesskeyboard.wakeonlan
```
Or just use this PowerShell one-liner — replace the MAC address with yours:
```bash
$mac = "YOUR_MAC_ADDRESS"
$broadcast = [System.Net.IPAddress]::Broadcast
$udp = New-Object System.Net.Sockets.UdpClient
$udp.Connect($broadcast, 9)
$packet = [byte[]](,0xFF * 6) + ($mac.Split(':') | ForEach-Object { [Convert]::ToByte($_, 16) }) * 16
$udp.Send($packet, $packet.Length) | Out-Null
$udp.Close()
```

----
---

**The full picture once you're on ethernet:**

1. Kali is plugged into router via ethernet and powered off
2. You send a magic packet from Windows
3. Kali powers on automatically
4. SSH starts on boot
5. 30 seconds later you SSH in from Windows as normal

That's a proper home lab server setup. Once you're physically next to the router, run through Part 2 and share what `ip link show` gives you — the interface name is the key piece. Ready to move to Docker in the meantime?