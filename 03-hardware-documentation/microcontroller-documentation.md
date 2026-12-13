# Microcontroller Documentation

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

The ESP32 serves as the main processing and
communication device of the AgriMonitor system.

It receives signals from the ultrasonic sensor
and water flow sensor, processes the measurements,
and transmits the resulting information to
the Firebase Realtime Database through Wi-Fi.

The ESP32 allows the physical monitoring
components to communicate with the web-based
dashboard.

---

## 2. Microcontroller Information

| Information | Description |
|---|---|
| Microcontroller | ESP32 Development Board |
| Chip Model | ESP32-D0WD-V3 |
| Quantity | 1 |
| Manufacturer | Espressif Systems |
| Programming Environment | Arduino IDE |
| Programming Language | Arduino C/C++ |
| Primary Function | Sensor processing and wireless communication |
| Communication Method | Wi-Fi |

---

## 3. Technical Specifications

| Specification | Description |
|---|---|
| Processor | Dual-core Xtensa LX6 |
| Maximum CPU Frequency | Up to 240 MHz |
| Operating Logic Voltage | 3.3V |
| Prototype Power Input | 5V through USB |
| Wireless Connectivity | 2.4 GHz Wi-Fi |
| Bluetooth Support | Available but not utilized |
| Digital Input and Output | GPIO pins |
| Analog Input Support | Available |
| Communication Interfaces | UART, SPI, I2C |
| Serial Monitor Baud Rate | 115200 |

The specifications represent the general
capabilities of the identified ESP32 chip.

Development board specifications may vary
depending on the board manufacturer and model.

---

## 4. Purpose of the ESP32

The ESP32 performs the following functions
within the AgriMonitor system:

- Receives ultrasonic sensor signals.
- Detects water flow sensor pulses.
- Calculates water surface distance.
- Calculates water level percentage.
- Calculates water flow rate.
- Calculates accumulated water volume.
- Determines the current flow status.
- Establishes Wi-Fi connectivity.
- Authenticates with Firebase.
- Transmits processed sensor readings.
- Provides local HTTP monitoring endpoints.
- Supports automatic network reconnection.

---

## 5. Technical Justification

The ESP32 was selected because it provides
the processing capabilities and wireless
connectivity required by the proposed system.

### 5.1 Built-in Wi-Fi

The ESP32 supports wireless communication
without requiring a separate Wi-Fi module.

### 5.2 Sensor Compatibility

The available GPIO pins support the digital
signals required by the HC-SR04 ultrasonic
sensor and YF-S201 water flow sensor.

### 5.3 Processing Capability

The ESP32 can perform sensor measurements,
pulse counting, mathematical calculations,
network communication, and data transmission.

### 5.4 Cost Effectiveness

The ESP32 provides multiple hardware and
communication functions within a relatively
affordable development board.

### 5.5 Development Support

The ESP32 is supported by Arduino IDE and
software libraries that simplify firmware
development and hardware integration.

---

## 6. GPIO Pin Configuration

| ESP32 Pin | Connected Component | Function |
|---|---|---|
| GPIO25 | HC-SR04 TRIG | Ultrasonic trigger output |
| GPIO26 | HC-SR04 ECHO | Ultrasonic echo input |
| GPIO27 | YF-S201 Signal | Water flow pulse input |
| 3.3V | Logic Level Converter LV | Low-voltage reference |
| 5V Supply | Sensors and Converter HV | High-voltage power supply |
| GND | Common Ground | Electrical reference |
| USB Port | USB Cable | Programming and power supply |

The ultrasonic echo and water flow signals
are connected through the logic level converter
to maintain voltage compatibility.

---

## 7. Hardware Integration

The ESP32 is integrated with the following
hardware components:

| Component | Quantity | Purpose |
|---|---:|---|
| HC-SR04 Ultrasonic Sensor | 1 | Water level measurement |
| YF-S201 Water Flow Sensor | 1 | Water flow measurement |
| Four-Channel Logic Level Converter | 1 | Signal voltage conversion |
| Breadboard | 1 | Circuit connections |
| Jumper Wires | As required | Electrical connections |
| USB Cable | 1 | Programming and power |
| USB Power Adapter | 1 | Independent power supply |

All connected components must maintain
a common ground reference.

---

## 8. Power Supply Configuration

### 8.1 Development Stage

During the development and testing stages,
the ESP32 was connected to a laptop through
a USB cable.

The USB connection was used for:

- Firmware uploading.
- Microcontroller power supply.
- Serial monitoring.
- Sensor calibration.
- Hardware troubleshooting.

### 8.2 Final Prototype Configuration

The final AgriMonitor prototype uses
a USB power adapter to supply power
to the ESP32.

