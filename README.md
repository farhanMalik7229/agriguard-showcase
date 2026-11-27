# AgriGuard: AI Pest Prediction System

**A 4-wheeled field rover, IoT sensor stands and a web dashboard that help farmers spot crop disease and pest damage early.**

Final Year Project, Department of Information Technology, **The Islamia University of Bahawalpur**.

> 🔒 **This is a showcase repository.** The source code is kept in a private repository and is **available on request**
> (for recruiters, teachers and reviewers). Screenshots show **demo data**, not field measurements.

---

## The problem
Farmers usually notice pests and crop disease only when the damage is already visible across the field. Walking every
row is slow, and the weather conditions that favour pests are not tracked. AgriGuard brings the camera to the crop:
a small rover photographs the plants between the rows, an AI model checks each photo, sensor stands record field
conditions, and the farmer sees everything (with alerts) on one web dashboard.

## Screenshots (demo data)
| | |
|---|---|
| ![Login](screenshots/01-login.png) | ![Dashboard](screenshots/02-dashboard.png) |
| Login | Farmer dashboard |
| ![Live sensor charts](screenshots/03-live-sensor-charts.png) | ![Rover control](screenshots/04-rover-control-panel.png) |
| Device health and live sensor charts | Rover control panel + crop selection |
| ![Pest alerts](screenshots/05-pest-alerts.png) | ![AI crop analysis](screenshots/06-ai-crop-analysis.png) |
| Pest alerts | AI crop analysis (photo with rice pest boxes) |

## Features
- **Farmer accounts:** register, log in (hashed passwords + JWT), profile and password change.
- **Rover control from the browser:** press-and-hold arrows (mouse, touch or keyboard). The rover stops on release,
  when the tab loses focus, and **by itself if no new command arrives for 1 second** (safety stop).
- **AI crop analysis** on the rover's Raspberry Pi every 10 seconds, for the crop the farmer selects (rice / cotton /
  wheat). Every result is saved; the photo is kept only when a problem is found. Rice photos also go through a pest
  detector that draws boxes around possible pests.
- **Field sensor stands** (ESP32): temperature, humidity, soil moisture and light every 30 seconds, each stand with
  its own secret key.
- **Dashboard:** live temperature per stand, weather from the rover's last scan, 7-day risk trend, latest AI results.
- **Alerts** for high-risk problems (at most one per problem every 30 minutes).
- **Device health:** stands and the Pi show offline when they stop reporting.
- **No fake numbers:** anything no device measures (battery, GPS, field health) is shown as "—".

## System architecture
```
   FIELD                                   CLOUD                              FARMER
 ┌──────────────────────┐         ┌──────────────────────────┐         ┌──────────────────┐
 │ Sensor stand (ESP32) │ HTTPS → │  Supabase                │         │ React dashboard  │
 │ DHT22, soil, LDR     │         │  ─ PostgreSQL with Row   │ ← SQL → │ (browser, phone) │
 └──────────────────────┘         │    Level Security        │         └────────┬─────────┘
                                  │  ─ private photo storage │                  │ REST + JWT
 ┌──── 4-wheel rover ───────────┐ │                          │         ┌────────▼─────────┐
 │ Raspberry Pi 4 + camera      │→│                          │←───────│ Express backend  │
 │  AI models, weather, uploads │ │  rover commands ◄────────┼─────────│ (Node.js)        │
 │ ESP32 + 2×L298N, 4 motors  ◄─┼─┼──────── polled ~150 ms   │         └──────────────────┘
 └──────────────────────────────┘ └──────────────────────────┘
```
Security by design: the browser holds no database key; the ESP32 boards use a public key that can only add a
reading (with that stand's own hashed secret) or read rover commands; photos are private and shown through
short-lived signed links.

## Tech stack
| Part | Technology |
|---|---|
| Frontend | React 18, React Router 6, Recharts |
| Backend | Node.js 22, Express 4, PostgreSQL client, Supabase JS |
| Database | Supabase (PostgreSQL 17): Row Level Security, SQL triggers and functions, private storage |
| AI | PyTorch (trained in Google Colab), MobileNetV3-Small, YOLOv8n, ONNX Runtime |
| Rover computer | Raspberry Pi 4, Pi camera, Python 3 |
| Firmware | ESP32 (Arduino C++), certificate-checked HTTPS, L298N motor drivers, DHT22, soil-moisture, LDR |

## AI model
The farmer selects the crop; each crop has its own model.

| Model | Classes | Images | Held-out test result |
|---|---|---|---|
| Rice condition (MobileNetV3-Small) | 10 (blast, brown spot, tungro, hispa, bacterial leaf blight, … normal) | 10,407 | **96.94% accuracy** (1,047 test images) |
| Cotton condition (MobileNetV3-Small) | 10 (bacterial blight, leaf curl virus, leafhopper damage, … healthy) | 3,510 | **97.97% accuracy** (344 test images) |
| Rice pests (YOLOv8n detector) | 6 (brown planthopper, green leafhopper, leaf folder, rice bug, stem borer, whorl maggot) | 5,496 | **mAP50 0.83**, precision 0.87, recall 0.75 |
| Wheat disease (multi-label) | 5 rusts / mildew / septoria | | 65.62% exact-match: experimental |

Trained with transfer learning (ImageNet-pretrained MobileNetV3, COCO-pretrained YOLOv8n). Duplicate and near-duplicate
images were kept together in one split, so test images were never seen in training; the test split was not used
for tuning.

**Honest limits:** these numbers are on held-out photos from the same datasets. On photos from other sources the
models were clearly weaker, and **field accuracy on the rover's own photos has not been measured yet.**

## Testing
| What | Result |
|---|---|
| Database access rules (local copy of the cloud setup) | 26/26 checks pass |
| Live cloud access rules, checked from outside | 21/21 |
| Every API route | 48/48 |
| Raspberry Pi software with the real AI models and the cloud database | rice 17/17, cotton 13/13 |
| Rover command loop against the live database | 6/6: start ~0.3 s, stop ~0.3 s, safety stop ~1.0 s |
| Browser test incl. press-and-hold driving on mouse and touch | passed |
| Both ESP32 firmware sketches compile | 69% flash, 14% RAM |

**Not done yet:** running on the physical hardware (rover and sensor stands) and measuring field accuracy.

## My role
Two-person team. **I was the sole software developer:** React dashboard, Node.js/Express API, database and security
design, Raspberry Pi software, ESP32 firmware, AI model integration and all testing. My partner did the mechanical
build of the rover.

## Source code
The code is in a private repository. If you would like to review it, please contact me on LinkedIn and I will give
you read access.

© All rights reserved. The screenshots and text may not be reused without permission.
