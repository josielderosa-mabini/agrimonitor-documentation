# AgriMonitor Data Flow Diagram

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Introduction

The Data Flow Diagram (DFD) illustrates how information
moves between the sensors, processing components,
cloud database, web application, and users of
AgriMonitor.

It describes the collection, processing, transmission,
storage, and presentation of irrigation monitoring
information.

## 3. DFD Symbols

| Symbol | Description |
|---|---|
| Rectangle | External entity |
| Rounded rectangle | Data processing activity |
| Cylinder | Data store |
| Directed arrow | Movement of information |

## 4. Level 0 Data Flow Diagram (Context Diagram)

The context diagram represents AgriMonitor as a
single system and illustrates its interaction with
external entities.

```mermaid
flowchart LR

    A["HC-SR04 Ultrasonic Sensor"]
    B["YF-S201 Water Flow Sensor"]
    C(["0. AgriMonitor IoT Monitoring System"])
    D["Farmers / Authorized Users"]

    A -->|"Ultrasonic Echo Signal"| C
    C -->|"Trigger Signal"| A
    B -->|"Water Flow Pulse Signals"| C

    D -->|"Authentication and Monitoring Requests"| C
    C -->|"Monitoring Readings, Status and Alerts"| D

    classDef entity fill:#E8F5E9,stroke:#388E3C,color:#1B5E20
    classDef process fill:#E3F2FD,stroke:#1976D2,color:#0D47A1

    class A,B,D entity
    class C process
```

### 4.1 External Entities

| External Entity | Function |
|---|---|
| HC-SR04 | Provides ultrasonic echo signals |
| YF-S201 | Provides water flow pulse signals |
| Farmers and Authorized Users | Access monitoring information and alerts |

### 4.2 Main System Inputs

- Ultrasonic echo signals.
- Water flow pulse signals.
- User authentication information.
- Monitoring access requests.

### 4.3 Main System Outputs

- Water level percentage.
- Water flow rate.
- Accumulated water volume.
- Water flow status.
- Latest update information.
- Web-based alerts.
- Recent monitoring information.

## 5. Level 1 Data Flow Diagram

The Level 1 DFD divides AgriMonitor into individual
processes to provide a detailed representation of
how monitoring information is handled.

```mermaid
flowchart TD

    A["HC-SR04 Ultrasonic Sensor"]
    B["YF-S201 Water Flow Sensor"]
    U["Farmers / Authorized Users"]

    P1(["1.0 Collect Sensor Signals"])
    P2(["2.0 Process Sensor Measurements"])
    P3(["3.0 Transmit Monitoring Data"])
    P4(["4.0 Authenticate User"])
    P5(["5.0 Retrieve Monitoring Data"])
    P6(["6.0 Display Monitoring Information"])
    P7(["7.0 Evaluate Alert Conditions"])

    D1[("D1 Firebase Realtime Database")]
    F["Firebase Authentication"]

    A -->|"Echo Signal"| P1
    P1 -->|"Trigger Signal"| A
    B -->|"Pulse Signals"| P1

    P1 -->|"Raw Sensor Measurements"| P2

    P2 -->|"Processed Sensor Readings"| P3

    P3 -->|"Device Authentication Request"| F
    F -->|"Device Authentication Result"| P3

    P3 -->|"Sensor Data via HTTPS"| D1

    U -->|"Login Information"| P4
    P4 -->|"Authentication Request"| F
    F -->|"Authentication Result"| P4
    P4 -->|"Authentication Status"| U

    P4 -->|"Authorized Session"| P5
    U -->|"Monitoring Access Request"| P5

    P5 -->|"Authorized Data Request"| D1
    D1 -->|"Latest Sensor Readings"| P5

    P5 -->|"Monitoring Values"| P6
    P5 -->|"Sensor Readings"| P7

    P6 -->|"Dashboard and Recent Readings"| U
    P7 -->|"Web-Based Alerts"| U

    classDef entity fill:#E8F5E9,stroke:#388E3C,color:#1B5E20
    classDef process fill:#E3F2FD,stroke:#1976D2,color:#0D47A1
    classDef database fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    classDef service fill:#F3E5F5,stroke:#8E24AA,color:#4A148C

    class A,B,U entity
    class P1,P2,P3,P4,P5,P6,P7 process
    class D1 database
    class F service
```

## 6. Process Descriptions

### 6.1 Process 1.0 - Collect Sensor Signals

The ESP32 collects signals from the HC-SR04
ultrasonic sensor and YF-S201 water flow sensor.

The ultrasonic sensor provides information used
to determine the distance to the water surface.

The water flow sensor generates pulses when
water passes through the sensor.

### 6.2 Process 2.0 - Process Sensor Measurements

The ESP32 processes the collected sensor signals
and calculates the following monitoring values:

- Distance in centimeters.
- Water level percentage.
- Water flow rate in liters per minute.
- Accumulated water volume in liters.
- Water flow status.

Calibration values are applied during the
calculation of water level and flow measurements.