| Parameter | Configuration |
|---|---|
| Power Source | USB Power Adapter |
| Rated Output Voltage | 5V |
| Rated Output Current | 2.4A |
| Power Connection | ESP32 USB Port |
| Operating Configuration | Independent of laptop connection |

The voltage and current ratings
are based on the power adapter label.

Actual electrical current consumption
was not formally measured.

Independent power operation was
successfully demonstrated while
the development laptop was turned off.

The ESP32 continued transmitting
sensor information to Firebase,
allowing remote dashboard monitoring.

Independent Power Verification: PASS

Long-duration power stability and
actual electrical consumption remain
unverified.

### 8.3 Power Requirements

- Maintain a stable power supply.
- Use a compatible USB cable and adapter.
- Maintain a common ground connection.
- Avoid exposing ESP32 GPIO pins directly
  to incompatible voltage levels.
- Disconnect power before modifying wiring.

---

## 9. Firmware Development Environment

| Development Tool | Purpose |
|---|---|
| Arduino IDE | Firmware development and uploading |
| ESP32 Board Package | Microcontroller development support |
| Serial Monitor | Debugging and measurement verification |
| WiFiManager | Wireless network configuration |
| FirebaseClient | Firebase authentication and database communication |

The firmware is written using Arduino C/C++
and uploaded to the ESP32 through a USB
connection.

---

## 10. Firmware Libraries

| Library | Purpose |
|---|---|
| WiFi.h | ESP32 Wi-Fi connectivity |
| WiFiManager.h | Wireless network configuration portal |
| WebServer.h | Local HTTP server |
| WiFiClientSecure.h | Secure network communication |
| FirebaseClient.h | Firebase authentication and database operations |
| time.h | Network time synchronization |

These libraries support sensor integration,
network management, local monitoring,
and cloud communication.

---

## 11. Firmware Organization

The firmware contains the following
major functional components:

### 11.1 Configuration

Defines GPIO assignments, sensor calibration
parameters, network settings, and Firebase
connection requirements.

### 11.2 System Initialization

Initializes the serial connection, GPIO pins,
sensor processing, Wi-Fi connectivity,
and Firebase services.

### 11.3 Sensor Measurement

Collects ultrasonic distance measurements
and water flow sensor pulses.

### 11.4 Data Processing

Converts sensor measurements into water
level percentage, flow rate, accumulated
water volume, and flow status.

### 11.5 Network Communication

Manages wireless connectivity and secure
communication with Firebase.

### 11.6 Local Web Server

Provides local HTTP endpoints for checking
device availability and sensor readings.

### 11.7 Continuous Operation

Repeats sensor measurements, processes
network requests, and transmits updated
monitoring information.

---

## 12. Sensor Processing Configuration

### 12.1 Ultrasonic Sensor Parameters

| Parameter | Configured Value |
|---|---:|
| Trigger Pin | GPIO25 |
| Echo Pin | GPIO26 |
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Minimum Accepted Distance | 2 cm |
| Maximum Accepted Distance | 400 cm |
| Echo Timeout | 30,000 microseconds |

The ESP32 calculates ultrasonic
distance using the measured
echo duration.

```text
d = (t x 0.0343) / 2
```

Where:

- d = Measured distance in centimeters.
- t = Echo duration in microseconds.

The relative water level is
calculated using the configured
reference distances.

```text
WL = ((22.16 - d) / 16.26) x 100
```

Valid calculated percentages are
limited to the range of 0% to 100%.

The calculated percentage represents
relative water height within the
calibrated container range.

It does not necessarily represent
the percentage of total water volume.

### 12.2 Water Flow Sensor Parameters

| Parameter | Configured Value |
|---|---:|
| Signal Pin | GPIO27 |
| Calibration Factor | 7.7167 Hz per (L/min) |
| Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Accumulated Volume Unit | L |

The ESP32 detects electrical pulses
generated by the YF-S201 sensor.

Pulse frequency:

```text
f = P / t
```

Where:

- f = Pulse frequency in Hz.
- P = Detected pulse count.
- t = Elapsed measurement time in seconds.

Water flow rate:

```text
Q = f / 7.7167
```

Accumulated water volume:

```text
V = PT / 463.0
```

Where:

- Q = Calculated flow rate in L/min.
- V = Estimated accumulated volume in liters.
- PT = Total accumulated pulse count.

The accumulated water volume resets
when the ESP32 restarts.

### 12.3 Flow Calibration Results

| Trial | Reference Volume | Recorded Pulses | Calibration Factor |
|---|---:|---:|---:|
| 1 | 1.000 L | 454 | 7.5667 |
| 2 | 1.000 L | 470 | 7.8333 |
| 3 | 1.000 L | 465 | 7.7500 |
| Average | 1.000 L | 463 | 7.7167 |

