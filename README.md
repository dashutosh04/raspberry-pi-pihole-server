# 🛡️ Raspberry Pi Pi-hole Home Server

Self-hosted DNS filtering server using a Raspberry Pi 3B+, providing network-wide DNS filtering and privacy-focused infrastructure across home devices.

![Platform](https://img.shields.io/badge/platform-Raspberry%20Pi-red)
![OS](https://img.shields.io/badge/OS-Raspberry%20Pi%20OS%20Lite-green)
![DNS](https://img.shields.io/badge/DNS-Pi--hole-orange)
![Status](https://img.shields.io/badge/status-active-brightgreen)

---

## Overview

This project deploys Pi-hole on a Raspberry Pi 3B+ as a DNS sinkhole for the home network. The setup filters ads, trackers, telemetry domains, and unwanted DNS requests before they reach connected devices.

The project also explores practical networking, Linux administration, and DNS infrastructure concepts through real-world deployment and troubleshooting.

Key areas covered:

- Linux server setup and SSH management
- DNS filtering and resolver architecture
- Router-level DHCP and DNS integration
- Network interface troubleshooting
- Per-device filtering using Pi-hole Groups

---

## Hardware

| Component | Used |
|---|---|
| SBC | Raspberry Pi 3 Model B+ |
| Storage | microSD Card |
| Router | TP-Link Archer C6 |

---

## Software

| Software | Purpose |
|---|---|
| Raspberry Pi OS Lite | Lightweight Debian-based operating system |
| Pi-hole | DNS filtering and network-wide ad blocking |
| NetworkManager | Network interface management |
| SSH | Remote server access |

---

## Features

- Network-wide DNS filtering
- Ad and tracker blocking
- Real-time DNS query monitoring
- Router-integrated DNS management
- Per-device filtering using Pi-hole Groups
- Custom blocklist management
- Lightweight always-on deployment
- Secure SSH remote administration

---
## Pi-hole Dashboard

![Dashboard](./screenshots/dashboard.png)

*Live DNS filtering statistics, blocked queries, and client activity.*

---

## Query Monitoring

![Query Log](./screenshots/query-log.png)

*Real-time DNS query monitoring and filtering.*

---

## System Information

![System Settings](./screenshots/system-settings.png)

*Pi-hole system statistics, DNS cache metrics, and interface information.*

---


## Network Architecture

```text
Devices (Phone / Laptop / TV)
             │
          Router
             │
   Raspberry Pi (Pi-hole)
             │
       DNS Resolver
```

---

## Project Structure

```text
pihole-home-server/
│
├── README.md
├── SETUP.md
└── blocklists/
    ├── recommended.md
    └── regex.md
```

---

## Setup

See [SETUP.md](./SETUP.md) for the complete installation and configuration guide.

---

## Blocklists Used

### StevenBlack Hosts

```text
https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
```

### Polish Filters Team — KADhosts

```text
https://raw.githubusercontent.com/PolishFiltersTeam/KADhosts/master/KADhosts.txt
```

### FadeMind Spam Hosts

```text
https://raw.githubusercontent.com/FadeMind/hosts.extras/master/add.Spam/hosts
```

### OISD Blocklist

```text
https://big.oisd.nl
```

---

## Commands Reference

```bash
ip a              # Check network interfaces
lsusb             # List USB devices
dmesg             # View kernel logs
nmcli             # NetworkManager CLI
pihole -g         # Update gravity (blocklists)
pihole -up        # Update Pi-hole
pihole -t         # Live DNS query log
pihole restartdns # Restart DNS resolver
systemctl         # Manage system services
rfkill            # Manage wireless interfaces
```

---

## Concepts Learned

### Networking

- DNS architecture and recursive resolution
- DHCP configuration and router integration
- DNS sinkholes and domain filtering
- LAN/WAN interface management

### Linux Administration

- SSH server setup and management
- Systemd service management
- NetworkManager and interface diagnostics
- Log analysis using `dmesg`

### Privacy & Security

- DNS-level filtering
- Tracker and telemetry reduction
- Privacy-focused home network infrastructure
- Device-level filtering policies

---

## Troubleshooting

During deployment, the project involved diagnosing and troubleshooting several networking issues, including:

- Ethernet interface instability
- USB device enumeration issues
- DHCP configuration conflicts
- DNS resolution failures
- Interface recovery using NetworkManager tools
- Router DNS configuration issues

This provided practical experience with Linux networking diagnostics and low-level system troubleshooting.

---

## Resources

- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)
- [Pi-hole Official Site](https://pi-hole.net/)
- [Pi-hole Documentation](https://docs.pi-hole.net/)

---

## Author

**Ashutosh Das**  
[LinkedIn](https://www.linkedin.com/in/ashutosh-das04) · [GitHub](https://github.com/dashutosh04)