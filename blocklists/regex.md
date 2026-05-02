# Custom Regex Filters

## Important Notice

These regex filters are provided for educational, administrative, and network-management purposes only.

Examples of legitimate use cases include:

- Educational institutions
- School or library networks
- Managed home networks
- Child-safe browsing environments
- Productivity-focused network policies
- Controlled lab or training environments

The purpose of these filters is to demonstrate DNS-level content filtering and Pi-hole Group-based policy management.

This repository does not encourage unauthorized use on networks or devices without permission from the network owner or administrator.

---

Add these under **Domains → RegEx filter** in the Pi-hole dashboard.

Regex filters block entire domain families including subdomains, making them more flexible than plain domain entries.

> **Note:** Assign these filters to a specific Pi-hole Group to apply them only to selected devices instead of the entire network. See [SETUP.md](../SETUP.md) for Group setup instructions.

---

### Social Media

Blocks social media platforms and related CDN/asset domains.

```text
(^|\.)facebook\.com$
(^|\.)fbcdn\.net$
(^|\.)instagram\.com$
(^|\.)cdninstagram\.com$
(^|\.)threads\.net$
(^|\.)twitter\.com$
(^|\.)x\.com$
(^|\.)snapchat\.com$
(^|\.)tiktok\.com$
(^|\.)tiktokcdn\.com$
(^|\.)musical\.ly$
(^|\.)linkedin\.com$
(^|\.)reddit\.com$
(^|\.)redd\.it$
(^|\.)pinterest\.com$
(^|\.)tumblr\.com$
(^|\.)quora\.com$
(^|\.)discord\.com$
(^|\.)discordapp\.com$
(^|\.)telegram\.org$
(^|\.)slack\.com$
(^|\.)signal\.org$
```

---

### Gaming

Blocks game launchers, storefronts, CDNs, and gaming-related services.

```text
(^|\.)steampowered\.com$
(^|\.)steamcommunity\.com$
(^|\.)epicgames\.com$
(^|\.)riotgames\.com$
(^|\.)roblox\.com$
(^|\.)minecraft\.net$
(^|\.)discord\.com$
(^|\.)discordapp\.com$
(^|\.)twitch\.tv$
(^|\.)playstation\.com$
(^|\.)xbox\.com$
(^|\.)nintendo\.com$
(^|\.)ea\.com$
(^|\.)ubisoft\.com$
(^|\.)rockstargames\.com$
(^|\.)supercell\.com$
(^|\.)garena\.com$
(^|\.)callofduty\.com$
```

---

## How to Add Regex Filters in Pi-hole

### Via Dashboard

1. Open Pi-hole dashboard → **Domains**
2. Enter the regex string in the domain field
3. Select **RegEx filter** as type
4. Select **Blacklist**
5. Assign the rule to the relevant Group
6. Click **Add to Blacklist**

---

## Notes

- To whitelist a domain for a specific device, add it under **Domains → Whitelist** and assign it to that client's group.
- Some services may use shared CDNs or third-party domains, so filtering may occasionally affect related services.