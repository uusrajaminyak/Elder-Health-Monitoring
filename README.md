# Elder Health Monitoring (Zero-Interaction Smartband)

An end-to-end IoT health monitoring and early-warning prototype designed for passive (*zero-interaction*) elderly care. The system collects vital signs and fall events from an ESP32-C3 wearable node, evaluates anomalies in a backend alert engine, streams live telemetry to a Flutter family dashboard, and triggers automated Telegram emergency escalations when alerts go unacknowledged.

---

## System Architecture

```text
+-----------------------------------+
|  Wearable Node (firmware/)        |
|  - ESP32-C3 (PlatformIO / Wokwi)  |
|  - MPU6050 Fall Detection         |
|  - DS18B20 Temp + Vital Sensors   |
+-----------------+-----------------+
                  |  MQTT (QoS 1 / HiveMQ)
                  v
+-----------------------------------+
|  Alert Engine (backend/)          |
|  - Node.js, TypeScript, Express   |
|  - Prisma ORM + PostgreSQL        |
|  - Safety Guardrails & Escalation |
+--------+-----------------+--------+
         | WebSocket       | Telegram Bot API (3-min escalation)
         v                 v
+------------------+  +------------------------+
|  Family App      |  |  Emergency Contacts    |
|  (mobile/)       |  |  (Telegram Alerts)     |
|  Flutter/Riverpod|  +------------------------+
+------------------+
```

---

## Key Capabilities

### Wearable IoT Firmware (`firmware/`)
- **Passive Telemetry Streaming:** Reads heart rate (BPM), blood oxygen (SpO2), skin temperature (`DS18B20`), and acceleration (`MPU6050`) on an `ESP32-C3` and publishes JSON telemetry over MQTT.
- **Fall Detection and Anti-Loss Alert:** Detects sudden high-G impacts (`> 2.5g`) as fall candidates, tracks worn/charging status, and activates an onboard piezo buzzer ("Find My Band") if the device remains unworn for more than 15 seconds.
- **Simulation-Ready:** Configured for PlatformIO and Wokwi simulation (`wokwi.toml`, `diagram.json`), with BPM and SpO2 simulated via analog potentiometers for repeatable testing without physical optical sensors.

### Backend Alert Engine (`backend/`)
- **MQTT Ingestion and Storage:** Subscribes to wearable telemetry and event topics, persisting vital history and alerts in PostgreSQL via Prisma ORM.
- **Threshold and Signal-Quality Guardrails:** Evaluates incoming vitals against configurable safety thresholds and filters out low-quality readings before raising anomalies.
- **Real-Time Broadcast and Escalation:** Streams updates to connected mobile clients over WebSockets (`ws`) and automatically dispatches a **Telegram** emergency notification if an alert is not acknowledged within 3 minutes.

### Family Mobile Dashboard (`mobile/`)
- **Live Monitoring and History:** Displays real-time vital signs, historical anomaly charts (`fl_chart`), and alert acknowledgment workflows using Flutter and Riverpod.
- **Configurable Safety Thresholds:** Allows family members or caregivers to adjust alert limits directly from the app and view built-in vital-sign reference guides.

---

## Repository Structure

```text
Elder-Health-Monitoring/
├── firmware/                   # ESP32-C3 PlatformIO & Wokwi firmware (C++ / Arduino)
├── backend/                    # Node.js + TypeScript + Express + Prisma + MQTT + WS
├── mobile/                     # Flutter mobile client (Riverpod, WebSocket, fl_chart)
├── docker-compose.yml          # PostgreSQL 16 container configuration
└── .env.example                # Environment variable template
```

---

## Technology Overview

- **Firmware / IoT:** ESP32-C3, C++ (Arduino / PlatformIO), Wokwi Simulator, PubSubClient (MQTT), Adafruit MPU6050, DS18B20
- **Backend:** Node.js, TypeScript, Express, Prisma ORM, PostgreSQL 16 (Docker), MQTT, WebSockets (`ws`), `node-telegram-bot-api`
- **Mobile Client:** Flutter, Dart, Riverpod, `web_socket_channel`, `fl_chart`, `flutter_secure_storage`

---

## Local Setup

### Prerequisites
- Node.js (v18+)
- Docker and Docker Desktop
- Flutter SDK (v3.20+)

### 1. Start PostgreSQL

From the repository root:

```powershell
docker compose up -d
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` in the repository root and update values as needed (use `localhost` when running the backend locally outside Docker):

```env
PORT=3000
DATABASE_URL="postgresql://postgres:postgres123@localhost:5432/zero_band_db?schema=public"
JWT_SECRET="replace_with_a_local_secret"
MQTT_BROKER_URL="mqtt://broker.hivemq.com:1883"
DEVICE_ID="BAND-001"
TELEGRAM_BOT_TOKEN="your_telegram_bot_token"
TELEGRAM_DEFAULT_CHAT_ID="your_telegram_chat_id"
```

### 3. Install, Migrate, and Run Backend

```powershell
cd backend
npm install
npx prisma migrate dev --name init
npx prisma db seed
npm run dev
```

### 4. Run Mobile Application

```powershell
cd ../mobile
flutter pub get

# Run on your preferred target (Chrome, Windows, or Android Emulator)
flutter run -d chrome
```

---

## Project Status

Developed as a hackathon IoT prototype demonstrating end-to-end wearable telemetry, MQTT/WebSocket event pipelines, automated Telegram escalation, and cross-platform mobile monitoring. Hardware sensor inputs for BPM and SpO2 are currently configured for Wokwi simulation.
