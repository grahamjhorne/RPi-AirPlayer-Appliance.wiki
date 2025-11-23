# RPi-AirPlayer-Appliance

The **RPi-AirPlayer-Appliance** project turns a Raspberry Pi into a **dedicated, minimal, low-latency appliance** for AirPlayer-based flight instrumentation.

- **Primary target**: Raspberry Pi 5  
- **Compatible**: Raspberry Pi 4  

Originally, this project assumed you would **re-image the micro-SD card** each time you rebuilt the appliance. However, AirPlayer licensing treats each re-image as a **new installation**, which is undesirable.

To address this, the project now focuses on **idempotent configuration**:

- The Raspberry Pi Imager is used **only once** to place a minimal OS on the SD card.
- All appliance configuration is performed by the `setup.sh` script.
- You can **re-run `setup.sh` at any time** (for upgrades or recovery) **without re-imaging** the SD card and without triggering new AirPlayer licensing.

The original `install.sh` script has been renamed to **`setup.sh`** to reflect this idempotent, re-runnable behaviour.

---

## 📋 Setup Overview

High-level steps to get the appliance running:

1. **Prepare the SD Card Image**  
   Use Raspberry Pi Imager to install a minimal, headless OS image (Lite, no desktop), with SSH public key authentication enabled.  
   → [Preparing the SD Card »](./Preparing-the-SD-Card)

2. **First Boot and Network**  
   - Insert the SD card into the Raspberry Pi.  
   - Connect the Pi via **wired Ethernet** to a **dedicated network switch** that also connects the flight simulator PC.  
   - Power on the Pi and connect via SSH using your configured username and SSH key.

3. **Clone the Repository and Run `setup.sh`**  
   On the Raspberry Pi:
   ```bash
   git clone <your-repo-url> RPi-AirPlayer-Appliance
   cd RPi-AirPlayer-Appliance
   ./setup.sh
