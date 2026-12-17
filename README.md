# 🚦 Emergency Traffic Light Preemption System
### ESP-NOW & IoT-Based Intelligent Emergency Vehicle Traffic Control

An intelligent traffic management system designed to prioritize emergency vehicles at road intersections using ESP32 microcontrollers, ESP-NOW wireless communication, MQTT, and Raspberry Pi-based monitoring.

The system aims to reduce emergency vehicle delays by coordinating traffic signals and providing a dedicated route towards the hospital.

---

## 📌 Project Overview

Conventional traffic signals can delay ambulances and other emergency vehicles, particularly at busy intersections.

Our project proposes an intelligent Emergency Traffic Light Preemption System that detects an approaching emergency vehicle, coordinates traffic signals, and provides a safer passage through the junction.

The system combines embedded systems, wireless communication, IoT monitoring, and intelligent route management.

## 🎯 Project Objectives

- Prioritize emergency vehicles at intersections.
- Coordinate four directional traffic signals.
- Enable wireless communication between ESP32 controllers.
- Implement safe traffic signal transitions.
- Monitor junction activity through a Raspberry Pi-based dashboard.
- Explore intelligent hospital-distance estimation.

## 🏗️ System Architecture

The proposed system consists of three major units:

### 1. Vehicle Unit
- ESP32-based emergency vehicle transmitter.
- Siren activation switch.
- ESP-NOW emergency beacon transmission.
- Periodic emergency signal broadcasting (200 ms interval in the firmware design).

### 2. Junction Control Unit
- Four directional traffic signal positions: North, East, South and West.
- ESP32-based traffic signal control.
- ESP-NOW communication.
- Finite State Machine (FSM) for signal coordination.
- Emergency route prioritization.

### 3. Monitoring Unit
- Raspberry Pi 5.
- Monitoring/gateway ESP32.
- MQTT communication over Wi-Fi.
- Flask and Socket.IO dashboard.
- Traffic event monitoring and data logging.

**Hardware architecture note:** The project diagrams describe four directional ESP32 signal controllers, in addition to the vehicle and monitoring ESP32 units. The supplied firmware is organized into vehicle, junction-controller and monitoring-unit modules. The exact deployed board-to-firmware mapping should be confirmed against the final hardware setup.

## ⚙️ Working Principle

1. The ambulance driver activates the emergency siren switch.
2. The vehicle ESP32 broadcasts an emergency beacon.
3. The junction controller receives and processes the emergency information.
4. The system identifies the required direction and route.
5. Traffic signals transition through safe intermediate states.
6. Conflicting traffic movements are stopped.
7. The emergency vehicle receives a priority passage.
8. The system resumes normal traffic operation after emergency clearance.
9. Monitoring information is transmitted to the Raspberry Pi dashboard.

### Example Scenario

An ambulance approaches the junction from the North and needs to turn left towards a hospital located to the West.

The system coordinates the junction signals to clear the required route and stop conflicting traffic movements before allowing the ambulance to proceed.

## 🔄 Traffic Signal Control – FSM

The system uses a Finite State Machine to manage traffic signal transitions.

**Normal → Yellow → All-Red → Emergency Green → Resume**

This structured transition helps prevent conflicting traffic movements during emergency prioritization.

## 🧰 Technologies Used

| Category | Technologies |
|---|---|
| Microcontrollers | ESP32 |
| Wireless Communication | ESP-NOW |
| IoT Communication | MQTT |
| Monitoring Hardware | Raspberry Pi 5 |
| Dashboard Backend | Python, Flask |
| Real-Time Communication | Socket.IO |
| Embedded Programming | Arduino IDE / C++ |
| Traffic Control | Finite State Machine |
| Intelligent Processing | Hospital-distance estimation (proposed/integration pending) |

## 🔌 Hardware Components

- ESP32 development boards
- Raspberry Pi 5
- Traffic signal LED modules
- Siren activation switch
- USB power supplies
- Connecting wires
- Computer for monitoring and dashboard access

## 📊 Dashboard and Monitoring

The monitoring interface is designed to provide:

- Real-time junction status.
- Traffic signal visualization.
- Emergency event monitoring.
- Manual control options.
- Event logging.
- MQTT-based communication.

## 📁 Repository Structure

```text
Emergency-Traffic-Light-Preemption/
│
├── README.md
│
├── assets/
│   └── images/
│
├── circuit-diagrams/
│
├── dashboard/
│
├── docs/
│   └── project-report.pdf
│
├── firmware/
│   ├── vehicle-unit/
│   ├── junction-controller/
│   └── monitoring-unit/
│
├── LICENSE
└── .gitignore
```

## 🚀 Getting Started

### Requirements

- Arduino IDE
- ESP32 board support package
- Raspberry Pi OS
- Python 3
- MQTT broker
- Required Python dependencies

### Firmware Setup

1. Install Arduino IDE.
2. Install the ESP32 board package.
3. Open the required `.ino` firmware file from the `firmware/` directory.
4. Configure the appropriate Wi-Fi and device settings.
5. Select the correct ESP32 board and COM port.
6. Compile and upload the firmware.
7. Repeat for the required vehicle, junction and monitoring controllers.

### Dashboard Setup

1. Set up Python on Raspberry Pi 5.
2. Install the dashboard dependencies from the supplied requirements file.
3. Configure MQTT broker and network settings.
4. Start the Flask application using the supplied entry-point script.
5. Access the dashboard through a browser on the network.

Refer to the source files and project documentation for the exact configuration.

## ⚠️ Challenges and Limitations

- ESP-NOW communication can be affected by interference and physical obstacles.
- Wireless communication range requires real-world validation.
- Synchronization between controllers is important for safe signal transitions.
- Emergency detection and siren activation require reliable operation.
- The supplied source does not yet include the complete ML distance-estimation implementation.
- Multi-intersection scalability and communication security require further development.

## 🔮 Future Enhancements

- GPS-based automatic emergency vehicle detection.
- Machine Learning-based distance-to-hospital estimation.
- Dynamic route optimization.
- Secure wireless communication.
- Multi-junction coordination.
- Cloud-based monitoring and analytics.
- Sensor-based vehicle detection.

## 📸 Project Documentation

The `assets/images/` directory contains project architecture diagrams, hardware photographs, circuit references and dashboard screenshots.

The `docs/` directory contains the original academic project report.

## 👥 Project Team

Developed collaboratively as part of the Design Thinking and Innovations project at **Sathyabama Institute of Science and Technology, Chennai**.

**Project Domain:** Embedded Systems | IoT | Intelligent Transportation Systems

## 📄 License

See the [LICENSE](LICENSE) file for licensing information. Confirm the licensing terms with all contributors before redistributing the jointly developed source code.

---

⭐ If you find this project interesting, feel free to explore the repository and its implementation.
