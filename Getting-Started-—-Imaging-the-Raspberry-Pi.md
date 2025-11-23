# Getting Started — Imaging the Raspberry Pi

## Purpose
Before this appliance can run, it needs a clean, hardened operating system on a micro-SD card.  
The goal is not to “set up a Raspberry Pi.” The goal is to **create a secure, minimal foundation** that the appliance can trust.

This process uses the official Raspberry Pi Imager — not because it’s clever, but because it’s consistent.  
You’ll use it once, correctly, and never have to think about it again.

---

## Supported hardware
- **Primary platform:** Raspberry Pi 5  
- **Also supported:** Raspberry Pi 4 (4 GB or better recommended)  

Performance on Pi 5 is exceptional; Pi 4 runs perfectly but with slightly longer provisioning times.

---

## Step 1 — Download the Raspberry Pi Imager
1. Go to [https://www.raspberrypi.com/software](https://www.raspberrypi.com/software).  
2. Install the Imager for your desktop OS.  
3. Insert the micro-SD card into your computer — directly or through an SD cradle.

When the Imager launches, you’ll see three buttons:  
**Choose Device**, **Choose OS**, and **Choose Storage**.  
You’ll press each exactly once.

---

## Step 2 — Choose the right components

### 🔹 Device
Select your hardware (Raspberry Pi 5 or 4).

### 🔹 Operating System
Select  
**Raspberry Pi OS (Lite) – 32-bit (Without Desktop)**

That choice matters:
- The desktop builds use **Wayland**, which breaks Air Player’s dependency on X-11.  
- “Lite” avoids every unnecessary package, saving CPU cycles and boot time.  
- Minimal OS = minimal attack surface = less to patch, less to fail.

### 🔹 Storage
Select your SD card — double-check the target before writing.

---

## Step 3 — Edit Settings (critical)

Before writing, click **Edit Settings**.  
This is where you define identity, credentials, and access.

### 🧭 General tab
| Setting | Action | Reason |
|----------|---------|--------|
| **Hostname** | e.g. `instruments` | Identifies the appliance on your network. |
| **Username & Password** | e.g. `airman` + strong password | Used once for provisioning; SSH keys take over later. |
| **Configure wireless LAN** | **Untick** | Wireless adds latency and jitter. Use wired Ethernet through a **dedicated switch** shared with your simulator. |
| **Set locale settings** | **Tick and configure** | Select keyboard and timezone; the appliance syncs time automatically from this. |

### 🛡 Services tab
- **Enable SSH** ✅  
- Select **“Allow public-key authentication only.”**

That single checkbox is the difference between *secure by default* and *compromised by lunch*.  
Public-key authentication eliminates password brute-force attacks and fits professional automation.

If you don’t yet have an SSH key pair, see [[Generating SSH Keys]] — it’s a one-time setup, and once done, it “just works.”

---

## Step 4 — Write the image
Click **Save**, then **Write**.  
Confirm the target and let the Imager do its job.  
When it reports success, eject the card safely and insert it into your Raspberry Pi.

---

## Step 5 — First boot
1. Connect the Pi to the **dedicated network switch** (no Wi-Fi).  
2. Power it on.  
3. The first-boot provisioning will automatically:
   - Apply OS updates  
   - Lock or remove the default `pi` user  
   - Enforce SSH-key-only access  
   - Install and configure Air Player and mDNS  
   - Enable the firewall and fail2ban  
   - Register logs for local or remote inspection  

You’ll see nothing on screen — that’s the point.  
It’s a headless appliance, not a workstation.

---

## Step 6 — Verification
From your main system, SSH to the hostname you set earlier:  
```bash
ssh airman@instruments.local
