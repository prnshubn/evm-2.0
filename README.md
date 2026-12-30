# EVM 2.0 — Multi-Factor Authenticated Electronic Voting Machine

A prototype that upgrades the Indian Electronic Voting Machine with layered voter authentication: **fingerprint → face recognition → vote → SMS confirmation**. Only voters who pass both biometric checks reach the voting step, and every authentication and vote is logged to Google Sheets.

> **Status:** completed academic project, kept here as a reference implementation. It is not under active development.

Developed as a B.Tech final-year project in Applied Electronics & Instrumentation Engineering (Academy of Technology, affiliated to MAKAUT), under the guidance of Prof. Jayjeet Sarkar.

![Block diagram](docs/images/block-diagram.png)

## How it works

1. **Fingerprint** — the voter places a finger on an R307 optical sensor. Templates are stored in the sensor's own flash memory; the ESP32 only accepts a match above a confidence threshold.
2. **Face match** — the voter then looks at a camera. A Python service compares the live frame against enrolled face images. (Physically disabled voters can skip step 1 and go straight to face recognition.)
3. **Vote** — an OLED prompts the voter to press one of the candidate push-buttons.
4. **Log and notify** — the ESP32 posts to IFTTT webhooks, which append rows to a Google Sheet (authentication log, vote counts). The face service sends a confirmation SMS to the voter's registered mobile via Twilio, so a fraudulent vote is noticed by the real voter.

User flow: [docs/images/user-flow.png](docs/images/user-flow.png) · Wiring: [docs/images/circuit-diagram.png](docs/images/circuit-diagram.png)

## Repository layout

```
.
├── firmware/                    ESP32 sketches (Arduino IDE / arduino-cli)
│   ├── fingerprint_enroll/      Enroll fingerprints into the sensor (IDs 1–127)
│   ├── fingerprint_attendance/  Fingerprint match + IFTTT/Google Sheets logging (stage-1 prototype)
│   ├── evm_voting/              Full voting flow: fingerprint, face check, buttons, OLED, vote logging
│   └── oled_display_test/       SSD1306 OLED smoke test (Adafruit example)
├── face_recognition/            Python face-matching + SMS service
├── docs/
│   ├── architecture.md · hardware.md · setup.md · testing.md
│   ├── reports/                 Final report, interim report, synopsis, bill of materials
│   ├── presentation/            Project presentation deck
│   └── images/                  Diagrams, build photos, setup screenshots
├── LICENSE
└── README.md
```

## Hardware

| Part | Role |
|---|---|
| ESP32 dev board | Main controller, Wi-Fi |
| R307 optical fingerprint sensor | Voter authentication (UART2 on the ESP32) |
| SSD1306 128×64 OLED (I²C) | Voter prompts and status |
| Push buttons (GPIO 12 and 14) | Candidate selection |
| Webcam (laptop) | Face recognition input |

Full bill of materials and wiring: [docs/hardware.md](docs/hardware.md).

## Quick start

```bash
git clone https://github.com/prnshubn/evm-2.0.git
cd evm-2.0
```

1. Wire the hardware as shown in [docs/hardware.md](docs/hardware.md).
2. Enrol fingerprints with `firmware/fingerprint_enroll`.
3. Copy `secrets.example.h` to `secrets.h` in the firmware sketch you want to flash, fill it in, and upload.
4. Run the face service in `face_recognition/` (`pip install -r requirements.txt`, then `python face_match.py`).

The full walkthrough, including IFTTT and Google Sheets configuration, is in the [setup guide](docs/setup.md).

## Documentation

| Guide | Contents |
|---|---|
| [Architecture](docs/architecture.md) | Components, voting sequence, data storage, design limits |
| [Hardware](docs/hardware.md) | Bill of materials, pin-by-pin wiring, build photos |
| [Setup guide](docs/setup.md) | Libraries, fingerprint enrolment, IFTTT, firmware, face service, troubleshooting |
| [Testing and results](docs/testing.md) | Test scenarios and outcomes |

Original submissions: [final report](docs/reports/EVM-2.0-Final-Report.pdf) · [interim report](docs/reports/EVM-2.0-Interim-Report-7th-Sem.pdf) · [synopsis](docs/reports/EVM-2.0-Synopsis.docx) · [presentation](docs/presentation/EVM-2.0-Presentation-Deck.pptx)

## Limitations

This is an academic prototype, not a production voting system. Votes and logs pass through third-party cloud services over plain HTTP, the voter database is a spreadsheet, vote counters reset when the ESP32 reboots, and the firmware has not been security-audited. See [Architecture → Known design limits](docs/architecture.md#known-design-limits). A real deployment would need a secure voter registry (the report suggests UIDAI/Aadhaar), tamper-resistant hardware, and an auditable vote record.

## Team

Sayan Sengupta · Sarthak Mukherjee · Priyanshu Bandyopadhyay · Nirmalya Maity · Anusree Mukherjee

Guide: Prof. Dr. Jayjeet Sarkar, Dept. of AEIE, Academy of Technology.

## License

MIT for the original code in this repository — see [LICENSE](LICENSE). `firmware/oled_display_test` is based on Adafruit's SSD1306 example (BSD license); its original header is retained.
