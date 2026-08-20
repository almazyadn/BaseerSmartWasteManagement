# ♻️ Baseer (بصير) | Smart Waste Management System

## 📌 Project Overview
Baseer is an IoT-based smart waste monitoring and collection optimization system designed for Riyadh municipalities. Developed as our IT Graduation Project at King Saud University, the system aims to replace traditional fixed-route waste collection with a data-driven approach. 

By utilizing hardware sensors and a real-time cloud database, Baseer monitors bin fill levels and fire hazards, providing a mobile application for drivers with optimized routing and a comprehensive web dashboard for administrators.

## 🛠️ Technologies & Architecture
* **Hardware:** ESP32 Microcontroller, HC-SR04 (Ultrasonic Sensor), MQ-2 (Gas/Fire Sensor)
* **Mobile & Web App:** Flutter, Dart
* **Database & Cloud:** Firebase Realtime Database
* **Mapping & Routing:** Google Maps API
* **Domain:** Internet of Things (IoT), Smart Cities, Mobile Development

## 📂 Repository Structure
* `/code`: Contains the Flutter source code for both the driver mobile application and the administrator web dashboard, as well as the ESP32 microcontroller firmware.
* `/docs`: Contains the final academic project report, Admin User Guide, and Driver User Guide.
* `/media`: Demonstration video of the working hardware and software integration.

## 🚀 Key Features
1. **IoT Hardware Monitoring:** ESP32 integrates with ultrasonic sensors to detect garbage fill levels and gas/fire sensors to detect immediate hazards, transmitting data in real-time.
2. **Driver Mobile Application (Flutter):** Provides collection drivers with live bin statuses, hazard alerts, and optimized collection routes using Google Maps integration to reduce fuel and time waste.
3. **Admin Web Dashboard:** Allows supervisors to monitor all city bins, track driver activity, and oversee system performance through a centralized interface.
4. **Real-Time Synchronization:** Firebase handles live updates between the physical bins, the driver app, and the admin dashboard, ensuring robust offline/reconnection handling.

## 🔗 Demo & Testing
*(Optional: Add a link to your YouTube video demo here if the video was too large for GitHub)*
- **Admin Dashboard (Web):** [Live Link](https://baseer-40cf2.web.app)

---
*Group Members: Najla Almazyad, Jood Alkhrashi, Dalal Alyousef, Aljazi Alhassan*  
*Supervised by: Dr. Rana Alkadhi*
