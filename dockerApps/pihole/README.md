# Pi-hole DNS Sinkhole

## Overview

Pi-hole is a network-level DNS sinkhole that blocks advertisements and malicious domains before they ever reach a device on the network. Rather than blocking ads at the browser level, Pi-hole intercepts DNS queries and drops requests to known ad-serving and tracking domains.

This instance runs as a Docker container on Ubuntu Server and serves as the primary DNS resolver for the home network.

---

## Why I Run This

- Block malicious domains and known ad-serving infrastructure at the DNS layer
- Gain visibility into all DNS traffic on the network — useful for spotting unusual or suspicious lookups
- Hands-on experience with DNS infrastructure and network-level traffic filtering
- Reduces attack surface by blocking known C2 (command and control) domains via community blocklists

---

## Stack

| Component | Detail |
|-----------|--------|
| Host OS | Ubuntu Server |
| Deployment | Docker / Docker Compose |
| DNS Port | `53` (UDP/TCP) |
| Web UI Port | `80` (HTTP) |
| Data Path | `/homelab/dockerApps/pihole` |

---

## Directory Structure

```
pihole/
├── docker-compose.yml
├── etc-pihole/      # Pi-hole config and database
└── etc-dnsmasq.d/  # dnsmasq config overrides
```

---

## Docker Compose

```yaml
  GNU nano 7.2                                                                          docker-compose.yml                                                                                   
# More info at https://github.com/pi-hole/docker-pi-hole/ and https://docs.pi-hole.net/
services:
  pihole:
    container_name: pihole
    image: pihole/pihole:latest
    ports:
      # DNS Ports
      - "53:53/tcp"
      - "53:53/udp"
      # Default HTTP Port
      - "80:80/tcp"
      # Default HTTPs Port. FTL will generate a self-signed certificate
      - "443:443/tcp"
      # Uncomment the line below if you are using Pi-hole as your DHCP server
      #- "67:67/udp"
      # Uncomment the line below if you are using Pi-hole as your NTP server
      #- "123:123/udp"
    environment:
      # Set the appropriate timezone for your location (https://en.wikipedia.org/wiki/List_of_tz_database_time_zones), e.g:
      TZ: 'America/Chicago'
      # Set a password to access the web interface. Not setting one will result in a random password being assigned
      FTLCONF_webserver_api_password: 'XXXX'
      # If using Docker's default `bridge` network setting the dns listening mode should be set to 'ALL'
      FTLCONF_dns_listeningMode: 'ALL'
    # Volumes store your data between container upgrades
    volumes:
      # For persisting Pi-hole's databases and common configuration file
      - './etc-pihole:/etc/pihole'
      # Uncomment the below if you have custom dnsmasq config files that you want to persist. Not needed for most starting fresh with Pi-hole v6. If you're upgrading from v5 you and have u>
      #- './etc-dnsmasq.d:/etc/dnsmasq.d'
    cap_add:
      # See https://docs.pi-hole.net/docker/#note-on-capabilities
      # Required if you are using Pi-hole as your DHCP server, else not needed
      - NET_ADMIN
      # Required if you are using Pi-hole as your NTP client to be able to set the host's system time
      - SYS_TIME
      # Optional, if Pi-hole should get some more processing time
      - SYS_NICE
    restart: unless-stopped

```


---

## Setup Steps

1. Create the directory structure above
2. Create a `.env` file for secrets and reference it in compose:
   ```bash
   echo "WEBPASSWORD=yourpassword" > .env
   ```
3. Update `docker-compose.yml` with your timezone and upstream DNS
4. Start the container:
   ```bash
   docker compose up -d
   ```
5. Set your router's DNS server to the Ubuntu Server's IP address
6. Access the admin dashboard at `http://<server-ip>/admin`

---

## Blocklists

Pi-hole ships with a default blocklist. Additional lists I've added:

| List | Source | Purpose |
|------|--------|---------|
| Default | StevenBlack/hosts | Ads & tracking |
| _Add your lists here_ | | |

Recommended security-focused lists:
- [Hagezi DNS Blocklists](https://github.com/hagezi/dns-blocklists) — Malware, phishing, tracking
- [OISD](https://oisd.nl/) — General purpose, well-maintained

---

## Hardening & Configuration

- [ ] Admin UI not exposed to the internet (local network only)
- [ ] Strong web password set via environment variable, not hardcoded
- [ ] `.env` file added to `.gitignore`
- [ ] UFW firewall allows port 53 only from local subnet
- [ ] DNS-over-HTTPS (DoH) or DNS-over-TLS (DoT) configured for upstream queries

---

## Lessons Learned


- Port 53 conflict with `systemd-resolved` on Ubuntu — resolved by disabling the stub listener in `/etc/systemd/resolved.conf`
- Some devices ignored router-pushed DNS — manually set DNS on those devices to point to Pi-hole

---

## Resources

- [Pi-hole Official Docs](https://docs.pi-hole.net/)
- [Pi-hole Docker Hub](https://hub.docker.com/r/pihole/pihole)
- [Hagezi Blocklists](https://github.com/hagezi/dns-blocklists)
