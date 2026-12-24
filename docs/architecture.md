# Architecture

EVM 2.0 splits the voting flow across three cooperating parts: an ESP32 that owns the voter-facing hardware, a Python service that does face recognition and SMS, and Google Sheets (reached through IFTTT and Google Apps Script) acting as the shared database and log.

![Block diagram](images/block-diagram.png)

## Components

| Component | Location | Responsibility |
|---|---|---|
| ESP32 firmware | [`firmware/evm_voting`](../firmware/evm_voting) | Fingerprint matching, OLED prompts, candidate buttons, cloud logging |
| Face service | [`face_recognition/face_match.py`](../face_recognition/face_match.py) | Webcam capture, face matching, writing the recognised name to the sheet, SMS confirmation |
| Google Sheet | external | Voter log, vote counts, hand-off of the recognised face to the ESP32 |
| IFTTT Webhooks | external | Receives HTTP triggers from the ESP32 and appends rows to the sheet |
| Google Apps Script | external | Web endpoint (`?read`) the ESP32 calls to read the face-match result |
| Twilio | external | Sends the confirmation SMS to the voter's registered number |

## Voting sequence

![User flow](images/user-flow.png)

1. **Fingerprint.** The R307 sensor matches the finger against templates stored in its own flash (`fingerFastSearch`). The firmware accepts the match only if the confidence score is **at least 60**.
2. **Face match.** The OLED asks the voter to look at the camera. The Python service matches the webcam frame against the enrolled face images and writes the recognised name into the Google Sheet. The ESP32 then calls the Apps Script endpoint; an **empty response is treated as a face match**, anything else as a mismatch.
3. **Vote.** The OLED shows *Cast your vote* and the firmware blocks until one of the two candidate buttons (GPIO 12 / GPIO 14) is pressed.
4. **Log.** The ESP32 posts two IFTTT webhook events: one with the voter's name and phone number, and one with the running vote count for each button.
5. **Confirmation.** After a recognised voter is recorded in that day's CSV, the Python service sends the voter an SMS.

Physically disabled voters can skip step 1 and authenticate by face only (a design decision in the report; the current firmware always runs the fingerprint step first).

## Data storage

| Data | Where | Notes |
|---|---|---|
| Fingerprint templates | R307 sensor flash | Up to 127 IDs addressable by the enrolment sketch |
| Face images | `face_recognition/images/` | One image per voter, file name = voter name. Git-ignored |
| Voter phone numbers | `face_recognition/voters.json` | Git-ignored. The report proposes the UIDAI/Aadhaar registry for a real deployment |
| Authentication and vote logs | Google Sheets | Written through IFTTT |
| Per-day face records | `face_recognition/records/record_<date>.csv` | Used to send at most one SMS per voter per day. Git-ignored |

## Configuration and secrets

No credentials are stored in the repository.

- Firmware reads Wi-Fi, IFTTT and Apps Script values from `secrets.h` (template: `secrets.example.h`).
- The Python service reads Google and Twilio credentials from environment variables (template: `face_recognition/.env.example`).

## Known design limits

- The fingerprint-to-voter mapping (`NAME`, `PHONENO`) is hard-coded per fingerprint ID in the sketch.
- Vote counters live in ESP32 RAM and reset on reboot; the Google Sheet is the durable record.
- The firmware does not itself block a second vote from the same voter; repeat-vote handling relies on the face service's per-day record.
- The Google Apps Script source is not part of this repository.
- Transport to IFTTT uses plain HTTP (port 80).
