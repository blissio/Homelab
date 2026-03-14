# 🏠 Homelab — Personal Enterprise Infrastructure

> My self-hosted, self-managed home network stack. Built for learning, security research, and running services I actually use.

---

## Architecture overview

```
                    ┌────────────────────────────────┐
                    │         Internet / ISP         │
                    └──────────────┬─────────────────┘
                                   │
                    ┌──────────────▼─────────────────┐
                    │       Router / Firewall        │
                    └──────────────┬─────────────────┘
                                   │
             ┌─────────────────────┼──────────────────────┐
             │                     │                      │
   ┌─────────▼──────┐   ┌──────────▼────────┐  ┌─────────▼──────┐
   │  Pi-hole (DNS) │   │ Proxmox Hypervisor│  │  NAS Storage   │
   │  Ad/tracker    │   │                   │  │  RAID array    │
   │  filtering     │   │  ┌─────────────┐  │  └────────────────┘
   └────────────────┘   │  │ Debian 12   │  │
                        │  │ (hardened)  │  │
                        │  ├─────────────┤  │
                        │  │  Nextcloud  │  │
                        │  ├─────────────┤  │
                        │  │   Gitea     │  │
                        │  ├─────────────┤  │
                        │  │  AD Domain  │  │
                        │  │  (lab/test) │  │
                        │  └─────────────┘  │
                        └───────────────────┘
                                   │
                    ┌──────────────▼──────────────────────┐
                    │     WireGuard VPN + Tailscale       │
                    │     (remote access overlay)         │
                    └─────────────────────────────────────┘
```

---

## Services running

### Core infrastructure
| Service | Purpose |
|---|---|
| **Proxmox VE** | Type-1 hypervisor — runs all VMs and containers |
| **Debian 12 (hardened)** | Primary server OS — SSH hardened, minimal attack surface |
| **NAS** | Centralized storage with RAID for redundancy |

### Self-hosted services
| Service | Purpose |
|---|---|
| **Nextcloud** | Personal cloud storage, calendar, contacts — no Google needed |
| **Gitea** | Private Git server for personal and sensitive projects |
| **Pi-hole** | Network-wide DNS filtering — blocks ads and trackers at the DNS level |

### Networking & access
| Service | Purpose |
|---|---|
| **WireGuard VPN** | Hardened VPN tunnel for secure remote access |
| **Tailscale** | Zero-config overlay network for device mesh |

### Security lab
| Service | Purpose |
|---|---|
| **Active Directory VM** | Domain controller lab for testing AD attacks/defenses |
| **Isolated VMs** | Sandboxed environments for malware analysis and pentesting |

---

## What I've learned from this

- **Virtualization** — managing resources, snapshots, VM networking, container vs VM tradeoffs
- **Linux hardening** — SSH key auth, fail2ban, firewall rules, minimal installs, audit logging
- **Network security** — DNS filtering, VPN config, VLAN concepts, traffic analysis
- **Self-hosting** — reverse proxies, SSL certs, service dependencies, backup strategies
- **Active Directory** — domain setup, group policy, common attack paths (used for red team practice)

---

## Upgrading to Debian 13 soon

Currently on Debian 12 (Bookworm). Planning migration to Debian 13 (Trixie) once it hits stable.

---

*by [Rayane EL YASTI](https://github.com/blissio) · actively maintained*
