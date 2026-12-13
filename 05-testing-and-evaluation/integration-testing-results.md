# Integration Testing Results

## AgriMonitor

**Project Title:** Development of an IoT-Based Irrigation Water Level and Flow Monitoring System with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

Integration testing was conducted to evaluate
the interaction between the hardware, embedded
firmware, wireless communication, cloud database,
and web application of AgriMonitor.

The testing activities focused on verifying
whether the individual system components
could operate together as an integrated
IoT-based irrigation monitoring system.

This document presents recorded integration
testing observations, functional results,
identified issues, corrective actions,
and system limitations.

---

## 2. Integration Testing Objectives

The integration testing activities aim to:

- Verify communication between sensors and ESP32.
- Verify sensor data processing.
- Verify wireless network communication.
- Verify ESP32 and Firebase integration.
- Verify Firebase and web application integration.
- Verify end-to-end monitoring data transmission.
- Verify web-based alert generation.
- Verify device connection status monitoring.
- Verify remote monitoring accessibility.
- Verify independent power operation.
- Evaluate system recovery after disconnection.
- Identify integration issues and limitations.

---

## 3. Integrated System Components

| Component | Integration Function |
|---|---|
| HC-SR04 Ultrasonic Sensor | Provides distance measurements |
| YF-S201 Water Flow Sensor | Generates water flow pulses |
| Logic Level Converter | Supports signal voltage compatibility |
| ESP32 | Processes sensor data and manages communication |
| WiFiManager | Supports wireless network configuration |
| Wi-Fi Network | Provides internet connectivity |
| Firebase Authentication | Supports authenticated communication |
| Firebase Realtime Database | Stores the latest monitoring information |
| GitHub Pages | Hosts the web application |
| AgriMonitor Dashboard | Displays monitoring information |
| Alert Mechanism | Provides applicable monitoring warnings |
| USB Power Adapter | Supports independent device operation |

---

## 4. Integration Testing Environment

| Information | Description |
|---|---|
| Project | AgriMonitor |
| Testing Location | Daet, Camarines Norte |
| Testing Environment | Controlled prototype setup |
| Microcontroller | ESP32 |
| Water Level Sensor | HC-SR04 |
| Water Flow Sensor | YF-S201 |
| Breadboard | One breadboard |
| Power Supply | 5V USB power adapter |
| Network Connection | Wi-Fi and mobile hotspot |
| Cloud Platform | Firebase |
| Web Hosting | GitHub Pages |
| Viewing Devices | Computer and mobile phone |
| Sensor Sampling | Approximately 1 second |
| Cloud Upload | Approximately 5 seconds |

The testing environment represents
controlled prototype conditions.

Comprehensive agricultural field
testing was not conducted.

---

## 5. Integrated System Architecture

```mermaid
flowchart TD
    A[HC-SR04 Ultrasonic Sensor] --> C[ESP32 Microcontroller]
    B[YF-S201 Water Flow Sensor] --> C
    P[USB Power Adapter] --> C
    C --> D[Wi-Fi Network]
    D --> E[Internet Connection]
    E --> F[Firebase Authentication and Realtime Database]
    F --> G[AgriMonitor Web Application]
    G --> H[Live Monitoring Dashboard]
    G --> I[Recent Monitoring History]
    G --> J[Web-Based Alerts]
    G --> K[Device Connection Status]
    H --> L[Authorized User]
    I --> L
    J --> L
    K --> L

    classDef hardware fill:#DCFCE7,stroke:#15803D,color:#14532D
    classDef controller fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A
    classDef network fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef cloud fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef application fill:#CCFBF1,stroke:#0D9488,color:#134E4A

    class A,B,P hardware
    class C controller
    class D,E network
    class F cloud
    class G,H,I,J,K,L application
```

The diagram illustrates the logical
integration of the monitoring components.

Detailed electrical connections are
documented separately in the hardware
wiring diagram.

---

## 6. Integration Testing Methodology

The integration testing approach
consisted of the following activities:

