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
| Water Level Sensor | HC-SR04 |
| Water Flow Sensor | YF-S201 |
| Signal Voltage Conversion | 4-channel HV/LV logic level converter |
| Breadboard Quantity | 1 |
| Wireless Technology | 2.4 GHz Wi-Fi |
| Network Configuration | WiFiManager |
| Network Types | Home Wi-Fi and mobile hotspot |
| Cloud Platform | Firebase |
| Database | Firebase Realtime Database |
| Authentication | Firebase Authentication |
| Communication Security | HTTPS/TLS |
| Web Hosting | GitHub Pages |
| Power Supply | 5V 2.4A USB power adapter |
| Viewing Devices | Computer and mobile phone |
| Monitoring Tool | Arduino Serial Monitor |

The testing environment represents
controlled prototype conditions
rather than actual agricultural
field conditions.

The USB power adapter rating
represents its labeled output
capacity rather than measured
system current consumption.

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
| NTP Synchronization Timeout | 60 seconds |
| Database Path | /sensorData |
| Sensor Measurement Interval | 1 second |
| Firebase Upload Interval | 5 seconds |
| Dashboard Stale-Data Threshold | Approximately 20 seconds as documented |
| Local Diagnostic Server | HTTP port 80 |
| Serial Monitoring | 115200 baud |

The configuration values describe
the implemented firmware and
documented application behavior.

Firebase transmission attempts
are scheduled approximately every
five seconds when the required
network, authentication, sensor
data, and database operation
conditions are satisfied.

The configured values do not
represent independently measured
network performance or guaranteed
communication response times.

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

| Evaluation | Verification Status |
|---|---|
| Normal Wi-Fi Connectivity | PASS |
| Mobile Hotspot Connectivity | PASS |
| Complete WiFiManager Configuration Behavior | PARTIALLY VERIFIED |
| Configuration Portal Operation | NOT VERIFIED |
| Saved Credential Recovery | NOT VERIFIED |
| Incorrect Password Handling | NOT VERIFIED |
| Connection Timeout Verification | NOT VERIFIED |
| Configuration Portal Timeout Verification | NOT VERIFIED |

Normal wireless connectivity
was functionally demonstrated
during prototype testing.

The firmware includes WiFiManager
configuration and automatic
reconnection mechanisms.

However, dedicated testing
records for all configuration
portal functions and failure
conditions are unavailable.

The implementation of these
features does not establish
complete functional verification.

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

| Field | Data Type | Description |
|---|---|---|
| distance | Number | Ultrasonic distance measurement in centimeters |
| waterLevel | Number | Calculated water level percentage based on the calibrated water height range |
| flowRate | Number | Calculated water flow rate in liters per minute |
| totalWater | Number | Estimated accumulated water volume during the current operating session |
| status | String | FLOWING or NO FLOW |
| lastUpdated | Number | Firebase server-generated timestamp in milliseconds since Unix epoch |

The current implementation
maintains the latest available
monitoring record under the
/sensorData database path.

Each successful upload replaces
the previous monitoring record.

The accumulated water volume
resets when the ESP32 restarts.

Invalid ultrasonic measurements
may produce unavailable distance
and water level values.

Firebase Realtime Database may
remove fields assigned null values.

During communication interruptions,
the database may retain the last
successfully uploaded record.

The retained record does not
necessarily represent the current
physical irrigation condition.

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

| Evaluation | Verification Status |
|---|---|
| Device Disconnection Detection | PASS |
| Device Reconnection Detection | PASS |
| Status Update Without Manual Refresh | PASS |
| Exact Stale-Data Threshold Timing | NOT VERIFIED |
| Missing Timestamp Handling | NOT VERIFIED |
| Invalid Timestamp Handling | NOT VERIFIED |
| Repeated Stale-Data Detection Testing | NOT VERIFIED |

The recorded disconnection test
demonstrated a change in the
dashboard connection status.

The documented stale-data threshold
is approximately 20 seconds.

However, the actual elapsed
time between the interruption
and displayed status change
was not formally measured.

A stale-data indication means
that recent monitoring information
is unavailable.

It does not independently identify
whether the cause is power loss,
Wi-Fi interruption, authentication
failure, or cloud service failure.

Complete stale-data handling
remains partially verified.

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

| Evaluation | Verification Status |
|---|---|
| General Device Disconnection Detection | PASS |
| General Device Reconnection and Recovery | PASS |
| Dashboard Status Recovery Without Manual Refresh | PASS |
| Controlled Router Interruption | NOT VERIFIED |
| Controlled Internet-Only Interruption | NOT VERIFIED |
| Local Sensor Processing During Network Interruption | NOT VERIFIED |
| Repeated Automatic Network Recovery | NOT VERIFIED |
| Exact Network Recovery Duration | NOT VERIFIED |
| Permanent Offline Data Buffering | NOT APPLICABLE |

