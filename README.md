# 🖥️ Homelab Infrastructure (`probook`)

![Debian](https://img.shields.io/badge/OS-Debian_13-A81D33?style=flat-square&logo=debian&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Portainer](https://img.shields.io/badge/Management-Portainer-13BEF9?style=flat-square&logo=portainer&logoColor=white)
![Tailscale](https://img.shields.io/badge/VPN-Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![Nginx](https://img.shields.io/badge/Proxy-Nginx_Proxy_Manager-F15833?style=flat-square&logo=nginxproxymanager&logoColor=white)
![Pi-hole](https://img.shields.io/badge/DNS-Pi--hole-96060C?style=flat-square&logo=pihole&logoColor=white)

A self-hosted home server infrastructure built by repurposing an **HP ProBook 450 G4** into a low-power, 24/7 headless Linux server (`probook`). Designed to replace commercial cloud dependencies with self-hosted storage, media streaming, automated photo backups, network-wide DNS filtering, and zero-trust remote access.

---

## 📌 Project Overview

Instead of letting older hardware sit idle, I repurposed this laptop into a silent, power-efficient central node for my two-story home network. Every service runs inside isolated Docker containers managed via **Portainer** and **Docker Compose**, backed by a unified wired Ethernet backhaul.

**Goals:**
* **Data Sovereignty:** Keep photos, documents, Git repositories, and media local.
* **Low Power & Silent:** Target ~6–12W idle draw with passive/low-RPM thermals.
* **Zero-Trust Access:** No open WAN ports; all remote traffic goes through Tailscale.
* **Reproducible Setup:** Sanitized Infrastructure-as-Code (`docker-compose.yml` + `.env.example`).

---

## ⚙️ Hardware Specifications

| Component | Specification | Notes |
| :--- | :--- | :--- |
| **Host Machine** | HP ProBook 450 G4 (`probook`) | Headless, lid-closed operation |
| **Operating System** | Debian 13 (x86_64) | Minimal install, `systemd`-tuned |
| **CPU** | Intel Core i7-7200U | Intel QuickSync hardware transcoding |
| **Memory** | 8 GB DDR4 | Tuned for low container overhead |
| **Primary Storage** | NVMe SSD | OS, Docker engine, and active container volumes |
| **Secondary Storage** | SATA Drive | Media library, Immich uploads, and Nextcloud bulk data |
| **Built-in UPS** | Internal Laptop Battery | Prevents abrupt shutdowns during brief power flickers |
| **Network Interface** | Gigabit Ethernet | Static IP `192.168.0.111` |

---

## 🌐 Network Architecture

The home network was migrated from a double-NAT layout to a flat `192.168.0.0/24` subnet with wired Ethernet backhaul across floors:

```text
Internet
   │
   ▼
Main Router (192.168.0.1)
   │
   ▼
TP-Link 8-Port Gigabit Switch
   ├──► Secondary Access Points (Wired Ethernet Backhaul)
   └──► probook (Debian 13 | 192.168.0.111)
           ├── Nginx Proxy Manager (SSL & Local Routing)
           ├── Pi-hole (Local DNS & Ad-blocking)
           ├── Tailscale (Zero-Trust SSH & Remote Access)
           └── Docker Stacks (Media, Cloud, Monitoring)
```

* **Local DNS & Routing:** Pi-hole handles network-wide ad/tracker blocking and custom local DNS records. Nginx Proxy Manager terminates SSL and maps friendly local subdomains to internal container ports.
* **Remote Access:** Tailscale WireGuard mesh VPN provides encrypted SSH and service access from outside the LAN with zero port-forwarding.

---

## 📦 Deployed Stacks

All services are deployed via Docker Compose and managed through Portainer:

| Category | Service | Purpose |
| :--- | :--- | :--- |
| **Networking & Security** | **Pi-hole** | Network-wide DNS sinkhole, ad-blocking, and local DNS records |
| | **Nginx Proxy Manager** | Internal reverse proxy routing and SSL termination |
| | **Tailscale** | Encrypted mesh VPN for secure remote access & SSH |
| **Management & Monitoring** | **Portainer** | Web UI for container lifecycle and stack management |
| | **Homepage** | Unified service dashboard |
| | **Monitoring & Observability** | Host/container metrics and uptime tracking |
| **Cloud & Backups** | **Immich** | Self-hosted photo/video backup with ML search & tagging |
| | **Nextcloud** | Private file sync, calendars, and contacts |
| | **Samba & Gitea** | Local SMB file shares and private Git forge |
| **Media** | **Jellyfin** | Media streaming with Intel QuickSync hardware transcoding |
| | **Kavita** | Self-hosted reading server for books, manga, and comics |
| | **Bazarr** | Automated subtitle management |

---

## 🛠️ Engineering Challenges & Solutions

* **Headless Lid Management:** Configured `systemd-logind` (`HandleLidSwitch=ignore`) so the server stays online 24/7 with the lid shut.
* **Display Backlight Power-Down:** Used ACPI scripts to power off the internal panel when closed, extending lifespan and reducing idle power draw.
* **Thermal & Power Tuning:** Applied CPU scaling governors (`powersave`/`schedutil`) to keep thermals quiet and idle power draw around ~6–12W.
* **Flat Network Migration:** Eliminated double-NAT across a two-story home by migrating `probook` from `192.168.1.111` to `192.168.0.111` behind a unified Gigabit switch backhaul, updating Nginx proxy hosts, Pi-hole DNS records, and Tailscale SSH access.

---

## 🔒 Security Posture

* **No Exposed Ports:** Zero services are port-forwarded on the main router.
* **Key-Based SSH:** Password authentication disabled; SSH access restricted to local LAN and Tailscale.
* **Container Isolation:** Services communicate over internal Docker bridge networks where possible rather than exposing raw host ports.
* **Sanitized Repository:** All `.env` files, database volumes, certificates, and tokens are excluded via `.gitignore`.

---

---

## 📸 Screenshots

### Homepage Dashboard
![Homepage Dashboard](docs/screenshots/homepage-dashboard.png)

### Portainer Stacks
![Portainer Stacks](docs/screenshots/portainer-stacks.png)

### Grafana Observability (Node Exporter)
![Grafana Metrics](docs/screenshots/grafana-metrics.png)

## 🚀 Quick Start (Deploying a Stack)

```bash
# 1. Clone the repository
git clone [https://github.com/rdn91/homelab-infrastructure.git](https://github.com/rdn91/homelab-infrastructure.git)
cd homelab-infrastructure

# 2. Copy the environment template and fill in your values
cp .env.example .env

# 3. Deploy a stack (example: Pi-hole)
docker compose -f stacks/pihole/docker-compose.yml --env-file .env up -d
```

---

## 📂 Repository Structure

> *Note: Compose files and environment templates in this repository are sanitized. No real credentials, API keys, or personal data are committed.*

```text
homelab-infrastructure/
├── README.md                  # Project overview, architecture, and stack list
├── .env.example               # Template for required environment variables
├── .gitignore                 # Blocks real secrets, volumes, and DB files
├── docs/
│   ├── network-topology.md    # IP scheme, switch/AP layout, and Tailscale notes
│   ├── hardware-tuning.md     # systemd-logind, ACPI, and CPU governor guides
│   └── screenshots/           # Dashboard and monitoring screenshots
└── stacks/                    # Sanitized docker-compose.yml files per service
```

---

## 🗺️ Roadmap

* [ ] Automate scheduled Docker volume & PostgreSQL backups to off-box storage
* [ ] Add dashboard and Portainer screenshots to `docs/screenshots/`
* [ ] Set up automated uptime alerts via Discord/Telegram webhooks
* [ ] Document disaster-recovery / rebuild steps from scratch
