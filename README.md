💉 IoT-Based IV Bag Monitoring and Automatic Flow Control System
An IoT-based healthcare monitoring system that continuously tracks IV bag fluid levels, streams real-time data through the Blynk IoT platform, sends SMS alerts via a SIM900A GSM module, and automatically shuts off flow using a solenoid valve when the bag runs empty. Built to cut down manual ward-round checks, reduce the risk of air embolism or fluid overload, and give nurses timely, remote alerts.
📖 Table of Contents
Overview
Features
System Architecture
Hardware Components
Software Used
Working Principle
System Logic
ESP32 Pin Connections
Blynk Dashboard Setup
Getting Started
Project Structure
Applications
Advantages
Future Enhancements
License
Author
🩺 Overview
Manual IV monitoring in hospitals relies on nurses physically checking bag levels at intervals, which can lead to delayed response when a bag runs low or empty. This project automates that process end-to-end: an ESP32 tracks the IV level, pushes live data to the cloud, alerts staff through SMS and app notifications, and cuts fluid flow automatically at 0% — without needing a nurse present at the bedside.
✨ Features
Real-time IV level tracking in mL and %
Live dashboard via the Blynk IoT platform
SMS alerts through the SIM900A GSM module
Blynk push notifications
Green LED for normal level, Red LED for low level
Buzzer alert at critical threshold
Automatic solenoid valve shutoff via relay
Wireless monitoring over ESP32 Wi-Fi
🧩 System Architecture
Code
🛠 Hardware Components
ESP32 Development Board
SIM900A GSM Module
Relay Module
Solenoid Valve
Green LED
Red LED
Active Buzzer
Breadboard
Jumper Wires
12V Power Supply (for solenoid valve)
USB Cable
💻 Software Used
Arduino IDE
Blynk IoT Platform
Embedded C / Arduino Programming
ESP32 Board Package
⚙️ Working Principle
The ESP32 continuously monitors the (simulated) IV bag level.
The level is calculated in milliliters and converted to percentage.
Current level is pushed to the Blynk cloud in real time.
LED and buzzer indicators respond based on the level thresholds.
At 0%, the relay cuts power to the solenoid valve, stopping fluid flow.
SMS alerts are sent via the SIM900A module.
Push notifications are sent through the Blynk app.
📊 System Logic
Above 30% IV level: Green LED ON, Red LED OFF, Buzzer OFF, Relay ON (valve open), no notification.
At or below 30%: Green LED ON, Red LED ON, Buzzer OFF, Relay ON (valve open), Low Level Alert sent.
At or below 5%: Green LED ON, Red LED ON, Buzzer ON, Relay ON (valve open), Critical Warning sent.
At 0%: Green LED OFF, Red LED ON, Buzzer ON, Relay OFF (valve closed), IV Empty Alert sent.
🔌 ESP32 Pin Connections
Green LED → GPIO 18
Red LED → GPIO 19
Buzzer → GPIO 23
Relay Module → GPIO 25
GSM TX → GPIO 16
GSM RX → GPIO 17
📱 Blynk Dashboard Setup
Datastreams
V0 → IV Level (mL)
V1 → IV Level (%)
Events
level_low — triggered at ≤30%
critical_level — triggered at ≤5%
🚀 Getting Started
Install the ESP32 Board Package in Arduino IDE.
Install the Blynk library via Library Manager.
Open Code/IV_Bag_Monitoring.ino and enter your:
Wi-Fi SSID and password
Blynk auth token
Wire the components as per the pin connections.
Upload the code to the ESP32.
Set up the Blynk datastreams (V0, V1) and events as listed above.
Power the circuit and monitor live data on the Blynk app.
📖 Applications
Hospitals
Clinics
Intensive Care Units (ICU)
Emergency Medical Services
Home Healthcare Monitoring
🎯 Advantages
Reduces manual monitoring workload for nursing staff
Improves patient safety through automatic flow cutoff
Delivers real-time, remote notifications
Low-cost IoT solution built on off-the-shelf hardware
Simple to deploy and replicate
🔮 Future Enhancements
Integration of a real IV level sensor (e.g., load cell or ultrasonic)
Cloud database logging for historical data
Dedicated mobile application
AI-based IV usage/depletion prediction
Centralized nurse station dashboard for multiple beds
Patient history management module
📜 License
This project is developed for educational and academic purposes. Feel free to use and modify it for learning and research.
👨‍💻 Author
Logeshwaran G
Electronics and Communication Engineering (ECE)
Embedded Systems & IoT Enthusiast
GitHub: https://github.com/logesh4605
