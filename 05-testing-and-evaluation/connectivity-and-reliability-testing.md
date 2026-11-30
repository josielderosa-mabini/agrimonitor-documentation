# Connectivity and Reliability Testing

## AgriMonitor

**Project Title:** Development of an IoT-Based Irrigation Water Level and Flow Monitoring System with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

Connectivity and reliability testing was conducted
to evaluate the communication capabilities and
operational behavior of the AgriMonitor prototype.

The testing activities focused on wireless
connectivity, cloud communication, remote
monitoring, device disconnection, reconnection,
and independent power operation.

This document presents recorded connectivity
observations, functional testing results,
reliability limitations, and recommended
additional testing activities.

---

## 2. Testing Objectives

The connectivity and reliability testing aims to:

- Verify ESP32 wireless network connectivity.
- Verify WiFiManager configuration.
- Evaluate mobile hotspot compatibility.
- Verify Firebase cloud communication.
- Verify remote monitoring accessibility.
- Evaluate device disconnection detection.
- Evaluate monitoring recovery after reconnection.
- Verify normal secure communication.
- Verify independent power operation.
- Identify communication limitations.
- Establish requirements for long-duration
  reliability and performance testing.

---

## 3. Testing Environment

| Information | Description |
|---|---|
| Project | AgriMonitor |
| Testing Location | Daet, Camarines Norte |
| Testing Environment | Controlled residential prototype setup |
| Microcontroller | ESP32 |
| Wireless Technology | 2.4 GHz Wi-Fi |
| Network Configuration | WiFiManager |
| Network Types | Home Wi-Fi and mobile hotspot |
| Cloud Platform | Firebase |
| Database | Firebase Realtime Database |
| Authentication | Firebase Authentication |
| Communication Security | HTTPS and TLS |
| Web Hosting | GitHub Pages |
| Power Supply | 5V USB power adapter |
| Viewing Devices | Computer and mobile phone |
| Monitoring Tool | Arduino Serial Monitor |

The testing environment represents
controlled prototype conditions rather
than actual agricultural field conditions.

---

## 4. Connectivity Architecture

The AgriMonitor system uses cloud-based
communication to transmit monitoring
information from the ESP32 to the
web application.

```mermaid
flowchart TD
    A[HC-SR04 and YF-S201 Sensors] --> B[ESP32]
    B --> C[WiFiManager]
    C --> D[Home Wi-Fi or Mobile Hotspot]
    D --> E[Internet]
    E --> F[Firebase Authentication]
    E --> G[Firebase Realtime Database]
    F --> G
    G --> H[AgriMonitor Web Application]
    I[GitHub Pages] --> H
    H --> J[Computer]
    H --> K[Mobile Phone]

    classDef hardware fill:#DCFCE7,stroke:#15803D,color:#14532D
    classDef network fill:#FEF3C7,stroke:#D97706,color:#78350F
    classDef cloud fill:#F3E8FF,stroke:#9333EA,color:#581C87
    classDef application fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A

    class A,B hardware
    class C,D,E network
    class F,G cloud
    class H,I,J,K application
```

The ESP32 and viewing device do not
need to use the same local network
when accessing Firebase-based
monitoring information.

Both devices require suitable
internet connectivity.

---

## 5. Communication Configuration

| Configuration | Implemented Value |
|---|---|
| Wireless Mode | Wi-Fi Station Mode |
| Wireless Frequency | 2.4 GHz |
| Configuration Library | WiFiManager |
| Setup Access Point | AgriMonitor-Setup |
| Wi-Fi Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| Automatic Wi-Fi Reconnection | Enabled |
| Cloud Communication | HTTPS/TLS |
| Time Synchronization | NTP |
| Database Path | /sensorData |
| Sensor Sampling Interval | Approximately 1 second |
| Firebase Upload Interval | Approximately 5 seconds |
| Dashboard Stale-Data Threshold | Approximately 20 seconds |
| Local Diagnostic Server | HTTP port 80 |

The configuration values describe
the implemented firmware and
documented application behavior.