1. Verify individual hardware components.
2. Connect the sensors to the ESP32.
3. Upload the integrated firmware.
4. Verify sensor measurements.
5. Establish wireless connectivity.
6. Initialize Firebase communication.
7. Verify successful database uploads.
8. Access the web application.
9. Observe monitoring information.
10. Change the physical water conditions.
11. Observe corresponding system outputs.
12. Verify alert generation.
13. Disconnect and reconnect the device.
14. Verify remote monitoring operation.
15. Record observed results and issues.

The available testing records primarily
represent functional integration testing
conducted during prototype development.

---

## 7. Sensor and ESP32 Integration

### 7.1 Testing Purpose

To verify whether the ESP32 can
receive and process signals from
both monitoring sensors.

### 7.2 Hardware Configuration

| Sensor Connection | ESP32 Pin |
|---|---|
| HC-SR04 Trigger | GPIO25 |
| HC-SR04 Echo | GPIO26 |
| YF-S201 Signal | GPIO27 |

Appropriate signal voltage conditioning
and common ground connections are
required for normal operation.

### 7.3 Recorded Observations

| Test | Observed Result |
|---|---|
| Ultrasonic sensor communication | Distance readings obtained |
| Water level calculation | Percentage readings generated |
| Water flow pulse detection | Pulses successfully detected |
| Flow rate calculation | Flow rate readings generated |
| Accumulated volume calculation | Total water volume increased during flow |
| No-flow detection | Zero flow and NO FLOW status recorded |

### 7.4 Integration Result

Status: PASS

The ESP32 successfully processed
water level and water flow information
during recorded prototype operation.

---

## 8. ESP32 and Wireless Network Integration

### 8.1 Testing Purpose

To verify whether the ESP32 can
establish wireless connectivity
for cloud-based monitoring.

### 8.2 Implemented Configuration

The firmware uses WiFiManager
to support wireless network
configuration.

The device supports compatible
2.4 GHz wireless networks.

The configuration portal allows
network credentials to be entered
without permanently hardcoding
the network credentials in the
published firmware.

### 8.3 Recorded Observations

| Testing Condition | Observed Result |
|---|---|
| Wireless network connection | Successfully established |
| Mobile hotspot connection | Successfully demonstrated |
| Internet communication | Firebase uploads available |
| Network reconnection | Monitoring operation resumed |

### 8.4 Integration Result

Status: PASS

Wireless connectivity was
functionally demonstrated.

Complete testing across different
network configurations remains
recommended.

---

## 9. ESP32 and Firebase Integration

### 9.1 Testing Purpose

To verify whether processed
sensor measurements can be
transmitted to Firebase.

### 9.2 Database Configuration

| Parameter | Configuration |
|---|---|
| Database Service | Firebase Realtime Database |
| Project ID | agrimonitor-iot |
| Database Region | asia-southeast1 |
| Monitoring Node | /sensorData |
| Communication | HTTPS with TLS |
| Authentication | Firebase Authentication |
| Upload Interval | Approximately 5 seconds |

### 9.3 Transmitted Monitoring Fields

| Field | Description |
|---|---|
| distance | Ultrasonic distance in centimeters |
| waterLevel | Calculated water level percentage |
| flowRate | Calculated flow rate in L/min |
| totalWater | Accumulated water volume in liters |
| status | Detected water flow condition |
| lastUpdated | Server-generated update timestamp |

### 9.4 Recorded Firmware Output

The following startup output was
recorded on November 26, 2026:

```text
WiFi Connected Successfully!
Synchronizing time...
Time synchronized!
TLS certificate verification enabled.
Firebase Event: ready
Firebase Connected Successfully!
Distance: 20.55 cm
Water Level: 9.93 %
Pulse Count: 0 | Flow Rate: 0.00 L/min
Sensor data uploaded to Firebase!
```

### 9.5 Integration Result

Status: PASS

The recorded output demonstrates
successful sensor processing,
wireless communication, Firebase
initialization, and database upload.

---

## 10. Firebase and Web Application Integration

### 10.1 Testing Purpose

To verify whether the web application
can retrieve monitoring information
stored in Firebase.

