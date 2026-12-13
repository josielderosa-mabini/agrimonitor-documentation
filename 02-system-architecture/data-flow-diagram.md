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

### System Boundary

For this Data Flow Diagram, the
system boundary focuses on the
embedded data processing, cloud
communication, and web-based
monitoring functions of AgriMonitor.

The HC-SR04 and YF-S201 sensors
are represented as external data
sources relative to this processing
boundary.

Although the sensors are physical
components of the complete IoT
prototype, they provide input
signals to the system's data
processing functions.

Firebase Authentication and Firebase
Realtime Database are represented
as supporting services within the
logical system architecture.

Farmers and agricultural workers
represent the intended users of
the monitoring application.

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

The ESP32 connects to a compatible
wireless network using WiFiManager.

After establishing network connectivity,
the ESP32 synchronizes its system
time and establishes secure
Firebase communication.

The device uses Firebase Authentication
and HTTPS/TLS to transmit the latest
available sensor readings.

Sensor measurements are performed
at a configured interval of one second.

Firebase transmission attempts are
scheduled approximately every five
seconds when the required network,
authentication, sensor data, and
database operation conditions
are satisfied.

Successful Firebase data transmission
was demonstrated during prototype
testing.

However, actual transmission intervals,
end-to-end latency, and packet loss
were not formally measured.

The configured intervals do not
guarantee exact communication timing.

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

The AgriMonitor web application
presents monitoring information
through its user interface.

The displayed information includes:

- Water level percentage.
- Water flow rate in liters per minute.
- Estimated accumulated water volume.
- Water flow status.
- Latest monitoring update information.
- Device connection status.

Recent readings may also be presented
through monitoring charts and
history visualization.

The recent monitoring history does
not represent a permanent historical
database archive.

### Display Verification

| Monitoring Function | Verification Status |
|---|---|
| Water level display | PASS |
| Water flow display | PASS |
| Firebase data synchronization | PASS |
| Remote monitoring | PASS |
| Device connection status changes | PASS |
| Complete history visualization | NOT VERIFIED |
| Complete invalid data handling | NOT VERIFIED |

The available testing records
demonstrate the primary monitoring
functions of the prototype.

Complete application behavior
remains subject to additional
functional verification.

### 6.7 Process 7.0 - Evaluate Alert Conditions

The web application evaluates
available sensor readings against
configured monitoring conditions.

| Monitoring Condition | System Response |
|---|---|
| Valid water level below 25% | Low Water Level Warning |
| Water flow rate of 0 L/min | No-Flow Alert Condition |
| No configured warning condition detected | Normal Monitoring |

During prototype testing, a low
water level warning was successfully
displayed at a recorded water
level of 23.75%.

No-flow detection was also
demonstrated through a recorded
flow rate of 0 L/min and a
NO FLOW status.

A no-flow condition does not
necessarily indicate equipment
failure because water flow may
have been intentionally stopped.

Complete no-flow notification
behavior, threshold boundary testing,
simultaneous alerts, and invalid
measurement handling remain
unverified.

Users remain responsible for
determining the cause of the
monitoring condition and performing
necessary corrective actions.

The system does not automatically
activate water pumps or irrigation
valves.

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
### 7.1 Data Storage Behavior

Firebase Realtime Database maintains
the latest available monitoring
record under the /sensorData path.

Each successful upload replaces
the previous monitoring record.

The current implementation does
not maintain a permanent historical
archive of every sensor measurement.

The accumulated water volume is
maintained during the current
ESP32 operating session and resets
when the device restarts.

During network interruptions,
Firebase may retain the last
successfully uploaded monitoring
record.

The retained record does not
necessarily represent the current
physical irrigation condition.

The current firmware does not
permanently buffer or automatically
retransmit every missed measurement.

Successful database transmission
and dashboard synchronization were
demonstrated during prototype testing.

Long-duration database reliability
and complete invalid measurement
handling remain unverified.

