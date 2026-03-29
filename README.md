# Homelab

A self-hosted homelab running on Ubuntu Server, built to develop hands-on experience with Linux system administration, containerized application deployment, network security, and infrastructure management.

All services run as Docker containers and are isolated from the public internet behind a WireGuard VPN.

---

## Services

All services are only reachable after connecting to the WireGuard VPN. DNS for all VPN clients is routed through Pi-hole for network-level filtering.

| Service | Purpose | Docs |
|---------|---------|------|
| [WireGuard](./dockerApps/wireguard/) | VPN server — secure remote access to all homelab services | [README](./dockerApps/wireguard/README.md) |
| [Pi-hole](./dockerApps/pihole/) | DNS sinkhole — network-wide ad and malicious domain blocking | [README](./dockerApps/pihole/README.md) |
| [Jellyfin](./dockerApps/jellyfin/) | Self-hosted media server | [README](./dockerApps/jellyfin/README.md) |

---

## Infrastructure

| Component | Detail |
|-----------|--------|
| Host OS | Ubuntu Server |
| Deployment | Docker / Docker Compose |
| VPN | WireGuard |
| DNS | Pi-hole (router-level, applied to all network devices) |
| Firewall | UFW — only port 51820/udp exposed publicly |

---

## Security Posture

- **No services exposed to the internet** — WireGuard is the only open port
- **Network-level DNS filtering** — Pi-hole blocks malicious and ad-serving domains for all devices via router DNS configuration
- **UFW firewall** configured with a default-deny inbound policy
- **Containerized workloads** — each service isolated in its own Docker container
- **No secrets committed to Git** — runtime config directories and `.env` files are gitignored

---

## Skills Demonstrated

- Linux system administration (Ubuntu Server)
- Docker and Docker Compose
- VPN setup and network tunneling (WireGuard)
- DNS infrastructure and network-level filtering (Pi-hole)
- Firewall configuration (UFW)
- Network architecture and service isolation
- Infrastructure documentation

---

## Roadmap

Planned additions to expand the security monitoring capabilities of the lab:

- [ ] **Wazuh** — SIEM/XDR for centralized log collection and alerting
- [ ] **Suricata** — Network intrusion detection system (IDS)
- [ ] **Fail2ban** — Automated IP banning for brute-force attempts
- [ ] **Portainer** — Docker container management UI

---

## About

This homelab serves as a hands-on learning environment for cybersecurity and infrastructure concepts.
