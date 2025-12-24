# setup.properties Configuration Reference

Complete reference for all configuration properties in the Air Player Appliance Builder.

**Version:** 1.1 - Idempotent Configuration Management  
**Applies To:** Air Player Appliance Builder for Raspberry Pi 5

---

## Table of Contents

- [About This Reference](#about-this-reference)
- [Network Configuration](#network-configuration)
- [SSH Configuration](#ssh-configuration)
- [System User](#system-user)
- [GPU Configuration](#gpu-configuration)
- [Display Configuration](#display-configuration)
- [Air Player Configuration](#air-player-configuration)
- [Firewall Configuration](#firewall-configuration)
- [Cursor Configuration](#cursor-configuration)
- [Configuration Examples](#configuration-examples)

---

## About This Reference

This reference documents all properties in the `setup.properties` configuration file.

**Version 1.1 Note:** You can now edit properties on a running system and apply changes with `./setup.sh` - no need to reimage! See IDEMPOTENT_GUIDE.md for details.

### Property Format

```properties
PROPERTY_NAME=value
```

**Rules:**
- No spaces around `=`
- No quotes around values (unless value contains spaces)
- Comments start with `#`
- Boolean values: `yes` or `no`

---

## Network Configuration

### NETWORK_INTERFACE

**Purpose:** Specifies which network interface to configure with static IP.

**Default:** `eth0`

**Valid Values:** 
- `eth0` - Primary Ethernet port (most common)
- `eth1` - Secondary Ethernet (if using USB adapter)

**Usage:**
```properties
NETWORK_INTERFACE=eth0
```

**Notes:**
- WiFi interfaces (wlan0) are not supported - Air Player requires low latency and Ethernet limits broadcasts to the local switch only, preventing network flooding
- To find your interface name: `ip link show`

---

### NETWORK_IP

**Purpose:** Static IP address assigned to the Raspberry Pi.

**Default:** `192.168.5.198`

**Valid Values:** Any valid IPv4 address in your network range

**Usage:**
```properties
NETWORK_IP=192.168.5.198
```

**Important:**
- Must be within your network subnet
- Should NOT conflict with DHCP range
- Must be reachable from your Air Manager computer
- Choose an address you can remember for SSH access

**Example Network Schemes:**
```properties
# Home network (192.168.1.x)
NETWORK_IP=192.168.1.100

# Lab network (10.0.0.x)
NETWORK_IP=10.0.0.50

# Custom range
NETWORK_IP=192.168.5.198
```

---

### NETWORK_SUBNET

**Purpose:** Subnet mask in CIDR notation (the number after the /).

**Default:** `22`

**Valid Values:** `8` to `30` (typical: `24` or `22`)

**Usage:**
```properties
NETWORK_SUBNET=22
```

**Common Subnet Values:**
| CIDR | Subnet Mask | Usable IPs | Example Use |
|------|-------------|------------|-------------|
| /24 | 255.255.255.0 | 254 | Small networks (192.168.1.0/24) |
| /22 | 255.255.252.0 | 1022 | Medium networks (192.168.4.0/22) |
| /16 | 255.255.0.0 | 65534 | Large networks |
| /8 | 255.0.0.0 | 16777214 | Very large (10.0.0.0/8) |

**What Subnet Does:**
- Defines which IP addresses are "local" (direct communication)
- Defines which addresses must be sent to the gateway (remote)
- Limits broadcast traffic to the local subnet

**How to Choose:**
- Typically matches your network design
- Most home/lab networks use `/24` or `/22`
- Check your current network: `ip addr show` to see your current IP/subnet

**Example:**
```properties
# For network 192.168.1.0 - 192.168.1.255 (254 hosts)
NETWORK_SUBNET=24

# For network 192.168.4.0 - 192.168.7.255 (1022 hosts)
NETWORK_SUBNET=22
```

---

### NETWORK_GATEWAY

**Purpose:** IP address of your gateway (router) - where to send traffic destined for other networks.

**Default:** `192.168.4.1`

**Valid Values:** IPv4 address of your gateway

**Usage:**
```properties
NETWORK_GATEWAY=192.168.4.1
```

**What is a Gateway:**
- Routes traffic to addresses outside your local subnet
- May be your internet gateway (router)
- May be a gateway to other parts of your network
- Handles all non-local traffic

**How to Find:**
- Check your router's IP (often printed on device)
- Common values: `192.168.1.1`, `192.168.0.1`, `10.0.0.1`
- From another computer: `ip route show` (Linux) or `ipconfig` (Windows)

**Important:** Gateway must be reachable from your configured IP address

---

### NETWORK_DNS

**Purpose:** DNS server for resolving domain names (apt updates, NTP sync).

**Default:** `192.168.4.1`

**Valid Values:** IPv4 address of DNS server

**Usage:**
```properties
NETWORK_DNS=192.168.4.1
```

**Common Configurations:**
```properties
# Use router as DNS (most common)
NETWORK_DNS=192.168.4.1

# Use Google DNS
NETWORK_DNS=8.8.8.8

# Use Cloudflare DNS
NETWORK_DNS=1.1.1.1

# Use local DNS server
NETWORK_DNS=192.168.1.10
```

**Notes:**
- Using your router as DNS (same as gateway) is typical
- Public DNS (8.8.8.8, 1.1.1.1) works but may be slower
- Required for `apt update` and NTP time synchronization

---

## SSH Configuration

### SSH_PORT

**Purpose:** TCP port for SSH connections.

**Default:** `22`

**Valid Values:** `1` to `65535` (avoid 0-1023 unless you have a reason)

**Usage:**
```properties
SSH_PORT=22
```

**Security Considerations:**
```properties
# Standard port (default)
SSH_PORT=22

# Non-standard port (security through obscurity)
SSH_PORT=2222
SSH_PORT=49222
```

**Notes:**
- Using port 22 is fine with key-only authentication
- Changing the port reduces automated attack noise
- If changed, connect with: `ssh -p 2222 airman@192.168.5.198`

---

### SSH_ALLOWED_USER

**Purpose:** The only user account allowed to SSH into the appliance.

**Default:** `airman`

**Valid Values:** Any valid Linux username (must match SYSTEM_USER)

**Usage:**
```properties
SSH_ALLOWED_USER=airman
```

**Important:**
- Must match the username configured in Raspberry Pi Imager
- Must match SYSTEM_USER property
- Only this user can SSH in
- Root SSH is always disabled

---

## System User

### SYSTEM_USER

**Purpose:** Primary user account that runs Air Player.

**Default:** `airman`

**Valid Values:** Any valid Linux username

**Usage:**
```properties
SYSTEM_USER=airman
```

**Must Match:**
- Username configured in Raspberry Pi Imager
- SSH_ALLOWED_USER property
- SSH public key associated with this user

---

### SYSTEM_USER_HOME

**Purpose:** Home directory path for the system user.

**Default:** `/home/airman`

**Valid Values:** Full path to home directory

**Usage:**
```properties
SYSTEM_USER_HOME=/home/airman
```

**Notes:**
- Automatically derived from SYSTEM_USER
- Only change if using non-standard home directory
- Must match actual home directory location

---

## GPU Configuration

### GPU_MEMORY

**Purpose:** Amount of RAM (in MB) allocated to the GPU for graphics processing.

**Default:** `384`

**Valid Values:** `128` to `512` (on Raspberry Pi 5 with 4GB RAM)

**Usage:**
```properties
GPU_MEMORY=384
```

**Recommendations by Display Count:**
| Displays | Recommended | Notes |
|----------|-------------|-------|
| 1 | 256-384 | Adequate for single 1080p |
| 2 | 384 | Recommended for dual displays |
| 3 | 512 | Maximum for triple displays |

**Performance Impact:**
```properties
# Conservative (slower graphics, more system RAM)
GPU_MEMORY=256

# Balanced (recommended)
GPU_MEMORY=384

# Maximum graphics performance (less system RAM)
GPU_MEMORY=512
```

**Trade-offs:**
- Higher = Better graphics performance, smoother rendering
- Higher = Less RAM for system/applications
- Too low = Graphics stutter, poor performance
- Too high = May cause system instability

**Testing:**
- Start with default (384)
- If graphics stutter with multiple displays, increase to 512
- Check GPU memory: `vcgencmd get_mem gpu`

**Version 1.1:** Can be changed without reimaging - edit property and run `./setup.sh`, then reboot

---

## Display Configuration

### NUM_DISPLAYS

**Purpose:** Total number of physical displays/monitors connected to the Raspberry Pi.

**Default:** `2`

**Valid Values:** `1`, `2`, or `3`

**Usage:**
```properties
NUM_DISPLAYS=2
```

**Impact:**
- Controls how many display configurations are generated in xrandr
- Air Player runs as a single instance and automatically detects all configured monitors via X11
- Set to actual number of connected monitors (HDMI and/or DSI)

**Examples:**
```properties
# Single monitor setup
NUM_DISPLAYS=1

# Dual monitor (most common)
NUM_DISPLAYS=2

# Triple monitor (with DSI screen)
NUM_DISPLAYS=3
```

**Important:**
- Air Player is ONE process that spans multiple monitors through X11/xorg
- Not multiple Air Player instances - just one with multi-monitor support
- The script configures xrandr to set up the displays, then Air Player detects them automatically

**Version 1.1:** Display configuration can be updated without reimaging - edit properties and run `./setup.sh`

---

### Primary Display Properties

#### PRIMARY_DISPLAY

**Purpose:** X11 name of the primary display output.

**Default:** `HDMI-1`

**Valid Values:** 
- `HDMI-1` - First HDMI port (Raspberry Pi 5)
- `HDMI-2` - Second HDMI port
- `HDMI-0` - Some systems (rare on Pi 5)

**Usage:**
```properties
PRIMARY_DISPLAY=HDMI-1
```

**How to Find:** 
After first boot with displays connected: `xrandr` (lists all outputs)

---

#### PRIMARY_DISPLAY_ENABLED

**Purpose:** Enable or disable the primary display.

**Default:** `yes`

**Valid Values:** `yes` or `no`

**Usage:**
```properties
PRIMARY_DISPLAY_ENABLED=yes
```

**Notes:**
- Should always be `yes` unless testing
- At least one display must be enabled

---

#### PRIMARY_RESOLUTION

**Purpose:** Screen resolution for primary display.

**Default:** `1920x1080`

**Valid Values:** Any resolution supported by your display (format: `WIDTHxHEIGHT`)

**Usage:**
```properties
PRIMARY_RESOLUTION=1920x1080
```

**Common Resolutions:**
```properties
# Full HD / 1080p
PRIMARY_RESOLUTION=1920x1080

# 4K / UHD (if display supports)
PRIMARY_RESOLUTION=3840x2160

# HD / 720p
PRIMARY_RESOLUTION=1280x720

# Custom instrument display
PRIMARY_RESOLUTION=1024x768
PRIMARY_RESOLUTION=1680x1050
```

**Finding Supported Resolutions:**
```bash
xrandr --output HDMI-1 --verbose
# Lists all modes supported by display
```

---

#### PRIMARY_ROTATION

**Purpose:** Rotate the primary display output.

**Default:** `normal`

**Valid Values:** `normal`, `left`, `right`, `inverted`

**Usage:**
```properties
PRIMARY_ROTATION=normal
```

**Rotation Effects:**
| Value | Rotation | Use Case |
|-------|----------|----------|
| `normal` | 0° | Standard landscape/portrait |
| `left` | 90° CCW | Portrait from landscape |
| `right` | 90° CW | Portrait from landscape |
| `inverted` | 180° | Upside down |

**Examples:**
```properties
# Standard horizontal
PRIMARY_ROTATION=normal

# Vertical (portrait mode)
PRIMARY_ROTATION=left
```

---

### Secondary Display Properties

#### SECONDARY_DISPLAY

**Purpose:** X11 name of the secondary display output.

**Default:** `HDMI-2`

**Valid Values:** `HDMI-1`, `HDMI-2`, `DSI-1`, etc.

**Usage:**
```properties
SECONDARY_DISPLAY=HDMI-2
```

---

#### SECONDARY_DISPLAY_ENABLED

**Purpose:** Enable or disable the secondary display.

**Default:** `yes`

**Valid Values:** `yes` or `no`

**Usage:**
```properties
SECONDARY_DISPLAY_ENABLED=yes
```

**Notes:**
- Set to `no` if NUM_DISPLAYS=1
- Set to `yes` if NUM_DISPLAYS >= 2

---

#### SECONDARY_RESOLUTION

**Purpose:** Screen resolution for secondary display.

**Default:** `800x600`

**Valid Values:** Any resolution supported by display

**Usage:**
```properties
SECONDARY_RESOLUTION=800x600
```

**Common for Instrument Panels:**
```properties
# Smaller instrument displays
SECONDARY_RESOLUTION=800x600
SECONDARY_RESOLUTION=1024x768

# Standard displays
SECONDARY_RESOLUTION=1920x1080
SECONDARY_RESOLUTION=1280x1024
```

---

#### SECONDARY_ROTATION

**Purpose:** Rotate the secondary display.

**Default:** `left`

**Valid Values:** `normal`, `left`, `right`, `inverted`

**Usage:**
```properties
SECONDARY_ROTATION=left
```

**Common Configurations:**
```properties
# Portrait mode (vertical instrument stack)
SECONDARY_ROTATION=left

# Standard landscape
SECONDARY_ROTATION=normal

# Portrait (opposite direction)
SECONDARY_ROTATION=right
```

**Version 1.1:** Can be changed easily - edit property, run `./setup.sh --dry-run`, then `./setup.sh`, then reboot

---

#### SECONDARY_POSITION

**Purpose:** Position of secondary display relative to primary.

**Default:** `left-of`

**Valid Values:** `left-of`, `right-of`, `above`, `below`

**Usage:**
```properties
SECONDARY_POSITION=left-of
```

**Physical Layout Examples:**
```properties
# Secondary to the left of primary
SECONDARY_POSITION=left-of
# Layout: [SECONDARY][PRIMARY]

# Secondary to the right of primary
SECONDARY_POSITION=right-of
# Layout: [PRIMARY][SECONDARY]

# Secondary above primary
SECONDARY_POSITION=above
# Layout: [SECONDARY]
#         [PRIMARY]

# Secondary below primary
SECONDARY_POSITION=below
# Layout: [PRIMARY]
#         [SECONDARY]
```

---

### Tertiary Display Properties

#### TERTIARY_DISPLAY

**Purpose:** X11 name of the tertiary display (usually DSI).

**Default:** `DSI-1`

**Valid Values:** `DSI-1`, `DSI-0`, `HDMI-1` (if available)

**Usage:**
```properties
TERTIARY_DISPLAY=DSI-1
```

**Notes:**
- Typically a DSI ribbon cable display
- Check actual name with `xrandr` after connecting
- May be `DSI-0` on some systems

---

#### TERTIARY_DISPLAY_ENABLED

**Purpose:** Enable or disable tertiary display.

**Default:** `no`

**Valid Values:** `yes` or `no`

**Usage:**
```properties
TERTIARY_DISPLAY_ENABLED=no
```

**When to Enable:**
- Set to `yes` when you add a third display
- Requires NUM_DISPLAYS=3
- Only enable when display is physically connected

**Version 1.1:** Enable DSI without reimaging:
```bash
nano setup.properties  # Change to yes, NUM_DISPLAYS=3
./setup.sh --dry-run   # Preview
./setup.sh             # Apply
sudo reboot             # Activate
```

---

#### TERTIARY_RESOLUTION

**Purpose:** Screen resolution for tertiary display.

**Default:** `800x800`

**Valid Values:** Resolution supported by your DSI display

**Usage:**
```properties
TERTIARY_RESOLUTION=800x800
```

**Common DSI Resolutions:**
```properties
# Square displays
TERTIARY_RESOLUTION=800x800
TERTIARY_RESOLUTION=480x480

# Small rectangles
TERTIARY_RESOLUTION=720x720
TERTIARY_RESOLUTION=1024x600
```

---

#### TERTIARY_ROTATION

**Purpose:** Rotate the tertiary display.

**Default:** `normal`

**Valid Values:** `normal`, `left`, `right`, `inverted`

**Usage:**
```properties
TERTIARY_ROTATION=normal
```

**Notes:**
- Usually `normal` for round/square displays
- Set to match physical mounting orientation

---

#### TERTIARY_POSITION

**Purpose:** Position of tertiary relative to reference display.

**Default:** `above`

**Valid Values:** `left-of`, `right-of`, `above`, `below`

**Usage:**
```properties
TERTIARY_POSITION=above
```

---

#### TERTIARY_POSITION_REFERENCE

**Purpose:** Which display the tertiary is positioned relative to.

**Default:** `SECONDARY`

**Valid Values:** `PRIMARY` or `SECONDARY`

**Usage:**
```properties
TERTIARY_POSITION_REFERENCE=SECONDARY
```

**Examples:**
```properties
# Tertiary above secondary (which is left of primary)
TERTIARY_POSITION=above
TERTIARY_POSITION_REFERENCE=SECONDARY
# Layout: [TERTIARY]    [PRIMARY]
#         [SECONDARY]

# Tertiary right of primary
TERTIARY_POSITION=right-of
TERTIARY_POSITION_REFERENCE=PRIMARY
# Layout: [SECONDARY][PRIMARY][TERTIARY]
```

---

## Air Player Configuration

### AIRPLAYER_INSTALL_DIR

**Purpose:** Installation directory for Air Player.

**Default:** `/opt/AirPlayer`

**Valid Values:** Any valid Linux path (recommend staying with default)

**Usage:**
```properties
AIRPLAYER_INSTALL_DIR=/opt/AirPlayer
```

**Notes:**
- `/opt` is standard for third-party applications
- Must have write permissions
- Don't change unless you have a specific reason

---

### AIRPLAYER_ZIP_NAME

**Purpose:** Filename of the Air Player installation package.

**Default:** `AirPlayer.zip`

**Valid Values:** Must be exactly `AirPlayer.zip` (case-sensitive)

**Usage:**
```properties
AIRPLAYER_ZIP_NAME=AirPlayer.zip
```

**Important Renaming Requirement:**

Air Player downloads from Sim Innovations have version-specific names like:
- `Air Player 5.0 Linux ARM-64.zip`
- `Air Player 5.1 Home use.zip`
- `Air Player 5.2 Pro.zip`

**You must rename the downloaded file to `AirPlayer.zip`** before using it:

```bash
# Example: After downloading Air Player 5.1
mv "Air Player 5.1 Home use.zip" AirPlayer.zip

# Example: After downloading Air Player 5.0
mv "Air Player 5.0 Linux ARM-64.zip" AirPlayer.zip
```

**Why this matters:**
- ✅ Setup script always looks for `AirPlayer.zip`
- ✅ No need to edit setup.properties when upgrading versions
- ✅ Seamless updates regardless of Air Player version
- ✅ Consistent filename across all deployments

**Don't change this property** - Always keep it as `AirPlayer.zip`

**Upgrading Air Player:**
```bash
# Download new version from Sim Innovations
# Rename to AirPlayer.zip (replaces old version)
# Copy to Pi and run setup.sh
# Air Player upgrades automatically
```

**Note on Air Player Execution:**
- Air Player runs as a **single instance**: `./AirPlayer &`
- It automatically detects all monitors configured via xrandr
- No need for `--display` parameters or display numbers
- X11/xorg handles multi-monitor setup, Air Player discovers them

**Upgrading Air Player (Version 1.1):**

Air Player can now be upgraded without reimaging:

**Step 1:** Download new version from Sim Innovations

**Step 2:** Rename to `AirPlayer.zip`:
```bash
# On your computer
mv "Air Player 5.2 Pro.zip" AirPlayer.zip
```

**Step 3:** Copy to Pi and run setup:
```bash
# Copy to Pi (replaces old version)
scp AirPlayer.zip airman@192.168.5.198:.

# SSH and run setup
ssh airman@192.168.5.198
./setup.sh

# Reboot
sudo reboot
```

**Result:** Air Player upgraded, license preserved, no reimaging required

---

## Firewall Configuration

### FIREWALL_ALLOWED_NETWORK

**Purpose:** Network range (CIDR) allowed to SSH into the appliance.

**Default:** `192.168.4.0/22`

**Valid Values:** Any valid CIDR notation network range

**Usage:**
```properties
FIREWALL_ALLOWED_NETWORK=192.168.4.0/22
```

**Security:**
- Only devices on this network can SSH
- Blocks all other SSH attempts
- Should match your local network range

**Examples:**
```properties
# Single /24 network
FIREWALL_ALLOWED_NETWORK=192.168.1.0/24

# Larger network
FIREWALL_ALLOWED_NETWORK=192.168.4.0/22

# Class B network
FIREWALL_ALLOWED_NETWORK=10.0.0.0/16

# Single IP only (very restrictive)
FIREWALL_ALLOWED_NETWORK=192.168.1.100/32
```

---

### FIREWALL_AIRMANAGER_IP

**Purpose:** IP address of the computer running Air Manager.

**Default:** `192.168.5.199`

**Valid Values:** IPv4 address of your Air Manager computer

**Usage:**
```properties
FIREWALL_AIRMANAGER_IP=192.168.5.199
```

**Security:**
- Only this IP can connect to Air Player ports
- Blocks all other computers from accessing instruments
- Must be within your network range

**Important:**
- Must be accurate or Air Manager cannot connect
- If Air Manager IP changes, update and rerun setup.sh (v1.1)
- Can be same as your desktop/laptop

---

### FIREWALL_PORT_HTTP

**Purpose:** HTTP port for Air Player web interface.

**Default:** `8080`

**Valid Values:** `1-65535` (recommend keeping default)

**Usage:**
```properties
FIREWALL_PORT_HTTP=8080
```

**Notes:**
- Used by Air Manager to communicate with Air Player
- Must match Air Manager configuration
- Standard is 8080

---

### FIREWALL_PORT_API

**Purpose:** API port for Air Manager to control Air Player.

**Default:** `5555`

**Valid Values:** `1-65535`

**Usage:**
```properties
FIREWALL_PORT_API=5555
```

---

### FIREWALL_PORT_AIRPLAYER

**Purpose:** Air Player protocol port.

**Default:** `17222`

**Valid Values:** `1-65535`

**Usage:**
```properties
FIREWALL_PORT_AIRPLAYER=17222
```

---

## Cursor Configuration

### CURSOR_IDLE_TIME

**Purpose:** Seconds of inactivity before cursor is hidden.

**Default:** `1`

**Valid Values:** `0` to `60` (seconds)

**Usage:**
```properties
CURSOR_IDLE_TIME=1
```

**Recommendations:**
```properties
# Hide almost immediately (recommended)
CURSOR_IDLE_TIME=1

# Wait a bit longer
CURSOR_IDLE_TIME=3

# Never hide (set very high)
CURSOR_IDLE_TIME=999
```

---

## Configuration Examples

### Example 1: Basic Home Network

```properties
# Network
NETWORK_IP=192.168.1.100
NETWORK_SUBNET=24
NETWORK_GATEWAY=192.168.1.1
NETWORK_DNS=192.168.1.1

# Single display
NUM_DISPLAYS=1
PRIMARY_DISPLAY=HDMI-1
PRIMARY_RESOLUTION=1920x1080

# Air Manager on same computer
FIREWALL_AIRMANAGER_IP=192.168.1.100
```

### Example 2: Dual Display Portrait Panel

```properties
# Network
NETWORK_IP=192.168.5.198
NETWORK_SUBNET=22
NETWORK_GATEWAY=192.168.4.1

# Displays
NUM_DISPLAYS=2
PRIMARY_DISPLAY=HDMI-1
PRIMARY_RESOLUTION=1920x1080
PRIMARY_ROTATION=normal

SECONDARY_DISPLAY=HDMI-2
SECONDARY_DISPLAY_ENABLED=yes
SECONDARY_RESOLUTION=800x600
SECONDARY_ROTATION=left        # Portrait
SECONDARY_POSITION=left-of

# Air Manager
FIREWALL_AIRMANAGER_IP=192.168.5.199
```

### Example 3: Triple Display with DSI

```properties
# Network
NETWORK_IP=10.0.0.50
NETWORK_SUBNET=24
NETWORK_GATEWAY=10.0.0.1

# Three displays
NUM_DISPLAYS=3

PRIMARY_DISPLAY=HDMI-1
PRIMARY_RESOLUTION=1920x1080

SECONDARY_DISPLAY=HDMI-2
SECONDARY_DISPLAY_ENABLED=yes
SECONDARY_RESOLUTION=1024x768
SECONDARY_POSITION=left-of

TERTIARY_DISPLAY=DSI-1
TERTIARY_DISPLAY_ENABLED=yes
TERTIARY_RESOLUTION=800x800
TERTIARY_POSITION=above
TERTIARY_POSITION_REFERENCE=SECONDARY

# More GPU for 3 displays
GPU_MEMORY=512

# Air Manager
FIREWALL_AIRMANAGER_IP=10.0.0.100
```

### Example 4: High Security Setup

```properties
# Restrictive network
FIREWALL_ALLOWED_NETWORK=192.168.100.50/32  # Single IP only

# Non-standard SSH port
SSH_PORT=49222

# Air Manager locked to specific IP
FIREWALL_AIRMANAGER_IP=192.168.100.100

# Standard display config
NUM_DISPLAYS=2
PRIMARY_RESOLUTION=1920x1080
SECONDARY_RESOLUTION=800x600
SECONDARY_ROTATION=left
```

---

## Version 1.1 Features

### Configuration Updates Without Reimaging

Version 1.1 allows configuration changes without reimaging:

```bash
# On the Raspberry Pi
ssh airman@192.168.5.198

# Edit configuration
nano setup.properties

# Preview changes
./setup.sh --dry-run

# Apply changes
./setup.sh

# Reboot if prompted (network/display changes)
sudo reboot
```

### State Tracking

Location: `/var/lib/airplayer-appliance/state`

Tracks what's been configured and current values.

### Automatic Backups

Location: `/var/backups/airplayer-appliance/`

All modified files backed up with timestamp before changes.

### Command Line Options

```bash
./setup.sh              # Normal: Apply changes as needed
./setup.sh --dry-run    # Preview: Show what would change
./setup.sh --force      # Rebuild: Force all changes
```

See IDEMPOTENT_GUIDE.md for complete v1.1 documentation.

---

## Tips

1. **Start Simple:** Begin with 1 display, verify it works, then add more
2. **Document Changes:** Keep notes on your working configuration
3. **Check Display Names:** Always verify with `xrandr` after first boot
4. **Match Your Network:** Ensure all IPs are in your actual network range
5. **Firewall IP:** Double-check Air Manager IP is correct or connection will fail
6. **GPU Memory:** Start with 384MB, only increase if you see graphics issues
7. **Use v1.1 Features:** Edit properties and rerun setup.sh instead of reimaging

---

## Validation

Before deploying, verify:

- [ ] NETWORK_IP is within your network range
- [ ] NETWORK_GATEWAY matches your router
- [ ] NETWORK_SUBNET matches your network (/24 most common)
- [ ] NUM_DISPLAYS matches physical displays connected
- [ ] Resolutions are supported by your displays
- [ ] FIREWALL_AIRMANAGER_IP is correct
- [ ] SSH_ALLOWED_USER matches your Raspberry Pi Imager username

---

## Getting Help

If configuration isn't working:

1. Check syntax (no spaces around `=`)
2. Verify IPs are valid and in your network
3. Run `xrandr` after boot to check display names
4. Check firewall allows Air Manager: `sudo ufw status`
5. Test display manually: `xrandr --output HDMI-1 --mode 1920x1080`
6. Use `./setup.sh --dry-run` to see what would change (v1.1)
7. Check state: `cat /var/lib/airplayer-appliance/state` (v1.1)
8. Try: `./setup.sh --force` to rebuild configuration (v1.1)

---

**Last Updated:** 2024-12-23  
**Version:** 1.1 - Idempotent Configuration Management  
**Applies To:** Air Player Appliance Builder for Raspberry Pi 5

For more information:
- IDEMPOTENT_GUIDE.md - v1.1 features
- SETUP_GUIDE.md - Complete installation guide
- QUICK_REFERENCE.txt - Quick command reference