They do not represent independently
measured network performance.

---

## 6. Home Wi-Fi Connectivity Testing

### 6.1 Testing Purpose

To verify whether the ESP32 can
connect to a compatible home
wireless network and communicate
with Firebase.

### 6.2 Testing Procedure

1. Power on the ESP32.
2. Establish wireless connectivity.
3. Configure the network through
   WiFiManager when required.
4. Observe the Serial Monitor.
5. Verify successful Wi-Fi connection.
6. Verify Firebase initialization.
7. Observe sensor data transmission.
8. Access the AgriMonitor dashboard.

### 6.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| Home Wi-Fi connection | Successfully established |
| Internet communication | Available |
| Firebase initialization | Successful |
| Sensor data upload | Successful |
| Dashboard monitoring | Available |

### 6.4 Functional Result

Status: PASS

The ESP32 demonstrated functional
wireless communication using
a home Wi-Fi network.

Wireless signal strength, maximum
communication distance, and
network throughput were not
formally measured.

---

## 7. WiFiManager Configuration Testing

### 7.1 Feature Description

WiFiManager allows the ESP32 to
connect using previously configured
wireless network credentials.

When the saved network is unavailable
during startup, the firmware can
provide a configuration portal.

### 7.2 Configuration Workflow

```mermaid
flowchart TD
    A[Power On ESP32] --> B[Attempt Saved Wi-Fi Connection]
    B --> C{Connection Successful?}
    C -->|Yes| D[Continue Initialization]
    C -->|No| E[Start Configuration Portal]
    E --> F[User Selects Compatible Network]
    F --> G[Enter Network Credentials]
    G --> H{Connection Successful?}
    H -->|Yes| D
    H -->|No| I[Configuration Timeout or Restart]
    I --> A
    D --> J[Synchronize Time]
    J --> K[Initialize Firebase]
    K --> L[Begin Monitoring]
```

### 7.3 Expected Behavior

- Connect to a previously configured network.
- Provide a setup portal when required.
- Accept compatible wireless network credentials.
- Continue initialization after connection.
- Restart when the configured connection
  process fails.

### 7.4 Testing Status

Normal wireless connectivity:
Functionally demonstrated.

Complete configuration portal testing,
incorrect password testing, and
timeout verification:
PENDING COMPLETE VERIFICATION.

---

## 8. Mobile Hotspot Connectivity Testing

### 8.1 Testing Purpose

To verify whether the ESP32 can
operate using a compatible mobile
hotspot instead of a fixed
home wireless network.

### 8.2 Testing Procedure

1. Enable a compatible mobile hotspot.
2. Ensure mobile internet is available.
3. Connect the ESP32 to the hotspot.
4. Verify wireless connectivity.
5. Verify Firebase communication.
6. Access the web application.
7. Observe monitoring information.

### 8.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| Mobile hotspot connection | Successfully demonstrated |
| Internet communication | Available |
| Firebase uploads | Confirmed |
| Dashboard accessibility | Available |
| Remote monitoring | Demonstrated |

### 8.4 Functional Result

Status: PASS

The prototype demonstrated
operation using a mobile hotspot.

This provides an alternative
connection method when a fixed
wireless network is unavailable.

Mobile data availability, signal
coverage, and hotspot battery
capacity may affect operation.

---

## 9. Remote Monitoring Testing

### 9.1 Testing Purpose

To verify whether monitoring
information can be accessed
when the ESP32 and viewing
device use different networks.

### 9.2 Testing Configuration

```mermaid
flowchart LR
    A[ESP32 Prototype] --> B[Network A]
    B --> C[Internet]
    C --> D[Firebase]
    D --> E[Network B]
    E --> F[User Mobile Phone or Computer]
```

Network A and Network B represent
separate internet connections.

### 9.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| ESP32 connected to hotspot | Successful |
| Browser connected through separate network | Successful |
| Firebase data uploads | Confirmed |
| Dashboard monitoring | Available |
| Same-network requirement | Not required |

### 9.4 Functional Result

Status: PASS