### 6.3 Process 3.0 - Transmit Monitoring Data

The ESP32 connects to a compatible wireless
network using WiFiManager.

After establishing the required network connection
and Firebase authentication, the ESP32 transmits
the latest available sensor readings through HTTPS.

Sensor measurements are collected every second,
while Firebase uploads are configured to occur
every five seconds under normal operating conditions.

### 6.4 Process 4.0 - Authenticate User

Firebase Authentication supports authorized
access to the monitoring application.

Authentication information is processed through
Firebase Authentication services.

Database security rules determine whether
a request is permitted.

### 6.5 Process 5.0 - Retrieve Monitoring Data

The web application accesses the latest available
sensor readings from Firebase Realtime Database.

The retrieved monitoring information is provided
to the dashboard and alert mechanism.

### 6.6 Process 6.0 - Display Monitoring Information

The AgriMonitor web application presents
monitoring information through its user interface.

The displayed information includes water level,
water flow, and other supported monitoring values.

Recent readings may also be presented through
monitoring charts and history visualization.

### 6.7 Process 7.0 - Evaluate Alert Conditions

The web application evaluates sensor readings
against predefined monitoring conditions.

When a configured condition is detected,
the application displays the appropriate alert.

The alert mechanism informs users about conditions
such as low water level and absence of water flow.

Users remain responsible for determining the cause
of the condition and performing corrective actions.

## 7. Data Store Description

### D1 - Firebase Realtime Database

Firebase Realtime Database serves as the
primary cloud data store of AgriMonitor.

The latest available monitoring information
is stored under the sensorData database path.

```text
sensorData
├── distance
├── flowRate
├── lastUpdated
├── status
├── totalWater
└── waterLevel
```

## 8. Data Dictionary

| Data Name | Data Type | Unit | Description |
|---|---|---|---|
| distance | Number | cm | Distance between sensor and water surface |
| flowRate | Number | L/min | Calculated water flow rate |
| lastUpdated | Number | Milliseconds | Firebase server timestamp |
| status | String | None | FLOWING or NO FLOW |
| totalWater | Number | L | Accumulated water volume |
| waterLevel | Number | % | Calculated water level |

Invalid ultrasonic measurements may result in
unavailable distance and water level values.

The firmware may send null values for invalid
measurements. Firebase Realtime Database may
remove fields assigned a null value.

## 9. Data Flow Summary

| Source | Destination | Transmitted Information |
|---|---|---|
| ESP32 | HC-SR04 | Trigger signal |
| HC-SR04 | ESP32 | Echo signal |
| YF-S201 | ESP32 | Water flow pulses |
| ESP32 | Firebase Authentication | Device authentication request |
| ESP32 | Firebase Realtime Database | Processed sensor readings |
| User | Web Application | Authentication and monitoring requests |
| Web Application | Firebase Authentication | User authentication request |
| Firebase Realtime Database | Web Application | Latest sensor readings |
| Web Application | User | Monitoring information and alerts |

## 10. Data Update Configuration

| Operation | Configuration |
|---|---|
| Sensor Measurement | Every 1 second |
| Firebase Upload | Every 5 seconds |
| Cloud Communication | HTTPS |
| Local Communication | HTTP |
| Cloud Data Storage | Latest sensor readings |
| Water Volume Accumulation | During ESP32 operation |

Actual update timing depends on network connectivity,
authentication status, sensor availability, and
cloud service availability.

## 11. Local Data Access

The ESP32 also provides a local HTTP interface
for development and troubleshooting.

The available endpoints are:

| Endpoint | Output |
|---|---|
| / | ESP32 online status |
| /data | Current sensor readings in JSON format |

The local interface provides an alternative way
to inspect sensor information within a trusted
local network.

It does not replace the Firebase cloud monitoring
architecture.

The local endpoints do not implement authentication
and should not be exposed directly to the internet.

## 12. Data Security

The system uses Firebase Authentication, database
security rules, and HTTPS communication to support
authorized data access.

Sensor data modification is restricted to the
authorized device account through database
security rules.

Private credentials must not be included in
public source code or documentation.

## 13. Data Flow Limitations

- Remote data transmission requires internet connectivity.
- Cloud uploads may be delayed or interrupted.
- The sensorData path maintains the latest readings.
- Permanent historical data storage is not implemented.
- Accumulated water volume resets when the ESP32 restarts.
- Invalid sensor readings may produce unavailable values.
- Web-based alerts depend on available monitoring data.
- No automatic pump or valve control is implemented.

## 14. Conclusion

The AgriMonitor Data Flow Diagram demonstrates
how sensor information is collected, processed,
transmitted, stored, and presented to users.

The integration of the ESP32, Firebase services,
and the web application provides a structured
approach to IoT-based irrigation monitoring.

## 15. Reference

The data flow is based on the original AgriMonitor
project proposal for Academic Year 2026-2027
and the current prototype implementation.

The diagrams represent the logical movement
of information within the enhanced system.
