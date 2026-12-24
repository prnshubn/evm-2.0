# Setup guide

This guide takes you from a bare ESP32 to the full voting flow. Parts 1–2 need only the ESP32 and fingerprint sensor.

## Prerequisites

- Arduino IDE 2.x (or `arduino-cli`) with the **ESP32 board package**
- Python 3.8+ (for the face service)
- Accounts: [IFTTT](https://ifttt.com) (Webhooks + Google Sheets), Google Cloud (service account), [Twilio](https://www.twilio.com) (SMS)
- The hardware wired as in [hardware.md](hardware.md)

### Arduino libraries

| Library | Used by |
|---|---|
| Adafruit Fingerprint Sensor Library | all fingerprint sketches |
| Adafruit SSD1306, Adafruit GFX | `fingerprint_attendance`, `oled_display_test` |
| ESP8266 and ESP32 OLED driver for SSD1306 displays | `evm_voting` (provides `SSD1306Wire.h`) |

## 1. Enrol fingerprints

1. Open `firmware/fingerprint_enroll/fingerprint_enroll.ino`, select your ESP32 board and port, and upload.
2. Open the Serial Monitor at **9600 baud**.
3. Type an ID (1–127) and press Enter, then place the finger, lift it, and place it again when prompted.
4. Repeat for each voter. Write down which ID belongs to which voter.

| | |
|---|---|
| ![Enrolment start](images/software/01-arduino-ide-enrollment-start.png) | ![Enrolled as ID 1](images/software/02-enroll-id1-serial.png) |

## 2. Configure IFTTT and Google Sheets

Create one applet per event: **If** Webhooks (*Receive a web request*) **Then** Google Sheets (*Add row to spreadsheet*).

| Event name | Used by | Values sent |
|---|---|---|
| `Fingerprint` | `fingerprint_attendance` | `value1` = name, `value2` = ID |
| `Temp_logs` | `evm_voting` | `value1` = name, `value2` = phone |
| `Vote_Count` | `evm_voting` | `value1` = count for button A, `value2` = count for button B |

Your webhook key is under *Webhooks → Documentation*. Screenshots of each step are in [`images/software`](images/software) (files `06` to `10`).

## 3. Flash the firmware

1. In the sketch folder (`fingerprint_attendance` or `evm_voting`), copy `secrets.example.h` to `secrets.h` and fill in Wi-Fi, IFTTT key and, for `evm_voting`, the Apps Script deployment ID.
2. In the sketch, set the voter `NAME` and `PHONENO` for each fingerprint ID you enrolled.
3. Upload. The Serial Monitor (115200 baud) reports sensor detection, Wi-Fi status and each match.

Start with `fingerprint_attendance` to verify the sensor, Wi-Fi and IFTTT chain, then move to `evm_voting`.

## 4. Run the face service

```bash
cd face_recognition
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`face_recognition` builds on `dlib`, which needs CMake and a C++ toolchain to install.

Then:

1. Add one clear, front-facing photo per voter to `images/`, named after the voter (`voter_one.jpg`). Each image must contain exactly one detectable face.
2. `cp voters.example.json voters.json` and map each name to a mobile number in international format.
3. `cp .env.example .env` and fill in the Google service-account path, sheet name and Twilio credentials. Share the Google Sheet with the service account's email.
4. Run:

```bash
set -a; source .env; set +a
python face_match.py
```

Press `q` in the video window to quit.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| "Did not find fingerprint sensor" | TX/RX swapped, wrong supply voltage, or wrong baud rate |
| OLED stays blank | Wrong I²C address (0x3C vs 0x3D) or SDA/SCL swapped |
| Wi-Fi never connects | Sketch only waits 10 s; check SSID/password and that the network is 2.4 GHz |
| IFTTT row not added | Wrong key or event name; the ESP32 talks plain HTTP to `maker.ifttt.com` |
| `IndexError` when starting `face_match.py` | A photo in `images/` has no detectable face |
| `KeyError` on start | An environment variable from `.env.example` is not exported |
