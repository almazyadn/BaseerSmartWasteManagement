# ♻️ Baseer (بصير) | Smart Waste Management System

## 📌 Project Overview
Baseer is an IoT-based smart waste monitoring and collection optimization system designed for Riyadh municipalities. Developed as our IT Graduation Project at King Saud University, the system replaces traditional fixed-route waste collection with a data-driven approach. 

By utilizing hardware sensors and a real-time cloud database, Baseer monitors bin fill levels and fire hazards, providing a mobile application for drivers with optimized routing and a comprehensive web dashboard for administrators.

## 🛠️ Technologies & Architecture
* **Hardware:** ESP32 Microcontroller, HC-SR04 (Ultrasonic Sensor), MQ-2 (Gas/Fire Sensor)
* **Mobile & Web App:** Flutter, Dart
* **Database & Cloud:** Firebase Realtime Database
* **Mapping & Routing:** Google Maps API
* **Domain:** Internet of Things (IoT), Smart Cities, Mobile Development

## 📂 Repository Structure
* `/mobile-app`: Contains the Flutter source code for the driver mobile application.
* `/web-dashboard`: Contains the Flutter source code for the administrator web dashboard.
* `/hardware-esp32`: Contains the C++/Arduino firmware for the ESP32 microcontroller and sensors.
* `/docs`: Contains the final academic project report, Admin User Guide, and Driver User Guide.
* `/executable`: Contains the `31_Baseer_Executable.zip` for iOS simulator testing.

## 🚀 Key Features
1. **IoT Hardware Monitoring:** ESP32 integrates with ultrasonic and fire sensors to transmit live fill levels and hazard alerts.
2. **Driver Mobile Application:** Provides drivers with live bin statuses and optimized Google Maps routing to reduce fuel and time waste.
3. **Admin Web Dashboard:** Allows supervisors to oversee city bins, track driver activity, and monitor system performance centrally.
4. **Real-Time Synchronization:** Firebase handles live, synchronized updates between physical bins, the app, and the dashboard.

## 🧪 Installation, Testing & Demo

### 📱 Driver Mobile App (iOS Simulator)
To test the driver mobile application locally on a Mac:
1. Download and extract `31_Baseer_Executable.zip` from this repository to get the `Runner.app` file.
2. Open the **Simulator** application on your Mac (Requires iPhone 15 / iOS 13.0+).
3. Drag and drop `Runner.app` directly onto the Simulator screen to install it.
4. Click the Baseer icon to launch.
* **Test Credentials:**
  * **ID:** `D3`
  * **Password:** `g*037dZ!`

### 🌐 Admin Dashboard (Web)
You can access the live administrative dashboard directly from any browser.
* **Live Link:** [https://baseer-40cf2.web.app](https://baseer-40cf2.web.app)
* **Test Credentials:**
  * **Email:** `najlaalmazyad@gmail.com`
  * **Password:** `Nalmazyad123!`

---
*Group Members: Najla Almazyad, Jood Alkhrashi, Dalal Alyousef, Aljazi Alhassan*  
*Supervised by: Dr. Rana Alkadhi*
