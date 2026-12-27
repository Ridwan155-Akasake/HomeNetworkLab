# From old laptop to home server: a case study

**Written:** 27 December 2026

A 2014 HP 15 with four slow cores and about 11 GB of usable memory now runs 47 containers around the clock. This case study shows how it got there, what broke, and what is worth copying.

## The laptop and what it became

The project began in May 2026 with a laptop whose password had been forgotten. The login was recovered from the boot menu, and the machine was kept on its existing Kali Linux install. The goal was hands-on practice for Network+ and CCNA on real hardware behind a real home router.

| Part | What the laptop has | What that meant in practice |
| --- | --- | --- |
| Model | HP 15 Notebook, 2014 BIOS | Twelve-year-old hardware is enough |
| Processor | AMD A8-6410, 4 cores, 2.0 GHz listed maximum | Fine for web apps and DNS, poor for AI models |
| Memory | 10.6 GiB usable, plus 9 GB swap | The first real limit |
| System drive | 240 GB SSD, 72% full | Holds Linux, containers and databases |
| Data drives | 500 GB internal hard disk, 2 TB external SSD | Hold media, files and archives |
| Network | 100 Mbit/s Ethernet | Caps file copies at about 11 MB/s |
| Battery | 315 charge cycles, held at 100% | May cover a short power cut, but needs watching for swelling |

### How it grew

| When (2026) | Step |
| --- | --- |
| May | Password recovery, updates, SSH keys, Docker, then ad-blocking DNS, VPN, media and file sharing |
| July | Moved from Wi-Fi to Ethernet |
| August | Password manager, log viewer, private cloud and reverse proxy added; 8 GB of swap added; VPN firewall fault fixed |
| October | Six unused services switched off to free memory |
| November | Kernel crash and recovery; file-sync server added; DNS made fully private |
| December | Duplicate-tunnel outage fixed; memory limits set on the file server |

### Where it stands

Measured on 27 December 2026:

- **Uptime:** 52 days since the last restart. The run before the October restart lasted about 80 days.
- **Load:** 47 containers running across 12 Compose projects. The processor was over 80% idle when sampled.
- **Memory:** 5.4 GiB in use and 5.3 GiB available, with 2.1 GiB of swap used.
- **Heat:** about 59 °C at the processor.
- **Ad blocking:** 198,495 DNS lookups in seven days, of which 21,219 (10.7%) were blocked.

Power draw and total cost were never recorded, so this document makes no claim about savings.

## How it fits together

The VPN is the normal way in from outside. The tunnel is the exception, for apps that other people use.

```mermaid
flowchart TB
  home["Home devices"] --> router["Home router<br/>reserves the address, sends DNS to the laptop"]
  away["You, away from home"] --> vpn["WireGuard VPN<br/>one forwarded UDP port"]
  other["People without the VPN"] --> tunnel["Cloudflare Tunnel<br/>the laptop dials out"]
  subgraph laptop["The laptop: Linux and Docker"]
    private["Private services<br/>DNS, files, media, search, admin pages"]
    public["Public apps<br/>only what other people need"]
    ssd[("SSD, Linux format<br/>system, settings, databases")]
    hdd[("Hard disk and external drive<br/>media, uploads, archives")]
    private --- ssd
    private --- hdd
    public --- ssd
    public --- hdd
  end
  router --> private
  vpn --> private
  tunnel --> public
```

## What went wrong, and what fixed it

Most faults looked like something else at first. These are the ones most likely to happen to you.

| What it looked like | Real cause | Fix |
| --- | --- | --- |
| SSH refused every login | Password login was already off before any key had been copied over | Turn passwords back on, install the key, test it, then turn passwords off |
| The laptop lost its network | A fixed address was set by hand with the wrong gateway | Go back to automatic addressing and reserve the address in the router |
| Ad blocking worked, but lookups still went to public DNS companies | Pi-hole 6 ignores the settings names used by version 5 | Set the upstream with the version 6 names and check the live value |
| Private DNS answers still came from Cloudflare | The router’s default DNS mode intercepted outgoing lookups | Set custom DNS in the router |
| VPN connected and ping worked, but every page timed out | The firewall allowed ping and dropped other traffic from the VPN container | Allow the VPN container’s subnet through the firewall |
| File apps refused to start on the big drive | The drive is NTFS, so Linux ownership and permissions cannot be set | Keep databases and settings on the Linux SSD, and only bulk files on NTFS |
| Uploads timed out after quiet periods | The file server’s memory had been moved to swap | Give it a memory limit equal to its memory-plus-swap limit |
| A public site failed at random with error 502 | Two tunnel connectors shared one token, so traffic was split between them | Run one connector per tunnel and give each service a unique name |

### The day it would not stay up

On 5 November the network began failing, and the laptop was restarted. Three minutes after that restart the Linux kernel crashed with a memory-list corruption error. The machine came back about 80 minutes later through the recovery entry in the boot menu.

The root cause was never established. It has not crashed in the 52 days since. The practical lesson is that a home server sometimes needs a person, a screen and a keyboard in front of it.

### The notes drifted from the machine

Checking the live system against its own notes turned up differences nobody had noticed:

- The Wake-on-LAN service had a misspelled setting, `WantBy` instead of `WantedBy`, so it was never enabled at boot.
- Old Pi-hole settings were still in the Compose file, doing nothing.

## What to copy and what to change

The parts that aged well were simple: containers, one configuration folder and a private-first network. The parts to change are the operating system choice, moving version tags and backups.

**Copy these**

- **Describe services in Compose files.** One text file rebuilds a service, and a dated copy before each edit makes undoing easy.
- **Keep services private by default.** Use the home network and a VPN. Publish something only when a person without the VPN needs it.
- **Switch off what nobody uses.** Six services were disabled with a Compose profile, and their data was kept for later.
- **Write down the symptom as well as the fix.** “Ping works but pages time out” is what you will search for next time.

**Change these**

- **Start with Debian stable, not Kali.** Kali was kept because it was already installed. Its own documentation describes it as [geared to professional penetration testing](https://www.kali.org/docs/introduction/should-i-use-kali-linux/), and Docker’s automatic installer did not recognise it.
- **Pin versions once something works.** Most services here follow `latest`, which can change underneath you.
- **Back up the whole setup to another device.** Databases are dumped every night, but no scheduled copy of the full configuration folder was found.
- **Measure power from day one.** A cheap plug-in meter answers the cost question that this project cannot.