Average pulses per liter:

```text
PPL = (454 + 470 + 465) / 3

PPL = 463 pulses/L
```

Calibration factor:

```text
K = 463 / 60

K = approximately 7.7167
```

### 12.4 Invalid Measurement Handling

Invalid ultrasonic measurements
are represented as unavailable.

The Firebase payload may contain
null distance and water level values.

Firebase may remove fields assigned
null values.

Unavailable measurements must not
be interpreted as valid zero readings.

### 12.5 Sensor Processing Verification

| Evaluation | Status |
|---|---|
| Ultrasonic Distance Processing | PASS |
| Water Level Calculation | PASS |
| Flow Pulse Detection | PASS |
| Flow Rate Calculation | PASS |
| Accumulated Volume Calculation | PASS |
| Calibration Parameter Integration | PASS |
| No-Flow Detection | PASS |
| Independent Water Level Percentage Accuracy | NOT VERIFIED |
| Independent Flow Rate Accuracy | NOT VERIFIED |
| Complete Invalid Measurement Handling | NOT VERIFIED |

Functional sensor processing does not
establish certified measurement accuracy.

Detailed calibration and measurement
comparison results are maintained in
the Sensor Calibration and Sensor
Accuracy Testing documents.

---

## 13. Wi-Fi Connectivity

The ESP32 uses WiFiManager to simplify
wireless network configuration.

### 13.1 Network Configuration

| Parameter | Configuration |
|---|---|
| Wireless Frequency | 2.4 GHz |
| Normal Operating Mode | Station Mode |
| Configuration Access Point | AgriMonitor-Setup |
| Access Point Password | Private configuration value |
| Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| Automatic Reconnection | Enabled |

The configuration access point
is used when wireless network
configuration is required.

Actual access point passwords and
wireless network credentials are
excluded from public documentation.

### 13.2 Connection Procedure

1. Power on the ESP32.
2. Allow the device to attempt connection
   to a previously configured network.
3. If configuration is required, connect
   to the AgriMonitor-Setup access point.
4. Open the WiFiManager configuration portal.
5. Select a compatible 2.4 GHz network.
6. Enter the required network credentials.
7. Allow the ESP32 to establish connectivity.
8. Verify monitoring operation.

### 13.3 Connection Recovery

Automatic Wi-Fi reconnection is enabled.

The firmware restarts the ESP32 when
the initial WiFiManager connection
procedure fails.

Cloud monitoring depends on available
network connectivity and internet access.

Previously uploaded Firebase information
may remain available during interruptions.

### 13.4 Connectivity Verification

| Evaluation | Status |
|---|---|
| Home Wi-Fi Connectivity | PASS |
| Mobile Hotspot Connectivity | PASS |
| Firebase Communication | PASS |
| Remote Dashboard Access | PASS |
| Device Disconnection Detection | PASS |
| Monitoring Recovery | PASS |
| Complete Configuration Portal Testing | NOT VERIFIED |
| Saved Credential Recovery Testing | NOT VERIFIED |
| Exact Network Recovery Duration | NOT VERIFIED |

The recorded results demonstrate
functional wireless communication.

Complete controlled network interruption
and recovery testing remains unavailable.

---

## 14. Network Time Synchronization

### 14.1 NTP Configuration

The ESP32 synchronizes its system time
using Network Time Protocol (NTP).

| Parameter | Configuration |
|---|---|
| Primary Time Server | time.google.com |
| Secondary Time Server | pool.ntp.org |
| Synchronization Timeout | 60 seconds |
| Failure Response | Device restart |

Time synchronization supports TLS
certificate validity verification.

The firmware uses trusted root
certificates for secure Firebase
communication.

If valid system time cannot be
obtained within the configured
timeout, the firmware restarts
the ESP32.

### 14.2 Recorded Verification

Successful time synchronization
was observed during secure firmware
startup testing.

| Evaluation | Status |
|---|---|
| Normal Network Time Synchronization | PASS |
| Normal Secure Firebase Communication | PASS |
| NTP Timeout Failure Testing | NOT VERIFIED |
| Negative TLS Certificate Testing | NOT VERIFIED |

Successful normal synchronization
does not establish complete recovery
behavior under all network conditions.

---

## 15. Firebase Integration

### 15.1 Firebase Configuration

| Configuration | Description |
|---|---|
| Firebase Project | agrimonitor-iot |
| Database Type | Firebase Realtime Database |
| Database Region | asia-southeast1 |
| Authentication | Firebase Email and Password |
| Communication Protocol | HTTPS/TLS |
| Primary Database Node | /sensorData |
| Upload Interval | 5-second configured interval |

