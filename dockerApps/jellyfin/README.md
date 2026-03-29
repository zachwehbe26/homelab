# Jellyfin Media Server

## Overview

Jellyfin is a free, open-source media server that allows you to host and stream your personal media library. Running it self-hosted means no subscriptions, no data collection, and full control over your content.

This instance runs as a Docker container on Ubuntu Server as part of a self-hosted homelab.

---

## Why I Run This

- Full ownership of my media without relying on third-party streaming services
- Remote access to my library from any device on any network
- Hands-on experience with containerized application deployment and management

---

## Stack

| Component | Detail |
|-----------|--------|
| Host OS | Ubuntu Server |
| Deployment | Docker / Docker Compose |
| Port | `8096` (HTTP) |
| Data Path | `/homelab/dockerApps/jellyfin` |

---

## Directory Structure

```
jellyfin/
├── docker-compose.yml
├── config/          # Jellyfin configuration files
├── cache/           # Transcoding cache
└── /mnt/drive/media # Media stored in seperate drive
```

---

## Docker Compose

```yaml
version: "3.8"

services:
  jellyfin:
    image: jellyfin/jellyfin
    container_name: jellyfin
    network_mode: "host"
    volumes:
      - ./config:/config
      - ./cache:/cache
      - /mnt/drive/media:/media
    restart: unless-stopped

```

---

## Setup Steps

1. Clone or create the directory structure above
2. Update the `docker-compose.yml` with your actual media path and timezone
3. Start the container:
   ```bash
   docker compose up -d
   ```
4. Access the web UI at `http://<server-ip>:8096`
5. Complete the initial setup wizard to configure your media libraries

---

## Hardening & Configuration

- [ ] Disabled public-facing access (only accessible via WireGuard VPN)
- [ ] Set a strong admin password
- [ ] Configured a non-default admin username
- [ ] Restricted transcoding to reduce server load
- [ ] UFW firewall rule allows port 8096 only from local network

---

## Lessons Learned

- Importance of disabling public-facing access to reduce accessibility from threats
- Challenges of enabling hardware transcoding with NVIDIA drivers
- Administration with a multi-user media server

---

## Resources

- [Jellyfin Official Docs](https://jellyfin.org/docs/)
- [Jellyfin Docker Hub](https://hub.docker.com/r/jellyfin/jellyfin)
