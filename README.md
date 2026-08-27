# 🖥️ HP ProBook 450 G4 Home Server

A personal infrastructure project turning an older HP ProBook 450 G4 laptop into a dedicated, low-power, 24/7 headless home server to replace commercial cloud dependencies.

---

## 📌 Project Overview
Instead of letting older hardware sit idle, I repurposed this laptop into a central homelab server. It handles our local network storage, automated photo management, media streaming, network-wide ad-blocking, and remote access—all while drawing minimal power and running silently.

---

## ⚙️ Hardware Specs & Architecture
* **Machine:** HP ProBook 450 G4[cite: 1]
* **CPU:** Intel Core i7-7200 
* **RAM:** 8GB DDR4 
* **Storage:** Dual-drive setup (NVMe SSD for OS/Docker volumes + SATA SSD/HDD for media & bulk storage)[cite: 1]
* **Network:** Gigabit Ethernet (Static IP)[cite: 1]
* **Built-in UPS:** Used the laptop's internal battery as a built-in battery backup, preventing abrupt shutdowns during brief power flickers.

---

## 📦 What Was Built & Deployed
The entire application layer is containerized using **Docker** and managed via **Docker Compose**:

* **Immich:** Automated, self-hosted photo & video backup with machine learning search/tagging (Google Photos alternative)[cite: 1].
* **Nextcloud:** Private cloud storage for multi-device document syncing, calendars, and contacts[cite: 1].
* **Jellyfin:** Home media server with hardware-accelerated video transcoding via Intel QuickSync[cite: 1].
* **Pi-hole:** Network-wide DNS sinkhole for blocking ads and telemetry trackers across all household devices[cite: 1].
* **Portainer:** Lightweight web UI for monitoring and managing container lifecycles[cite: 1].
* **Nginx Reverse Proxy:** Internal domain routing and SSL termination for clean, secure local URLs[cite: 1].
* **Tailscale:** Encrypted WireGuard-based mesh VPN providing secure remote access to all services without exposing vulnerable open ports to the public internet[cite: 1].
* **Samba & Gitea:** Local high-speed SMB file shares and a private, lightweight Git forge for local code repositories[cite: 1].

---

## 🛠️ The Journey & Challenges Overcome
Repurposing a commercial laptop into a server presented several hardware-level challenges:
* **Headless Lid Management:** Laptop firmware defaults to sleep mode when the lid is closed. I reconfigured `systemd-logind` to ignore lid-switch ACPI events so it stays active 24/7 with the screen shut.
* **Thermal & Power Tuning:** Applied CPU governors (`powersave`/`schedutil`) and power profiles to prevent unnecessary heat buildup and keep idle power draw low (~6–12W).
* **Display Power-Down:** Ensured the internal display backlight was completely powered off via ACPI scripts when closed to extend screen lifespan and reduce power waste.
* **Network Stability:** Bound the host to a static Ethernet interface and isolated service communication via internal Docker bridge networks.

---

## 💡 What I Learned
* **Linux Systems Administration:** Deepened hands-on experience with systemd service management, ACPI power event handling, kernel governor tuning, and headless server hardening.
* **Container Orchestration:** Gained practical skills organizing multi-container microservices (like Immich's server, Redis, and vector database stack) with persistent storage and environment isolation.
* **Networking & Security:** Implemented reverse proxy routing, local DNS sinkholing, and zero-trust mesh networking via Tailscale.
* **Sustainable Computing:** Learned how to extract high-utility computing power from existing consumer electronics rather than purchasing dedicated server hardware.
