# AgriMonitor System Architecture

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Architecture Overview

AgriMonitor uses an IoT-based system architecture
that integrates physical sensors, embedded processing,
wireless communication, cloud database services,
and a web-based monitoring application.

The architecture enables the collection, processing,
transmission, and presentation of irrigation water
level and water flow information.

The system is divided into the following layers:

1. Physical and Sensing Layer
2. Embedded Processing Layer
3. Network Communication Layer
4. Cloud and Data Management Layer
5. Application Layer
6. User Layer

## 3. Enhanced System Architecture Diagram

```mermaid
flowchart TD

    subgraph L1["Physical and Sensing Layer"]
        A["Irrigation Water Container"]
        B["Water Pipe or Hose"]
        C["HC-SR04 Ultrasonic Sensor"]
        D["YF-S201 Water Flow Sensor"]
        A --> C
        B --> D
    end

    subgraph L2["Embedded Processing Layer"]
        E["4-Channel HV/LV Logic Level Converter"]
        F["ESP32 Microcontroller"]
        G["Sensor Data Processing"]
        E --> F
        F --> G
    end

    subgraph L3["Network Communication Layer"]
        H["WiFiManager"]
        I["Wi-Fi Router / Access Point"]
        J["Internet Connection"]
        H --> I
        I --> J
    end

    subgraph L4["Cloud and Data Management Layer"]
        K["Firebase Authentication"]
        L["Firebase Realtime Database"]
        M["Database Security Rules"]
        K -.-> M
        M -.-> L
    end

    subgraph L5["Application Layer"]
        N["AgriMonitor Web Application"]
        O["Monitoring Dashboard"]
        P["Monitoring History"]
        Q["Web-Based Alerts"]
        R["System Information"]
        N --> O
        N --> P
        N --> Q
        N --> R
    end

    subgraph L6["User Layer"]
        S["Desktop / Laptop / Smartphone"]
        T["Farmers and Authorized Users"]
        S --> T
    end

    C -->|"Echo Signal"| E
    F -->|"Trigger Signal"| C
    D -->|"Pulse Signal"| E
    G --> H
    J -->|"HTTPS"| L
    F -.->|"Device Authentication"| K
    L -->|"Latest Sensor Readings"| N
    N -.->|"User Authentication"| K
    O --> S
    P --> S
    Q --> S
    R --> S

    classDef physical fill:#E8F5E9,stroke:#388E3C,color:#1B5E20
    classDef embedded fill:#E3F2FD,stroke:#1976D2,color:#0D47A1
    classDef network fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    classDef cloud fill:#FFF8E1,stroke:#F9A825,color:#795548
    classDef application fill:#E0F2F1,stroke:#00897B,color:#004D40
    classDef user fill:#F3E5F5,stroke:#8E24AA,color:#4A148C

    class A,B,C,D physical
    class E,F,G embedded
    class H,I,J network
    class K,L,M cloud
    class N,O,P,Q,R application
    class S,T user
```

## 4. Architecture Layer Description

### 4.1 Physical and Sensing Layer

This layer consists of the physical irrigation
environment and the sensors responsible for
collecting measurements.

Components:

- Water container or selected irrigation source.
- Water pipe or hose.
- HC-SR04 ultrasonic sensor.
- YF-S201 water flow sensor.

The HC-SR04 measures the distance between the
sensor and the water surface.

The YF-S201 generates pulse signals when water
passes through the sensor.

### 4.2 Embedded Processing Layer

The ESP32 serves as the main processing device
of AgriMonitor.

The logic level converter provides signal voltage
compatibility between the sensors and ESP32
where required.

The ESP32 performs the following operations:

- Reads ultrasonic distance measurements.
- Counts water flow sensor pulses.
- Calculates water level percentage.
- Calculates water flow rate.
- Calculates accumulated water volume.
- Determines water flow status.
- Prepares sensor data for cloud transmission.

### 4.3 Network Communication Layer

The network communication layer connects the
ESP32 to the cloud platform.

WiFiManager allows the monitoring device to
connect to a compatible wireless network.

When a previously configured network is unavailable,
the device can provide a configuration access point.

Internet connectivity allows the ESP32 to
communicate with Firebase through HTTPS.

### 4.4 Cloud and Data Management Layer

Firebase Realtime Database serves as the
centralized cloud data platform.

It receives and stores the latest available
sensor readings transmitted by the ESP32.

Firebase Authentication and database security
rules support authorized access and restrict
sensor data modification.

The current database implementation stores
the latest sensor readings under the sensorData
database path.

### 4.5 Application Layer

The AgriMonitor web application is developed
using HTML, CSS, and JavaScript.

The application is hosted through GitHub Pages
and integrates Firebase services.

Its major functions include:

- Water level monitoring.
- Water flow monitoring.
- Recent monitoring history visualization.
- Web-based warning and critical alerts.
- System information display.

### 4.6 User Layer

The user layer represents the intended users
of the AgriMonitor system.

Users may access the web application through
compatible desktop computers, laptops, or
smartphones with internet connectivity.

The intended users include small-scale farmers,
farm owners, and agricultural workers.

Users interpret the displayed monitoring
information and perform necessary corrective
actions manually.

## 5. Hardware Architecture

