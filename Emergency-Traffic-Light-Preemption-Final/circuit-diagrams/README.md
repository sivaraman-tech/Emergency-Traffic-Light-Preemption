# Circuit diagrams

`hardware-connection-overview.png` is a visual overview only. GPIO numbers in the image are placeholders.

## Pin mapping (matches the default firmware)
| Node | Red | Yellow | Green | GND |
|---|---|---|---|---|
| ESP32-N | GPIO 25 | GPIO 26 | GPIO 27 | GND |
| ESP32-E | GPIO 25 | GPIO 26 | GPIO 27 | GND |
| ESP32-S | GPIO 25 | GPIO 26 | GPIO 27 | GND |
| ESP32-W | GPIO 25 | GPIO 26 | GPIO 27 | GND |

Each junction ESP32 drives its own traffic light module, so the same pins are reused on every board. Edit `PIN_RED/PIN_YELLOW/PIN_GREEN` in `junction-controller.ino` if your wiring differs.

Siren switch: BOOT button (GPIO 0) on the vehicle-unit ESP32.