The ESP32 uses Firebase Authentication
and secure network communication to
transmit monitoring information.

### 15.2 Database Access Control

| Database Location | Read Access | Write Access |
|---|---|---|
| Root Database | Denied by default | Denied by default |
| /sensorData | Authenticated users | Designated device account only |
| /waterLevel | Authenticated users | Denied |

The /sensorData node is the primary
monitoring record used by the
current firmware.

The separate /waterLevel node exists
in the database but is not updated
by the current firmware.

Actual device credentials and the
restricted authentication UID are
excluded from public documentation.

### 15.3 Data Transmission Requirements

Firebase upload attempts depend on:

- Available Wi-Fi connectivity.
- Available internet connectivity.
- Firebase authentication readiness.
- Available sensor readings.
- Configured upload timing.
- Availability of database operations.

### 15.4 Firebase Verification

| Evaluation | Status |
|---|---|
| ESP32 Firebase Authentication | PASS |
| Normal Secure Cloud Communication | PASS |
| Authorized Sensor Data Upload | PASS |
| Dashboard Data Synchronization | PASS |
| Database Access Control Implementation | PARTIALLY VERIFIED |
| Invalid Authentication Testing | NOT VERIFIED |
| Unauthorized Database Read Testing | NOT VERIFIED |
| Unauthorized Database Write Testing | NOT VERIFIED |

Successful normal communication was
demonstrated during prototype testing.

Complete negative authentication and
database permission testing remains
unverified.

---

## 16. Data Transmission Configuration

### 16.1 Configured Timing Parameters

| Operation | Configured Behavior |
|---|---|
| Sensor Measurement | 1-second configured interval |
| Sensor Data Processing | 1-second configured interval |
| Firebase Upload | 5-second configured interval |
| Dashboard Update | Based on available database changes |
| Stale-Data Detection | Approximately 20 seconds as documented |

The ESP32 processes sensor measurements
locally before transmitting the latest
available readings to Firebase.

Firebase upload attempts are scheduled
approximately every five seconds when
the required operating conditions
are satisfied.

### 16.2 Timing Verification

| Evaluation | Status |
|---|---|
| Functional Sensor Processing | PASS |
| Functional Firebase Upload | PASS |
| Dashboard Data Synchronization | PASS |
| Exact Sensor Measurement Interval | NOT VERIFIED |
| Exact Firebase Upload Interval | NOT VERIFIED |
| Exact Stale-Data Detection Duration | NOT VERIFIED |
| End-to-End Communication Latency | NOT VERIFIED |
| Packet-Loss Rate | NOT VERIFIED |

The configured intervals represent
firmware operating parameters rather
than independently measured
communication performance.

Actual transmission timing may be
affected by network conditions,
authentication readiness, database
operations, and cloud service
availability.

---

## 17. Transmitted Data Structure

### 17.1 Monitoring Data Dictionary

| Data Field | Data Type | Description | Unit |
|---|---|---|---|
| distance | Number | Ultrasonic distance | cm |
| waterLevel | Number | Calculated relative water height | % |
| flowRate | Number | Calculated water flow rate | L/min |
| totalWater | Number | Estimated accumulated session water volume | L |
| status | String | FLOWING or NO FLOW | Text |
| lastUpdated | Number | Firebase server-generated update timestamp | Milliseconds since Unix epoch |

### 17.2 Database Update Behavior

The ESP32 transmits monitoring
information to the /sensorData
node of Firebase Realtime Database.

Each successful firmware upload
replaces the previous monitoring record.

The database maintains the latest
available monitoring information
rather than a permanent archive
of every sensor reading.

### 17.3 Invalid Measurement Handling

Invalid ultrasonic measurements
may produce null distance and
water level values.

Firebase Realtime Database may
remove fields assigned null values.

Unavailable measurements must not
be interpreted as valid zero readings.

### 17.4 Data Freshness

The lastUpdated field represents
the Firebase server-generated
database update timestamp.

It does not independently represent
the original sensor measurement time.

During communication interruptions,
the database may retain the last
successfully uploaded monitoring record.

### 17.5 Data Retention Limitations

The current implementation does
not provide:

- Permanent historical sensor storage.
- Permanent offline measurement buffering.
- Automatic retransmission of missed readings.
- Persistent accumulated water volume across device restarts.

The accumulated water volume resets
when the ESP32 restarts.

---

## 18. Local Web Server

### 18.1 Server Configuration

The ESP32 includes a local HTTP
server for technical monitoring
and troubleshooting.