## 8. Data Dictionary

| Data Name | Data Type | Unit | Description |
|---|---|---|---|
| distance | Number | cm | Measured distance between the ultrasonic sensor and water surface |
| flowRate | Number | L/min | Calculated current water flow rate |
| lastUpdated | Number | Milliseconds since Unix epoch | Firebase server-generated update timestamp |
| status | String | None | FLOWING or NO FLOW |
| totalWater | Number | L | Estimated accumulated water volume during the current operating session |
| waterLevel | Number | % | Calculated water level based on the calibrated water height range |

### 8.1 Data Interpretation

The calculated water level percentage
represents the calibrated water
height range rather than a direct
measurement of total container volume.

Valid calculated water level values
are constrained to a range of
0% to 100%.

The accumulated water volume resets
when the ESP32 restarts.

The lastUpdated field represents
the latest successful database
update rather than the exact time
of every individual sensor measurement.

### 8.2 Invalid Measurement Handling

Invalid ultrasonic measurements
are represented as null in the
transmitted sensor data payload.

Firebase Realtime Database may
remove fields assigned null values
from the stored record.

An unavailable water level value
must be distinguished from a
valid water level reading of 0%.

A valid flow rate of 0 L/min
represents the absence of detected
water flow during the measurement
interval.

Complete end-to-end invalid
measurement handling remains
unverified.

---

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
| Sensor Measurement | 1-second configured interval |
| Firebase Upload | 5-second configured interval |
| Cloud Communication | HTTPS/TLS |
| Local Communication | HTTP on port 80 |
| Cloud Data Storage | Latest available monitoring record |
| Water Volume Accumulation | Current ESP32 operating session |
| Dashboard Data Freshness Threshold | Approximately 20 seconds as documented |

Actual update timing depends on
network connectivity, authentication
readiness, sensor data availability,
and database operation status.

### 10.1 Data Flow Verification

| Evaluation | Recorded Result | Status |
|---|---|---|
| Sensor data acquisition | Functional sensor measurements demonstrated | PASS |
| Firebase data transmission | Successful sensor data uploads recorded | PASS |
| Dashboard synchronization | Monitoring readings successfully displayed | PASS |
| Remote monitoring | Separate-network access demonstrated | PASS |
| Network interruption detection | Disconnected status displayed | PASS |
| Network recovery | Monitoring resumed after reconnection | PASS |
| Actual transmission interval | Formal timing measurements unavailable | NOT VERIFIED |
| End-to-end latency | Formal measurements unavailable | NOT VERIFIED |
| Packet-loss measurement | Formal measurements unavailable | NOT VERIFIED |
| Complete invalid data handling | End-to-end verification unavailable | NOT VERIFIED |
| Long-duration data flow reliability | Formal continuous testing unavailable | NOT VERIFIED |

The configured intervals describe
the intended firmware scheduling.

They do not represent independently
measured communication performance.

The recorded observations overlap
with existing system testing records
and must not be counted as additional
independent experiments.

---

## 11. Local Data Access

The ESP32 provides a local HTTP
interface on port 80 for development
and technical troubleshooting.

| Endpoint | Output | Verification Status |
|---|---|---|
| / | ESP32 online status | PASS |
| /data | Current sensor readings in JSON format | NOT VERIFIED |

The root endpoint was successfully
demonstrated during development.

Complete verification of the current
sensor data endpoint was not documented.

The local interface provides an
alternative way to inspect sensor
information within a trusted
local network.

It does not replace the Firebase
cloud monitoring architecture.

The local HTTP endpoints:

- Do not implement user authentication.
- Do not implement HTTPS encryption.
- Permit cross-origin requests.
- May be accessed by devices that
  can reach the ESP32.

Although local HTTP communication
does not inherently require internet
access, normal firmware startup
requires successful network time
synchronization.

Direct public internet exposure
and port forwarding are not recommended.