General device disconnection
and monitoring recovery were
successfully demonstrated.

However, these observations
do not establish successful
recovery from every possible
network interruption scenario.

Separate controlled router
interruption, internet-only
interruption, and repeated
network recovery testing
remain unverified.

Permanent offline measurement
buffering and historical data
backfilling are not implemented
in the current prototype.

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
a local HTTP diagnostic server
operating on port 80.

### 17.1 Local Endpoints

| Endpoint | Function |
|---|---|
| / | Device availability message |
| /data | Latest sensor information in JSON format |

### 17.2 Recorded Development Evidence

During initial connectivity
development, the ESP32 local
HTTP root endpoint was accessed
using the following assigned
local IP address:

    192.168.1.25

The recorded device response was:

    AgriMonitor ESP32 is Online!

The assigned local IP address
represents the development
network configuration and
may change when the ESP32
connects to another network.

### 17.3 Endpoint Verification

| Evaluation | Verification Status |
|---|---|
| Initial Local HTTP Root Endpoint | PASS |
| Final Firmware Root Endpoint Retesting | NOT VERIFIED |
| Local HTTP Sensor Data Endpoint | NOT VERIFIED |
| Complete Final-Version Endpoint Verification | NOT VERIFIED |

The initial development test
demonstrated functional local
HTTP communication.

The final firmware includes
both the root endpoint and
the sensor data endpoint.

However, complete final-version
endpoint testing was not
independently established.

### 17.4 Local Communication Security

The local diagnostic server
is intended for troubleshooting
within a trusted local network.

Unlike Firebase-based monitoring,
local endpoint access generally
requires network reachability
between the viewing device
and ESP32.

The local HTTP interface does
not implement authentication
or HTTPS encryption.

The sensor data endpoint
permits cross-origin requests
through its configured CORS
response header.

The local diagnostic interface
should not be directly exposed
to the public internet.

---

## 18. Communication Timing Configuration

### 18.1 Configured Timing Values

| Process | Configured Behavior |
|---|---|
| Sensor Sampling | 1-second configured interval |
| Sensor Processing | 1-second configured interval |
| Firebase Upload | 5-second configured interval |
| Dashboard Update | Based on received Firebase updates |
| Stale-Data Detection | Approximately 20 seconds as documented |
| Wi-Fi Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| NTP Synchronization Timeout | 60 seconds |

### 18.2 Timing Verification

| Evaluation | Verification Status |
|---|---|
| Functional Sensor Data Updates | PASS |
| Functional Firebase Uploads | PASS |
| Functional Dashboard Synchronization | PASS |
| Actual Sensor Sampling Interval | NOT VERIFIED |
| Actual Firebase Upload Interval | NOT VERIFIED |
| Actual Stale-Data Detection Duration | NOT VERIFIED |
| End-to-End Communication Latency | NOT VERIFIED |
| Actual Network Recovery Duration | NOT VERIFIED |
| Actual Alert Response Time | NOT VERIFIED |

The configured intervals describe
the intended firmware scheduling
and documented application
behavior.

They do not establish guaranteed
end-to-end response times.

Actual communication timing
may be affected by:

- Wireless signal quality.
- Internet connection speed.
- Network congestion.
- Firebase communication delays.
- Authentication processing.
- Pending database operations.
- Browser processing.
- Device initialization.
- Temporary service interruptions.

The Firebase lastUpdated value
represents a server-generated
update timestamp.

It does not independently
identify the original sensor
measurement time.

Additional synchronized timing
measurements are required
to establish actual end-to-end
communication latency.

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
recommended for future quantitative
reliability testing.

### 20.1 System Availability

```text
Availability (%) = (OT / TT) x 100
```

Where:

- OT = Operational time.
- TT = Total observation time.

The criteria for operational
and unavailable conditions
must be defined before testing.

### 20.2 Upload Success Rate

```text
USR (%) = (SU / TU) x 100
```

Where:

- USR = Upload success rate.
- SU = Successful upload attempts.
- TU = Total upload attempts.

### 20.3 Upload Failure Rate

```text
UFR (%) = (FU / TU) x 100
```

Where:

- UFR = Upload failure rate.
- FU = Failed upload attempts.
- TU = Total upload attempts.

Upload attempts must be
classified using their final
recorded outcomes.

