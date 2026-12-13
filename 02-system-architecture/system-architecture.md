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
        P["Recent Monitoring History"]
        Q["Web-Based Alerts"]
        R["System Information"]
        N --> O
        N --> P
        N --> Q
        N --> R
    end

    subgraph L6["User Layer"]
        S["Desktop / Laptop / Smartphone"]
        T["Intended Farmers and Authorized Users"]
        S --> T
    end

    C -->|"Echo Signal"| E
    F -->|"Trigger Signal"| C
    D -->|"Pulse Signal"| E
    G --> H
    J -->|"HTTPS/TLS"| L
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
- Accumulated water volume display.
- Recent monitoring history visualization.
- Web-based monitoring alerts.
- Device connection status monitoring.
- System information display.

The configured low water level warning
threshold is below 25%.

A low water level warning was successfully
demonstrated at a recorded water level
of 23.75%.

The application retrieves the latest
available monitoring information from
Firebase Realtime Database.

Recent monitoring history does not
represent a permanent historical
database archive.

Complete history visualization,
authentication workflows, and alert
condition handling remain subject
to additional functional verification.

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
| HC-SR04 VCC | 5V supply |
| HC-SR04 TRIG | GPIO25 |
| HC-SR04 ECHO | GPIO26 through voltage conversion |
| YF-S201 Power | 5V supply |
| YF-S201 Signal | GPIO27 through voltage conversion |
| Logic Level Converter | 4-channel HV/LV signal voltage converter |
| Logic Level Converter HV | 5V supply |
| Logic Level Converter LV | 3.3V supply |
| Ground | Common ground connection |
| Breadboard | One breadboard for prototype connections |
| Jumper Wires | Electrical connections between components |
| Power Supply | 5V 2.4A USB power adapter |
| Water Container | 5-liter prototype container |
| Water Pathway | PVC transparent hose and compatible fittings |

The pin assignments are based on the
current AgriMonitor firmware configuration.

The USB power adapter allows the ESP32
to operate independently of the
development computer.

Independent operation using the USB
power adapter was successfully
demonstrated during prototype testing.

The adapter rating represents its
labeled output capacity rather than
measured system current consumption.

The hardware architecture does not
include automatic water pump or
irrigation valve control.

---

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

The current Firebase Realtime Database
monitoring structure includes the
following sensor data fields:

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
| flowRate | Current detected water flow rate | L/min |
| lastUpdated | Firebase server-generated update timestamp | Milliseconds since Unix epoch |
| status | Detected water flow status | Text |
| totalWater | Estimated accumulated water volume during the operating session | L |
| waterLevel | Calculated water level based on calibrated water height | % |

The sensorData path maintains the
latest available monitoring record
rather than a permanent historical
measurement archive.

Each successful upload replaces
the previous monitoring record.

Invalid ultrasonic measurements are
represented as null in the
transmitted payload.

Firebase may remove fields assigned
null values from the stored record.

The calculated water level percentage
represents the calibrated water
height range rather than a direct
measurement of total container volume.

The accumulated water volume resets
when the ESP32 restarts.

Successful database transmission
and dashboard synchronization were
demonstrated during prototype testing.

Complete invalid data handling
and long-duration database reliability
remain unverified.

---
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

The ESP32 provides a local HTTP
web server on port 80.

The following endpoints are implemented:

| Endpoint | Function | Verification Status |
|---|---|---|
| / | Displays ESP32 online status | PASS |
| /data | Returns current sensor readings in JSON format | NOT VERIFIED |

The root endpoint was successfully
demonstrated during development.

Complete independent verification
of the current sensor data endpoint
was not documented.

The local interface is intended
for development, testing, and
troubleshooting within a trusted
local network.

The current local HTTP endpoints:

- Do not implement user authentication.
- Do not use HTTPS encryption.
- Permit cross-origin requests.
- May be accessed by devices that
  can reach the ESP32.

Although local HTTP communication
does not inherently require internet
access, the current firmware requires
successful network time synchronization
during normal startup.

Direct public internet exposure
and port forwarding are not recommended.

---

## 10. System Update Configuration

| Operation | Configuration |
|---|---|
| Sensor Measurement Interval | 1 second |
| Firebase Upload Interval | 5 seconds |
| Serial Communication | 115200 baud |
| Local Web Server Port | 80 |
| Cloud Communication | HTTPS/TLS |
| Wi-Fi Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| NTP Synchronization Timeout | 60 seconds |
| Dashboard Data Freshness Threshold | Approximately 20 seconds as documented |

The sensor measurement interval
and Firebase upload interval
represent separate firmware operations.

Firebase transmission attempts
are scheduled approximately every
five seconds when the required
network, authentication, sensor data,
and database operation conditions
are satisfied.

Actual dashboard update timing may
vary depending on communication
conditions.

### 10.1 Update Configuration Verification

| Evaluation | Status |
|---|---|
| Successful Firebase data transmission | PASS |
| Dashboard synchronization | PASS |
| Remote monitoring through separate networks | PASS |
| Network interruption detection | PASS |
| Network recovery | PASS |
| Actual upload interval measurement | NOT VERIFIED |
| Actual disconnection detection duration | NOT VERIFIED |
| Formal end-to-end latency | NOT VERIFIED |
| Packet-loss measurement | NOT VERIFIED |
| Long-duration monitoring reliability | NOT VERIFIED |

