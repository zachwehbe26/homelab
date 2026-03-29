# WireGuard VPN

## Overview

WireGuard is a modern, fast, and secure VPN protocol built into the Linux kernel. This instance acts as a VPN server, allowing secure remote access to the homelab from any device or network without exposing services directly to the internet.

All homelab services (Jellyfin, Pi-hole, etc) are only accessible through this VPN tunnel — nothing is exposed publicly.

---

## Why I Run This

- Secure remote access to all homelab services without opening ports publicly
- All traffic to internal services is encrypted in transit
- Pi-hole DNS filtering applies to all connected VPN clients
- Hands-on experience with VPN protocols, key-based authentication, tunneling, and network routing
- Demonstrates understanding of network segmentation and the principle of least exposure

---

## Stack

| Component | Detail |
|-----------|--------|
| Host OS | Ubuntu Server |
| Deployment | Docker / Docker Compose |
| Protocol | WireGuard (UDP) |
| Port | `51820` (UDP) |
| Data Path | `/homelab/dockerApps/wireguard` |

---

## How It Works

```
[Remote Device]
      |
      | Encrypted WireGuard tunnel (UDP 51820)
      |
[Ubuntu Server - WireGuard]
      |
      |-- Jellyfin (port 8096)
      |-- Pi-hole  (port 80/53)
      |-- Other internal services
```

Remote devices connect to the server's public IP on port 51820. Once connected, they receive an internal VPN IP and can reach all homelab services as if they were on the local network. DNS is also routed through Pi-hole.

---

## Directory Structure

```
wireguard/
├── docker-compose.yml
├── config/
│   ├── wg0.conf.example
│   └── peer_*/           
└── .gitignore
```


---

## Docker Compose

```yaml
  GNU nano 7.2                                                                          docker-compose.yml                                                                                   
version: "3.8"

services:
  wg-easy:
    image: weejewel/wg-easy
    container_name: wg-easy
    environment:
      - WG_HOST=<PUBLIC IPv4>
      - PASSWORD=obfuscated69
      - WG_DEFAULT_ADDRESS=10.0.0.x
      - WG_DEFAULT_DNS=1.1.1.1
    ports:
      - "51820:51820/udp"
      - "51821:51821/tcp"
    volumes:
      - ./wg-easy:/etc/wireguard
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    sysctls:
      - net.ipv4.ip_forward=1
    restart: unless-stopped

```

---

## Setup Steps

1. Ensure port `51820/udp` is forwarded on your router to the Ubuntu Server
2. Update `docker-compose.yml` with your public IP, timezone, and Pi-hole IP
3. Start the container:
   ```bash
   docker compose up -d
   ```
4. Retrieve generated peer configs:
   ```bash
   docker exec wireguard cat /config/peer_1/peer_1.conf
   # Or use QR code for mobile:
   docker exec wireguard /app/show-peer 1
   ```
5. Import the peer config into a WireGuard client on your device

---

## Hardening & Configuration

- [ ] WireGuard is the only externally exposed port (51820/udp)
- [ ] All other services are firewalled from the public internet
- [ ] UFW configured to allow only port 51820 inbound
- [ ] Separate peer configs generated per device (not shared)
- [ ] DNS for VPN clients routed through Pi-hole
- [ ] Server private key stored only on the server, never committed to Git

---

## Example Server Config (Scrubbed)

```ini
[Interface]
Address = 10.13.13.1/24
ListenPort = 51820
PrivateKey = <SERVER_PRIVATE_KEY>

[Peer]
# Peer 1 - Laptop
PublicKey = <PEER_1_PUBLIC_KEY>
AllowedIPs = 10.13.13.2/32
```

---

## Lessons Learned

- Had to enable IP forwarding on the host: `net.ipv4.ip_forward=1` in `/etc/sysctl.conf`
- Router needed a static DHCP lease for the server so the internal IP doesn't change
- Configured router-level DNS at `192.168.1.1` so all network devices
  automatically use Pi-hole — no per-device configuration needed

---

## Resources

- [WireGuard Official Docs](https://www.wireguard.com/)
- [LinuxServer WireGuard Docker](https://docs.linuxserver.io/images/docker-wireguard/)
- [WireGuard Conceptual Overview](https://www.wireguard.com/papers/wireguard.pdf)
