# Raspberry Pi Appliance — Overview

## Purpose
This project provides a **secure, reproducible, headless Raspberry Pi appliance** that runs an Air-Player (AirPlay receiver) reliably and safely for flight-sim setups and other small-scale audio streaming needs — with **no Linux experience or keyboard required**.

Most flight-sim enthusiasts are focused on Windows/Microsoft ecosystems and often lack Unix skills. That creates a security problem: inexperienced users deploy cheap Raspberry Pis and unintentionally create footholds for attackers. This project solves that by giving a simple, locked-down image + automated first-boot setup that implements sensible defaults and reduces attack surface.

---

## Goals
- **Security first.** Minimal, well-documented attack surface; defensive defaults so devices aren’t “lurk­ing places” for bad actors.
- **Zero CLI requirement for users.** Imaging + one-time minimal setup; after that the appliance runs headless and self-manages.
- **Reproducible and fast.** Small, performant image for a typical Pi 3/4/Zero2W class device.
- **Open and auditable.** All scripts and configuration are open source so operators can inspect and modify.
- **Designed for people who *don’t* want to learn Linux.** Simple steps and clear verification.

---

## Outcome (what success looks like)
A user can:
1. Write the provided image (or run the included setup script) to a micro-SD card.
2. Boot the Pi, connect it to their network, and let the automated provisioning run.
3. Have a headless, up-to-date Pi that:
   - Runs an AirPlay receiver (Air Player) and advertises itself for streaming.
   - Has SSH available only by key (password authentication disabled).
   - Has the default account removed/disabled or replaced with a unique admin user.
   - Runs a minimal firewall and basic intrusion mitigations (updates/unattended upgrades, fail2ban).
   - Logs are forwarded / available for inspection (optional).
4. Never needs a keyboard attached for routine operation.

---

## Quick Principles (design philosophy)
- **Reduce exposure:** fewer services listening, only those required (AirPlay + mDNS + management).
- **Secret hygiene:** no passwords in images; keys only for administration; rotate and revoke easily.
- **Least privilege:** services run as non-root where possible.
- **Automate safe defaults:** automated updates for security patches; safe ssh/firewall defaults.
- **Transparent & extendable:** everything in the repo is a small, auditable script/config — not a black box.

---

## Target hardware & stack (recommended)
- **Hardware:** Raspberry Pi 3 / 3B+ / 4 / Zero 2 W (4 recommended for best performance)  
- **Storage:** 16–32 GB micro-SD (industrial / high endurance recommended)  
- **Power:** Official Pi PSU or equivalent stable supply  
- **OS base:** Raspberry Pi OS (lite) or a minimal Debian derivative built for Pi  
- **Key packages (examples):** shairport-sync (or equivalent AirPlay receiver), avahi-daemon (mDNS), sshd, ufw, fail2ban, unattended-upgrades  
- **Networking:** wired preferred (more secure and reliable); Wi-Fi supported if necessary

---

## Quick Start (user workflow)
1. **Download** the latest release image from this repo (or clone and run the provided `build-image.sh`).
2. **Write** the image to the SD card with Raspberry Pi Imager or balenaEtcher (GUI recommended for novices).  
   *Advanced (power users):* `dd if=image.img of=/dev/sdX bs=4M conv=fsync` — be careful; `dd` will overwrite the target device.
3. **Place** the SD card into the Pi and power it up on the same network as your controller device.
4. **Find** the device on the network:
   - Use your router admin or `nmap`/network scanner, or `hostname.local` via mDNS (e.g., `raspberrypi.local`) if your network supports it.
5. **Provisioning** runs automatically on first boot:
   - Creates an admin account (you’ll be prompted to register the admin SSH public key if you used the GUI provisioning tool).
   - Performs OS updates.
   - Installs and configures the AirPlay service and mDNS advertising.
   - Applies firewall and SSH hardening.
6. **Stream**: open your AirPlay-capable client and select the new device.

---

## First-boot & admin (what we automate)
On first boot the device will:
- Replace or disable the default `pi` user and create a unique admin user (or accept a provided SSH public key).
- `apt update` + `apt upgrade` (security packages).
- Install and configure:
  - AirPlay receiver (runs under its own non-root user).
  - Avahi for service discovery.
  - `ufw` with minimal rules (SSH key only; necessary local services).
  - `fail2ban` to mitigate brute force attempts.
  - `unattended-upgrades` to auto-install security fixes.
- Optionally register the device into a management/monitoring workflow (if enabled).

---

## Security checklist (what the image enforces)
- [x] SSH password authentication disabled; only key-based logins allowed.  
- [x] Default user removed/locked.  
- [x] Automatic security updates enabled.  
- [x] Minimal services installed; unused services removed.  
- [x] Local firewall policy (deny incoming unless explicit).  
- [x] Fail2ban installed and active for SSH and any exposed services.  
- [x] Logs retained locally and optionally forwarded (configurable).  
- [x] Clear instructions for rotating / removing admin keys.  
- [x] Clear instructions for rebuilding from source (no black-box images).

---

## Example hardening commands (what the setup script does)
> These are examples of what the provisioning script implements. They are safe to paste into docs for advanced readers but the end user will not need to run them manually.

```bash
# Example: create admin user, add to sudoers
sudo adduser --disabled-password --gecos "" rpiadmin
sudo usermod -aG sudo rpiadmin
# Lock default 'pi' user
sudo passwd -l pi

# Example: enable unattended upgrades and update system
sudo apt update && sudo apt upgrade -y
sudo apt install -y unattended-upgrades fail2ban ufw avahi-daemon shairport-sync

# Example: minimal UFW rules
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
# enable UFW
sudo ufw --force enable

# Example: sshd hardening (in /etc/ssh/sshd_config)
# PermitRootLogin no
# PasswordAuthentication no
# ChallengeResponseAuthentication no
# UsePAM yes
# AllowUsers rpiadmin

