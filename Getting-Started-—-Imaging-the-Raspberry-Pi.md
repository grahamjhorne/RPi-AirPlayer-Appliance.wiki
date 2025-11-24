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

<img width="674" height="485" alt="RPi-Imager" src="https://github.com/user-attachments/assets/b7522382-2542-41a8-bd09-e5d60243eb8f" />

---
## Step 2 — Choose the Right Components

### Device
Select your hardware — **Raspberry Pi 5** (primary) or **Raspberry Pi 4**.

<img width="579" height="398" alt="RPi-Device" src="https://github.com/user-attachments/assets/0c488eb5-ebbe-47ac-bba4-dd24f6d7dbb5" />

---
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

<img width="580" height="398" alt="RPi-OS" src="https://github.com/user-attachments/assets/37ce55b5-a2d2-4fbf-8ef5-dd4d23760112" />

---
### Storage
Click **Choose Storage** and select your SD card.  
**Confirm you have the correct device**—imaging will erase it completely.

---

## Step 3 — Edit Settings (Critical)

Before writing, click **EDIT SETTINGS**.  
This is where you define identity, credentials, and access.

<img width="528" height="167" alt="RPi-Edit" src="https://github.com/user-attachments/assets/9c6e8afb-041f-4c9c-83d4-97b15ad1fdcd" />

### General Tab
| Setting | Action | Reason |
|----------|---------|--------|
| **Hostname** | e.g. `instruments` | Identifies the appliance on your network. Choose something memorable and descriptive. |
| **Username & Password** | e.g. `airman` + strong password | Used for initial provisioning. SSH keys will handle access after first boot. |
| **Configure wireless LAN** | **Uncheck** | Wireless adds latency and jitter. Wired Ethernet provides consistent performance. |
| **Set locale settings** | **Check and configure** | Select your keyboard layout and timezone. The appliance syncs time automatically using this information. |

<img width="549" height="673" alt="RPi-General" src="https://github.com/user-attachments/assets/e8958ca7-767a-4115-83ae-88e7638cc624" />



**Network Configuration:**  
Connect both the Pi and your simulator PC to the same network switch for optimal latency. While a dedicated switch provides the best performance, any wired connection to your home network will work well.

### Services Tab
- **Enable SSH** ✅  
- Select **"Allow public-key authentication only."**

This configuration is critical for security. Public-key authentication prevents password brute-force attacks. Without it, your Pi will face thousands of automated login attempts daily from bots scanning the internet. A single misconfigured Pi can become a foothold for attackers on your entire network.

**Paste your public SSH key** into the provided field.  
If you don't yet have an SSH key pair, see [[Generating SSH Keys]]—it's a one-time setup that provides secure, password-free access to all your systems.

<img width="546" height="668" alt="RPi-Services" src="https://github.com/user-attachments/assets/d9d7e4cf-029e-4d75-b05b-9e8b49671cf6" />

---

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

## Next Steps

Your SD card is now ready. Insert it into your Raspberry Pi and power it on.

→ **[[Appliance Installation]]** — Follow this guide for first boot and the automated provisioning process

---

*Part of the [RPi-AirPlayer Appliance](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance/wiki) project — secure, minimal, and open by design.*