# Smart-Monitoring-Cable-Drum-System-ElSewedy-Case-

## Project Overview
An **embedded IoT system** designed to monitor cable drum usage in real time. This project tracks consumption, temperature, location, and motion, providing instant alerts and analytics through cloud integration and a web dashboard with **full native C language**.  Features **ESP32, Arduino, sensors (LM35, MPU6050, U-blox NEO-7M), Firebase, and Flask GUI**.

The system integrates sensors to track real-time cable consumption, temperature, and location, transmitting data wirelessly to a **cloud database** (**Firebase**) for visualization and alerts via a custom **Flask GUI**. It aims to reduce project delays, material shortages, and safety hazards by automating monitoring in construction and industrial environments.

---

## Key Objectives

- Monitor cable drum consumption, temperature, and location in **real time**.

- Predict wire usage trends and trigger alerts when:

    - Cable length ≤ 5 m

    - Temperature ≥ 40 °C

- Enable **remote management** of cable drums across multiple sites.

- Ensure easy installation in **factories and construction areas**.

- Identify and log off-site cable usage to **prevent material loss**.

---

## ⚙️ Core Features

- Real-Time Monitoring:

    - **Cable length** using MPU6050 gyroscope/accelerometer with **Kalman filtering** for noise reduction.

    - **Temperature** via LM35 sensor.

    - Location via U-blox NEO-7M GPS module.

- Alerts & Visualization:

    - **Flask-based GUI** with **map** pins:

        - 🟦 Blue – Normal

        - 🟨 Yellow – High temperature

        - 🟥 Red – Low cable length

    - Real-time consumption graphs and status messages.

- Data Export:

    - Generate **Excel reports** containing:

    - Drum ID, Remaining Length, Temperature, and Predicted Consumption Time.

- Hardware Reset:

    - Physical **push button resets** the cable counter for new sessions.

- Cloud Integration:

    - Firebase stores all metrics:

        - Drum ID | Remaining Length | Temperature | Latitude | Longitude | Status | Timestamp

- Future Enhancements:

    - Integration of **LoRa** for offline/long-range operation.

    - Advanced GPS (SBAS, RTK, PPP, multi-GNSS).

    - Solar-powered operation.

    - Enhanced GUI for defining drum parameters (radii, width, thickness).

---

## Software and Algorithms

### 🧠 Filters

- Kalman Filter: Used for gyroscope noise and drift correction.

- Complementary Filter: Considered but excluded due to adaptability issues.

- Calculations:
    - Gyroscope Angle: θGy += gyroz * dt
    - Accelerometer Angle: θAcc = -atan(accy / accx) * (180.0 / PI)
    - Filtered Angle: θfilter = θGy + k(θGy - θAcc)
    - Total Length Consumption: LT = (2π / 1000) × Σ (R_outer - d × ((k-1)/N))
    - Temperature: T(°C) = (ADC Value * 0.225 * 100.0) / 1023

### Data Flow

Sensors → Arduino (Data Collection) → ESP32 (Wi-Fi Upload) → Firebase → Flask GUI


### OSI Layer Mapping:

| Layer       | Implementation        |
| ----------- | --------------------- |
| Physical    | UART / I²C            |
| Data Link   | Serial Communication  |
| Network     | Wi-Fi                 |
| Transport   | TCP/IP                |
| Application | Flask GUI (Dashboard) |


### IoT Connectivity:

- Wi-Fi: Short-range communication.

- Firebase: Cloud storage and synchronization.

- **UART/I²C**: Sensor and inter-module communication.


---

## 🧰 Hardware Components

| Component              | Function                             |
| ---------------------- | ------------------------------------ |
|   ESP32                | Main controller, Wi-Fi communication |
|   Arduino (Optional)   | Intermediate data collection         |
|   LM35                 | Temperature sensing                  |
|   MPU6050              | Motion & tilt detection              |
|   U-blox NEO-7M        | GPS location tracking                |
|   Push Button          | Manual reset for cable counter       |


---

## 🧩 Applications

- Industrial cable management

- Utility and power distribution monitoring

- Construction site logistics

- Asset tracking and predictive maintenance