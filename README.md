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
