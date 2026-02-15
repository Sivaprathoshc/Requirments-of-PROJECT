# 🏠 AI-Based Smart Home Monitoring and Predictive Safety System

---

## 📌 1. Project Overview

This project proposes an AI-powered Smart Home Monitoring and Predictive Safety System that integrates IoT sensors, embedded systems, and machine learning algorithms to detect abnormal household conditions.

The system monitors water pressure, gas leakage, electrical usage, appliance activity, and user presence. It operates intelligently in two modes (Home and Away) and performs real-time anomaly detection using AI techniques.

---

## 🎯 2. Objectives

- Monitor water pressure at multiple pipeline points
- Detect pipe damage using pressure variation
- Detect gas leakage
- Detect electrical overload or abnormal energy usage
- Implement intelligent Home/Away mode switching
- Predict abnormal behavior using machine learning
- Provide real-time alerts and automatic control actions

---

## ⚙️ 3. Functional Requirements

### 3.1 Intelligent Mode Switching

The system shall operate in two modes:

- **Home Mode**
- **Away Mode**

Mode shall be determined using:
- Door lock status
- Motion detection history
- Time-based usage patterns
- Energy consumption behavior

---

### 3.2 Water Pressure Monitoring

- Install pressure sensors at P1, P2, and P3
- Continuously monitor pressure values
- Calculate pressure difference:

ΔP = |P1 - P2|

- Detect possible pipe leakage if abnormal deviation occurs
- Trigger alert and optionally close solenoid valve in critical cases

---

### 3.3 Gas Monitoring

- Monitor gas level using MQ-series gas sensor
- Compare with learned normal baseline
- Trigger buzzer and alert if unsafe level detected

---

### 3.4 Electrical Monitoring

- Monitor current using ACS712 current sensor
- Detect abnormal power consumption
- Automatically cut off supply using relay during overload
- Log energy usage pattern

---

### 3.5 Motion & Security Monitoring

- Use PIR sensor to detect motion
- If motion detected in Away Mode → trigger intrusion alert
- Log all security events

---

### 3.6 Web Dashboard

- Display real-time sensor readings
- Display system mode (Home/Away)
- Show anomaly alerts
- Show historical data graphs
- Provide manual override control

---

## 🤖 4. AI System Requirements

### 4.1 Problem Definition

The system must detect abnormal behavior in household parameters such as water pressure variation, gas leakage, electrical overload, and unusual appliance usage without relying only on fixed thresholds.

---

### 4.2 Data Collection for AI

The system shall continuously collect:

- Pressure1, Pressure2, Pressure3
- Gas level
- Current consumption
- Motion status
- Door status
- Timestamp

All historical data shall be stored in a database for training and analysis.

---

### 4.3 Feature Engineering

The AI model shall use the following derived features:

- Pressure difference (ΔP)
- Moving average of pressure
- Standard deviation of pressure
- Energy consumption pattern
- Time-of-day usage pattern
- Motion frequency over time

---

### 4.4 Machine Learning Model

The system shall implement an anomaly detection algorithm using:

- Isolation Forest

Model Input:
[pressure1, pressure2, gas_level, current]

Model Output:
-1 → Anomaly detected  
 1 → Normal condition

---

### 4.5 Training and Inference

- Initial training performed using collected normal operational data
- Model updated periodically
- Real-time inference performed on incoming sensor data
- If anomaly detected → classify severity level

---

### 4.6 AI-Based Mode Prediction

The system shall predict Home/Away mode using:

- Door status
- Motion history
- Time pattern
- Energy usage pattern

This ensures intelligent classification rather than simple rule-based switching.

---

### 4.7 System Classification Levels

Based on AI output, system shall classify state as:

- **Normal**
- **Warning**
- **Critical**

Each level shall trigger appropriate action:
- Warning → Notification
- Critical → Automatic shutoff + alert

---

## 🗄 5. Database Requirements

Table: sensor_data

| Field Name | Type |
|------------|------|
| id | INTEGER (Primary Key) |
| timestamp | TEXT |
| pressure1 | REAL |
| pressure2 | REAL |
| pressure3 | REAL |
| gas_level | REAL |
| current | REAL |
| motion | INTEGER |
| door | INTEGER |
| mode | TEXT |
| anomaly_status | TEXT |

---

## 🔐 6. Non-Functional Requirements

- Real-time processing capability
- Secure communication between devices
- Reliable data storage
- Low power consumption
- High system availability
- Scalable architecture for future expansion

---

## 🧰 7. Hardware Requirements

- Arduino Uno
- Raspberry Pi 4
- Pressure Sensors (3 units)
- MQ-2 Gas Sensor
- ACS712 Current Sensor
- PIR Motion Sensor
- Relay Module
- Solenoid Valve
- Door Lock Sensor
- Buzzer

---

## 💻 8. Software Requirements

- Python 3
- Flask (Web Framework)
- HTML, CSS, JavaScript
- SQLite Database
- Scikit-learn (Machine Learning Library)
- Serial Communication Library

---

## 🚀 9. Expected Outcomes

- Early detection of pipe leakage
- Reduced energy wastage
- Improved household safety
- Intelligent anomaly detection
- Automated emergency response
- Real-time monitoring dashboard
# Requirments-of-PROJECT
