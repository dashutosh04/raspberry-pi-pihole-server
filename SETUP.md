# Setup Guide - Raspberry Pi Pi-hole Server

A beginner-friendly guide to setting up a self-hosted Pi-hole DNS filtering server on a Raspberry Pi 3B+.

---

## Hardware Requirements

| Component | Recommended |
|---|---|
| SBC | Raspberry Pi 3 Model B+ |
| Storage | 8GB+ microSD card |
| Power Supply | 5V 2.5A |
| Internet | Wi-Fi or Ethernet |
| Router | Router with DHCP support |

---

## Step 1 — Flash Raspberry Pi OS Lite

1. Download and install [Raspberry Pi Imager](https://www.raspberrypi.com/software/)

2. Open Raspberry Pi Imager and select:

| Option | Value |
|---|---|
| Device | Raspberry Pi 3 |
| OS | Raspberry Pi OS Lite (64-bit) |

Official OS page:

https://www.raspberrypi.com/software/operating-systems/

---

## Step 2 — Configure Raspberry Pi Before Flashing

Inside Raspberry Pi Imager:

Click:

```text
Edit Settings / Gear Icon
```

Configure the following:

| Setting | Recommended Value |
|---|---|
| Hostname | `pihole` |
| Username | `pihole` |
| SSH | Enable |
| Wi-Fi | Configure SSID and password |
| Country | `IN` |

Then flash the SD card.

---

## Step 3 — Boot the Raspberry Pi

1. Insert the SD card into the Raspberry Pi
2. Connect the power supply
3. Connect Ethernet (optional)
4. Wait around 1–2 minutes for the system to boot

If Wi-Fi credentials were configured correctly, the Pi should automatically connect to the network.

---

## Step 4 — Find the Raspberry Pi IP Address

Open your router admin page and look for hostname:

```text
pihole
```

OR run:

```bash
ping pihole.local
```

Example IP:

```text
192.168.1.232
```

---

## Step 5 — SSH Into the Raspberry Pi

Open PowerShell / Terminal:

```bash
ssh pihole@192.168.1.232
```

Accept the SSH fingerprint prompt:

```text
yes
```

Then enter your password.

---

## Step 6 — Update the System

Run:

```bash
sudo apt update && sudo apt full-upgrade -y
```

Reboot:

```bash
sudo reboot
```

Reconnect through SSH afterward.

---

## Step 7 — Install Pi-hole

Official Pi-hole website:

https://pi-hole.net/

Official documentation:

https://docs.pi-hole.net/

Install Pi-hole:

```bash
curl -sSL https://install.pi-hole.net | bash
```

---

## Step 8 — Pi-hole Installation Configuration

During installation, configure the following:

| Setting | Recommended Value |
|---|---|
| Network Interface | `wlan0` (Wi-Fi) or `eth0` |
| Upstream DNS | Cloudflare `1.1.1.1` or Quad9 `9.9.9.9` |
| Web Interface | Yes |
| Query Logging | Yes |

Save the generated admin password shown at the end of installation.

---

## Step 9 — Access the Pi-hole Dashboard

Open your browser:

```text
http://192.168.1.232/admin
```

Replace the IP with your Raspberry Pi IP address if different.

---

## Step 10 — Configure Router DNS

1. Open your router admin page
2. Navigate to:

```text
DHCP Settings
```

3. Set:

| Option | Value |
|---|---|
| Primary DNS | Raspberry Pi IP |
| Secondary DNS | Leave blank if possible |

Example:

```text
192.168.1.232
```

4. Save settings
5. Reconnect devices to Wi-Fi

---

## Step 11 — Add Blocklists

Open Pi-hole dashboard:

```text
Group Management → Adlists
```

Add the following blocklists.

---

### StevenBlack Hosts

```text
https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
```

Source:

https://github.com/StevenBlack/hosts

---



### KADhosts

```text
https://raw.githubusercontent.com/PolishFiltersTeam/KADhosts/master/KADhosts.txt
```

Source:

https://github.com/PolishFiltersTeam/KADhosts

---

### FadeMind Spam Hosts

```text
https://raw.githubusercontent.com/FadeMind/hosts.extras/master/add.Spam/hosts
```

Source:

https://github.com/FadeMind/hosts.extras

---

### OISD Blocklist

```text
https://big.oisd.nl
```

Source:

https://oisd.nl/

---

## Step 12 — Apply Blocklists

Update Pi-hole gravity:

```bash
pihole -g
```

This downloads and applies all configured blocklists.

---

## Step 13 — Configure Per-Device Filtering (Optional)

Pi-hole supports device-specific filtering rules using Groups.

Example use cases:

- Block gaming domains on study devices
- Apply stricter filtering to children's devices
- Create separate filtering policies per device

---

### Create Group

Go to:

```text
Group Management → Groups
```

Create a group:

```text
Games-Blocked
```

---

### Add Client

Go to:

```text
Group Management → Clients
```

Add device IP address.

Example:

```text
192.168.1.150
```

Assign the client to the created group.

---

### Add Domains To Block

Go to:

```text
Domains → Blacklist
```

Example domains:

```text
abc.com
xyz.com
```

Pi-hole will now apply those rules only to selected clients.

---

## Useful Commands

```bash
pihole -up          # Update Pi-hole
pihole -g           # Update gravity
pihole restartdns   # Restart DNS resolver
pihole -t           # Live DNS query log
ip a                # Check network interfaces
dmesg               # View kernel logs
lsusb               # List USB devices
nmcli               # NetworkManager CLI
```

---

## Troubleshooting

### Ads Not Blocking

Check device DNS configuration.

On Windows:

```bash
ipconfig /all
```

Verify DNS points to the Raspberry Pi IP.

---

### Flush DNS Cache (Windows)

```bash
ipconfig /flushdns
```

---

### Browser Bypassing Pi-hole

Disable:

```text
Secure DNS / DNS-over-HTTPS
```

inside browser settings.

---

### Pi-hole Dashboard

Open:

```text
http://192.168.1.232/admin
```

Check:

- Query Log
- Total Queries
- Blocked Queries

---

## References

- [Raspberry Pi Documentation](https://www.raspberrypi.com/documentation/)
- [Pi-hole Official Site](https://pi-hole.net/)
- [Pi-hole Documentation](https://docs.pi-hole.net/)
- [StevenBlack Hosts](https://github.com/StevenBlack/hosts)
- [OISD Blocklist](https://oisd.nl/)