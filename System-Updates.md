# System Updates

## Purpose

This page explains how to safely update your Air Player appliance when you need to install security patches or system upgrades.

**Important:** The appliance is designed to run occasionally (during flight sim sessions), not 24/7. Therefore, automatic updates are **disabled by design**. You manually update the system when needed using the `update.sh` script.

---

## Why Manual Updates?

### Design Philosophy

The Air Player appliance is an **occasional-use device**:
- Powers on when you fly
- Runs for a few hours
- Powers off when finished

**Automatic updates don't make sense** for this use pattern because:
- ❌ Update services would run unnecessarily when powered off
- ❌ Updates could interrupt active flight sessions
- ❌ Increased SD card writes from background update checks
- ❌ Risk of unattended updates breaking functionality
- ✅ Manual updates give you control over timing
- ✅ You can test Air Player after updates before your next session

---

## When to Update

### Recommended Update Schedule

**Before major use:**
- Before a long flight sim session
- After the appliance has been powered off for weeks/months
- When you hear about critical security vulnerabilities

**After Air Player updates:**
- When Sim Innovations releases new Air Player versions
- After making configuration changes

**Periodic maintenance:**
- Every 1-3 months of active use
- Before competition or serious training sessions

**Security updates:**
- When notified of critical Raspberry Pi OS vulnerabilities
- After major Linux kernel updates

---

## The update.sh Script

### What It Does

The `update.sh` script performs safe, validated system updates:

1. **Validates repositories** - Confirms you're updating from official sources
2. **Shows available updates** - Lets you review what will change
3. **Separates security updates** - Highlights critical patches
4. **Performs updates** - Upgrades packages safely
5. **Cleans up** - Removes unnecessary packages and cache
6. **Checks for reboot** - Tells you if restart needed

### Safety Features

- ✅ Repository validation before updates
- ✅ Shows what will be updated before proceeding
- ✅ Requires confirmation at each step
- ✅ Identifies security vs. regular updates
- ✅ Automatic cleanup of unused packages
- ✅ Reboot detection and prompting

---

## How to Update

### Step 1 – Connect to Your Appliance

```bash
# SSH to your Air Player appliance
ssh airman@192.168.5.198
```

### Step 2 – Download update.sh (First Time Only)

If you don't have `update.sh` yet, download it from GitHub:

```bash
# Download update script
wget https://raw.githubusercontent.com/grahamjhorne/RPi-AirPlayer-Appliance/main/update.sh

# Make it executable
chmod +x update.sh
```

### Step 3 – Run the Update Script

```bash
# Run update script
./update.sh
```

### Step 4 – Review and Confirm

The script will show you:

```
╔═══════════════════════════════════════════════════════════════════╗
║     Air Player Appliance - System Update                          ║
║     Safe Manual Updates with Repository Validation                ║
╚═══════════════════════════════════════════════════════════════════╝

[1/5] Validating repository configuration...
Configured repositories:

deb http://deb.debian.org/debian trixie main contrib non-free
deb http://deb.debian.org/debian trixie-security main contrib non-free
deb http://archive.raspberrypi.com/debian/ trixie main

Do repositories look correct? (yes/no):
```

Type `yes` and press Enter.

### Step 5 – Review Available Updates

The script shows what will be updated:

```
[3/5] Checking for available updates...
  → 15 package(s) can be upgraded

Available updates:
firmware-brcm80211/trixie 20230625-1 all [upgradable from: 20230210-1]
raspberrypi-kernel/trixie 1.20231123-1 arm64 [upgradable from: 1.20231020-1]
...

Security updates:
libssl3/trixie-security 3.0.11-1 arm64 [upgradable from: 3.0.10-1]

Review the updates above. Continue? (yes/no):
```

Review the list, then type `yes` to proceed.

### Step 6 – Updates Install

The script installs updates:

```
[4/5] Installing updates...
Reading package lists... Done
Building dependency tree... Done
...
  ✓ Packages upgraded
  ✓ Full upgrade completed

[5/5] Cleaning up...
  ✓ Unnecessary packages removed
  ✓ Package cache cleaned
```

### Step 7 – Reboot if Needed

If a reboot is required:

