# Configuring Air Player

## Purpose

This page covers the final steps to configure your Air Player appliance: packaging your files, transferring them to the Raspberry Pi, and running the setup script.

**Prerequisites:**
- ✅ SD card imaged and Pi has booted – [[Getting Started – Imaging the Raspberry Pi]]
- ✅ SSH keys generated and working – [[Generating SSH Keys]]
- ✅ Configuration file edited – [[Setup Properties]]
- ✅ Air Player Linux ARM-64 zip file obtained from [Sim Innovations](https://www.siminnovations.com/)
  - **Important:** Rename the downloaded file to `AirPlayer.zip` (regardless of original name)
  - Example: `Air Player 5.1 Home use.zip` → `AirPlayer.zip`
  - This allows seamless updates regardless of version

---

## Step 1 – Download Files from GitHub

If you haven't already obtained the setup files, download them from the GitHub repository:

### Option A: Download as Zip (Easiest)

1. Go to the [GitHub repository](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance)
2. Click the green **"Code"** button
3. Select **"Download ZIP"**
4. Extract the zip file to a folder on your computer
5. Navigate to the extracted folder

You'll need these two files from the repository:
- `setup.sh` - The installation script
- `setup.properties` - The configuration template

### Option B: Clone with Git

If you have Git installed:

```bash
# Clone the repository
git clone https://github.com/grahamjhorne/RPi-AirPlayer-Appliance.git

# Navigate to the folder
cd RPi-AirPlayer-Appliance
```

### Verify You Have the Files

```bash
# On Windows (PowerShell or Command Prompt)
dir

# On macOS/Linux
ls -l

# You should see:
# setup.sh
# setup.properties
# (and other documentation files)
```

---

## Step 2 – Package Your Files

**Important:** First, rename your Air Player zip file to `AirPlayer.zip`

```bash
# On your computer - rename the Air Player file
# Example: if you downloaded "Air Player 5.1 Home use.zip"
mv "Air Player 5.1 Home use.zip" AirPlayer.zip

# Or if you downloaded "Air Player 5.0 Linux ARM-64.zip"
mv "Air Player 5.0 Linux ARM-64.zip" AirPlayer.zip
```

**Why rename?** The setup script always looks for `AirPlayer.zip`. This allows you to upgrade Air Player versions without editing setup.properties.

Now create a zip file containing the three required files:

```bash
# On your computer
cd /path/to/your/files

# Create installation package
zip airplayer-setup.zip setup.sh setup.properties AirPlayer.zip

# Verify contents
unzip -l airplayer-setup.zip
```

You should see all three files:
```
  Length      Date    Name
---------  ---------- -----
    31744  2024-11-23 setup.sh
     1638  2024-11-23 setup.properties
 12345678  2024-11-23 AirPlayer.zip
```

*Note: Your AirPlayer.zip file size will vary by version*
```

---

## Step 3 – Copy Files to Raspberry Pi

Transfer the package to your Pi using SCP:

```bash
# For fresh installation, use the DHCP IP shown during first boot
scp airplayer-setup.zip airman@192.168.1.150:.

# For configuration updates, use your configured static IP
scp airplayer-setup.zip airman@192.168.5.198:.
```

Replace the IP address with your Pi's actual address.

---

## Step 4 – Connect and Extract

```bash
# Connect via SSH
ssh airman@192.168.1.150

# Extract files
unzip airplayer-setup.zip

# Make script executable
chmod +x setup.sh
```

---

## Step 5 – Run Configuration

### For Remote Installation (Recommended)

Use `screen` or `tmux` to ensure the installation completes even if SSH disconnects:

```bash
# Start a persistent session
screen -S airplayer

# Run the setup script
./setup.sh

# If disconnected, reconnect and reattach:
# ssh airman@<IP>
# screen -r airplayer
```

### For Console Installation (Most Reliable)

If you have a keyboard and monitor connected directly to the Pi, simply run:

```bash
./setup.sh
```

### Command Options

The setup script supports three modes:

```bash
# Normal mode – apply changes as needed (recommended)
./setup.sh

# Dry-run mode – preview what would change without making modifications
./setup.sh --dry-run

# Force mode – rebuild everything even if already configured
./setup.sh --force
```

**Dry-run is useful when:**
- You've edited setup.properties and want to see what will change
- You're updating an existing system
- You want to verify configuration before applying

---

## What Happens During Setup

The script performs 10 configuration steps:

1. **Network Configuration** – Static IP (applies on reboot)
2. **SSH Hardening** – Key-only authentication
3. **System Packages** – Install dependencies and graphics drivers
4. **Auto-Login** – Configure automatic user login
5. **X11 Configuration** – Display server setup
6. **Boot Configuration** – GPU memory, disable WiFi/Bluetooth
7. **Air Player Installation** – Extract and configure Air Player
8. **Display Configuration** – Generate xrandr layout from properties
9. **System Hardening** – Firewall, logging, service management
10. **Finalization** – Prepare for reboot

**Time:** 
- Fresh installation: ~10 minutes
- Configuration update: <1 minute

---

## Step 6 – Reboot

When the script completes, it will prompt:

```
Press Enter to reboot now, or Ctrl+C to reboot later...
```

Press **Enter** to reboot.

**What happens during reboot:**
- Network switches to your static IP (fresh installs only)
- X11 starts automatically
- Air Player launches and detects configured displays

**Wait 2-3 minutes** for full boot.

---

## Step 7 – Verify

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
- ✅ Displays detected by xrandr
- ✅ Single `./AirPlayer` process running
- ✅ Static IP configured
- ✅ Firewall status: active
- ✅ Throttling: 0x0 (no issues)

---

## Configuration Updates (Version 1.1)

To update configuration on a running system **without reimaging:**

```bash
# SSH to your appliance
ssh airman@192.168.5.198

# Edit configuration
nano setup.properties

# Preview changes (optional)
./setup.sh --dry-run

# Apply changes
./setup.sh

# Reboot if prompted
sudo reboot
```

**Preserves:**
- Air Player license
- System state
- Configuration history

**Update time:** <1 minute + reboot if needed

### Upgrading Air Player

To upgrade Air Player to a new version **without reimaging:**

```bash
# On your computer - download new version from Sim Innovations
# Rename it to AirPlayer.zip (overwriting old version)
mv "Air Player 5.2 Home use.zip" AirPlayer.zip

# Copy to your appliance (replaces old version)
scp AirPlayer.zip airman@192.168.5.198:.

# SSH to appliance
ssh airman@192.168.5.198

# Run setup to extract new version
./setup.sh

# Reboot to load new Air Player
sudo reboot
```

**Result:** Air Player upgraded, license preserved, configuration unchanged

See [[Setup Properties]] for complete configuration reference.

---

## Troubleshooting

### Can't Connect After Reboot

**Using wrong IP?**
- Fresh install: Use the static IP from your `setup.properties` (e.g., 192.168.5.198)
- The DHCP IP from first boot is no longer valid

**Network not ready?**
- Wait 2-3 minutes for full boot
- Verify Pi is connected via Ethernet
- Try: `ping 192.168.5.198`

### Installation Failed or Stopped

**SSH disconnected?**
- If using `screen`, reconnect with: `screen -r airplayer`
- If using `tmux`, reconnect with: `tmux attach -t airplayer`

**Want to start over?**
```bash
# Force clean rebuild
./setup.sh --force

# Or reimage SD card for guaranteed clean state
```

### Display Issues

See [[Setup Properties]] for display configuration reference.

Common fixes:
- Verify display names with `xrandr` (HDMI-1, HDMI-2, DSI-1)
- Check rotation values (normal, left, right, inverted)
- Ensure resolutions match your displays' capabilities

### Under-Voltage Warnings

```bash
vcgencmd get_throttled
# 0x0 = good
# 0x50000 = under-voltage detected
```

**Solution:** Use official Raspberry Pi 27W PSU or equivalent 5V 5A supply

---

## Next Steps

- **[[Setup Properties]]** – Complete configuration property reference
- **[[Designing Your Panel Layout]]** – Plan your instrument arrangement
- **Configure Air Manager** – Connect and set up instruments
- **Fly!** – Start training with your new panel

---

*Part of the [RPi-AirPlayer Appliance](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance/wiki) project – secure, minimal, and open by design.*