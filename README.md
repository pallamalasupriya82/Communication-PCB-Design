# Communication Interface PCB (RS485 / Web Logger) 🔌

The hardware design files for the **Industrial IoT Data Logger**. This PCB bridges industrial sensors with the embedded web server.

## 💡 Overview
While the software handles the web interface and CSV logging, this hardware ensures the physical connection is robust. It interfaces the microcontroller with industrial RS485/RS232 sensors and provides a stable platform for the WiFi/Ethernet telemetry.

## ⚡ Features
- **Industrial Interfaces:** On-board RS485 transceiver (MAX485/SP3485) for long-distance communication.
- **Isolation:** Protection circuitry to prevent high-voltage spikes from sensors damaging the microcontroller.
- **Compact Form Factor:** Designed to fit inside standard industrial DIN-rail enclosures.
- **Reliable Connectivity:** Uses screw terminals for secure field wiring.

## 🛠️ Tech Stack
- **Design Software:** KiCad
- **Protocols Supported:** RS485, UART, I2C
- **Hardware Core:** ESP32 / STM32 footprint

## 📂 Repository Contents
- **Schematics:** PDF and KiCad source files showing circuit logic.
- **Gerbers:** Manufacturing files for PCB fabrication.
- **3D Renders:** Visualizations of the final assembled board.