The system demonstrated remote
monitoring through separate
internet connections.

This capability allows users
to monitor the prototype without
remaining physically near the
ESP32, provided that the required
internet and authentication
services remain available.

---

## 10. Firebase Communication Testing

### 10.1 Testing Purpose

To verify whether the ESP32 can
transmit processed sensor data
to Firebase Realtime Database.

### 10.2 Database Configuration

| Parameter | Value |
|---|---|
| Project ID | agrimonitor-iot |
| Database Region | asia-southeast1 |
| Database Type | Realtime Database |
| Monitoring Node | /sensorData |
| Communication Protocol | HTTPS |
| Authentication | Dedicated authenticated device account |
| Upload Interval | Approximately 5 seconds |

### 10.3 Monitoring Data Fields

| Field | Description |
|---|---|
| distance | Ultrasonic distance measurement |
| waterLevel | Calculated water level percentage |
| flowRate | Water flow rate in L/min |
| totalWater | Accumulated water volume in liters |
| status | Detected water flow condition |
| lastUpdated | Server-generated update timestamp |

### 10.4 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| Firebase initialization | Successful |
| Device authentication | Normal communication established |
| Sensor data transmission | Successful |
| Dashboard data retrieval | Functional |
| Monitoring updates | Displayed without manual refresh |

### 10.5 Functional Result

Status: PASS

Successful Firebase communication
was recorded during prototype
operation.

Formal upload success-rate and
packet-loss measurements were
not conducted.

---

## 11. Secure Communication Testing

### 11.1 Testing Purpose

To verify normal communication
using the implemented secure
firmware configuration.

### 11.2 Implemented Security Mechanisms

- HTTPS communication.
- TLS certificate verification.
- Trusted GTS root certificates.
- Network time synchronization.
- Firebase Authentication.
- Authentication-based database access.
- Device-specific write permissions.

### 11.3 Recorded Startup Evidence

Testing Date: November 26, 2026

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

### 11.4 Recorded Results

| Security Function | Observed Result |
|---|---|
| Wi-Fi connection | Successful |
| NTP time synchronization | Successful |
| TLS verification configuration | Enabled |
| Firebase initialization | Successful |
| Sensor data upload | Successful |

### 11.5 Functional Result

Status: PASS for normal secure communication.

The recorded startup demonstrates
normal communication using the
configured secure firmware.

Negative certificate testing,
invalid authentication testing,
and formal security assessments
remain incomplete.

---

## 12. Device Disconnection Testing

### 12.1 Testing Purpose

To verify whether the dashboard
can identify unavailable or
outdated monitoring information
when the ESP32 stops transmitting.

### 12.2 Testing Procedure

1. Establish normal prototype operation.
2. Open the AgriMonitor dashboard.
3. Observe the current connection status.
4. Disconnect the ESP32.
5. Observe the dashboard.
6. Wait for the stale-data condition.
7. Record the displayed connection status.

### 12.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| Normal operation | Connected status available |
| ESP32 disconnected | Dashboard status changed |
| Manual page refresh | Not required for observed status change |

### 12.4 Functional Result

Status: PASS

The dashboard demonstrated
functional device disconnection
detection.

The exact elapsed time between
device disconnection and the
displayed status change was
not formally measured.

---

## 13. Stale-Data Detection

### 13.1 Feature Description

The web application uses the
lastUpdated timestamp to determine
whether monitoring information
is recent or outdated.

The documented stale-data
threshold is approximately
20 seconds.

### 13.2 Detection Logic

```mermaid
flowchart TD
    A[Receive Firebase Monitoring Record] --> B[Read lastUpdated Timestamp]
    B --> C[Calculate Age of Latest Record]
    C --> D{Record Older Than Approximately 20 Seconds?}
    D -->|Yes| E[Mark Data as Stale or Unavailable]
    D -->|No| F[Display Current Monitoring Status]
    E --> G[Wait for New Monitoring Information]
    F --> G
    G --> B
```

### 13.3 Expected Behavior