Upload failure rate must not
be interpreted as network
packet-loss rate without
packet-level measurement.

### 20.4 Mean Recovery Time

```text
MRT = Sum of Recovery Durations / n
```

Where:

- MRT = Mean recovery time.
- n = Number of completed recovery trials.

Recovery duration must be
measured from a consistently
defined starting condition
until monitoring operation
successfully resumes.

Unsuccessful recovery trials
must be documented separately.

### 20.5 End-to-End Latency

```text
L = Td - Ts
```

Where:

- L = End-to-end latency.
- Td = Dashboard update time.
- Ts = Original sensor measurement time.

Accurate latency measurement
requires synchronized timestamps
or another suitable timing method.

The Firebase server timestamp
alone is insufficient to
establish complete sensor-to-dashboard
communication latency.

### 20.6 Alert Response Time

```text
ART = Ta - Tc
```

Where:

- ART = Alert response time.
- Ta = Alert display time.
- Tc = Warning condition detection time.

The warning condition detection
point must be consistently
defined before testing.

### 20.7 Measurement Requirements

Quantitative reliability testing
requires:

- Defined testing conditions.
- Recorded observation periods.
- Consistent timing references.
- Recorded successful and failed operations.
- Repeated testing trials.
- Documented interruption events.
- Nonzero denominators for percentage calculations.
- Clearly defined acceptance criteria.

The formulas presented in
this section are proposed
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

| Proposed Evaluation | Verification Status |
|---|---|
| 30-Minute Stability Test | NOT VERIFIED |
| 1-Hour Continuous Operation Test | NOT VERIFIED |
| 4-Hour Extended Operation Test | NOT VERIFIED |
| 24-Hour Continuous Operation Test | NOT VERIFIED |
| Quantitative System Availability | NOT VERIFIED |
| Long-Duration Power Stability | NOT VERIFIED |

Formal long-duration system
reliability testing has not
been established in the
available project records.

The proposed testing durations
must not be interpreted as
completed observation periods.

Successful short-term functional
operation does not establish
continuous system availability
or long-term reliability.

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
| NET-09 | WiFiManager portal verification | Complete configuration test record unavailable | NOT VERIFIED |
| NET-10 | Controlled network interruption | Separate router and internet interruption records unavailable | NOT VERIFIED |
| NET-11 | Stale-data timing | Exact detection duration not measured | NOT VERIFIED |
| NET-12 | Recovery time measurement | Exact recovery duration not measured | NOT VERIFIED |
| NET-13 | End-to-end latency | Formal measurements unavailable | NOT VERIFIED |
| NET-14 | Upload success and failure rates | Quantitative records unavailable | NOT VERIFIED |
| NET-15 | Continuous operation reliability | Formal long-duration records unavailable | NOT VERIFIED |

The test identifiers in this
document represent grouped
connectivity and reliability
result entries.

They are not necessarily
identical to the test identifiers
defined in the original
System Testing Plan.

The recorded results summarize
existing development and
implementation observations
rather than additional
independent experiments.

---

## 23. Testing Status Summary

### 23.1 Verification Status Distribution

| Verification Status | Number of Listed Evaluations |
|---|---:|
| Total Listed Evaluations | 15 |
| PASS | 8 |
| PARTIALLY VERIFIED | 0 |
| NOT VERIFIED | 7 |
| Recorded Final FAIL | 0 |

### 23.2 Verification Status Interpretation

| Status | Interpretation |
|---|---|
| PASS | The specified functional behavior was demonstrated in the available testing records |
| PARTIALLY VERIFIED | Some required behavior was demonstrated but complete verification remains unavailable |
| NOT VERIFIED | Sufficient testing evidence or quantitative measurements are unavailable |
| FAIL | The specified test condition was evaluated and did not meet its expected result |
| NOT APPLICABLE | The evaluation does not apply to the implemented prototype scope |

### 23.3 Overall Connectivity and Reliability Interpretation

The available testing records
demonstrate functional wireless
connectivity, cloud communication,
remote monitoring, device
disconnection detection,
monitoring recovery, and
independent power operation.

However, comprehensive connectivity
and reliability evaluation
remains partially verified.

The status distribution applies
only to the 15 grouped result
entries listed in Section 22.

Additional subsection evaluations
are not counted separately
in this summary.

Some recorded observations
overlap with hardware, software,
and integration testing records.

The absence of recorded final
failures does not establish
that the system is free from
communication defects.

The number of functional passes
must not be interpreted as
a system availability percentage,
upload success rate, or
quantitative reliability rating.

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

### 27.1 Testing Environment Limitations

