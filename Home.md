# Air Player RPi Appliance For Flight Simulators

## What This Is

A **secure, headless [Sim Innovations](https://www.siminnovations.com/) Air Manager and AirPlayer appliance running on Raspberry Pi** that runs  to display flight simulator instruments on dedicated screens—without loading down your main simulator PC.

Image the SD card, boot, run the build process and it works. No keyboard required, no manual setup, no compromise on security.

---

## Why Flight Simulation Training Matters

### Beyond Gaming: Building Real Skills

Serious flight simulation isn't about entertainment as it's more about **procedural training, muscle memory, and instrument proficiency**. Professional and student pilots use simulators to:

- Practice emergency procedures without risk
- Build instrument scan patterns that become automatic
- Develop checklist discipline and flow checks
- Maintain currency between real flights
- Learn new aircraft systems before stepping into the cockpit

The goal is simple: when you're in the real aircraft, **your hands should know where to go without thinking**.

<img width="1250" height="703" alt="Cessna-173-6-pack" src="https://github.com/user-attachments/assets/8d0ae395-3059-4796-a067-35e4fd3e8d72" />

### The Instrument Scan: Why Layout Matters

In instrument flight, pilots don't stare at one gauge—they **scan** across multiple instruments in a specific pattern, building a mental picture of the aircraft's state:

1. **Airspeed** — Am I flying too fast or too slow?
2. **Attitude** — Is my pitch and bank angle correct?
3. **Altimeter** — Am I at the right altitude?
4. **Heading** — Am I on course?
5. **Vertical Speed** — Am I climbing or descending as planned?
6. **Turn Coordinator** — Are my turns coordinated?

This scan happens **every few seconds** during flight. The instruments must be in their correct physical positions—just as they are in the real aircraft—so your eyes learn the pattern and your brain can process the information instantly.

### Why Multiple Screens Transform Training

A single screen showing everything at once creates a fundamental problem: **nothing is where it should be**.

In a real cockpit:
- The **primary flight instruments** are directly in front of you at eye level
- **Radio and navigation equipment** is typically to your right or in a centre stack
- **Engine instruments** occupy a separate cluster
- **Each gauge has a specific physical location** relative to your body and controls

When you practice on a single screen, you're not building the correct muscle memory. Your eyes scan *pixels*, not *positions*. When you transition to a real aircraft, you have to relearn everything.

**Multiple dedicated displays solve this**:

- **Instrument panel screen**: Shows the six-pack exactly as arranged in the aircraft you're training for
- **Radio/navigation screen**: NAV/COM radios, GPS, autopilot controls in their proper positions  
- **Engine/systems screen**: Oil pressure, fuel flow, electrical systems where you'd find them in the real plane
- **Main simulator display**: The outside world—runway, weather, terrain—just as you'd see through the windscreen

Now your scan pattern matches reality. Glance down-left for airspeed, centre for attitude, down-right for altimeter—**exactly as you would in the aircraft**. Your brain builds the correct spatial map. Your hands reach for controls in the right locations. The training transfers directly to real flight.

### The Professional Training Standard

Walk into any professional flight training centre and you'll see the same principle: **instruments are separate physical systems**. A Boeing 737 simulator doesn't render the EICAS display on the same screen as the outside world—it's a dedicated panel in the correct location.

This appliance brings that same standard to home simulators. It's not luxury; it's **effective training methodology**.

---

## The Technical Problem

This realistic, multi-screen setup creates a performance challenge.

Advanced flight simulators like X-Plane 12 demand serious GPU and CPU resources to render:
- Detailed 3D aircraft models with accurate lighting
- Realistic weather and atmospheric effects  
- High-resolution terrain and scenery
- Complex flight dynamics calculations

When you ask the **same computer** to simultaneously drive multiple instrument displays with animated gauges, digital readouts, and smooth updates at 30-60 FPS, something has to give. You face:

- **Frame rate drops** in the outside view
- **Stuttering instruments** that break immersion
- **GPU bottlenecks** that limit scenery quality
- **Heat and power load** that stresses your system

Real aircraft don't work this way. The glass displays and steam gauges aren't rendered by the same computer that manages flight controls—they're independent systems. Your simulator should mirror this architecture.

**Additionally**, most flight sim enthusiasts work primarily in Windows and may not have deep Linux experience. This creates a security gap: mis-configured Raspberry Pis are common entry points for attackers. A properly hardened appliance solves both problems at once.

---

## The Solution

This project provides a **professionally configured Raspberry Pi 5 (or 4)** that:

- **Offloads instrument rendering** to a dedicated device over your network
- **Displays instruments in their correct physical positions** across multiple screens
- **Boots automatically** into Air Player with no manual intervention
- **Runs securely** with hardened defaults, key-only SSH, firewall, and automatic security updates
- **Minimises SD card wear** through volatile logging and optimised file access
- **Requires zero Linux knowledge** to deploy—just image and boot

You get the realism of a physical instrument panel without compromising your simulator's performance or your network's security.

---

## How It Works

### The Separation of Concerns

**Your main simulator PC** handles:
- 3D graphics (outside world, aircraft exterior, weather)
- Flight dynamics calculations
- Scenery loading and rendering
- Audio and weather engine

**The Air Player appliance** handles:
- All instrument panel graphics
- Gauge animations and updates
- Display output to dedicated screens
- Network communication with the simulator

This division mirrors real aircraft architecture and delivers measurably better performance on both sides.

### Hardware Setup
1. Raspberry Pi 5 (or 4) running Raspberry Pi OS Lite (64-bit, no desktop)
2. Connected via Ethernet to your network
3. Drives one or more displays showing Sim Innovations Air Manager instrument panels positioned to match your aircraft

### Software Stack
- **[Air Manager/Air Player](https://siminnovations.com/wiki/index.php/Air_Player_5.x_Desktop_Installation)** renders realistic flight instruments
- **mDNS (Avahi)** provides automatic network discovery
- **SSH** with public-key authentication only (passwords disabled)
- **UFW firewall** and **fail2ban** protect against common attacks
- **Unattended upgrades** keep security patches current

### First Boot Process
The appliance provisions itself automatically:
- Applies system hardening
- Installs Sim Innovations Air Manager dependencies and Air Player
- Configures networking and security services
- Starts advertising on the network
- Begins streaming instruments immediately

Power on, and your instruments are ready—every single time.

---

## Key Features

### Training Effectiveness
- **Correct spatial layout** builds proper scan patterns
- **Dedicated instrument displays** match real cockpit geometry
- **Smooth, responsive gauges** maintain immersion during critical phases
- **Checklist-driven workflows** become practical with proper panel arrangement

### Performance
- Simulator PC freed to render high-quality scenery and weather
- Consistent frame rates during instrument-intensive operations
- Reduced system heat and power consumption
- Minimal network latency over wired Ethernet

### Security
- SSH access via public keys only—no password authentication
- Default user removed during provisioning
- Automatic security updates enabled
- Minimal attack surface (only essential services running)
- Firewall and intrusion detection active by default

### Reliability
- Volatile logging and disabled file timestamps extend SD card lifespan
- Reproducible builds—re-image anytime from trusted source
- No hidden state or configuration drift
- Headless operation—no monitor or keyboard needed

### Simplicity
- Zero Linux administration required
- No manual configuration after imaging
- Works exactly the same way every time
- Professional-grade results without professional-grade knowledge

---

## Getting Started

### Prerequisites
- Raspberry Pi 5 (recommended) or Pi 4
- High-quality micro-SD card (32GB+ recommended)
- Ethernet connection to your network
- SSH key pair for secure access
- One or more displays for instrument panels

### Next Steps

1. **[[Getting Started — Imaging the Raspberry Pi]]** — Create your appliance image using Raspberry Pi Imager
2. **[[Generating SSH Keys]]** — Set up secure, password-free authentication
3. **[[Configuring Air Player]]** — Fine-tune performance and connect to your simulator
4. **[[Designing Your Panel Layout]]** — Match your instrument arrangement to your target aircraft

That's it. Image, boot, fly.

---

## Design Philosophy

This appliance follows a simple principle: **do one thing exceptionally well**.

An appliance isn't a general-purpose computer—it's a purpose-built device that exposes only what's necessary and can be rebuilt from a trusted image at any time. This approach delivers both performance and security without requiring ongoing maintenance.

### Why Security Matters

Home lab devices—including Raspberry Pis—have become common targets for attackers looking for easy entry points into networks. This project demonstrates that security and usability don't have to conflict. By applying professional security practices from the start, the appliance provides peace of mind alongside performance.

### Open and Transparent

Every configuration choice is documented, scriptable, and auditable. No corporate telemetry, no opaque binaries, no hidden behaviour. The code is open-source, the decisions are explained, and the system serves your needs—not a vendor's interests.

---

## What Success Looks Like

- Power on the Pi and instruments appear in their correct positions, every time
- Your eyes automatically scan the panel in the same pattern you'd use in the real aircraft
- Checklist items flow naturally because switches and gauges are where they belong
- Your main simulator PC runs smoother without the burden of extra displays
- The appliance runs silently for months without intervention
- When you transition to actual flight training, the cockpit feels familiar

That's what effective simulation training should deliver.

---

*Part of the [RPi-AirPlayer Appliance](https://github.com/grahamjhorne/RPi-AirPlayer-Appliance/wiki) project — secure, minimal, and open by design.*