# AgriMonitor Project Objectives

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. General Objective

To develop an IoT-based irrigation water level and flow
monitoring system with web-based alerts for small-scale farms.

## 3. Specific Objectives

1. To measure the water level of a selected irrigation
   water source using a suitable sensor.

2. To measure water flow through a selected irrigation
   pipe using a flow sensor.

3. To transmit sensor readings to a web-based monitoring
   interface through Wi-Fi.

4. To display water level and flow readings in a clear
   dashboard.

5. To provide web-based alerts when readings reach
   predefined warning conditions.

6. To evaluate the system's measurement performance,
   data transmission, and reliability.

## 4. Implementation of Project Objectives

| Specific Objective | System Implementation |
|---|---|
| Water level measurement | HC-SR04 ultrasonic sensor |
| Water flow measurement | YF-S201 water flow sensor |
| Wireless data transmission | ESP32, WiFiManager, and Firebase Realtime Database |
| Dashboard development | HTML, CSS, and JavaScript web application |
| Web-based alerts | Warning and critical alert conditions |
| System evaluation | Sensor calibration, functionality testing, connectivity testing, and reliability evaluation |

## 5. Current Technical Implementation

The AgriMonitor prototype integrates the following
technologies to support the original project objectives:

- ESP32 microcontroller
- HC-SR04 ultrasonic sensor
- YF-S201 water flow sensor
- 4-channel HV/LV logic level converter
- WiFiManager
- Firebase Authentication
- Firebase Realtime Database
- HTML, CSS, and JavaScript
- GitHub Pages

The ESP32 reads sensor measurements every second and
uploads the latest available readings to Firebase every
five seconds under normal operating conditions.

## 6. Objective Evaluation Criteria

| Objective | Evaluation Criteria |
|---|---|
| Water level measurement | Sensor readings respond consistently to changes in water level |
| Water flow measurement | Flow readings are compared with reference measurements |
| Wireless transmission | Sensor readings are successfully transmitted through Wi-Fi |
| Dashboard display | Latest available readings are displayed clearly |
| Alert functionality | Alerts activate under predefined test conditions |
| System reliability | Interruptions, measurement errors, and recovery behavior are documented |

Actual evaluation results must be supported by
recorded measurements, observations, and testing evidence.

## 7. Expected Output

The expected output is a functional IoT prototype
with connected sensors, an ESP32 controller, a
web-based dashboard, and a configurable alert mechanism.

The prototype demonstrates how connected monitoring
can support irrigation water management for
small-scale farms.

## 8. Project Boundaries

The project focuses on irrigation water level and
flow monitoring rather than automatic irrigation control.

Automatic pump activation, automatic valve control,
and automated irrigation scheduling are not included
in the current implementation.

## 9. Reference

The general and specific objectives presented in this
document are based on the original AgriMonitor
project proposal for Academic Year 2026-2027.
