# Hardware

## Bill of materials

| Component | Qty | Notes |
|---|---|---|
| ESP32 development board | 1 | Main controller. Chosen over an Arduino for built-in Wi-Fi/Bluetooth, a second core and more GPIOs |
| R307 optical fingerprint sensor | 1 | 3.3 V supply, under 60 mA, image time under 1 s, 500 dpi, 15.3 × 18.2 mm window |
| SSD1306 OLED, 128×64, I²C | 1 | Voter prompts |
| Push buttons | 2 | One per candidate |
| Pull-up/pull-down resistors | 2 | One per button (see wiring diagram) |
| Jumper wires | – | |
| Laptop webcam | 1 | Face capture for the Python service |

Original costing and supplier links: [`reports/EVM-2.0-Bill-of-Materials.xlsx`](reports/EVM-2.0-Bill-of-Materials.xlsx). The report puts the sensor at roughly ₹1,900 and the whole prototype at a few thousand rupees.

## Wiring

![Circuit diagram](images/circuit-diagram.png)

| Peripheral | Peripheral pin | ESP32 pin |
|---|---|---|
| R307 fingerprint sensor | TX | RX2 (GPIO 16) |
| | RX | TX2 (GPIO 17) |
| | VCC | VIN |
| | GND | GND |
| SSD1306 OLED | SDA | GPIO 21 |
| | SCL | GPIO 22 |
| | VCC | 3V3 |
| | GND | GND |
| Button A | signal | GPIO 12 |
| Button B | signal | GPIO 14 |

The fingerprint sensor uses `Serial2` (hardware UART2); the OLED uses the default I²C pins. The report's text describes the sensor supply as 5 V from VIN, while the sensor datasheet figure is 3.3 V, so check your module's rating before powering it.

## Build photos

| | |
|---|---|
| ![Fingerprint sensor wiring](images/hardware/fingerprint-sensor-wiring.jpg) | ![OLED interfacing](images/hardware/oled-interfacing.jpg) |
| Fingerprint sensor wired to the ESP32 | OLED connected to the ESP32 |