```
╔═══════════════════════════════════════════════════════════════════╗
║                   Update Complete!                                 ║
╚═══════════════════════════════════════════════════════════════════╝

⚠ REBOOT REQUIRED

Some updates require a reboot to take effect.

Packages requiring reboot:
linux-image-6.1.0-rpi7-arm64
raspberrypi-kernel

Reboot now? (yes/no):
```

**If actively using Air Player:** Type `no`, finish your session, then reboot later with `sudo reboot`

**If not in use:** Type `yes` to reboot immediately

---

## Update Workflow Examples

### Example 1: Quick Security Update

```bash
# Before your flight sim session
ssh airman@192.168.5.198
./update.sh

# Review updates, confirm
# Type "yes" at each prompt
# Reboot if requested

# Verify Air Player works after reboot
# Start your flight session
```

**Time:** 5-10 minutes depending on update size

---

### Example 2: Monthly Maintenance

```bash
# Connect to appliance
ssh airman@192.168.5.198

# Run update
./update.sh

# Review available updates
# Note any Air Player or graphics driver updates

# Proceed with update
# Reboot if needed

# Test Air Player before next session
cd /opt/AirPlayer
./AirPlayer

# Verify displays work correctly
# Check Air Manager connection
```

**Time:** 10-15 minutes with testing

---

### Example 3: No Updates Available

```bash
$ ./update.sh

[1/5] Validating repository configuration...
Do repositories look correct? (yes/no): yes
  ✓ Repository configuration validated

[2/5] Updating package lists...
  ✓ Package lists updated

[3/5] Checking for available updates...
  ✓ System is already up to date!

No updates available. Your system is current.
```

**Time:** <1 minute

---

## What Gets Updated

### Packages Included

The update script updates:
- ✅ Raspberry Pi firmware and kernel
- ✅ Debian security patches
- ✅ System libraries (OpenSSL, glibc, etc.)
- ✅ Graphics drivers (Mesa, X11)
- ✅ Network components
- ✅ SSH and security tools (fail2ban, UFW)
- ✅ Air Player dependencies (if available)

### What Doesn't Update

The script does NOT update:
- ❌ Air Player itself (use the method below for Air Player upgrades)
- ❌ Your configuration files (setup.properties)
- ❌ Your display layout settings
- ❌ Custom configurations

---

## Upgrading Air Player

While `update.sh` handles system packages, Air Player itself is upgraded differently.

### When to Upgrade Air Player