### 10.2 Testing Procedure

1. Establish normal ESP32 operation.
2. Verify Firebase communication.
3. Open the AgriMonitor web application.
4. Complete authentication when required.
5. Observe the monitoring dashboard.
6. Change the physical water conditions.
7. Observe updated monitoring values.

### 10.3 Recorded Results

| Monitoring Function | Observed Result |
|---|---|
| Firebase data retrieval | Monitoring information displayed |
| Water level display | Changing percentage readings observed |
| Water flow display | Positive and zero-flow readings observed |
| Device status | Connection status changes observed |
| Remote accessibility | Separate-network access demonstrated |

### 10.4 Integration Result

Status: PASS

The recorded observations demonstrate
functional communication between
Firebase and the AgriMonitor
web application.

---

## 11. End-to-End Water Level Integration

### 11.1 Testing Purpose

To verify the complete monitoring
process from physical water level
changes to web dashboard updates.

### 11.2 Data Flow

```mermaid
flowchart LR
    A[Water Level Changes] --> B[HC-SR04]
    B --> C[ESP32 Processing]
    C --> D[Firebase]
    D --> E[Web Dashboard]
    E --> F[Updated Water Level]
```

### 11.3 Recorded Results

| Observation | Dashboard Water Level |
|---|---:|
| Observation 1 | 25.75% |
| Observation 2 | 71.21% |
| Recorded Difference | 45.46 percentage points |

### 11.4 Integration Result

Status: PASS

The dashboard displayed changing
water level information in response
to physical water level changes.

The observations demonstrate
functional end-to-end monitoring.

Independent measurement agreement
is documented separately in
sensor-accuracy-testing.md.

---

## 12. End-to-End Water Flow Integration

### 12.1 Testing Purpose

To verify the complete monitoring
process from water movement through
the sensor to the displayed flow rate.

### 12.2 Data Flow

```mermaid
flowchart LR
    A[Water Movement] --> B[YF-S201]
    B --> C[ESP32 Pulse Processing]
    C --> D[Firebase]
    D --> E[Web Dashboard]
    E --> F[Flow Information]
```

### 12.3 Recorded Flow Measurements

| Reading | Flow Rate (L/min) | Total Water (L) |
|---|---:|---:|
| 1 | 2.59 | 0.143 |
| 2 | 2.46 | 0.352 |
| 3 | 2.46 | 0.564 |
| 4 | 2.59 | 0.778 |
| 5 | 2.59 | 0.989 |
| 6 | 2.46 | 1.197 |
| 7 | 2.46 | 1.400 |
| 8 | 2.46 | 1.598 |

### 12.4 Recorded Summary

| Indicator | Result |
|---|---:|
| Minimum Flow Rate | 2.46 L/min |
| Maximum Flow Rate | 2.59 L/min |
| Mean Flow Rate | 2.51 L/min |
| Final Recorded Volume | 1.598 L |

These measurements were recorded
during sensor operation.

The dashboard also demonstrated
functional flow information display.

### 12.5 Integration Result

Status: PASS

The integrated system demonstrated
water flow detection, pulse processing,
cloud communication, and web-based
flow monitoring.

The recorded results do not
independently establish flow rate
measurement accuracy.

---

## 13. No-Flow Condition Integration

### 13.1 Testing Purpose

To verify the integrated system
response when water movement stops.

### 13.2 Testing Procedure

1. Allow water to pass through
   the monitored outlet.
2. Observe the flow measurements.
3. Close the manual water outlet.
4. Observe the resulting sensor data.
5. Verify the reported flow condition.

### 13.3 Recorded Results

| Measurement | Observed Result |
|---|---|
| Flow Rate | 0.00 L/min |
| Flow Status | NO FLOW |
| Accumulated Volume | Stable at 1.758 L |

### 13.4 Integration Result

Status: PASS

The system detected the absence
of measurable water movement.

A no-flow condition does not
automatically indicate irrigation
failure because the outlet may
be intentionally closed.

---

## 14. Alert Mechanism Integration

### 14.1 Testing Purpose

