# Emergency Traffic Light Preemption System (ETLPS)

**ESP32 · ESP-NOW · MQTT · Raspberry Pi · Flask · Socket.IO**

An embedded/IoT prototype for emergency-vehicle traffic-signal preemption at a four-way intersection. The vehicle node broadcasts an emergency direction over ESP-NOW. The junction controller transitions traffic through warning/all-red phases before granting the requested approach a green signal. A monitoring ESP32 bridges event data and dashboard override commands to a Raspberry Pi over MQTT.

> **Implementation note:** The firmware and README from the supplied GitHub source archive document a **three-ESP32 arrangement**: (1) vehicle node, (2) one junction controller driving all four traffic-light modules, and (3) monitoring/MQTT gateway. This differs from the separate concept/wiring images in `assets/images/design-reference/`, which depict four signal-side ESP32s plus vehicle and gateway. Confirm the actual hardware revision before presenting those images as the final implemented wiring.

## System overview

![System architecture](assets/images/architecture.png)

### Main modules

| Module | Responsibility |
|---|---|
| Vehicle ESP32-C3 | Siren/BOOT-button input; broadcasts direction and active state via ESP-NOW |
| Junction ESP32 | Controls North/East/South/West R-Y-G outputs; executes traffic FSM |
| Monitoring ESP32 | Bridges ESP-NOW and Wi-Fi/MQTT; forwards dashboard overrides |
| Raspberry Pi | Hosts Mosquitto MQTT broker and Flask dashboard |

## Emergency workflow

1. The vehicle node selects an emergency direction and broadcasts a beacon periodically.
2. The junction controller receives the emergency packet.
3. The controller performs a safe transition, including yellow and all-red phases.
4. The requested approach receives green while conflicting approaches remain red.
5. When the emergency clears or times out, the controller returns to its normal cycle.
6. The monitoring node publishes emergency status to MQTT; the dashboard displays events and can send manual override commands.

![Flowchart](assets/images/flowchart.png)

## Hardware and software

- ESP32-C3 vehicle node and ESP32 DevKit controllers (see source README for the documented three-node configuration)
- Four red/yellow/green traffic-light modules
- Raspberry Pi (the source README describes Raspberry Pi hosting Mosquitto and Flask)
- Arduino framework / ESP32 Arduino core
- ESP-NOW for device-to-device messages
- Mosquitto MQTT broker and PubSubClient
- Python, Flask, Flask-SocketIO, Paho MQTT, SQLite

## Repository structure

```text
.
├── README.md
├── assets/images/
│   ├── architecture.png
│   ├── block-diagram.png
│   ├── flowchart.png
│   ├── hardware-prototype.jpg
│   ├── hardware-with-raspberry-pi.jpg
│   ├── dashboard.jpg
│   ├── dashboard-mobile.jpg
│   ├── components/
│   └── design-reference/
├── circuit-diagrams/
├── dashboard/
│   ├── app.py
│   └── requirements.txt
├── docs/
│   └── project-report.pdf
├── firmware/
│   ├── vehicle-unit/
│   ├── junction-controller/
│   └── monitoring-unit/
├── LICENSE
└── .gitignore
```

## Setup

### 1. Raspberry Pi / MQTT broker

Install Mosquitto and Python, then install dashboard dependencies:

```bash
sudo apt update
sudo apt install -y mosquitto mosquitto-clients python3-venv
sudo systemctl enable --now mosquitto
cd dashboard
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export MQTT_HOST=localhost
export MQTT_PORT=1883
export FLASK_SECRET_KEY='replace-with-a-long-random-secret'
python app.py
```

Open `http://<raspberry-pi-ip>:5000` from a device on the same network. Configure Mosquitto network access securely for your deployment; do not expose an unauthenticated broker to the public internet.

### 2. ESP32 firmware

Open each `.ino` file in Arduino IDE, install the ESP32 board package and required libraries, then configure the monitoring node using `firmware/monitoring-unit/secrets.example.h` as a template. Copy it to `secrets.h` and fill in local settings. `secrets.h` is ignored by Git.

Flash order and board-specific settings are documented in `firmware/README.md` and the source comments. Verify board MAC addresses, Wi-Fi channel, GPIO mapping and ESP32 core/library compatibility against the actual hardware before deployment.

## Dashboard capabilities

- Live intersection visualization
- Emergency direction/status display
- Manual signal override through MQTT
- Event log and summary statistics
- SQLite-backed event persistence

## Images and project report

The `assets/images/` folder contains the project diagrams, prototype photographs and dashboard screenshots extracted from the project materials. The original report is available in `docs/project-report.pdf`.

## Limitations and verification notes

- The supplied source does not contain a trained ML model or distance-to-hospital inference code. Add the actual model, training/inference scripts and dataset documentation before claiming that ML is implemented in this repository.
- A 400 m detection radius is a project-stated target; the supplied code does not implement or validate a physical 400 m range measurement.
- The supplied code uses a selected direction and a junction-level green phase; it does not demonstrate GPS-based dynamic route selection or a dedicated left-turn arrow.
- ESP-NOW beacon authentication is not implemented in the supplied source.
- This is an academic prototype, not a certified traffic-control system. It must not be connected to public-road signals without formal safety engineering, security, regulatory approval and fail-safe validation.

## Team

Developed collaboratively by the project team, Department of Electronics and Communication Engineering, Sathyabama Institute of Science and Technology. Add/confirm contributor names and roles before publishing.
