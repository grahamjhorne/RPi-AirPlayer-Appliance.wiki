# Configuring Air Player

## Purpose

This page covers the final steps to configure your Air Player appliance: packaging your files, transferring them to the Raspberry Pi, and running the setup script.

**Prerequisites:**
- [[Getting Started SSH keys generated and working Configuration file edited Air Player Linux ARM-64 zip file obtained from [Sim Innovations](https://www.siminnovations.com/) (e.g., `Air Player 5.0 Linux ARM-64.zip`, `Air Player 5.1 Linux ARM-64.zip`)
 - Note: Replace `5.x` with your actual version (e.g., `5.0`, `5.1`, `5.2`)

---

## Step 1 Package Your Files

Create a zip file containing the three required files:

```bash
# On your computer
cd /path/to/your/files

# Create installation package (replace 5.x with your actual version: 5.0, 5.1, etc.)
zip airplayer-setup.zip setup.sh setup.properties "Air Player 5.x Linux ARM-64.zip"

# Verify contents
unzip -l airplayer-setup.zip
```

You should see all three files:
```
 Length      Date    Name
---------  ---------- -----
   31744  2024-11-23 setup.sh
    1638  2024-11-23 setup.properties
12345678  2024-11-23 Air Player 5.1 Linux ARM-64.zip
```

*Note: Your zip filename will match the specific version you downloaded (5.0, 5.1, 5.2, etc.)*
```

---

## Step 3 Connect and Extract

```bash
# Connect via SSH
ssh airman@192.168.1.150

# Extract files
unzip airplayer-setup.zip

# Make script executable
chmod +x setup.sh
```

---

## Step 5 apply changes as needed (recommended)
./setup.sh

# Dry-run mode rebuild everything even if already configured
./setup.sh --force
```

**Dry-run is useful when:**
- You've edited setup.properties and want to see what will change
- You're updating an existing system
- You want to verify configuration before applying

---

## What Happens During Setup

The script performs 10 configuration steps:

1. **Network Configuration** Key-only authentication
3. **System Packages** Configure automatic user login
5. **X11 Configuration** GPU memory, disable WiFi/Bluetooth
7. **Air Player Installation** Generate xrandr layout from properties
9. **System Hardening** Prepare for reboot

**Time:** 
- Fresh installation: ~10 minutes
- Configuration update: <1 minute

---

## Step 6 Verify

Reconnect via SSH using your static IP:

```bash
ssh airman@192.168.5.198
```

Quick verification commands:

```bash
# Check displays are configured
export DISPLAY=:0
xrandr --listmonitors

# Check Air Player is running
ps aux | grep AirPlayer

# Check network is static
ip addr show eth0

# Check firewall is active
sudo ufw status

# Check for power issues
vcgencmd get_throttled
```

Expected results:
- Single `./AirPlayer` process running
- Firewall status: active
- Complete configuration property reference
- **[[Designing Your Panel Layout]]** Connect and set up instruments
- **Fly!** secure, minimal, and open by design.*