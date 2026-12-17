# Firmware layout

The primary firmware in this repository is taken from the root-level implementation in the supplied `etlps-main` GitHub export. It documents three ESP32 nodes: a vehicle transmitter, one junction controller that drives the four traffic-light modules, and a monitoring/MQTT gateway.

- `vehicle-unit/vehicle.ino`: ESP32-C3 vehicle node; BOOT button cycles emergency direction and broadcasts ESP-NOW beacons.
- `junction-controller/junction.ino`: junction node; controls four sets of R/Y/G outputs and runs the traffic FSM.
- `monitoring-unit/monitor.ino`: Wi-Fi/MQTT bridge; receives emergency messages and forwards dashboard overrides.

## Configure monitoring node safely

1. Copy `monitoring-unit/secrets.example.h` to `monitoring-unit/secrets.h`.
2. Set your Wi-Fi SSID/password and Raspberry Pi MQTT host.
3. Never commit `secrets.h`.

The source archive also contained a second nested `etlps/` copy with different pin maps and MAC addresses. It is not merged into the primary firmware because choosing between two conflicting versions without hardware verification would be unsafe. Keep the original archive as a reference if that alternate version is needed.