| Data Condition | Expected Dashboard Behavior |
|---|---|
| Recent valid record | Current monitoring information available |
| Outdated record | Stale or disconnected status |
| New record received | Updated monitoring status |
| Missing timestamp | Requires appropriate unavailable-data handling |

### 13.4 Testing Interpretation

The recorded disconnection test
demonstrated a change in the
dashboard connection status.

However, the exact stale-data
threshold timing and missing
timestamp behavior were not
independently verified.

A stale-data indication means
that recent monitoring information
is unavailable.

It does not independently identify
whether the cause is power loss,
Wi-Fi interruption, authentication
failure, or cloud service failure.

---

## 14. Device Reconnection and Recovery Testing

### 14.1 Testing Purpose

To verify whether monitoring
operation can resume after
the ESP32 is reconnected.

### 14.2 Testing Procedure

1. Establish normal monitoring operation.
2. Disconnect the ESP32.
3. Observe the dashboard connection status.
4. Reconnect the ESP32.
5. Allow device initialization.
6. Verify wireless connectivity.
7. Verify Firebase communication.
8. Observe updated dashboard information.

### 14.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| ESP32 reconnected | Monitoring operation resumed |
| Firebase communication | Available after recovery |
| Dashboard status | Updated |
| Manual page refresh | Not required for observed status changes |

### 14.4 Functional Result

Status: PASS

The recorded observations
demonstrate monitoring recovery
after device reconnection.

The exact recovery duration and
recovery success rate across
repeated interruptions were not
formally measured.

---

## 15. Network Interruption Handling

### 15.1 Expected System Behavior

When wireless or internet
connectivity becomes unavailable,
the ESP32 may continue local
sensor processing while cloud
data transmission is interrupted.

The web application may retain
the last received record until
the stale-data mechanism identifies
the information as outdated.

### 15.2 Expected Recovery Process

```mermaid
flowchart TD
    A[Normal Monitoring] --> B{Network Available?}
    B -->|Yes| C[Transmit Sensor Data]
    C --> A
    B -->|No| D[Cloud Upload Interrupted]
    D --> E[Attempt Network Recovery]
    E --> F{Connection Restored?}
    F -->|No| E
    F -->|Yes| G[Resume Authenticated Cloud Communication]
    G --> H[Upload Latest Sensor Record]
    H --> A
```

This diagram represents the
intended logical recovery process.

Actual recovery may depend on
the network, authentication,
firmware state, and whether
a device restart is necessary.

### 15.3 Data Recovery Limitation

The current database primarily
stores the latest monitoring
record.

A permanent offline data queue
and automatic historical data
backfilling mechanism are not
implemented.

Individual readings generated
during an internet interruption
may therefore be unavailable
in the monitoring history.

### 15.4 Testing Status

General device disconnection
and recovery were demonstrated.

Separate controlled router
interruption, internet-only
interruption, and offline data
recovery tests remain pending.

---

## 16. Independent Power Operation Testing

### 16.1 Testing Purpose

To verify whether the prototype
can operate independently of
the development laptop.

### 16.2 Testing Configuration

| Parameter | Configuration |
|---|---|
| Power Source | USB charger |
| Rated Voltage | 5V |
| Rated Current | 2.4A |
| Device Connection | ESP32 USB port |
| Monitoring Method | Cloud-based web application |

The charger current rating
represents its supply capacity
rather than measured device
current consumption.

### 16.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| ESP32 powered through USB charger | Operational |
| Development laptop turned off | Monitoring continued |
| Firebase communication | Available |
| Remote dashboard monitoring | Continued |

### 16.4 Functional Result

Status: PASS

The prototype demonstrated
independent operation using
a USB power adapter.

The development laptop is not
required for continuous device
power during normal monitoring.

Long-duration power stability
and actual energy consumption
were not formally measured.

---

## 17. Local Diagnostic Connectivity

The ESP32 firmware includes
a local HTTP diagnostic server.

| Endpoint | Function |
|---|---|
| / | Device availability message |
| /data | Latest sensor information in JSON format |