To verify whether sensor-generated
monitoring information can trigger
an applicable web-based warning.

### 14.2 Alert Data Flow

```mermaid
flowchart TD
    A[Water Level Measurement] --> B[ESP32]
    B --> C[Firebase Realtime Database]
    C --> D[Web Application]
    D --> E{Water Level Below 25 Percent?}
    E -->|Yes| F[Display Low-Water Warning]
    E -->|No| G[Continue Normal Monitoring]
```

### 14.3 Recorded Results

| Test Condition | Observed Result |
|---|---|
| Configured Low-Water Threshold | Below 25% |
| Recorded Water Level | 23.75% |
| Water Level Condition | Low-water condition detected |
| Warning Mechanism | Low-water popup appeared |
| Monitoring Interface | Warning information successfully displayed |
|

### 14.4 Integration Result

Status: PASS

The recorded observation demonstrates
functional integration between
water level monitoring and the
web-based warning mechanism.

Complete alert boundary testing,
duplicate alert handling, and
alert response-time measurements
remain recommended.

---

## 15. Remote Monitoring Integration

### 15.1 Testing Purpose

To verify whether the ESP32 and
viewing device can operate through
different internet connections.

### 15.2 Testing Architecture

```mermaid
flowchart LR
    A[ESP32 Prototype] --> B[Mobile Hotspot or Wi-Fi]
    B --> C[Internet]
    C --> D[Firebase]
    D --> E[Separate Internet Connection]
    E --> F[User Mobile Phone or Computer]
```

### 15.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| ESP32 connected through hotspot | Firebase uploads confirmed |
| Viewing device on separate network | Dashboard accessible |
| Monitoring information | Available through cloud communication |
| Same-network requirement | Not required for cloud monitoring |

### 15.4 Integration Result

Status: PASS

The system demonstrated remote
monitoring through separate
internet connections.

The ESP32 and viewing device
do not need to use the same
local network for Firebase-based
monitoring.

---

## 16. Device Disconnection and Recovery Integration

### 16.1 Testing Purpose

To verify whether the web application
responds when the ESP32 stops
transmitting monitoring information.

### 16.2 Testing Procedure

1. Establish normal monitoring.
2. Observe the connected status.
3. Disconnect the ESP32.
4. Observe the dashboard status.
5. Reconnect the ESP32.
6. Allow monitoring communication
   to resume.
7. Observe the updated dashboard status.

### 16.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| Normal device operation | Connected status available |
| Device disconnected | Dashboard status changed |
| Device reconnected | Monitoring resumed |
| Manual page refresh | Not required for observed status changes |

### 16.4 Integration Result

Status: PASS

The system demonstrated functional
disconnection detection and
monitoring recovery.

The exact disconnection detection
and recovery durations were not
formally measured.

---

## 17. Independent Power Integration

### 17.1 Testing Purpose

To verify whether the complete
monitoring system can operate
without continuous laptop connection.

### 17.2 Testing Configuration

The ESP32 was powered using a
USB power adapter instead of
the development laptop.

Wireless communication and Firebase
provided the connection between
the prototype and web application.

### 17.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| USB charger connected | ESP32 remained operational |
| Development laptop turned off | Remote monitoring continued |
| Firebase communication | Monitoring uploads available |
| Mobile monitoring | Dashboard remained accessible |

### 17.4 Integration Result

Status: PASS

The prototype demonstrated
independent USB-powered operation
without continuous dependence
on the development computer.

The system still requires a
suitable power supply and
internet connectivity.

---

## 18. Secure Communication Integration

### 18.1 Testing Purpose

To verify normal authenticated
and encrypted communication
between the ESP32 and Firebase.

### 18.2 Implemented Security Mechanisms

- Firebase Authentication.
- Device-specific database write permission.
- Authentication-based database read permission.
- HTTPS communication.
- TLS certificate verification.
- Trusted root certificates.
- Network time synchronization.

### 18.3 Recorded Results

| Security Function | Observed Result |
|---|---|
| Network time synchronization | Successful |
| TLS verification configuration | Enabled |
| Firebase authentication | Successful normal communication |
| Authorized database upload | Successful |