| Parameter | Configuration |
|---|---|
| Communication Protocol | HTTP |
| Server Port | 80 |
| Access Requirement | Local network reachability |
| Authentication | Not implemented |
| HTTPS Encryption | Not implemented |

### 18.2 Available Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| / | GET | Device availability verification |
| /data | GET | Current sensor information in JSON format |

The root endpoint provides the
following response:

```text
AgriMonitor ESP32 is Online!
```

The /data endpoint is configured
to provide available sensor information
in machine-readable JSON format.

### 18.3 Recorded Local Server Verification

| Evaluation | Recorded Result | Status |
|---|---|---|
| Local Root Endpoint | Successfully accessed during development | PASS |
| Local JSON Endpoint | Configured in firmware | NOT VERIFIED |
| Complete Final-Version Local Server Testing | Dedicated testing unavailable | NOT VERIFIED |

The previously recorded local
IP address was 192.168.1.25.

This address represents an example
from the development environment.

The assigned IP address may change
when the ESP32 connects to another
network.

### 18.4 Local Server Security

The local HTTP endpoints do not
implement Firebase Authentication
or HTTPS encryption.

The /data endpoint permits
cross-origin requests through
its configured CORS response header.

The local server must remain
restricted to trusted local networks.

Direct public internet exposure
is not recommended.

The local monitoring interface
is separate from the hosted
AgriMonitor web application.

---

## 19. System Operation Flowchart

```mermaid
flowchart TD
    A([Power On]) --> B[Initialize ESP32 and Sensors]
    B --> C[Establish Wi-Fi Connection]
    C --> D{Wi-Fi Connected?}
    D -->|No| E[Wi-Fi Configuration or Recovery]
    E --> C
    D -->|Yes| F[Synchronize Network Time]
    F --> G[Initialize Firebase Authentication]
    G --> H[Read Ultrasonic Sensor]
    H --> I[Count Water Flow Pulses]
    I --> J[Process Sensor Measurements]
    J --> K[Update Local Sensor Data]
    K --> L{Firebase Ready and Upload Due?}
    L -->|Yes| M[Transmit Data to Firebase]
    L -->|No| N[Continue Monitoring]
    M --> N
    N --> H

    classDef start fill:#166534,color:#ffffff,stroke:#14532d
    classDef process fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef decision fill:#fef3c7,color:#78350f,stroke:#d97706
    classDef cloud fill:#dbeafe,color:#1e3a8a,stroke:#2563eb

    class A start
    class B,E,H,I,J,K,N process
    class D,L decision
    class C,F,G,M cloud
```

The flowchart represents the simplified
logical operation of the microcontroller.

Network communication and sensor processing
are managed continuously during operation.

---

## 20. Serial Monitoring and Debugging

### 20.1 Serial Monitor Configuration

| Parameter | Configuration |
|---|---|
| Baud Rate | 115200 |
| Communication Interface | USB Serial |
| Development Environment | Arduino IDE |

Serial monitoring supports:

- Firmware startup verification.
- Wi-Fi connection verification.
- Local IP address identification.
- Sensor measurement observation.
- Flow pulse verification.
- Sensor calibration.
- Network time synchronization monitoring.
- Firebase authentication monitoring.
- Database upload verification.
- Error identification and troubleshooting.

### 20.2 Recorded Firmware Compilation

The following compilation results
were recorded during secure firmware
development.

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| Program Storage | 1,174,790 bytes | 1,310,720 bytes | 89.63% |
| Dynamic Memory | 52,156 bytes | 327,680 bytes | 15.92% |

Remaining program storage:

```text
Remaining Storage = 1,310,720 - 1,174,790

Remaining Storage = 135,930 bytes
```

Remaining dynamic memory:

```text
Remaining Memory = 327,680 - 52,156

Remaining Memory = 275,524 bytes
```

The compilation results represent
the recorded secure firmware build.

They do not independently establish
runtime memory consumption or the
resource utilization of every
subsequent firmware revision.

Firmware Compilation Status: PASS

### 20.3 Recorded Secure Startup Output

The following messages were recorded
during secure firmware startup testing
on November 26, 2026.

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

The recorded output demonstrates
normal startup, network connectivity,
sensor processing, Firebase readiness,
and successful database transmission.

### 20.4 Recorded Sensor Processing Observations

| Evaluation | Recorded Result |
|---|---|
| Water Level Change | 25.75% and 71.21% observed |
| Functional Flow Rate | 2.46-2.59 L/min |
| Mean of Eight Flow Readings | Approximately 2.51 L/min |
| No-Flow Condition | 0.00 L/min |
| Flow Status | NO FLOW |
| Accumulated Volume After Flow Stopped | Stable at 1.758 L during the recorded observation |
| Low Water Level Warning | Displayed at 23.75% |
| Firebase Upload | Successful transmission demonstrated |
| Independent Power Operation | Monitoring continued with laptop turned off |