The local diagnostic server
is intended for troubleshooting
within a trusted local network.

Unlike Firebase-based monitoring,
local endpoint access generally
requires network reachability
between the viewing device
and ESP32.

The local endpoint does not
implement the same authentication
and TLS protections as the
Firebase communication path.

It should not be exposed
directly to the public internet.

The root endpoint was used
during initial connectivity
development.

Complete final-version endpoint
and access-control testing
remains recommended.

---

## 18. Communication Timing Configuration

| Process | Configured Behavior |
|---|---|
| Sensor sampling | Approximately every 1 second |
| Sensor processing | Approximately every 1 second |
| Firebase upload | Approximately every 5 seconds |
| Dashboard update | Based on received Firebase updates |
| Stale-data detection | Approximately 20 seconds |
| Wi-Fi connection timeout | 20 seconds |
| Configuration portal timeout | 180 seconds |

These values describe the
configured communication behavior.

They do not establish guaranteed
end-to-end response times.

Actual timing may be affected by:

- Wireless signal quality.
- Internet connection speed.
- Network congestion.
- Firebase communication delays.
- Authentication processing.
- Browser processing.
- Device initialization.
- Temporary service interruptions.

---

## 19. Reliability Evaluation

Reliability refers to the
ability of the system to
perform its intended functions
consistently under specified
operating conditions.

The available development
records demonstrate functional
operation under selected
prototype testing conditions.

However, comprehensive reliability
evaluation requires repeated
and long-duration testing.

### Recorded Functional Capabilities

- Home Wi-Fi connectivity.
- Mobile hotspot connectivity.
- Firebase data transmission.
- Remote dashboard monitoring.
- Device disconnection detection.
- Device reconnection and recovery.
- Independent USB-powered operation.
- Normal secure cloud communication.

### Reliability Indicators Not Yet Established

- Long-duration system uptime.
- Upload success rate.
- Packet-loss rate.
- Average recovery time.
- Maximum recovery time.
- Mean end-to-end latency.
- Alert response time.
- Maximum wireless operating range.
- Long-term hardware and software stability.

---

## 20. Proposed Reliability Measurement Methods

The following methods are
recommended for future
quantitative reliability testing.

### 20.1 System Availability

Availability (%) =

(Operational Time / Total Observation Time) x 100

### 20.2 Upload Success Rate

Upload Success Rate (%) =

(Successful Upload Attempts / Total Upload Attempts) x 100

### 20.3 Upload Failure Rate

Upload Failure Rate (%) =

(Failed Upload Attempts / Total Upload Attempts) x 100

Upload failure rate must not
be treated as network packet
loss without packet-level
measurement.

### 20.4 Mean Recovery Time

Mean Recovery Time =

Sum of Recorded Recovery Durations /
Number of Recovery Trials

### 20.5 End-to-End Latency

End-to-End Latency =

Dashboard Update Time - Sensor Measurement Time

Accurate latency measurement
requires synchronized timestamps
or another suitable timing method.

### 20.6 Alert Response Time

Alert Response Time =

Alert Display Time - Warning Condition Detection Time

The timing reference must
be clearly defined before testing.

These formulas are proposed
measurement methods.

No quantitative reliability
results are claimed because
the required measurements
were not formally recorded.

---

## 21. Proposed Continuous Operation Testing

### 21.1 Testing Purpose

To evaluate system stability
during an extended period
of normal prototype operation.

### 21.2 Suggested Testing Durations

| Test Stage | Proposed Duration |
|---|---|
| Initial Stability Test | 30 minutes |
| Short Continuous Test | 1 hour |
| Extended Operation Test | 4 hours |
| Long-Duration Test | 24 hours |

These durations are proposed
testing periods rather than
completed testing records.

### 21.3 Proposed Testing Procedure

1. Prepare the integrated prototype.
2. Connect the USB power adapter.
3. Establish wireless connectivity.
4. Verify Firebase communication.
5. Record the starting time.
6. Observe monitoring updates.
7. Record successful and failed uploads.
8. Record unexpected device restarts.
9. Record network interruptions.
10. Record monitoring recovery.
11. Record the ending time.
12. Calculate system availability.
13. Document identified issues.