The configured intervals describe
the intended system scheduling.

They do not represent independently
measured communication performance
or guarantee exact update timing.

---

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

The system incorporates the following
security mechanisms:

- Firebase Authentication.
- Firebase Realtime Database security rules.
- Authenticated sensor data access.
- Restricted sensor data write permissions.
- HTTPS/TLS cloud communication.
- TLS certificate verification.
- Network time synchronization.
- Sanitized firmware credentials in
  the public system repository.

### 12.1 Database Access Architecture

| Database Location | Read Permission | Write Permission |
|---|---|---|
| Root | Denied by default | Denied by default |
| /waterLevel | Authenticated users | Denied |
| /sensorData | Authenticated users | Authorized device account only |

The configured rules restrict sensor
data modification to the designated
device account.

However, the current implementation
does not distinguish between separate
authenticated viewer roles.

### 12.2 Security Verification

| Security Mechanism | Verification Status |
|---|---|
| Successful device authentication | PASS |
| Authorized sensor data upload | PASS |
| Normal network time synchronization | PASS |
| Normal secure Firebase communication | PASS |
| Complete database access control | PARTIALLY VERIFIED |
| Complete TLS certificate verification testing | PARTIALLY VERIFIED |
| Repository security review | PARTIALLY VERIFIED |
| Unauthorized database access testing | NOT VERIFIED |
| Negative TLS certificate testing | NOT VERIFIED |
| Comprehensive penetration testing | NOT VERIFIED |

### 12.3 Security Limitations

The local HTTP interface does not
implement authentication or
HTTPS encryption.

It is intended for trusted
local network access only.

The current database rules do not
implement comprehensive sensor field
validation or separate viewer roles.

The Firebase API key configuration
requires continued security review.

Overall security verification remains
PARTIALLY VERIFIED.

Additional security testing and
configuration review are required
before production or large-scale
deployment.

---

## 13. Architecture Boundaries

### 13.1 Features Outside the Current Architecture

The current architecture does not include:

- Automatic water pump control.
- Automatic irrigation valve control.
- Automated irrigation scheduling.
- Multiple irrigation monitoring locations.
- Permanent historical sensor data storage.
- Permanent offline measurement buffering.
- Automatic retransmission of every
  missed measurement.
- Persistent accumulated water volume
  across device restarts.
- Cellular communication.
- LoRa communication.
- Advanced predictive analytics.
- Separate authenticated viewer roles.

### 13.2 Implementation and Testing Limitations

The current architecture is subject
to the following limitations:

- Continuous operation requires
  stable electrical power.

- Cloud-based monitoring requires
  internet connectivity.

- Normal firmware startup requires
  successful network time synchronization.

- Sensor measurement performance
  depends on calibration and installation.

- Independent water level percentage
  accuracy was not established.

- Independent flow rate accuracy
  was not established.

- Actual transmission intervals,
  latency, and packet loss were
  not formally measured.

- Complete invalid sensor data
  handling remains unverified.

- Long-duration system reliability
  was not formally evaluated.

- Comprehensive security verification
  remains incomplete.

- Actual agricultural field deployment
  remains unverified.

The architecture focuses on monitoring,
data transmission, visualization,
and web-based alerts.

The current prototype supports manual
irrigation decisions rather than
automatic irrigation control.

---

## 14. Related Resources

System Repository:

https://github.com/josielderosa-mabini/agrimonitor

Deployed Web Application:

https://josielderosa-mabini.github.io/agrimonitor/index.html

### Related Documentation

- [Data Flow Diagram](data-flow-diagram.md)
- [Hardware Wiring Diagram](hardware-wiring-diagram.md)
- [System Process Flowchart](system-process-flowchart.md)
- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Bill of Materials](../03-hardware-documentation/bill-of-materials.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)
- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

## 15. Conclusion

The AgriMonitor system architecture integrates
physical sensing, embedded processing, wireless
communication, cloud data management, and
web-based monitoring.

The architecture demonstrates how IoT technology
can support accessible irrigation water level
and flow monitoring for small-scale farms.

## 16. Reference

The AgriMonitor system architecture
is based on the following project
resources:

- Original AgriMonitor project proposal
  for Academic Year 2026-2027.

- Current ESP32 firmware implementation.

- Documented hardware configuration.

- Sensor calibration records.

- Firebase database configuration
  and security rules.

- Web application implementation
  documentation.

- Actual system implementation records.

- Hardware and software testing results.

- Sensor accuracy testing records.

- Integration testing results.

- Connectivity and reliability
  testing records.

The architecture diagram represents
the logical relationships between
the hardware, embedded software,
communication network, cloud services,
web application, and intended users.

It does not represent an exact
physical wiring layout or every
internal software operation.

The available functional testing
results support the demonstrated
prototype architecture within its
documented scope and limitations.

Additional verification remains
necessary before production or
actual agricultural field deployment.