### 20.5 Microcontroller Verification Summary

| Evaluation ID | Evaluation | Status |
|---|---|---|
| MCU-01 | Firmware compilation | PASS |
| MCU-02 | Firmware uploading | PASS |
| MCU-03 | Serial monitoring | PASS |
| MCU-04 | Ultrasonic sensor integration | PASS |
| MCU-05 | Water flow sensor integration | PASS |
| MCU-06 | Calibration parameter integration | PASS |
| MCU-07 | Water level calculation | PASS |
| MCU-08 | Flow rate calculation | PASS |
| MCU-09 | Accumulated water volume calculation | PASS |
| MCU-10 | No-flow detection | PASS |
| MCU-11 | Wi-Fi connectivity | PASS |
| MCU-12 | Network time synchronization | PASS |
| MCU-13 | Normal TLS communication | PASS |
| MCU-14 | Firebase authentication | PASS |
| MCU-15 | Firebase database transmission | PASS |
| MCU-16 | Independent USB power operation | PASS |
| MCU-17 | Local HTTP server functionality | PARTIALLY VERIFIED |
| MCU-18 | Complete signal voltage compatibility | PARTIALLY VERIFIED |
| MCU-19 | Exact sensor and upload timing | NOT VERIFIED |
| MCU-20 | Complete invalid measurement handling | NOT VERIFIED |
| MCU-21 | Long-duration device reliability | NOT VERIFIED |
| MCU-22 | Actual electrical current consumption | NOT VERIFIED |
| MCU-23 | Negative authentication and TLS testing | NOT VERIFIED |

### 20.6 Verification Status Distribution

| Verification Status | Number of Listed Evaluations |
|---|---:|
| Total Listed Evaluations | 23 |
| PASS | 16 |
| PARTIALLY VERIFIED | 2 |
| NOT VERIFIED | 5 |
| Recorded Final FAIL | 0 |

### 20.7 Verification Interpretation

PASS indicates that the specified
functional behavior was demonstrated.

PARTIALLY VERIFIED indicates that
some required behavior was demonstrated
but complete verification remains
unavailable.

NOT VERIFIED indicates that sufficient
testing evidence or measurements
are unavailable.

The listed evaluations summarize
existing development, implementation,
and testing records.

They do not represent 23 additional
independent experiments.

The verification distribution must
not be interpreted as an overall
system accuracy, security, or
reliability percentage.

Overall Microcontroller Verification:

PARTIALLY VERIFIED

Detailed testing procedures and
supporting observations are documented
in the Testing and Evaluation
documentation.

---

## 21. Security Considerations

### 21.1 Implemented Security Mechanisms

The ESP32 firmware implements
the following security mechanisms:

- Firebase Email and Password Authentication.
- HTTPS/TLS cloud communication.
- Trusted root certificate verification.
- Network time synchronization.
- Device-specific database write permissions.
- Sanitized public firmware configuration.

### 21.2 Credential Protection

The following information must not
be exposed in public repositories
or documentation:

- Wireless network credentials.
- Configuration access point passwords.
- Device account passwords.
- Authentication tokens.
- Service account private keys.
- Other confidential configuration values.

Public firmware uses configuration
placeholders for sensitive information.

Valid local configuration is required
before firmware deployment.

### 21.3 Firebase API Key Review

The Firebase API key was reported
as being shared by the web application
and ESP32 firmware.

A GitHub secret scanning alert
associated with the Firebase API key
was identified during repository review.

The reviewed key configuration
included multiple permitted Google
Cloud APIs and no application-level
restriction.

The Firebase API key alone does not
grant authorization to protected
database records.

However, its permitted APIs and
application restrictions require
continued review.

The documented secret scanning alert
remains unresolved.

No API key revocation or restriction
changes are claimed as completed.

### 21.4 Local Communication Security

The ESP32 local HTTP server does not
implement authentication or HTTPS
encryption.

Local monitoring endpoints must
remain restricted to trusted
local networks.

### 21.5 Security Verification

| Evaluation | Status |
|---|---|
| Normal Firebase Authentication | PASS |
| Normal TLS Communication | PASS |
| Authorized Device Data Upload | PASS |
| Sanitized Firmware Configuration | PASS |
| Database Access Control Implementation | PARTIALLY VERIFIED |
| Firebase API Key Restriction Review | PARTIALLY VERIFIED |
| Invalid Authentication Testing | NOT VERIFIED |
| Unauthorized Database Access Testing | NOT VERIFIED |
| Negative TLS Certificate Testing | NOT VERIFIED |
| Comprehensive Device Security Assessment | NOT VERIFIED |

