<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/header-still.webp">
  <img src="assets/header.webp" width="100%" alt="A yellow robot arm on a rail writes the name Angelo Rison in glossy black plastic.">
</picture>

# Robotics engineer in Thrissur, Kerala

I design the mechanism, the circuit board and the firmware. I work on contract and take freelance projects.

**[Hire me on Upwork](https://www.upwork.com/freelancers/~012d47d8a0a92aa23e)**, message me on [LinkedIn](https://www.linkedin.com/in/angelorison/), or find my other links on [Linktree](https://linktr.ee/roskuttan).

## Robots

**Exoskeleton firmware.** At Astrek Innovations I worked full-time on the firmware of an exoskeleton for people with paralysis: motor control, sensor and hardware integration, and system tuning.

**Underwater ROV.** I designed and built this inspection vehicle for Smart India Hackathon 2023, from the mechanics to the software. A teammate helped with the ESC CAD, and the team paid for the ₹1.3 lakh build.

**EV charging arm.** A 6-axis arm with cycloidal drives that plugs in a charger. I did all the CAD in Fusion 360 and the simulation in Gazebo. It was designed and simulated, not manufactured.

**Mars rover.** An autonomous rover, built with my team for the ISRO Robotics Challenge 2024.

## Side projects

I build these in my free time, many with AI assistance.

<a href="https://github.com/roskuttan/DragonSlayer"><img src="assets/dragonslayer.webp" width="100%" alt="A black laptop on a blue surface. Its screen shows DragonSlayer with CPU and GPU temperatures, the fan speed and the battery limit."></a>

### [DragonSlayer](https://github.com/roskuttan/DragonSlayer)

Fan, battery and keyboard control for the MSI GF63 Thin, in place of MSI Dragon Center. Tested on my own 10UC: the idle fan used to jump between about 2,500 and 2,900 RPM, and now it stays near 1,800. Written in Rust, for Windows and Linux.

<br>

<a href="https://github.com/falkonda/PartScript"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/gearbox-still.webp">
  <img src="assets/gearbox.webp" width="100%" alt="A red planetary gearbox with five white gears turning around a black one. Its output plate and hand wheel lie behind it.">
</picture></a>

### [PartScript](https://github.com/falkonda/PartScript)

A small scripting language for 3D parts, written in Rust. A short script becomes an exact solid, ready as STEP, STL or 3MF. This gearbox is one of its examples: ten turns of the hand wheel give three turns out. PartScript is part of [Falkonda](https://github.com/falkonda), my open-source tools for designing circuit boards and 3D parts.

<br>

<a href="https://github.com/roskuttan/open_vettam_15CCT"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/lamp-still.webp">
  <img src="assets/lamp.webp" width="100%" alt="A round white board with spiral rows of LEDs. The light changes slowly from warm to cool white.">
</picture></a>

### [open_vettam_15CCT](https://github.com/roskuttan/open_vettam_15CCT)

An open-source ceiling light that changes from warm 3000 K to cool 5000 K. It has 84 LEDs on a 130 mm board and an ESP32-C6 to control them. Still in design.

<br>

### More code

**[mmWave Zigbee sensor](https://github.com/roskuttan/xiao_24Ghz_mmwave_zigbee_Example)** tells my Home Assistant when someone is in the room, with a 24 GHz radar on a Seeed XIAO.

**[zenoh-pico on NuttX](https://github.com/roskuttan/zenoh-pico-nuttx/tree/feature-nuttx-support-legecy-incomplete)** is my port for messages between a robot and its microcontrollers. It builds inside NuttX but does not work end to end yet. There is also [example code](https://github.com/roskuttan/zenoh-nuttx-examples).

## What I work with

| Area | Tools |
|---|---|
| **Firmware** | C, C++, Rust, NuttX, ESP32, STM32, motor control, CAN, I2C, SPI, UART |
| **Mechanics** | Fusion 360, 3D printing |
| **Circuit boards** | KiCad |
| **Robot software** | ROS 2, Zenoh, Gazebo, Python, Linux |

To start a project, [hire me on Upwork](https://www.upwork.com/freelancers/~012d47d8a0a92aa23e) or [write to me on LinkedIn](https://www.linkedin.com/in/angelorison/).

<sub>All pictures here are renders. The arm was modelled in PartScript for this page. The gearbox and the lamp come from their own project files, and the laptop screen shows DragonSlayer in its demo mode.</sub>