- Testing was conducted under
  controlled residential prototype
  conditions.

- Agricultural field network
  coverage was not formally
  evaluated.

- Maximum wireless operating
  range was not measured.

- Wireless signal strength
  was not systematically
  recorded.

### 27.2 Communication Performance Limitations

- Actual sensor measurement
  intervals were not formally
  measured.

- Actual Firebase upload
  intervals were not formally
  measured.

- End-to-end latency was not
  established.

- Packet-loss rate was not
  established.

- Upload success and failure
  rates were not quantitatively
  evaluated.

- Actual alert response time
  was not formally measured.

### 27.3 Network Recovery Limitations

- Complete WiFiManager portal
  behavior remains unverified.

- Incorrect network credential
  handling remains unverified.

- Separate controlled router
  interruption testing remains
  unverified.

- Separate internet-only
  interruption testing remains
  unverified.

- Exact stale-data detection
  duration was not formally
  measured.

- Exact network recovery
  duration was not formally
  measured.

- Repeated recovery success
  rates were not established.

### 27.4 Data Management Limitations

- Firebase maintains the
  latest available monitoring
  record.

- Permanent historical sensor
  data storage is not implemented.

- Permanent offline measurement
  buffering is not implemented.

- Missed measurements are not
  automatically retransmitted.

- Accumulated water volume
  resets when the ESP32
  restarts.

- Previously uploaded data
  may remain available during
  communication interruptions.

### 27.5 Power and Reliability Limitations

- Long-duration system availability
  was not established.

- Continuous power stability
  was not formally evaluated.

- Actual electrical current
  consumption was not measured.

- Backup power operation
  is not implemented.

- Formal long-duration reliability
  testing was not conducted.

### 27.6 Security Limitations

- Negative TLS certificate
  testing remains unverified.

- Invalid authentication
  testing remains unverified.

- Complete unauthorized
  database access testing
  remains unverified.

- Local HTTP endpoints do
  not implement authentication
  or HTTPS encryption.

- Complete final-version local
  endpoint testing remains
  unverified.

- Firebase API key configuration
  requires continued security
  review.

### 27.7 Deployment Limitations

Cloud monitoring depends on
stable electrical power,
compatible Wi-Fi connectivity,
internet availability, valid
authentication, and Firebase
service availability.

The prototype is intended
for controlled testing and
academic demonstration.

Automatic irrigation control
is outside the implemented
project scope.

The recorded functional
results do not establish
guaranteed communication
availability, uninterrupted
monitoring, or long-term
agricultural reliability.

Further quantitative testing
and agricultural field
evaluation are required.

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

### Project Documentation

- [Project Overview](../01-project-documentation/project-overview.md)
- [Project Objectives](../01-project-documentation/project-objectives.md)
- [Scope and Limitations](../01-project-documentation/scope-and-limitations.md)
- [IoT Technical Justification](../01-project-documentation/iot-technical-justification.md)

### System Architecture

- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [System Process Flowchart](../02-system-architecture/system-process-flowchart.md)

### Hardware Documentation

- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Microcontroller Documentation](../03-hardware-documentation/microcontroller-documentation.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)

### Technical Implementation

- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)

### Testing and Evaluation

- [System Testing Plan](system-testing-plan.md)
- [Hardware Testing Results](hardware-testing-results.md)
- [Sensor Accuracy Testing](sensor-accuracy-testing.md)
- [Software Testing Results](software-testing-results.md)
- [Integration Testing Results](integration-testing-results.md)

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Deployed Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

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

Normal secure cloud communication
using network time synchronization,
TLS certificate verification,
and Firebase Authentication
was also demonstrated.

The connectivity and reliability
testing summary contains 15
grouped evaluation entries.

Eight functional evaluations
were classified as PASS,
while seven evaluations
remain NOT VERIFIED.

The recorded results support
the functional feasibility
of AgriMonitor as a remotely
accessible IoT-based irrigation
monitoring prototype.

However, the configured
communication intervals do
not represent independently
measured response times.

Actual system availability,
upload success rates, packet
loss, end-to-end latency,
recovery duration, and
long-duration reliability
were not quantitatively
established.

Complete WiFiManager configuration,
controlled network interruption,
and comprehensive security
testing also require additional
verification.

Overall Connectivity and
Reliability Evaluation Status:

PARTIALLY VERIFIED

Further quantitative reliability
testing, extended operation
testing, network performance
measurement, and agricultural
field evaluation are necessary
to establish comprehensive
system reliability.

The current prototype demonstrates
functional IoT communication
and monitoring capabilities
within its documented academic
implementation scope.