Overall Security Verification:

PARTIALLY VERIFIED

Successful normal authenticated
communication does not establish
complete protection against
unauthorized access or other
security vulnerabilities.

---

## 22. Troubleshooting Guide

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| ESP32 does not power on | Power supply or USB cable issue | Check the USB adapter and cable |
| COM port unavailable | Port occupied or board disconnected | Close other serial applications and reconnect the ESP32 |
| Firmware compilation fails | Missing library or board package | Verify installed dependencies |
| Firmware upload fails | Incorrect COM port or boot mode | Select the correct board and port; follow board-specific upload instructions |
| No serial output | Incorrect baud rate | Set Serial Monitor to 115200 |
| Wi-Fi connection fails | Incorrect credentials or incompatible network | Verify credentials and use a compatible 2.4 GHz network |
| Configuration portal unavailable | Device state or saved network configuration | Check the device startup state and WiFiManager configuration |
| Network time synchronization fails | Internet or NTP connectivity issue | Check internet connectivity and serial output |
| Invalid water level reading | Sensor wiring, obstruction, or positioning issue | Check ultrasonic sensor installation and reference distances |
| Unstable ultrasonic readings | Water movement or unstable sensor mounting | Stabilize the sensor and water surface |
| Zero flow while water is moving | Wiring, pulse detection, or rotor issue | Check the flow sensor and logic level converter |
| Zero flow while water is stopped | Normal no-flow condition | No corrective action is required if water flow is intentionally stopped |
| Incorrect accumulated volume | Calibration or installation issue | Verify reference volume and calibration parameters |
| Firebase authentication fails | Incorrect device credentials | Verify private Firebase configuration |
| TLS communication fails | Invalid time or certificate configuration | Check NTP synchronization and trusted certificates |
| Database update fails | Network, authentication, or permission issue | Check connectivity, authentication, and database rules |
| Dashboard readings stop updating | Device, internet, or cloud communication interruption | Check ESP32 power, connectivity, and update timestamp |
| Unexpected device restart | Power instability or configured firmware recovery | Check power supply and serial messages |
| Accumulated volume returns to zero | ESP32 restart | Recognize that volume accumulation is session-based |
| Local HTTP endpoint unavailable | Incorrect local IP address or network reachability | Verify the current ESP32 IP address and local network connection |

### 22.1 Troubleshooting Precautions

- Disconnect power before modifying wiring.
- Do not expose ESP32 GPIO pins to incompatible voltage levels.
- Do not bypass TLS certificate verification to resolve connection errors.
- Do not publish private credentials when sharing error logs.
- Do not disable database security rules to resolve permission errors.
- Verify system operation after applying corrections.

The troubleshooting guide contains
recommended diagnostic procedures.

Not every listed failure condition
was independently reproduced during
prototype testing.

---

## 23. Microcontroller Limitations

### 23.1 Hardware and Power Limitations

- Requires continuous electrical power.
- Does not include battery backup.
- Actual electrical current consumption was not formally measured.
- Long-duration power stability remains unverified.
- Complete electrical signal characteristics were not formally measured.
- Agricultural environmental durability was not established.

### 23.2 Sensor Processing Limitations

- Supports one water level monitoring point.
- Supports one water flow monitoring point.
- Measurement performance depends on sensor installation and calibration.
- Independent water level percentage accuracy was not established.
- Independent flow rate accuracy was not established.
- Complete invalid measurement handling remains unverified.

### 23.3 Communication Limitations

- Requires compatible Wi-Fi and internet connectivity for cloud monitoring.
- Does not include cellular connectivity.
- Depends on Firebase service availability.
- Exact sensor processing and upload intervals were not independently measured.
- End-to-end communication latency was not established.
- Packet-loss rate was not established.
- Exact network recovery duration was not measured.

### 23.4 Data Management Limitations

- Maintains the latest available monitoring record in Firebase.
- Does not implement permanent offline measurement buffering.
- Does not automatically retransmit missed historical measurements.
- Does not maintain a permanent archive of every sensor reading.
- Accumulated water volume resets when the ESP32 restarts.

### 23.5 Security Limitations

- Complete unauthorized database access testing remains unverified.
- Negative authentication testing remains unverified.
- Negative TLS certificate testing remains unverified.
- Local HTTP endpoints do not implement authentication or HTTPS encryption.
- Firebase API key configuration requires continued review.
- Comprehensive device security assessment was not conducted.

### 23.6 Operational Limitations

The current implementation does
not provide:

- Automatic water pump control.
- Automatic irrigation valve control.
- Automatic irrigation scheduling.
- Multiple farm monitoring.
- Permanent agricultural field deployment.

### 23.7 Evaluation Limitations

The ESP32 implementation was developed
for controlled prototype testing
and academic demonstration.

Long-duration device reliability,
runtime memory stability, and
continuous agricultural operation
were not formally established.

The recorded results demonstrate
functional microcontroller operation
within the defined project scope.

They do not establish guaranteed
measurement accuracy, comprehensive
security, or uninterrupted operation
under all agricultural conditions.

---

## 24. Maintenance Recommendations

- Inspect electrical connections regularly.
- Maintain stable power and Wi-Fi connectivity.
- Protect the ESP32 from water and moisture.
- Keep firmware backups.
- Document changes to GPIO assignments.
- Verify sensor calibration after hardware changes.
- Review database permissions periodically.
- Test the device after firmware modifications.

---

## 25. Future Microcontroller Enhancements

Possible future improvements include:

- Battery backup integration.
- Solar-powered operation.
- Offline data buffering.
- Persistent accumulated water records.
- Multiple sensor monitoring points.
- Improved device health monitoring.
- Secure local device authentication.
- Automatic irrigation control using
  additional actuator hardware.

These features are not included in the
current operating prototype.

---

## 26. Related Documentation

### Project Documentation

- [Project Overview](../01-project-documentation/project-overview.md)
- [Project Objectives](../01-project-documentation/project-objectives.md)
- [Scope and Limitations](../01-project-documentation/scope-and-limitations.md)
- [IoT Technical Justification](../01-project-documentation/iot-technical-justification.md)

### System Architecture

- [System Architecture](../02-system-architecture/system-architecture.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [System Process Flowchart](../02-system-architecture/system-process-flowchart.md)

### Hardware Documentation

- [Hardware Specifications](hardware-specifications.md)
- [Bill of Materials](bill-of-materials.md)
- [Sensor Documentation](sensor-documentation.md)
- [Sensor Calibration](sensor-calibration.md)

### Technical Implementation

- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)

### Testing and Evaluation

- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

### ESP32 Firmware Source Code

https://github.com/josielderosa-mabini/agrimonitor/blob/main/firmware/AgriMonitor/AgriMonitor.ino

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Deployed Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

---

## 27. Conclusion

The ESP32 serves as the central
processing and communication component
of the AgriMonitor IoT-based irrigation
monitoring system.

The microcontroller integrates the
HC-SR04 ultrasonic sensor and
YF-S201 water flow sensor to
collect and process irrigation
monitoring information.

The configured firmware supports:

- Ultrasonic distance measurement.
- Relative water level calculation.
- Water flow pulse detection.
- Water flow rate calculation.
- Accumulated water volume calculation.
- Flow status determination.
- Wireless network connectivity.
- Network time synchronization.
- Firebase authentication.
- Secure cloud communication.
- Local HTTP monitoring.
- Automatic network reconnection.

The ultrasonic sensor uses configured
empty and full reference distances
of 22.16 cm and 5.90 cm.

The water flow sensor uses a
calibration factor of 7.7167 and
463 pulses per liter.

Sensor processing uses a configured
one-second interval, while Firebase
upload attempts use a configured
five-second interval.

The recorded firmware compilation
used 1,174,790 bytes of program
storage and 52,156 bytes of
dynamic memory.

Successful firmware uploading,
serial monitoring, sensor processing,
network connectivity, secure Firebase
communication, and independent USB
power operation were demonstrated.

The ultrasonic distance comparison
produced a mean measurement agreement
of 95.26% across six trials.

The five trials within the calibrated
distance range produced a mean
measurement agreement of 97.40%.

The independent water volume
comparison produced a mean
measurement agreement of 90.86%.

These values represent separate
measurement comparisons rather than
an overall system accuracy rating.

The microcontroller verification
summary contains 23 grouped
evaluation entries.

Sixteen evaluations were classified
as PASS, two as PARTIALLY VERIFIED,
and five as NOT VERIFIED.

These classifications summarize
existing development and testing
records rather than additional
independent experiments.

Overall Microcontroller Verification:

PARTIALLY VERIFIED

The recorded implementation demonstrates
the functional feasibility of using
the ESP32 as the primary processing
and communication device of AgriMonitor.

Complete electrical verification,
quantitative communication performance,
comprehensive security testing, and
long-duration device reliability
require further evaluation.

The current implementation supports
irrigation monitoring and manual
decision-making rather than automatic
irrigation control.

Further technical testing and
agricultural field validation are
recommended before permanent
agricultural deployment.