### 18.4 Integration Result

Status: PASS

The recorded startup demonstrates
successful normal operation using
the configured secure communication
mechanisms.

The PASS classification applies only
to normal authenticated and encrypted
communication between the ESP32
and Firebase.

Comprehensive security verification
remains incomplete.

Negative certificate testing,
unauthorized access testing,
and formal penetration testing
were not comprehensively documented.

Overall security verification status:
PARTIALLY VERIFIED.

---

## 19. System Communication Intervals

| Process | Configured Interval |
|---|---|
| Sensor Measurement | Approximately 1 second |
| Sensor Data Processing | Approximately 1 second |
| Firebase Upload | Approximately 5 seconds |
| Dashboard Update | Based on received Firebase updates |
| Stale-Data Detection | Approximately 20 seconds, as documented in the project presentation |

These intervals describe the
configured system behavior.

Actual end-to-end response time
may vary depending on network
conditions, processing delays,
authentication, and cloud service
availability.

Formal latency testing was not
conducted or documented.

---

## 20. Integration Testing Results Summary

| Test ID | Integration Test | Recorded Result | Status |
|---|---|---|---|
| INT-01 | Sensors and ESP32 | Sensor measurements successfully processed | PASS |
| INT-02 | ESP32 and Wi-Fi | Wireless connection established | PASS |
| INT-03 | ESP32 and Firebase | Sensor data successfully uploaded | PASS |
| INT-04 | Firebase and dashboard | Monitoring information displayed | PASS |
| INT-05 | End-to-end water level monitoring | Water levels of 25.75% and 71.21% displayed | PASS |
| INT-06 | End-to-end water flow monitoring | Flow measurements successfully displayed | PASS |
| INT-07 | No-flow detection | Zero flow and NO FLOW status recorded | PASS |
| INT-08 | Alert mechanism integration | Low-water popup appeared at 23.75% | PASS |
| INT-09 | Remote monitoring | Separate-network access demonstrated | PASS |
| INT-10 | Disconnection and recovery | Dashboard status changed and monitoring resumed | PASS |
| INT-11 | Independent power operation | Monitoring continued without laptop power | PASS |
| INT-12 | Normal secure communication | NTP, TLS, and Firebase communication successful | PASS |
| INT-13 | Monitoring history integration | Feature implemented; complete verification unavailable | NOT VERIFIED |
| INT-14 | Invalid sensor data handling | Complete end-to-end test record unavailable | NOT VERIFIED |
| INT-15 | Long-duration integrated operation | Formal reliability testing not documented | NOT VERIFIED |

The test identifiers in this table
organize the recorded integration
observations.

They do not represent additional
independent testing experiments.

---

## 21. Integration Testing Status Summary

| Status | Number of Test Cases |
|---|---:|
| Total Listed Integration Tests | 15 |
| PASS | 12 |
| NOT VERIFIED | 3 |
| Recorded Final FAIL | 0 |

The test cases were classified
according to available development
and implementation records.

The results demonstrate functional
integration of the major IoT
monitoring components.

Unverified test cases do not
necessarily indicate system failure.

The absence of recorded final
failures does not establish that
the system is free from defects.

These classifications do not
represent a comprehensive system
accuracy or reliability rating.

Some observations overlap with
hardware and software testing
records and must not be counted
as separate independent experiments.

---

## 22. Identified Integration Issues and Resolutions

| Identified Issue | Corrective Action | Observed Outcome |
|---|---|---|
| Initial zero-flow readings | Reviewed electrical connections and signal conditioning | Flow pulses successfully detected |
| Sensor voltage compatibility concerns | Integrated logic level converter | Functional sensor interfacing established |
| Fixed Wi-Fi credentials | Implemented WiFiManager | Portable network configuration supported |
| Local network monitoring dependency | Integrated Firebase Realtime Database | Remote monitoring demonstrated |
| Initial insecure TLS configuration | Added trusted certificates and time synchronization | Normal secure connection demonstrated |
| Dependence on laptop power | Used USB power adapter | Independent monitoring demonstrated |
| Unavailable device monitoring information | Implemented connection status monitoring | Disconnection and reconnection detected |

