# 🖥️ Homelab Infrastructure (`probook`)

![Debian](https://img.shields.io/badge/OS-Debian_13-A81D33?style=flat-square&logo=debian&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Tailscale](https://img.shields.io/badge/VPN-Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white)
![Nginx](https://img.shields.io/badge/Proxy-Nginx_Proxy_Manager-F15833?style=flat-square&logo=nginxproxymanager&logoColor=white)
![Pi-hole](https://img.shields.io/badge/DNS-Pi--hole-96060C?style=flat-square&logo=pihole&logoColor=white)

A self-hosted home server infrastructure built by repurposing an **HP ProBook 450 G4** into a low-power, 24/7 headless Linux server (`probook`). Designed to replace commercial cloud dependencies with self-hosted storage, media streaming, automated photo backups, network-wide DNS filtering, and zero-trust remote access.

---

## 📌 Project Overview

Instead of letting older hardware sit idle, I turned this laptop into a silent, power-efficient central node for my two-story home network. Every service runs inside isolated Docker containers managed via **Portainer** and **Docker Compose**, backed by a unified wired Ethernet backhaul.

---

## ⚙️ Hardware & Network Architecture

| Component | Specification |
| :--- | :--- |
| **Host Machine** | HP ProBook 450 G4 (`probook`) |
| **OS** | Debian 13 (headless, `systemd`-tuned) |
| **CPU** | Intel Core i7-7200U (QuickSync enabled) |
| **RAM** | 8 GB DDR4 |
| **Storage** | Dual-drive: NVMe SSD (OS & Docker volumes) + SATA drive (media & bulk storage) |
| **Built-in UPS** | Internal laptop battery protects against brief power flickers |
| **Network** | Gigabit Ethernet backhaul via 8-port TP-Link switch (`192.168.0.111` static) |
| **Remote Access** | Tailscale WireGuard mesh VPN (no open WAN ports) |

```text
Internet
   │
   ▼
Main Router (192.168.0.1)
   │
   ▼
TP-Link 8-Port Gigabit Switch
   ├──► Secondary APs (Wired Ethernet Backhaul)
   └──► probook (Debian 13 | 192.168.0.111)
           ├── Nginx Proxy Manager (SSL & Local Routing)
           ├── Pi-hole (Local DNS & Ad-blocking)
           ├── Tailscale (Zero-Trust SSH & Remote Access)
           └── Docker Stacks (Media, Cloud, Monitoring)
📦 Deployed StacksAll services are deployed via Docker Compose and managed through Portainer:CategoryServicePurposeNetworking & SecurityPi-holeNetwork-wide DNS sinkhole, ad-blocking, and local DNS recordsNginx Proxy ManagerInternal reverse proxy routing and SSL terminationTailscaleEncrypted mesh VPN for secure remote access & SSHManagement & MonitoringPortainerWeb UI for container lifecycle and stack managementHomepageUnified service dashboardMonitoring & ObservabilityHost/container metrics and uptime trackingCloud & BackupsImmichSelf-hosted photo/video backup with ML search & taggingNextcloudPrivate file sync, calendars, and contactsSamba & GiteaLocal SMB file shares and private Git forgeMediaJellyfinMedia streaming with Intel QuickSync hardware transcodingKavitaSelf-hosted reading server for books, manga, and comicsBazarrAutomated subtitle management🛠️ Engineering Challenges & SolutionsHeadless Lid Management: Configured systemd-logind to ignore lid-switch ACPI events so the server stays online 24/7 with the lid shut.Display Backlight Power-Down: Used ACPI scripts to power off the internal panel when closed, extending lifespan and reducing idle power draw.Thermal & Power Tuning: Applied CPU scaling governors (powersave/schedutil) to keep thermals quiet and idle power draw around ~6–12W.Flat Network Migration: Eliminated double-NAT across a two-story home by migrating probook from 192.168.1.111 to 192.168.0.111 behind a unified Gigabit switch backhaul, updating Nginx proxy hosts, Pi-hole DNS records, and Tailscale SSH access.📂 Repository StructureNote: Compose files and environment templates in this repository are sanitized. No real credentials, API keys, or personal data are committed.stacks/ — Sanitized docker-compose.yml definitions per service stackdocs/ — Network topology, hardware tuning notes, and dashboard screenshots.env.example — Required environment variables template
<ElicitationsGroup message="If you'd like to build out the rest of the repo files right now:">
  <Elicitation label="Generate sanitized stacks" query="Generate the sanitized docker-compose.yml folder structure and .env.example for my homelab repo."/>
  <Elicitation label="Write hardware tuning doc" query="Write docs/hardware-tuning.md covering systemd-logind lid ignore, ACPI backlight off, and CPU governors."/>
  <Elicitation label="Add .gitignore template" query="Give me a safe .gitignore file for a public Docker homelab repo so I don't leak secrets."/>
</ElicitationsGroup>
