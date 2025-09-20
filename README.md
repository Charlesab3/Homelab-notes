# homelab-notes

Sanitized, public-facing notes for my homelab and Security+ study. Sensitive details (WAN IPs, credentials, full configs) are intentionally omitted.

---

## Network Topology (high level)
- **Firewall**: OPNsense (Intel N100 platform)  
- **DNS filtering**: Pi-hole (Raspberry Pi 4 on LAN)  
- **Primary AP/Hub**: ASUS device running in Access Point mode (central ethernet termination)  
- **Additional APs**: AP-1 (Library), AP-2 (TV Room), AP-3 (Dining Room)
- **Modem/Gateway**: Motorolla B-12
> Notes: All internal IPs and device hostnames are redacted for security.

---

## Goals & Policies
- Use a single hardened firewall for perimeter filtering and segmentation.  
- Minimize on-device services; prefer central logging/monitoring.  
- Keep logs short (e.g., 24–48 hours) to reduce SD card wear and mitigate data leakage.  
- Schedule maintenance/firmware updates during low-use windows (e.g., Monday mornings).

---

## Monitoring & Tools
- Pi-hole dashboard (local) + PADD for CLI summaries.  
- OPNsense built-in reporting (traffic, states, logs).  
- Lightweight local stats tools for RPi (vnStat / top / df -h) — no cloud telemetry. 

---

## Failover capsule (public-safe summary)
1. If DNS filtering appliance fails: configure firewall to bypass external DNS for local devices temporarily (set firewall DNS override to use upstream ISP DNS).  
2. Reimage or replace Pi-hole at owner convenience; do not change network defaults unless you have console access and recovery plan.

---

## Study notes (Security+)
- Following Messer’s SY0-701 series; currently mid-course.  
- Focus areas: authentication models, network segmentation, basic threat detection, and incident response fundamentals.

---

## Private notes
Full device IPs, SSH keys, config snippets, and sensitive logs are kept in a private vault (private repo / local notes). Public repo only contains high-level and sanitized documentation.
