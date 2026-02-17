# Pages
- [Installation (OctoPi Setup)](https://github.com/SebastianVenter21/HotBox/wiki/Installation-(OctoPi-Setup))
- [Flashing ESP32 Firmware](https://github.com/SebastianVenter21/HotBox/wiki/Flashing-the-ESP32-Firmware)
- [Daemon Setup](https://github.com/SebastianVenter21/HotBox/wiki/Daemon-Setup)
- [OctoPrint Plugin Setup](https://github.com/SebastianVenter21/HotBox/wiki/OctoPrint-Plugin-Setup)
- [Troubleshooting](https://github.com/SebastianVenter21/HotBox/wiki/Troubleshooting)

## Project Overview - Enclosure Temperature Controller

This project implements an embedded **PID-based temperature control system** for a heated **3D printer enclosure**, developed for applications within **EMSS Antennas**.

The goal of the controller is to maintain a stable and controlled enclosure environment during printing, improving print reliability and material performance.

The system is built around an **ESP32 microcontroller**, which continuously monitors enclosure temperature and automatically regulates:

- A heating element (PWM controlled)  
- An exhaust fan for active cooling and airflow management  

Using a closed-loop **PID control algorithm**, the enclosure temperature can be held precisely at a user-defined setpoint, ensuring smooth transitions between heating and cooling modes.

---

### Why Enclosure Temperature Control Matters

Many engineering-grade filament materials (such as **ABS, ASA, Nylon, and Polycarbonate**) are highly sensitive to uneven cooling and temperature gradients. Without a controlled enclosure, prints often suffer from:

- Corner lifting and warping  
- Layer delamination and cracking  
- Reduced inter-layer bonding strength  
- Inconsistent surface finish  

By maintaining a warm and uniform ambient temperature, this controller helps ensure that printed parts cool gradually and evenly, leading to:

- **Reduced warping during cooldown**  
- **Improved layer adhesion and structural integrity**  
- **More repeatable, high-quality prints**  

---

### System Capabilities

The enclosure controller provides:

- Real-time temperature monitoring via a digital sensor  
- Automatic PID-based heater regulation  
- Exhaust fan control for cooling and airflow  
- Safety shutdown limits for over-temperature conditions  
- Full remote operation through the OctoPrint web interface  

# Pages
- Installation (OctoPi Setup)
- Flashing ESP32 Firmware
- Daemon Setup
- OctoPrint Plugin Setup
- STL Enclosure Assembly
- Troubleshooting
