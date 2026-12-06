# ♻️ Baseer (بصير) | Smart Waste Management System

An IoT-based smart waste monitoring and collection optimization system built for Riyadh municipalities (King Saud University IT Graduation Project). Baseer tracks bin fill levels and fire/gas hazards via ESP32 sensors, syncing real-time data to Firebase for an admin web dashboard and an optimized routing app for drivers.

▶️ **[Watch the Hardware & Software Demo (Google Drive)](https://drive.google.com/file/d/1_glSSEpcG_3LNEASeTPWMckungJuYAZz/view?usp=drive_link)**  
🌐 **[Open Live Admin Dashboard](https://baseer-40cf2.web.app)**

---

## 🛠️ Tech Stack
* **Hardware:** ESP32, HC-SR04 (Ultrasonic), MQ-2 (Gas/Fire)
* **Apps:** Flutter, Dart
* **Backend & Maps:** Firebase Realtime Database, Google Maps API

## 📂 Repository Structure
* `/driver-app` — Driver mobile app source code (`DriverMobile App.zip`)
* `/admin-dashboard` — Admin web dashboard source code (`AdministratorWeb Dashboard.zip`)
* `/hardware-esp32` — ESP32 sensor firmware (`Sensors.ino`)
* `/docs` — `ProjectReport.pdf`, `AdminUserGuide.pdf`, `DriverUserGuide.pdf`
* `/release` — Pre-built iOS Simulator driver app (`DriverApp-iOS-Simulator.zip`)

## 🔌 Hardware Wiring (`Sensors.ino`)
* **HC-SR04 Ultrasonic:** `VCC` → 5V | `GND` → GND | `Trig` → GPIO 12 | `Echo` → GPIO 13
* **MQ-2 Gas/Fire (Digital):** `VCC` → 5V/VIN | `GND` → GND | `D0` → GPIO 14

*Setup:* Open `Sensors.ino` in Arduino IDE with `WiFi.h` and `Firebase_ESP_Client.h`, add your Wi-Fi and Firebase credentials, and flash to the ESP32.

## 🧪 Testing & Credentials

**📱 Driver Mobile App (iOS Simulator)**
1. Extract `/release/DriverApp-iOS-Simulator.zip` to get `Runner.app`.
2. Drag `Runner.app` onto macOS **Simulator** (iPhone 15 / iOS 13.0+).
3. Log in with **ID:** `D3` | **Password:** `g*037dZ!`

**🌐 Admin Web Dashboard**
* **URL:** [https://baseer-40cf2.web.app](https://baseer-40cf2.web.app)
* **Login:** `najlaalmazyad@gmail.com` | **Password:** `Nalmazyad123!`

---
*Team: Najla Almazyad, Jood Alkhrashi, Dalal Alyousef, Aljazi Alhassan | Supervisor: Dr. Rana Alkadhi*
