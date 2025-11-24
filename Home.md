# AirPlayer Appliance for Flight Simulation

## Overview
In a realistic flight simulator environment, the goal is not simply to *play* but to **replicate the experience of actual flight**—building muscle memory, cockpit familiarity, and procedural discipline.  

To achieve that realism, a simulator setup typically includes physical flight controls such as a **yoke**, **rudder pedals**, and **throttle assemblies**, along with a dedicated **instrument panel** that mirrors the real aircraft layout.

---

## The Flight Instrument Layout
In a real cockpit, the **primary flight instruments**—known as the *six-pack*—include:

1. **Airspeed Indicator**  
2. **Attitude Indicator**  
3. **Altimeter**  
4. **Turn Coordinator**  
5. **Heading Indicator** or **HSI**  
6. **Vertical Speed Indicator**

Beyond these, the pilot also monitors **NAV/COM radios** and **engine instruments**, all of which occupy specific positions on the cockpit panel.

---

## The Challenge
When running advanced simulators such as **X-Plane 12**, the main computer has limited capacity to drive multiple displays.  
Rendering both the 3D flight environment and a full array of virtual instruments on separate screens can quickly overload even a high-performance PC.  

To preserve both **performance** and **realism**, the *visual world* (external view) should be separated from the *instrument world* (cockpit panel).

---

## The Solution: Air Manager and AirPlayer
**Air Manager** allows flight instruments to be rendered as independent, realistic gauges on separate screens.  

**AirPlayer**, its companion runtime, runs on a small, external computer—such as a **Raspberry Pi**—and connects to the simulator over the network.  
This allows instrument graphics to be generated and displayed **independently of the simulator’s main processing load**.

---

## The AirPlayer Appliance Concept
The Raspberry Pi is configured as a **self-contained AirPlayer appliance**:

- Connects to one or more dedicated instrument displays (e.g. two small monitors).  
- On power-up, it **automatically boots into AirPlayer**, requiring no keyboard or manual setup.  
- Presents the flight instruments exactly as they would appear in the aircraft cockpit.  
- Frees the main simulator PC from the overhead of driving extra instrument screens.

---

## The Outcome
This appliance transforms each instrument display into a **dedicated, purpose-built device**, much like the avionics in a real aircraft:

- Simply power it on — instruments appear in their correct configuration every time.  
- Enables full checklist operation and instrument scanning workflows using panels that visually and functionally match the real cockpit.  
- Provides both **technical efficiency** and **training authenticity**.

---

## Summary
The AirPlayer appliance serves as an **independent instrument-rendering system** for the flight simulator.  
By offloading instrument display processing to a Raspberry Pi, it:

- Enhances realism and cockpit immersion.  
- Reduces CPU and GPU load on the main simulator PC.  
- Creates a repeatable, reliable startup process with no manual configuration required.  

In essence, the appliance bridges the gap between **home-built simulators** and **professional training environments**, delivering a more authentic and efficient flying experience.

# Raspberry Pi Air Player Appliance

## Why this project exists
The Raspberry Pi Air Player Appliance is built for people who value **performance, simplicity, and security** over tinkering.  
Most flight-simulation setups run inside the Microsoft ecosystem, which means users rarely develop Unix or Linux experience. That gap is dangerous: mis-configured Raspberry Pis have become one of the easiest places for bad actors to hide.  

This project exists to fix that.  
It delivers a **professionally engineered, hardened Raspberry Pi 5 appliance** that runs Air Player headless, securely, and predictably — without requiring the user to learn Linux.

You don’t need to “admin” a Pi. You just image the SD card, boot, and it works.  
No passwords, no open ports, no unnecessary services. Just a **secure, fast, minimal appliance** doing one job flawlessly.

---

## The concept
An *appliance* is different from a general-purpose computer.  
- It does **one task** exceptionally well.  
- It exposes only what is necessary.  
- It can be rebuilt or replaced at any time from a trusted source image.  

The Air Player Appliance follows this philosophy: small, silent, headless, secure.  
It’s the professional alternative to the “plug-in-and-hope” hobby builds that fill forums and attract compromise.

---

## Core goals
- **Security first.** Hardened defaults that close every easy door before attackers even try.  
- **Zero-keyboard operation.** No console required — just image, boot, and stream.  
- **Performance by minimalism.** A stripped-down OS (Lite, no desktop, no Wayland) built purely for Air Player throughput.  
- **Reproducible builds.** Everything is open-source, scriptable, and auditable.  
- **Education through clarity.** Shows how a Pi *should* be configured when security actually matters.

---

## What success looks like
- A Raspberry Pi 5 (or 4) boots cleanly from a freshly imaged card.  
- First-boot provisioning locks it down, applies updates, enables key-only SSH, installs Air Player, and starts advertising on the network.  
- The device runs silently, headless, with predictable latency and zero user maintenance.  
- **Write activity to the SD card is almost completely eliminated** — logs are volatile, file-access timestamps are disabled, and the system runs primarily in memory.  
  This dramatically extends the lifespan of the SD card and keeps performance consistent.  
- When it’s time to rebuild, you just re-image the card — no mysterious state, no hidden drift.  

That’s an appliance.

---

## Quick start
This project targets **Raspberry Pi 5** as the primary platform (also runs on Pi 4).  
To create your appliance image, follow [[Getting Started — Imaging the Raspberry Pi]].

That guide covers:
- Choosing the correct model, OS, and storage in Raspberry Pi Imager  
- Customising hostname, user credentials, locale, and network  
- Enabling SSH with **public-key authentication only**  
- Why wired networking and a minimal OS are mandatory for both performance and security  

Once imaged, insert the card, power up, and the appliance provisions itself automatically.

---

## Security in brief
- Password authentication disabled — SSH keys only  
- Default user removed  
- Unattended security updates enabled  
- Minimal services (Air Player + mDNS + SSH)  
- UFW firewall and fail2ban active by default  
- Configuration is transparent and reproducible  

You can’t accidentally make it unsafe; you’d have to try.

---

## Philosophy
> *Convenience without security isn’t convenience — it’s negligence.*

Too many devices become attack footholds in homes and labs.  
Professionals don’t accept that risk, and neither should flight-sim enthusiasts.  

This appliance is **open, verifiable, and intentionally limited**:  
no corporate telemetry, no opaque binaries, no Windows-style hidden behaviour.  
It represents a simple idea — **technology should serve you, not the vendor**.  
Every line of code, every configuration, every choice is made for technical merit and public benefit, not commercial control.

---

## Next steps
➡ **[[Getting Started — Imaging the Raspberry Pi]]** – Create your first secure appliance image.  
➡ **[[Generating SSH Keys]]** – Set up professional-grade access.  
➡ **[[Configuring Air Player]]** – Fine-tune performance and audio output.  

---

*Part of the [RPi-Air Player Appliance](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance/wiki) project — secure, minimal, and open by design.*
