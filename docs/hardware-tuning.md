# Hardware & Power Tuning (`probook`)

Notes on converting an **HP ProBook 450 G4** (Debian 13) into a 24/7 headless server.

## 1. Ignore Lid Close (`systemd-logind`)
Edit `/etc/systemd/logind.conf`:
```ini
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore

Then apply: sudo systemctl restart systemd-logind
2. Display Backlight Power-Down

ACPI lid event scripts power off the internal display backlight when the lid is closed to extend panel lifespan and cut idle power draw (~6–12W).
3. CPU Scaling Governor

Using powersave / schedutil keeps fan noise and thermals low while allowing bursts for Jellyfin QuickSync transcoding or Immich ML indexing.
4. Built-in UPS

The laptop's internal battery acts as an integrated UPS against brief power flickers.