Testing must be conducted
under suitable electrical
and water safety conditions.

### 21.4 Testing Status

Status: PENDING

Formal long-duration system
reliability testing has not
been established in the
available project records.

---

## 22. Connectivity Testing Results Summary

| Test ID | Test Description | Recorded Result | Status |
|---|---|---|---|
| NET-01 | Home Wi-Fi connectivity | Wireless connection established | PASS |
| NET-02 | Mobile hotspot connectivity | Hotspot operation demonstrated | PASS |
| NET-03 | Firebase communication | Successful data uploads recorded | PASS |
| NET-04 | Remote monitoring | Separate-network access demonstrated | PASS |
| NET-05 | Device disconnection detection | Dashboard status changed | PASS |
| NET-06 | Device reconnection | Monitoring operation resumed | PASS |
| NET-07 | Independent power operation | Monitoring continued with laptop off | PASS |
| NET-08 | Normal secure communication | NTP, TLS, and Firebase communication demonstrated | PASS |
| NET-09 | WiFiManager portal verification | Complete configuration test record unavailable | PENDING |
| NET-10 | Controlled network interruption | Separate router and internet interruption records unavailable | PENDING |
| NET-11 | Stale-data timing | Exact detection duration not measured | PENDING |
| NET-12 | Recovery time measurement | Exact recovery duration not measured | PENDING |
| NET-13 | End-to-end latency | Formal measurements unavailable | PENDING |
| NET-14 | Upload success and failure rates | Quantitative records unavailable | PENDING |
| NET-15 | Continuous operation reliability | Formal long-duration records unavailable | PENDING |

---

## 23. Testing Status Summary

| Status | Number of Test Cases |
|---|---:|
| Total Listed Connectivity and Reliability Tests | 15 |
| Recorded Functional Passes | 8 |
| Recorded Final Failures | 0 |
| Pending Complete Verification | 7 |

The classifications are based
on available development and
implementation observations.

Some observations overlap with
hardware, software, and integration
testing records.

The number of functional passes
must not be interpreted as a
system availability percentage
or quantitative reliability rating.

---

## 24. Identified Connectivity Issues and Improvements

| Identified Issue | Implemented Improvement | Observed Outcome |
|---|---|---|
| Dependence on local network monitoring | Firebase cloud integration | Remote monitoring demonstrated |
| Fixed Wi-Fi credentials | WiFiManager integration | Flexible network configuration supported |
| Initial insecure TLS configuration | Trusted certificates and NTP synchronization | Normal secure connection demonstrated |
| Unavailable monitoring data during device disconnection | Timestamp-based connection status | Dashboard status changes observed |
| Dependence on laptop power | USB power adapter | Independent operation demonstrated |
| Need for current monitoring information | Periodic Firebase uploads | Updated monitoring information available |

The implemented improvements
addressed communication and
operational requirements identified
during prototype development.

---

## 25. Failure Handling and Recovery

| Failure Condition | Expected System Behavior | Recommended Action |
|---|---|---|
| Wi-Fi unavailable | Cloud uploads interrupted | Restore compatible wireless connection |
| Internet unavailable | Firebase communication interrupted | Verify router or mobile data |
| Incorrect Wi-Fi credentials | Connection attempt fails | Reconfigure network credentials |
| Firebase authentication failure | Authorized upload unavailable | Verify device authentication configuration |
| NTP synchronization failure | Secure initialization may fail | Verify internet and time service availability |
| Device power interruption | Monitoring stops | Restore suitable USB power |
| Outdated sensor record | Dashboard indicates stale information | Check device and network status |
| Browser connection interruption | Monitoring updates unavailable | Restore browser internet connection |

These behaviors represent
implemented mechanisms and
expected troubleshooting responses.

Not every failure scenario
has been independently tested.

---

## 26. Connectivity Testing Evidence

The following supporting evidence
should be retained:

| Evidence | Description |
|---|---|
| Wi-Fi Connection Screenshot | Successful ESP32 wireless connection |
| Mobile Hotspot Evidence | Alternative network operation |
| Firebase Database Screenshot | Received monitoring information |
| Serial Monitor Screenshot | Successful cloud communication |
| Secure Firmware Startup Record | NTP and TLS-enabled initialization |
| Remote Monitoring Screenshot | Separate-network dashboard access |
| Disconnection Evidence | Dashboard status change |
| Reconnection Evidence | Restored monitoring operation |
| Independent Power Photograph | USB charger-powered prototype |
| Reliability Test Logs | Future continuous operation measurements |

Available original evidence
should be organized inside
the testing-evidence directory.

Network passwords, private
authentication credentials,
tokens, and unnecessary personal
information must be removed
before publishing evidence.

---

## 27. Connectivity and Reliability Limitations

The testing activities have
the following limitations:

- Testing was conducted under
  controlled prototype conditions.
- Agricultural field network
  coverage was not formally evaluated.
- Maximum wireless operating
  range was not measured.
- Wireless signal strength was
  not systematically recorded.
- End-to-end latency was not
  formally measured.
- Packet-loss rate was not established.
- Upload success rate was not
  quantitatively evaluated.
- Exact recovery duration was
  not formally measured.
- Long-duration system availability
  was not established.
- Continuous power stability
  was not formally evaluated.
- Offline historical data buffering
  is not implemented.
- Cloud monitoring depends on
  internet and Firebase availability.
- Negative TLS and authentication
  testing remain incomplete.
- Automatic irrigation control
  is outside the implemented scope.

---

## 28. Recommended Reliability Improvements

Future development may include:

- Extended continuous operation testing.
- Wireless signal strength monitoring.
- Repeated network interruption testing.
- Recovery duration measurement.
- Upload success and failure logging.
- End-to-end latency measurement.
- Improved offline data buffering.
- Historical database storage.
- Improved device health monitoring.
- Power consumption measurement.
- Backup power evaluation.
- Improved protective enclosure.
- Network coverage assessment.
- Agricultural field testing.
- Comprehensive security testing.

These recommendations represent
future improvements rather than
currently implemented features.

---

## 29. Related Documentation

- [System Testing Plan](system-testing-plan.md)
- [Hardware Testing Results](hardware-testing-results.md)
- [Sensor Accuracy Testing](sensor-accuracy-testing.md)
- [Software Testing Results](software-testing-results.md)
- [Integration Testing Results](integration-testing-results.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)

---

## 30. Source Records

The connectivity testing observations
were compiled from the project's
existing development and
implementation documentation.

Primary documentary sources include:

- AgriMonitor Actual Implementation Report.
- AgriMonitor Final Implementation Documentation.
- Section A.3: Implementation Environment.
- Section A.6: Configuration and Connectivity.
- Section C.1: Test Procedures and Observed Results.
- Section C.4: Secure Firmware Test Evidence.
- Section C.5: Performance and Limitations.
- AgriMonitor Updated Final Defense Presentation.
- Recorded Arduino Serial Monitor observations.
- Recorded remote monitoring observations.
- Recorded independent power operation observations.

Test classifications were assigned
according to available functional
testing evidence.

Proposed reliability measurements
and continuous operation procedures
are presented separately from
completed testing observations.

---

## 31. Conclusion

The connectivity testing activities
demonstrated functional wireless
communication, Firebase data
transmission, remote monitoring,
device disconnection detection,
and monitoring recovery.

The prototype successfully
operated using home Wi-Fi,
a mobile hotspot, and an
independent USB power supply.

Normal secure communication
using time synchronization,
TLS certificate verification,
and Firebase Authentication
was also demonstrated.

The recorded results support
the functional feasibility of
AgriMonitor as a remotely
accessible IoT-based irrigation
monitoring prototype.

Additional quantitative reliability
testing, extended operation
testing, network performance
measurement, and agricultural
field evaluation are necessary
to establish comprehensive
system reliability.
