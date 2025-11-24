# Getting Started — Imaging the Raspberry Pi

## Purpose
Before this appliance can run, it needs a clean, hardened operating system on a micro-SD card.  
The goal is not to "set up a Raspberry Pi." The goal is to **create a secure, minimal foundation** that the appliance can trust.

This process uses the official Raspberry Pi Imager—not because it's clever, but because it's consistent.  
Follow these steps carefully, and you'll have a reliable foundation for your instrument appliance.

---

## Prerequisites

Before you begin, ensure you have:

- **Raspberry Pi 5** (recommended) or **Raspberry Pi 4** (4GB+ RAM recommended)
- **High-quality microSD card**: 32GB minimum, Class 10 or UHS-I speed rating
  - Use reputable brands (SanDisk, Samsung, Kingston)—cheap cards fail frequently and cause mysterious issues
- **SD card reader** for your computer
- **Wired Ethernet connection** between your Pi and network
- **Internet access** to download the Raspberry Pi Imager
- **SSH key pair** (see [[Generating SSH Keys]] if you don't have one yet)

---

## Supported Hardware
- **Primary platform:** Raspberry Pi 5  
- **Also supported:** Raspberry Pi 4 (4 GB or better recommended)  

Performance on Pi 5 is exceptional; Pi 4 runs perfectly but with slightly longer provisioning times.

---

## Step 1 — Download the Raspberry Pi Imager
1. Go to [https://www.raspberrypi.com/software](https://www.raspberrypi.com/software).  
2. Install the Imager for your desktop OS.  
3. Insert the microSD card into your computer—directly or through an SD card reader.

When the Imager launches, you'll see three buttons:  
**Choose Device**, **Choose OS**, and **Choose Storage**.  
You'll configure each in sequence.

---

## Step 2 — Choose the Right Components

### Device
Select your hardware — **Raspberry Pi 5** (primary) or **Raspberry Pi 4**.

### Operating System
Click **Choose OS** → scroll down and select **Raspberry Pi OS (other)** → then choose  
**"Raspberry Pi OS Lite (64-bit)"**

The description under that option reads:  
> *A port of Debian Trixie with no desktop environment (compatible with Raspberry Pi 3/4/400/5)*

This is the **only** version that meets this project's design goals.

**Why this specific OS:**
- The full desktop builds use **Wayland**, which is incompatible with [Air Player](https://siminnovations.com/wiki/index.php/Air_Player_5.x_Desktop_Installation).  
- "Lite (64-bit)" provides a clean, headless base with zero bloat and full compatibility with Pi 5 hardware.  
- A smaller footprint means faster boot, fewer updates, and a smaller attack surface.

### Storage
Click **Choose Storage** and select your SD card.  
**Confirm you have the correct device**—imaging will erase it completely.

---

## Step 3 — Edit Settings (Critical)

Before writing, click **Edit Settings**.  
This is where you define identity, credentials, and access.

### General Tab
| Setting | Action | Reason |
|----------|---------|--------|
| **Hostname** | e.g. `instruments` | Identifies the appliance on your network. Choose something memorable and descriptive. |
| **Username & Password** | e.g. `airman` + strong password | Used for initial provisioning. SSH keys will handle access after first boot. |
| **Configure wireless LAN** | **Uncheck** | Wireless adds latency and jitter. Wired Ethernet provides consistent performance. |
| **Set locale settings** | **Check and configure** | Select your keyboard layout and timezone. The appliance syncs time automatically using this information. |

**Network Configuration:**  
Connect both the Pi and your simulator PC to the same network switch for optimal latency. While a dedicated switch provides the best performance, any wired connection to your home network will work well.

### Services Tab
- **Enable SSH** ✅  
- Select **"Allow public-key authentication only."**

This configuration is critical for security. Public-key authentication prevents password brute-force attacks. Without it, your Pi will face thousands of automated login attempts daily from bots scanning the internet. A single misconfigured Pi can become a foothold for attackers on your entire network.

**Paste your public SSH key** into the provided field.  
If you don't yet have an SSH key pair, see [[Generating SSH Keys]]—it's a one-time setup that provides secure, password-free access to all your systems.

### Options Tab
- **Enable telemetry**: Your choice. This sends anonymous usage statistics to the Raspberry Pi Foundation.
- All other settings can remain at defaults.

---

## Step 4 — Write the Image
1. Click **Save** to store your settings.
2. Click **Write** to begin imaging.
3. Confirm the target device when prompted.
4. Wait for the write and verification process to complete (typically 5-10 minutes).
5. When the Imager reports success, **eject the card safely**.
6. Remove the card and insert it into your Raspberry Pi.

---

## Step 5 — First Boot and Initial Connection

### Understanding Network Identity

When you power on the Pi for the first time, it will obtain a **dynamic IP address** from your network's DHCP server. This temporary address allows initial connection but isn't suitable for long-term use.

An appliance needs a **fixed, known address** so it can be:
- Referenced consistently by Air Manager
- Protected by firewall rules
- Accessed reliably without hunting for it

The first-boot sequence:
1. DHCP assigns a temporary address
2. You connect using that address
3. You configure a static, permanent IP
4. The appliance reboots and adopts its final identity

### Finding the Initial IP Address

**Option 1: Check your router's DHCP lease table**
- Log into your router's admin interface
- Look for a device named with the hostname you configured (e.g., "instruments")
- Note the assigned IP address

**Option 2: Use mDNS hostname (may not work on first boot)**
- Try connecting using: `ssh airman@instruments.local`
- This often works but depends on your network configuration

**Option 3: Connect a monitor temporarily**
- The IP address displays on screen during boot
- Write it down, then disconnect the monitor

### Making the Initial SSH Connection

Once you have the IP address:

```bash
ssh airman@192.168.1.150
```

(Replace `192.168.1.150` with your Pi's actual address, and `airman` with your configured username)

On first connection, you'll see a message about host authenticity:
```
The authenticity of host '192.168.1.150 (192.168.1.150)' can't be established.
ED25519 key fingerprint is SHA256:...
Are you sure you want to continue connecting (yes/no)?
```

Type `yes` and press Enter. This adds the Pi to your list of known hosts.

---

## Step 6 — Configure Static IP Address

Now that you're connected, it's time to set a permanent IP address. This ensures the appliance always appears at the same network location.

### Choose Your Static IP

Select an address that:
- Is in your network's IP range (e.g., if your router is 192.168.1.1, choose 192.168.1.xxx)
- Is **outside** your router's DHCP range (often .100-.254, but check your router settings)
- Is not currently in use by another device
- Is easy to remember (e.g., 192.168.1.50)

### Example Configuration

For a typical home network:
- **Static IP**: 192.168.1.50
- **Router (Gateway)**: 192.168.1.1
- **DNS**: 192.168.1.1 (or use 8.8.8.8 for Google DNS)

### Edit the Network Configuration

```bash
sudo nano /etc/dhcpcd.conf
```

Scroll to the bottom and add:

```bash
# Static IP configuration for eth0
interface eth0
static ip_address=192.168.1.50/24
static routers=192.168.1.1
static domain_name_servers=192.168.1.1 8.8.8.8
```

**Adjust these values for your network.**

Press `Ctrl+X`, then `Y`, then `Enter` to save.

### Apply the Configuration

```bash
sudo reboot
```

The Pi will restart. Wait 30-60 seconds, then reconnect using the **new static IP**:

```bash
ssh airman@192.168.1.50
```

You should also be able to use the hostname:

```bash
ssh airman@instruments.local
```

---

## Step 7 — Verify the Installation

Once reconnected, verify basic functionality:

```bash
# Check hostname
hostname

# Check IP configuration
ip addr show eth0

# Check internet connectivity
ping -c 3 google.com

# Check system info
uname -a
```

If all commands return expected results, your base system is ready for provisioning.

---

## Common First-Boot Issues

### SSH Connection Refused
**Symptom**: `ssh: connect to host 192.168.1.50 port 22: Connection refused`

**Solutions**:
- Wait 2-3 minutes after boot for SSH to start
- Verify the IP address is correct
- Ensure you enabled SSH in Raspberry Pi Imager settings
- Check that your firewall isn't blocking port 22

### Hostname Doesn't Resolve
**Symptom**: `ssh: Could not resolve hostname instruments.local`

**Solutions**:
- Use the IP address directly instead
- Install Avahi/Bonjour on your client computer
- Check that mDNS is enabled on your network

### Permission Denied (publickey)
**Symptom**: `Permission denied (publickey)`

**Solutions**:
- Verify your SSH key was correctly pasted into Imager settings
- Check that the private key on your computer matches the public key on the Pi
- Ensure your SSH agent has the key loaded: `ssh-add -l`

### Pi Not Visible on Network
**Symptom**: Can't find the Pi's IP address anywhere

**Solutions**:
- Connect a monitor to see if it booted successfully
- Try re-imaging the SD card with verified settings
- Test the SD card in a card reader—it may be corrupted
- Ensure the Ethernet cable is properly connected

---

## Next Steps

Your Raspberry Pi now has a secure, minimal operating system with a permanent network identity.

The appliance is ready for automated provisioning:

→ **[[First Boot Provisioning]]** — The automated setup process that installs and configures Air Player  
→ **[[Connecting to Air Manager]]** — Link your instrument displays to the simulator  
→ **[[Configuring Air Player]]** — Fine-tune performance and audio output  

If you encounter issues, see **[[Troubleshooting]]** for detailed diagnostics.

---

*Part of the [RPi-AirPlayer Appliance](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance/wiki) project — secure, minimal, and open by design.*