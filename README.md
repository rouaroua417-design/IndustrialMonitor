# IndustrialMonitor
Embedded System for Industrial Machine Monitoring
# IndustrialMonitor
### Embedded System for Industrial Machine Monitoring

## 1. Project Overview

IndustrialMonitor is an embedded electronics project developed during a summer internship at Nexans Autoelectric.

The project focuses on designing an electronic monitoring system for industrial machines, combining environmental sensing, embedded processing, communication interfaces, and status indication.

The system is based on an STM32 microcontroller and integrates hardware design, PCB development, firmware programming, and circuit simulation.

## 2. Project Objectives

- Monitor environmental conditions around industrial machines.
- Measure temperature and humidity.
- Process sensor data using an embedded microcontroller.
- Enable data communication through an RS-485 interface.
- Provide visual machine status indication.
- Develop a compact electronic solution for industrial monitoring.

## 3. Hardware Components

| Component | Description |
|---|---|
| STM32F103C8Tx | Main microcontroller |
| SHT30 | Temperature and humidity sensor |
| SP3485 | RS-485 communication transceiver |
| AMS1117 | 5V to 3.3V voltage regulator |
| LEDs | Visual status indicators |
| Buzzer | Optional audible alert |

## 4. Hardware Architecture

The electronic system is organized into several functional blocks:

- **Power Supply:** 5V input with 3.3V regulation.
- **Processing Unit:** STM32F103C8Tx microcontroller.
- **Sensing Unit:** SHT30 temperature and humidity sensor.
- **Communication Unit:** SP3485 RS-485 interface.
- **Indication Unit:** LEDs and optional buzzer.

## 5. Embedded Firmware

The project includes embedded firmware development for the STM32 microcontroller.

The firmware is intended to manage:
- Microcontroller peripheral configuration.
- Sensor data acquisition.
- Environmental measurement processing.
- Communication interface management.
- System status monitoring.

**Programming language:** C

## 6. Electronic Design and PCB Development

The hardware design was developed using KiCad.

The design activities include:
- Electronic schematic development.
- Component integration and interconnection.
- PCB layout design.
- Power supply and communication circuit integration.

## 7. Simulation and Validation

Partial circuit simulation and validation activities were carried out during the project.

This section will include the available simulation results and technical observations.

## 8. Tools and Technologies

- KiCad – Electronic schematic and PCB design.
- STM32 development tools – Embedded firmware development.
- C – Embedded programming.
- Circuit simulation tools – Circuit analysis and validation.

## 9. Skills Applied

- Embedded Systems
- Electronic Circuit Design
- PCB Design
- Microcontroller Programming
- Industrial Communication
- Hardware Integration
- Technical Documentation

## 10. Project Context

**Project:** IndustrialMonitor  
**Context:** Summer Internship  
**Company:** Nexans Autoelectric  
**Field:** Embedded Systems and Industrial Electronics

## 11. Future Improvements

- Complete circuit simulation and validation.
- Perform hardware testing.
- Improve industrial communication.
- Extend monitoring and diagnostic functionalities.

---

*This repository presents the technical work and project documentation developed during the internship.*
