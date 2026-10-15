# Autonomous Reconnaissance Rover with Gas and Metal Detection

<div align="center">

[![GitHub Repository](https://img.shields.io/badge/GitHub-Repository-00f0ff?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ALWINTR/Autonomous-Reconnaissance-Rover-with-Gas-and-Metal-Detection)
[![Developer](https://img.shields.io/badge/Developer-Alwin_T_R-0284c7?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alwintr)
[![Portfolio](https://img.shields.io/badge/Portfolio-alwintr.github.io-00f0ff?style=for-the-badge&logo=googlechrome&logoColor=black)](https://alwintr.github.io)
[![License](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](LICENSE)

</div>

> Long-range tele-operated reconnaissance vehicle featuring real-time wireless video transmission, hazardous combustible gas leak detection, and inductive metal proximity sensing for dangerous environments.

---

## 📌 Executive Overview

Long-range tele-operated reconnaissance vehicle featuring real-time wireless video transmission, hazardous combustible gas leak detection, and inductive metal proximity sensing for dangerous environments. This repository contains production-ready firmware implementations, hardware wiring pinouts, signal conditioning routines, and real-time telemetry pipelines engineered for reliable physical operation.

- **Primary Domain**: Robotics
- **Microcontroller & Hardware Core**: ESP32 / Dual-Core
- **Specialization**: Robotics
- **Live Specs & BOM Viewer**: [alwintr.github.io](https://alwintr.github.io)

---

## 📐 System Architecture & Signal Flow

```
+----------------+      Wi-Fi UDP Video Stream      +--------------------+
|  ESP32 Cam/AP  | <==============================> |  Remote Web HUD    |
+-------+--------+                                  +--------------------+
        |
        | UART Telemetry / Command Bus
        v
+----------------+       PWM Drive Signals          +--------------------+
|  Arduino Uno   | -------------------------------> |  Dual L298N Driver | ===> 4WD Chassis
+-------+--------+                                  +--------------------+
        |
        +---> [MQ-2 Gas Sensor]       (Analog ADC / Interrupt Alert)
        +---> [Inductive Metal Sensor] (Digital High-Speed Proximity)
```

---

## 📋 Hardware Bill of Materials (BOM)

| Component Name | Operating Voltage | Interface / Functionality |
| :--- | :--- | :--- |
| **ESP32-CAM Module** | `5V DC` | Wi-Fi 802.11 b/g/n, OV2640 Video Stream |
| **Arduino Uno R3 (ATmega328P)** | `5V DC` | Motor Coordination & Sensor ADC |
| **Dual L298N Dual H-Bridge** | `12V DC Input` | 2A per channel motor driver |
| **MQ-2 Gas Sensor** | `5V DC` | Flammable gas & smoke detection |
| **Inductive Proximity Sensor** | `6-36V DC (Opto-Isolated)` | Ferrous metal sensing |

---

## 🔌 Circuit Pinout & Microcontroller Interconnect

| MCU Pin / Channel | Peripheral Pin | Signal Function / Bus |
| :--- | :--- | :--- |
| `ESP32 GPIO 1 / 3` | `Arduino Pin 0 / 1` | Hardware Serial Telemetry Bus |
| `Arduino Pin 5, 6, 9, 10` | `L298N IN1..IN4` | Hardware PWM Speed Control |
| `Arduino Analog A0` | `MQ-2 Analog Out` | Gas Concentration ADC Input |
| `Arduino Digital Pin 2` | `Inductive Proximity Out` | External Hardware Interrupt INT0 |

---

## ⚙️ Firmware Architecture & Control Logic

Dual-microcontroller architecture separating high-speed Wi-Fi video streaming on ESP32 from real-time low-latency motor PWM and sensor interrupt handling on Arduino Uno.

### Key Firmware Capabilities:
- **Zero-Blocking Architecture**: Real-time non-blocking scheduling eliminating delay() deadlocks.
- **Hardware Interrupt Servicing**: Microsecond-precision edge-triggered pulse detection and safety shutoffs.
- **Diagnostic Telemetry**: Continuous serial datastreaming and state-machine transition logging.

---

## 📁 Repository Structure

```
Autonomous-Reconnaissance-Rover-with-Gas-and-Metal-Detection/
├── .gitignore
├── LICENSE
├── spybot motor control.ino
├── spybot sensor control.ino
├── SpyBot-Metal-Gas-Detection
└── README.md
```

---

## 🚀 Build & Deployment Instructions

### 1. Hardware Assembly
- Verify common system ground across all microcontrollers, drivers, and peripheral sensor boards.
- Ensure dedicated power supply rails match the operating voltage specified in the Hardware Bill of Materials.

### 2. Firmware Compilation & Flashing
```bash
# Clone the repository
git clone https://github.com/ALWINTR/Autonomous-Reconnaissance-Rover-with-Gas-and-Metal-Detection.git

# Navigate to the project directory
cd Autonomous-Reconnaissance-Rover-with-Gas-and-Metal-Detection
```

- Open the project in **Arduino IDE**, **PlatformIO**, or **ESP-IDF**.
- Select the target board configuration and COM port.
- Compile and upload firmware directly to the microcontroller.

---

## 👨‍💻 Author

**Alwin T R** — Robotics & Automation Engineer  
- 💼 **LinkedIn**: [linkedin.com/in/alwintr](https://www.linkedin.com/in/alwintr)  
- 🌐 **Interactive Portfolio**: [alwintr.github.io](https://alwintr.github.io)  
- 🐙 **GitHub**: [github.com/ALWINTR](https://github.com/ALWINTR)  
- ✉️ **Direct Email**: [alwintr2003@gmail.com](mailto:alwintr2003@gmail.com)

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