---

## 12. Data Security

The system uses Firebase Authentication,
database security rules, HTTPS/TLS,
and network time synchronization
to support authorized cloud
communication.

### 12.1 Database Access Permissions

| Database Location | Read Permission | Write Permission |
|---|---|---|
| Root | Denied by default | Denied by default |
| /waterLevel | Authenticated users | Denied |
| /sensorData | Authenticated users | Authorized device account only |

Sensor data modification is
restricted to the designated
device account through Firebase
Realtime Database security rules.

The current implementation does
not distinguish between separate
authenticated viewer roles.

### 12.2 Security Verification

| Evaluation | Verification Status |
|---|---|
| Successful device authentication | PASS |
| Authorized sensor data transmission | PASS |
| Normal secure cloud communication | PASS |
| Complete database access control | PARTIALLY VERIFIED |
| Repository security review | PARTIALLY VERIFIED |
| Unauthorized database read testing | NOT VERIFIED |
| Unauthorized database write testing | NOT VERIFIED |
| Negative TLS certificate testing | NOT VERIFIED |
| Comprehensive security testing | NOT VERIFIED |

Private credentials must not be
included in public source code
or documentation.

The local HTTP interface does not
implement authentication or encryption.

Comprehensive database field
validation and separate viewer
roles are not implemented.

The Firebase API key configuration
requires continued security review.

Overall security verification
remains PARTIALLY VERIFIED.

Additional security testing is
required before production or
large-scale deployment.

---

## 13. Data Flow Limitations

The current AgriMonitor data flow
implementation has the following
limitations:

- Remote data transmission requires
  internet connectivity.

- Normal firmware startup requires
  successful network time synchronization.

- Cloud uploads may be delayed
  or interrupted.

- The sensorData path maintains
  the latest available monitoring
  record.

- Permanent historical data storage
  is not implemented.

- Permanent offline measurement
  buffering is not implemented.

- Missed measurements are not
  automatically retransmitted.

- Accumulated water volume resets
  when the ESP32 restarts.

- Invalid sensor readings may
  produce unavailable values.

- Complete invalid data handling
  remains unverified.

- Web-based alerts depend on
  available monitoring information.

- Actual transmission intervals,
  latency, and packet loss were
  not formally measured.

- Long-duration data flow reliability
  was not formally evaluated.

- Local HTTP endpoints do not
  implement authentication or
  HTTPS encryption.

- Comprehensive security verification
  remains incomplete.

- The current implementation supports
  one water level monitoring location
  and one water flow monitoring location.

- Actual agricultural field deployment
  remains unverified.

- Automatic water pump and irrigation
  valve control are not implemented.

The current data flow architecture
supports monitoring, information
presentation, and web-based alerts
within the defined prototype scope.

---

## 14. Conclusion

The AgriMonitor Data Flow Diagram demonstrates
how sensor information is collected, processed,
transmitted, stored, and presented to users.

The integration of the ESP32, Firebase services,
and the web application provides a structured
approach to IoT-based irrigation monitoring.

## 15. Reference

The AgriMonitor data flow diagrams
are based on the following project
resources:

- Original AgriMonitor project proposal
  for Academic Year 2026-2027.
- Current ESP32 firmware implementation.
- Documented hardware configuration.
- Firebase database structure and
  security rules.
- Web application implementation.
- Actual system implementation records.
- Hardware and software testing results.
- Integration testing results.
- Connectivity and reliability
  testing records.

The diagrams represent the logical
movement of information within
the enhanced system.

They do not represent the exact
physical wiring layout or every
internal firmware instruction.

Implemented functions and recorded
functional observations are
distinguished from behavior that
requires additional verification.

### Related Documentation

- [System Architecture](system-architecture.md)
- [Hardware Wiring Diagram](hardware-wiring-diagram.md)
- [System Process Flowchart](system-process-flowchart.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)
- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Deployed Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