| Component | Connection or Function |
|---|---|
| ESP32 | Main processing and communication device |
| HC-SR04 TRIG | GPIO25 |
| HC-SR04 ECHO | GPIO26 through voltage conversion |
| YF-S201 Signal | GPIO27 through voltage conversion |
| Logic Level Converter HV | 5V supply |
| Logic Level Converter LV | 3.3V supply |
| Ground | Common ground connection |
| Power Supply | Suitable USB power adapter |

The pin assignments are based on the current
AgriMonitor firmware configuration.

## 6. Software Architecture

| Software Component | Function |
|---|---|
| Arduino IDE | Firmware development and uploading |
| ESP32 Arduino Core | ESP32 programming support |
| WiFiManager | Wireless network configuration |
| FirebaseClient | ESP32 and Firebase communication |
| Firebase Authentication | User and device authentication |
| Firebase Realtime Database | Cloud data storage and synchronization |
| HTML | Web application structure |
| CSS | Web application design |
| JavaScript | Monitoring and application functionality |
| GitHub Pages | Web application hosting |

## 7. Database Architecture

The current Firebase Realtime Database structure
includes the following sensor data fields:

```text
sensorData
├── distance
├── flowRate
├── lastUpdated
├── status
├── totalWater
└── waterLevel
```

| Field | Description | Unit |
|---|---|---|
| distance | Distance from sensor to water surface | cm |
| flowRate | Calculated water flow rate | L/min |
| lastUpdated | Latest Firebase server timestamp | milliseconds |
| status | Detected water flow status | Text |
| totalWater | Accumulated water volume | L |
| waterLevel | Calculated water level | % |

The sensorData path maintains the latest
available readings rather than a permanent
historical archive.

The accumulated water volume resets when
the ESP32 restarts.

## 8. Communication Architecture

| Communication Process | Method |
|---|---|
| HC-SR04 to ESP32 | Ultrasonic trigger and echo signals |
| YF-S201 to ESP32 | Digital pulse signals |
| ESP32 to Wi-Fi Network | Wireless communication |
| ESP32 to Firebase | HTTPS |
| Firebase to Web Application | Firebase web services |
| Web Application to User | Web browser |
| Local ESP32 Interface | HTTP |

## 9. Local Device Interface

The ESP32 also provides a local HTTP web server
on port 80.

The following endpoints are available:

| Endpoint | Function |
|---|---|
| / | Displays ESP32 online status |
| /data | Returns current sensor readings in JSON format |

The local interface is intended for development,
testing, and troubleshooting within a trusted
local network.

The current local endpoints do not implement
user authentication and should not be exposed
directly to the public internet.

## 10. System Update Configuration

| Operation | Configuration |
|---|---|
| Sensor Measurement Interval | 1 second |
| Firebase Upload Interval | 5 seconds |
| Serial Communication | 115200 baud |
| Local Web Server Port | 80 |
| Cloud Communication | HTTPS |

The configured upload interval applies when
network connectivity, authentication, and
sensor data availability requirements are met.

Actual dashboard update timing may vary
depending on communication conditions.

## 11. Overall System Operation

1. The monitoring device receives electrical power.

2. The ESP32 initializes the connected sensors
   and required software components.

3. WiFiManager establishes a connection to a
   compatible wireless network.

4. The ESP32 synchronizes its network time and
   establishes secure cloud communication.

5. The HC-SR04 measures the distance between
   the sensor and the water surface.

6. The YF-S201 generates pulse signals when
   water passes through the sensor.

7. The ESP32 processes the sensor measurements
   and calculates the monitoring values.

8. The latest available sensor readings are
   transmitted to Firebase Realtime Database.

9. The AgriMonitor web application retrieves
   the available monitoring information.

10. The dashboard displays the water level,
    water flow, and other monitoring information.

11. The web application evaluates the configured
    alert conditions.

12. Users view the monitoring information and
    respond to alerts when necessary.

13. The monitoring process continues while
    the device remains operational.

## 12. Security Architecture

The system incorporates the following security
mechanisms:

- Firebase Authentication.
- Firebase database security rules.
- Restricted sensor data write permissions.
- HTTPS cloud communication.
- TLS certificate verification.
- Network time synchronization.
- Removal of private credentials from public
  firmware source code.

The local HTTP interface is intended for
trusted local network access only.

Additional security review is required before
production or large-scale deployment.

## 13. Architecture Boundaries

The current architecture does not include:

- Automatic water pump control.
- Automatic valve control.
- Automated irrigation scheduling.
- Multiple irrigation monitoring locations.
- Permanent historical sensor data storage.
- Advanced predictive analytics.

The architecture focuses on monitoring,
data transmission, visualization, and alerts.

## 14. Related Resources

System Repository:

https://github.com/josielderosa-mabini/agrimonitor

Deployed Web Application:

https://josielderosa-mabini.github.io/agrimonitor/index.html

## 15. Conclusion

The AgriMonitor system architecture integrates
physical sensing, embedded processing, wireless
communication, cloud data management, and
web-based monitoring.

The architecture demonstrates how IoT technology
can support accessible irrigation water level
and flow monitoring for small-scale farms.

## 16. Reference

The architecture is based on the original
AgriMonitor project proposal for Academic
Year 2026-2027 and the current prototype
hardware and software implementation.