The corrective actions represent
improvements implemented during
prototype development.

---

## 23. Integration Testing Evidence

The following supporting records
should be retained:

| Evidence | Description |
|---|---|
| Hardware Prototype Photographs | Integrated sensor and ESP32 configuration |
| Serial Monitor Screenshots | Sensor processing and device initialization |
| Firebase Database Screenshots | Received monitoring information |
| Dashboard Screenshots | Changing water level and flow readings |
| Alert Screenshots | Low-water warning demonstration |
| Connection Status Evidence | Disconnection and reconnection observations |
| Remote Monitoring Evidence | Separate-network dashboard access |
| Secure Firmware Records | NTP and TLS-enabled communication |
| Independent Power Evidence | USB charger operation |

Available original evidence should
be organized inside the
testing-evidence directory.

Credentials, passwords, private
authentication tokens, and unnecessary
personal information must not be
included in published evidence.

---

## 24. Integration Testing Limitations

The integration testing activities
have the following limitations:

- Testing was conducted using a
  controlled small-scale prototype.

- Comprehensive agricultural field
  testing was not conducted.

- Formal end-to-end latency
  measurements were not established.

- Packet-loss measurements were
  not formally recorded.

- Long-duration system uptime
  was not formally measured.

- Complete invalid sensor data
  handling was not independently verified.

- Monitoring history integration
  requires additional verification.

- Comprehensive security verification
  remains incomplete.

- Actual disconnection detection
  and recovery durations were not
  formally measured.

- Network availability affects
  remote monitoring.

- The system monitors one water
  source and one flow measurement point.

- Automatic pump and valve control
  are outside the implemented scope.

The recorded functional results
must be interpreted within these
testing limitations.

---

## 25. Recommended Additional Integration Testing

Future integration testing should include:

- Repeated end-to-end monitoring tests.
- Invalid sensor measurement handling.
- Extended continuous operation.
- Network interruption testing.
- Recovery time measurement.
- End-to-end latency measurement.
- Monitoring history verification.
- Alert threshold boundary testing.
- Unauthorized database access testing.
- Multiple browser and device testing.
- Power interruption and recovery testing.
- Regression testing after firmware changes.
- Actual agricultural field testing.

All additional testing activities
should include recorded observations,
actual measurements, and supporting
evidence.

---

## 26. Related Documentation

- [System Testing Plan](system-testing-plan.md)
- [Hardware Testing Results](hardware-testing-results.md)
- [Sensor Accuracy Testing](sensor-accuracy-testing.md)
- [Software Testing Results](software-testing-results.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)

---

## 27. Source Records

The integration testing observations
were compiled from the project's
existing development and implementation
documentation.

Primary documentary sources include:

- AgriMonitor Implementation Documentation.
- Section C.1: Test Procedures and Observed Results.
- Section C.3: Recorded Sensor Data.
- Section C.4: Secure Firmware Test Evidence.
- Section C.5: Performance and Limitations.
- Section C.6: Dashboard Evidence.
- AgriMonitor Final Implementation Report.
- AgriMonitor Final Defense Presentation.
- Recorded Arduino Serial Monitor observations.
- Recorded Firebase communication observations.
- Recorded dashboard monitoring observations.

Test classifications were assigned
according to available functional
testing evidence.

---

## 28. Conclusion

The integration testing activities
demonstrated functional communication
between the hardware, embedded
firmware, wireless network, cloud
database, and web application
of AgriMonitor.

The integrated system successfully
processed sensor measurements,
transmitted monitoring information,
displayed changing water level
and flow readings, and provided
a low-water warning.

Remote monitoring, independent
power operation, device connection
status monitoring, and normal
secure cloud communication were
also demonstrated.

The recorded results support
the functional feasibility of
AgriMonitor as an IoT-based
irrigation monitoring prototype.

Additional reliability, security,
performance, and agricultural
field testing are recommended
to establish comprehensive
system performance.
