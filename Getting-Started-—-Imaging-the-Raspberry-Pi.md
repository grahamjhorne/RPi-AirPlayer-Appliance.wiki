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
Select your hardware — **Raspberry Pi 5** (primary) or **Raspberry Pi 4**.

### 🔹 Operating System
Click **Choose OS** → scroll down and select **Raspberry Pi OS (other)** → then choose  
**“Raspberry Pi OS Lite (64-bit)”**

The description under that option reads:  
> *A port of Debian Trixie with no desktop environment (compatible with Raspberry Pi 3/4/400/5)*

That is the **only** version that meets this project’s design goals.

Why this specific OS:
- The full desktop builds use **Wayland**, which is incompatible with Air Player.  
- “Lite (64-bit)” provides a clean, headless base with zero bloat and full compatibility with Pi 5 hardware.  
- A smaller footprint means faster boot, fewer updates, and a smaller attack surface.

### 🔹 Storage
Click **Choose Storage** and select your SD card.  
Confirm you have the right device — imaging will erase it completely.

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

## Step 5 — First boot and network identity

When you power on the Pi for the first time, it will obtain a **dynamic IP address** from your network’s DHCP server.  
That address is visible on whatever display you have connected during first boot.

Write it down — you’ll need it to connect.

Dynamic addresses are convenient for casual use but unpredictable and insecure for appliances.  
An appliance needs a **fixed, known address** so it can be trusted by firewalls and referenced by other systems.

So, the boot sequence is:

1. DHCP assigns a temporary address.  
2. You connect once using that address.  
3. You then configure the **static, permanent IP** that the appliance will keep forever.

Example:

```bash
ssh airman@192.168.5.131

---