- New version released by [Sim Innovations](https://www.siminnovations.com/)
- Bug fixes for display issues
- New features you want to use
- Compatibility with new Air Manager version

### How to Upgrade Air Player

**Step 1:** Download new version from [Sim Innovations](https://www.siminnovations.com/)

**Step 2:** Rename to `AirPlayer.zip`

```bash
# On your computer
# Example: Downloaded "Air Player 5.2 Pro.zip"
mv "Air Player 5.2 Pro.zip" AirPlayer.zip

# Or if downloaded "Air Player 5.1 Home use.zip"
mv "Air Player 5.1 Home use.zip" AirPlayer.zip
```

**Important:** Always rename to exactly `AirPlayer.zip` - this allows seamless upgrades without editing configuration files.

**Step 3:** Copy to your appliance

```bash
# Replace old version with new
scp AirPlayer.zip airman@192.168.5.198:.
```

**Step 4:** Run setup to extract

```bash
# SSH to appliance
ssh airman@192.168.5.198

# Run setup (extracts new Air Player)
./setup.sh

# Reboot to load new version
sudo reboot
```

**Time:** ~2 minutes + reboot

**Preserves:**
- ✅ Your Air Player license
- ✅ Display configuration
- ✅ Network settings
- ✅ All other settings

### Verifying Air Player Version

After upgrade:
```bash
# Check Air Player files are updated
ls -lh /opt/AirPlayer/

# Check modification date (should be recent)
stat /opt/AirPlayer/AirPlayer
```

---

## Repository Validation

### Why Repository Validation Matters

The update script validates repositories before downloading updates to ensure:
- You're downloading from official Debian/Raspberry Pi sources
- No unauthorized repositories have been added
- Security updates come from legitimate sources

### Official Repositories

The script expects these repositories:
```
deb http://deb.debian.org/debian trixie main
deb http://deb.debian.org/debian-security trixie-security main
deb http://archive.raspberrypi.com/debian/ trixie main
```

If repositories don't look right, the script lets you cancel before proceeding.

---

## Troubleshooting

### Update Script Not Found

**Problem:** `./update.sh: No such file or directory`

**Solution:**
```bash
# Download the script
wget https://raw.githubusercontent.com/grahamjhorne/RPi-AirPlayer-Appliance/main/update.sh

# Make executable
chmod +x update.sh
```

---

### Repository Errors

**Problem:** "Failed to update package lists" or "Repository not found"

**Solution:**
```bash
# Check network connectivity
ping -c 3 google.com

# Verify DNS is working
cat /etc/resolv.conf

# Check repository files
cat /etc/apt/sources.list

# Try manual update
sudo apt update
```

If repositories are misconfigured, you may need to restore them:
```bash
# Restore default sources
sudo nano /etc/apt/sources.list

# Add official repositories:
deb http://deb.debian.org/debian trixie main contrib non-free
deb http://deb.debian.org/debian-security trixie-security main contrib non-free  
deb http://archive.raspberrypi.com/debian/ trixie main
```

---

### Updates Break Air Player

**Problem:** Air Player won't start after updates

**Solution:**
```bash
# Check Air Player is still installed
ls -l /opt/AirPlayer

# Try running manually
cd /opt/AirPlayer
./AirPlayer

# Check for missing libraries
ldd /opt/AirPlayer/AirPlayer

# Reinstall Air Player dependencies
sudo apt install --reinstall libzip5 libgtk-3-0 libfreeimage3 libcurl4
```

If still broken, rerun setup.sh to restore configuration:
```bash
./setup.sh --force
sudo reboot
```

---

### Kernel Updates Require Reboot

**Problem:** System says reboot required but Air Player is running

**Solution:**
- Save current state, close Air Manager
- SSH in: `sudo reboot`
- Wait 2-3 minutes for reboot
- Test Air Player before next session

**Or defer reboot:**
- Note that reboot is needed
- Continue using current session
- Reboot before next flight sim session

---

### Disk Space Issues

**Problem:** "No space left on device" during updates

**Solution:**
```bash
# Check disk usage
df -h

# Clean package cache
sudo apt clean

# Remove old kernels (keep current + one previous)
sudo apt autoremove --purge

# If still full, check Air Player logs
du -sh /opt/AirPlayer/*
```

---

## Update Best Practices

### Before Updating

1. ✅ Finish any active flight sessions
2. ✅ Close Air Manager connection
3. ✅ Note current Air Player version
4. ✅ Have keyboard/monitor available (optional, for troubleshooting)

### After Updating

1. ✅ Reboot if prompted
2. ✅ Test Air Player starts correctly
3. ✅ Verify displays work
4. ✅ Test Air Manager connection
5. ✅ Do a short flight session test

### Update Schedule

**Minimum:** Every 3 months  
**Recommended:** Before each month of active use  
**Best practice:** Before major sim events or training

---

## Security Updates

### Identifying Security Updates

The update script separates security updates:

```
Security updates:
libssl3/trixie-security 3.0.11-1 arm64
openssh-server/trixie-security 1:9.2p1-2+deb12u2 arm64
```

These should be installed promptly as they fix vulnerabilities.

### Critical Security Patches

If you see updates for:
- `openssh` - SSH vulnerabilities
- `libssl` - OpenSSL vulnerabilities  
- `linux-image` - Kernel vulnerabilities
- `fail2ban` - Security tool updates

**Install immediately** or as soon as possible.

---

## Automated vs. Manual Updates

### Why Not Automatic?

Other guides might enable `unattended-upgrades` for automatic security updates. This appliance **intentionally does not** because:

1. **Occasional use** - Device is off most of the time
2. **Controlled updates** - You choose when to update
3. **Testing required** - Air Player needs verification after updates
4. **SD card longevity** - Fewer background writes
5. **No surprises** - Updates won't interrupt sessions

### Manual Control Benefits

- ✅ Update only when convenient
- ✅ Test immediately after updates
- ✅ No background processes
- ✅ Full visibility into what changed
- ✅ Can defer non-critical updates

---

## Next Steps

After updating your system:

- **[[Configuring Air Player]]** - If Air Player needs upgrading
- **[[Setup Properties]]** - If you want to change display configuration
- **Test your setup** - Do a short flight session to verify everything works

---

*Part of the [[RPi-AirPlayer Appliance](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance/wiki)](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance/wiki) project – secure, minimal, and open by design.*