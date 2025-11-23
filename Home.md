# Getting Started — Imaging the Raspberry Pi

## Supported hardware
- **Primary target:** Raspberry Pi 5  
- **Also supported:** Raspberry Pi 4 (4 GB or better recommended)  

This process prepares the micro-SD card with a minimal, secure base operating system for the Air Player Appliance.  
The goal is not to create a general-purpose Pi but a **dedicated, fast, and hardened appliance**.  

---

## Step 1 — Download and start Raspberry Pi Imager
1. Download the official **Raspberry Pi Imager** from [https://www.raspberrypi.com/software](https://www.raspberrypi.com/software).  
2. Insert the **micro-SD card** into your computer (directly or in an SD-card cradle).  
3. Launch the Imager — you’ll see three primary buttons to configure:
   1. **Choose Device**
   2. **Choose OS**
   3. **Choose Storage**

---

## Step 2 — Select hardware and operating system
1. Click **Choose Device** and select your model (Raspberry Pi 5 or 4).  
2. Click **Choose OS** and scroll to select  
   **“Raspberry Pi OS (Lite) – 32-bit (Without Desktop)”**.  
   - *Why Lite?* The desktop versions use Wayland rather than X-11, which is **incompatible with Air Player**.  
   - *Why minimal?* The appliance must be fast, predictable, and free from unnecessary services.

3. Click **Choose Storage** and select your SD card.

---

## Step 3 — Edit custom settings
Click **Edit Settings** before writing the image.  
This opens the **OS Customisation** window with several tabs.  

### ✳️ General tab
| Setting | Action | Notes |
|----------|---------|-------|
| **Set hostname** | e.g. `instruments` | This identifies the appliance on your network. |
| **Set username and password** | e.g. `airman` + strong password | Choose a strong password; this user becomes the local admin. |
| **Configure wireless LAN** | **Untick** | Wireless adds latency and jitter. Use a **wired connection** through a **dedicated network switch** linking simulator and appliance for best responsiveness. |
| **Set locale settings** | **Tick** and configure | Select your keyboard layout and time zone. Network time synchronisation will align to this zone automatically. |

---

### 🛡 Services tab
This step is critical for security and automation.  

- **Tick** ✅ `Enable SSH`  
- Select **“Allow public key authentication only.”**

This method:
- Eliminates password attacks.
- Works seamlessly with automation and management.
- Reflects the standard used by security professionals.

> If you haven’t yet created an SSH key pair, the wiki includes a section **[[Generating SSH Keys]]** with step-by-step instructions.  
> Once your public key is provided here, secure access will “just work” every time.

---

## Step 4 — Write the image
Click **Save** to close the settings window, then click **Write**.  
Confirm the target card when prompted — this will **erase all data** on the card.  
The Imager will write and verify the image.  

When it completes, safely eject the SD card and insert it into your Raspberry Pi.

---

## Step 5 — First boot
1. Connect the Pi to the **dedicated network switch** shared with your simulator host.  
2. Power on.  
3. The appliance will perform its **first-boot provisioning**:
   - Initial system updates.  
   - Firewall and SSH configuration.  
   - Air Player installation.  
   - Hostname and user configuration per your custom settings.

No keyboard, monitor, or Linux knowledge required — the provisioning scripts handle it all.

---

## Result
You now have a **secure, minimal Raspberry Pi appliance** ready to act as an Air Player endpoint.  
From here, continue with the next wiki page: **[[Configuring the Air Player Service]]**.

---

## Notes and rationale
This imaging approach:
- Guarantees a consistent base environment.  
- Prevents Wayland/X-11 conflicts with Air Player.  
- Reduces attack surface to the bare minimum.  
- Simplifies onboarding for users without Linux experience.  

---

*This page is part of the [RPi-AirPlayer-Appliance](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance/wiki) project — a professional-grade, open, and secure design for flight-simulation hardware.*
