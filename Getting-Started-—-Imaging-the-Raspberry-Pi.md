# Getting Started — Imaging the Raspberry Pi

## Purpose
Before this appliance can run, it needs a clean, hardened operating system on a micro-SD card.  
The goal is not to "set up a Raspberry Pi." The goal is to **create a secure, minimal foundation** that the appliance can trust.

This process uses the official Raspberry Pi Imager to produce boot images consistently.  
Follow these steps carefully, and you'll have a reliable foundation for your instrument appliance.

---

## Prerequisites

Before you begin, ensure you have:

- **Raspberry Pi 5** (recommended) or **Raspberry Pi 4** (4GB+ RAM recommended)
- **High-quality micro-SD card**: 32GB minimum, Class 10 or UHS-I speed rating
  - Use reputable brands (SanDisk, Samsung, Kingston)—cheap cards fail frequently and cause mysterious issues
- **SD card reader** for your computer
- **Wired Ethernet connection** between your Pi and network
- **Internet access** to download the Raspberry Pi Imager
- **SSH key pair** (see [[Generating SSH Keys]] if you don't have one yet)
- **Plain text editor** (Notepad++, VS Code, nano, gedit, or similar)

---

## Supported Hardware
- **Primary platform:** Raspspacesberry Pi 5  
- **Also supported:** Raspberry Pi 4 (4GB or better recommended)  

Performance on Pi 5 is exceptional; Pi 4 runs perfectly but with slightly longer provisioning times.

---

## Step 1 — Download the Raspberry Pi Imager
1. Go to [https://www.raspberrypi.com/software](https://www.raspberrypi.com/software).  
2. Install the Imager for your desktop OS.  
3. Insert the microSD card into your computer—directly or through an SD card reader.

When the Imager launches, you'll see three buttons:  
**Choose Device**, **Choose OS**, and **Choose Storage**.  
You'll configure each in sequence.

<img width="674" height="485" alt="RPi-Imager" src="https://github.com/user-attachments/assets/b7522382-2542-41a8-bd09-e5d60243eb8f" />

---

## Step 2 — Choose the Right Components

### Device
Select your hardware — **Raspberry Pi 5** (primary) or **Raspberry Pi 4**.

<img width="579" height="398" alt="RPi-Device" src="https://github.com/user-attachments/assets/0c488eb5-ebbe-47ac-bba4-dd24f6d7dbb5" />

---


### Operating System
Click **Choose OS** → **Raspberry Pi OS (other)** → **Raspberry Pi OS Lite (64-bit)**

**Why Raspberry Pi OS Lite:**
- Raspberry Pi OS Lite uses **cloud-init** for configuration, which is compatible with our setup approach
- **No desktop bloat** — Minimal installation, boots directly to console
- **X11 compatible** — Works perfectly with Air Player (no Wayland conflicts)
- Native **Pi 5 support** — Optimized kernel and drivers
- **Official long-term support** — Maintained by Raspberry Pi Foundation
- **Smaller footprint** — Faster boot, fewer updates, smaller attack surface

**Important:** The base OS is Debian Trixie (testing), and Raspberry Pi OS has adopted cloud-init for system configuration.

---

### Storage
Click **Choose Storage** and select your SD card.  
**Confirm you have the correct device** as imaging will erase it completely.

---

## Step 3 — Start Writing (Skip Customization)

After selecting Device, OS, and Storage, you'll be prompted to apply OS customization settings:

<img width="528" height="167" alt="RPi-Edit" src="https://github.com/user-attachments/assets/9c6e8afb-041f-4c9c-83d4-97b15ad1fdcd" />

**Click "NO"** to proceed without customization.

**Why skip customization:**  
Raspberry Pi OS Lite now uses **cloud-init** for configuration (like Ubuntu Server). The Raspberry Pi Imager's customization settings don't work and are ignored with cloud-init now adopted. We'll configure the system manually using a cloud-init user-data file in the next step.

---

## Step 4 — Write the Image

1. After clicking **NO**, you'll be asked to confirm the write operation
2. Click **YES** to begin imaging
3. Wait for the write and verification process to complete (typically 5-10 minutes)
4. When the Imager reports success, **the card will be automatically ejected**

**Important:** Do NOT remove the SD card from your computer yet! We need to edit a configuration file before first boot.

---

## Next Steps — Preparing the SD Card

The SD card now has Raspberry Pi OS installed, but we need to configure it for headless SSH access before first boot using cloud-init.

### Step A — Download the user-data Configuration File

Download the pre-configured `user-data` file from the repository:

**Direct download link:**
[https://raw.githubusercontent.com/grahamjhorne/RPi-AirPlayer-Appliance/main/user-data](https://raw.githubusercontent.com/grahamjhorne/RPi-AirPlayer-Appliance/main/user-data)

Or from the repository:
1. Go to [https://github.com/grahamjhorne/RPi-AirPlayer-Appliance](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance)
2. Click on **user-data** file
3. Click **Raw** button
4. Save the file as `user-data` (no extension)

---

### Step B — Re-insert the SD Card

After the Raspberry Pi Imager ejects the card:

1. **Remove the SD card** from your computer
2. **Re-insert the SD card** into the same card reader
Your computer will mount the boot partition:

**On Windows:**
- A new drive letter will appear (e.g., `D:\` or `E:\`)
- The volume will be named **system-boot** or **bootfs**
- Open File Explorer to access it

**On macOS:**
- A volume called **system-boot** will mount
- It will appear on your Desktop and in Finder's sidebar
- Click to open it

**On Linux:**
- The partition will auto-mount to `/media/USERNAME/system-boot`
- Open your file manager to access it

---

### Step C — Edit the user-data File

In the boot partition, locate the file named **user-data** (no file extension).

1. **Replace the existing user-data file** with the one you downloaded from the repository

   **OR**

2. **Open user-data in a plain text editor:**
   - **Windows:** Right-click → Open with → Notepad++ or VS Code
   - **macOS:** Right-click → Open With → TextEdit (ensure Plain Text mode)
   - **Linux:** Right-click → Open With → gedit, nano, or your preferred editor

3. **Add YOUR SSH public key** (Critical step!)

   Find this section:
   ```yaml
   ssh_authorized_keys:
     - ssh-ed25519 REPLACE_THIS_ENTIRE_LINE_WITH_YOUR_PUBLIC_KEY
   ```

   Replace that line with your SSH public key. **YAML formatting is strict:**
   
   **Format must be exactly:**
   ```yaml
   ssh_authorized_keys:
     - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIYourKeyHere your_email@example.com
   ↑ 
   6 spaces + hyphen + space + Your complete public key
   ```

   **Critical formatting rules:**
   - Use **spaces**, NOT tabs
   - **6 spaces** before the hyphen (-)
   - **1 space** after the hyphen
   - Your **complete public key** on a single line
   - No line breaks in the key

   **Getting your SSH public key:**
   ```bash
   # Linux/macOS:
   cat ~/.ssh/id_ed25519.pub
   
   # Windows PowerShell:
   cat ~/.ssh/id_ed25519.pub
   ```
   
   Don't have an SSH key? See [[Generating SSH Keys]]

4. **Optional: Customize for your region**

   If you're not in the UK, you can change:
   
   **Keyboard:**
   ```yaml
   keyboard:
     layout: gb    # Change to: us, de, fr, es, etc.
   ```
   
   **Locale:**
   ```yaml
   locale: en_GB.UTF-8    # Change to: en_US.UTF-8, de_DE.UTF-8, etc.
   ```
   
   **Timezone:**
   ```yaml
   timezone: Europe/London    # Change to: America/New_York, etc.
   ```

5. **Save the file** (keep the filename as `user-data`)

---

### Step C — Eject and Boot

1. Close your text editor
2. **Safely eject the SD card** from your computer:
   - **Windows:** Right-click drive → Eject
   - **macOS:** Drag volume to Trash or click Eject button
   - **Linux:** Right-click volume → Unmount or Eject
3. Remove the SD card
4. Insert it into your Raspberry Pi
5. Connect the Pi to your network via **wired Ethernet**
6. Power on the Pi

---

# First Boot

### What to Expect

First boot takes approximately **90 seconds** while cloud-init configures the system:

**What happens:**
- Filesystem expansion (~10s)
- Network configuration (~10s)
- SSH service enabled (~10s)
- User account created (~5s)
- Cloud-init configuration applied (~10s)
- **System reboots automatically** (~30s)
- Second boot (~15s)
- **SSH ready!**

**Progress indicators:**
- Green LED blinks rapidly during setup
- LED goes off briefly (automatic reboot)
- LED comes back on
- System is ready when LED activity slows

**If you have a monitor connected:**
After boot completes, the console will display:
```
My IP address is xx.xx.xx.xx

Raspberry Pi OS Lite

instruments login: _
```

You can use this IP address to connect via SSH. **Note:** There is no console password configured in the provided user-data - you cannot login at the console. This is intentional for security.

---

## Connecting to Your Pi

### Find the IP Address

**Method 1: Monitor (If Connected)**
The IP address is displayed on the login screen:
```
My IP address is xx.xx.xx.xx
```
Use this IP address to connect via SSH from your computer.

**Method 2: Router DHCP table**
1. Log into your router (usually 192.168.1.1 or 192.168.0.1)
2. Look for "DHCP Clients" or "Connected Devices"
3. Find device named **"instruments"**
4. Note the IP address

**Method 3: Network scan**
```bash
# Linux/macOS:
sudo nmap -sn 192.168.1.0/24

# Look for hostname "instruments" or Raspberry Pi MAC address
```

**Method 4: Check ARP table**
```bash
# Linux/macOS:
arp -a | grep -i "b8:27:eb\|dc:a6:32\|e4:5f:01\|d8:3a:dd\|2c:cf:67"

# Windows:
arp -a
```

---

### Connect via SSH

```bash
ssh airman@192.168.1.133
# Replace with your Pi's actual IP address
```

**First connection:**
- Accept the host key (type `yes`)
- You'll connect immediately via SSH key (no password!)

**If connection fails:**
- Wait another minute (system may still be booting)
- Verify you added your SSH public key correctly
- Check YAML formatting in user-data (6 spaces, hyphen, space, key)

---

## Troubleshooting

### Cannot connect via SSH

1. **Is the Pi on the network?**
   ```bash
   ping 192.168.1.133
   ```

2. **Did you format the SSH key correctly?**
   - Re-insert SD card
   - Check user-data file
   - Verify: 6 spaces + hyphen + space + complete key on one line

3. **Is the key correct?**
   ```bash
   ssh -v airman@192.168.1.133
   # Verbose output helps debug
   ```

4. **YAML syntax error?**
   - YAML is very strict about formatting
   - Use spaces, NOT tabs
   - One error breaks the entire file
   - Try re-imaging and editing carefully

---

## Verify Setup

After connecting, verify the system:

```bash
# Check hostname
hostname
# Should show: instruments

# Check SSH is running
systemctl status ssh
# Should show: active (running)

# Check cloud-init completed
cloud-init status
# Should show: status: done
```

---

# Next Steps

Your SD card is now ready with Raspberry Pi OS Lite configured for headless operation via cloud-init.

→ **[[Configuring Air Player]]** — Follow this guide to run setup.sh and complete the automated provisioning

---

## Important Notes

**Security:**
- SSH key authentication ONLY (no password)
- Account locked (no console access by design)
- Secure by default

**Warning:**  
There is no console password in the provided user-data file. If you lose your SSH key or make a mistake in user-data, you'll need to re-image the SD card.

**Before first boot:**
- Double-check your SSH public key is in user-data
- Verify YAML formatting is correct (6 spaces + hyphen + space + key)
- Keep a backup of your private SSH key
- Save a copy of your working user-data file

**Cloud-init Configuration:**
The provided user-data file from the repository is pre-configured with:
- Hostname: `instruments`
- Username: `airman`
- UK keyboard and locale (customizable)
- SSH key-only authentication
- Console login disabled (security)
- Optimized for Air Player appliance

---

*Part of the [RPi-AirPlayer Appliance](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance/wiki) project — secure, minimal, and open by design.*