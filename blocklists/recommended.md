# Recommended Blocklists

This file contains curated blocklists used in this Pi-hole deployment for DNS-level filtering of advertisements, trackers, spam domains, and known unwanted domains.

The selected lists are intended to provide balanced filtering while maintaining general compatibility with common websites and services.

---

## Important Notice

These blocklists are provided for educational, administrative, and network-management purposes only.

Examples of legitimate use cases include:

- Educational institutions
- School or library networks
- Managed home networks
- Child-safe browsing environments
- Productivity-focused network policies
- Controlled lab or training environments

This repository does not encourage unauthorized use on networks or devices without permission from the network owner or administrator.

---

## Curated Adlists

Add these under **Group Management → Adlists** in the Pi-hole dashboard, then run:

```bash
pihole -g
```

to update Pi-hole gravity and apply the lists.

| Name | URL | Description |
|---|---|---|
| StevenBlack Hosts | `https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts` | General ads, telemetry, and malware domains |
| KADhosts | `https://raw.githubusercontent.com/PolishFiltersTeam/KADhosts/master/KADhosts.txt` | Spam, scam, and phishing-related domains |
| FadeMind Spam | `https://raw.githubusercontent.com/FadeMind/hosts.extras/master/add.Spam/hosts` | Additional spam and tracking hosts |
| OISD Big | `https://big.oisd.nl` | Large general-purpose aggregated blocklist |

---

## How to Add Adlists in Pi-hole

### Via Dashboard

1. Open Pi-hole dashboard
2. Navigate to:

```text
Group Management → Adlists
```

3. Paste the blocklist URL
4. Click **Add**
5. Repeat for additional lists
6. Run:

```bash
pihole -g
```

to apply the changes.

---

## Notes

- Larger blocklists may occasionally cause false positives or break specific websites/services.
- If a legitimate service is blocked, it can be added under:

```text
Domains → Whitelist
```

- Different blocklists may overlap; this is normal in Pi-hole deployments.
- OISD Big is significantly larger than the other lists and may block more aggressively depending on the environment.