# Bus Seating Capacity Monitoring System

An **IoT-based project** that monitors seat occupancy in buses in real-time, improving passenger comfort and transport management efficiency.

## Overview
The Bus Seating Capacity Monitoring System uses **IR sensors** and the **ESP8266** microcontroller to detect whether bus seats are occupied. Seat occupancy data is sent to the **Blynk app**, allowing passengers and bus operators to view real-time seat availability.

This system helps:
- Reduce overcrowding in buses  
- Improve passenger comfort  
- Support efficient bus transport management  

---

## Features
- Real-time seat occupancy detection using IR sensors  
- Wireless data transmission via ESP8266  
- Live updates on Blynk app for passengers and operators  
- Alerts when bus reaches full capacity  

---

## Components Used
- **ESP8266 Wi-Fi Module**  
- **IR Sensors** (for detecting seat occupancy)  
- **Blynk App** (for real-time monitoring)  
- **Jumper Wires & Breadboard**  
- **Power Supply**  

---

## How It Works
1. Each seat is equipped with an IR sensor to detect occupancy.  
2. The ESP8266 collects data from the sensors.  
3. The ESP8266 sends the data to the **Blynk app** over Wi-Fi.  
4. Passengers and operators can view real-time seat availability and take decisions accordingly.  

---

## Installation & Setup
1. Connect IR sensors to ESP8266 as per the circuit diagram.  
2. Install the **Blynk app** on your smartphone.  
3. Upload the Arduino/ESP8266 code to the ESP8266.  
4. Open the Blynk app and link your ESP8266 to the app using the provided authentication token.  
5. Monitor seat occupancy in real-time.  

---

## Benefits
- Minimizes overcrowding  
- Enhances passenger experience  
- Optimizes bus transport operations  

---

## License
This project is **open-source** and free to use.  

