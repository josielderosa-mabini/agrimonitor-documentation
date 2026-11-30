# Firmware Implementation Documentation

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

The AgriMonitor firmware is the embedded
software responsible for controlling the
ESP32 microcontroller and processing
sensor measurements.

It integrates hardware initialization,
sensor data acquisition, mathematical
calculations, wireless connectivity,
Firebase authentication, and cloud-based
data transmission.

The firmware was developed using Arduino
C/C++ through the Arduino IDE.

---

## 2. Firmware Development Information

| Information | Description |
|---|---|
| Microcontroller | ESP32 |
| Programming Language | Arduino C/C++ |
| Development Environment | Arduino IDE |
| Communication Technology | Wi-Fi |
| Cloud Platform | Firebase |
| Database | Firebase Realtime Database |
| Security Protocol | HTTPS/TLS |
| Local Communication | HTTP |
| Firmware File | AgriMonitor.ino |

---

## 3. Firmware Source Code Location

The complete firmware source code is
maintained in the AgriMonitor System
Repository.

Repository structure:

```text
agrimonitor/
└── firmware/
    └── AgriMonitor/
        └── AgriMonitor.ino
```

Source code:

[AgriMonitor ESP32 Firmware](https://github.com/josielderosa-mabini/agrimonitor/blob/main/firmware/AgriMonitor/AgriMonitor.ino)

The repository version excludes actual
device account passwords and private
configuration credentials.

---

## 4. Firmware Dependencies

The firmware uses the following libraries:

```cpp
#define ENABLE_USER_AUTH
#define ENABLE_DATABASE

#include <WiFi.h>
#include <WiFiManager.h>
#include <WebServer.h>
#include <WiFiClientSecure.h>
#include <FirebaseClient.h>
#include <time.h>
```

| Library | Implementation Purpose |
|---|---|
| WiFi.h | Wireless network connectivity |
| WiFiManager.h | Wi-Fi configuration and connection management |
| WebServer.h | Local HTTP monitoring endpoints |
| WiFiClientSecure.h | Secure cloud communication |
| FirebaseClient.h | Firebase authentication and database operations |
| time.h | Network time synchronization |

---

## 5. Hardware Pin Definitions

The firmware defines the GPIO assignments
required for sensor communication.

```cpp
#define FLOW_SENSOR_PIN 27
#define TRIG_PIN 25
#define ECHO_PIN 26
```

| Definition | GPIO | Function |
|---|---:|---|
| FLOW_SENSOR_PIN | 27 | Water flow pulse input |
| TRIG_PIN | 25 | Ultrasonic trigger output |
| ECHO_PIN | 26 | Ultrasonic echo input |

The hardware configuration uses one
breadboard and a four-channel logic
level converter for signal interfacing.

---

## 6. Sensor Calibration Configuration

The firmware uses the following
calibration parameters:

```cpp
const float EMPTY_DISTANCE = 22.16;
const float FULL_DISTANCE = 5.90;

const float calibrationFactor = 7.7167;
const float pulsesPerLiter = 463.0;
```

| Parameter | Value | Purpose |
|---|---:|---|
| EMPTY_DISTANCE | 22.16 cm | Empty water level reference |
| FULL_DISTANCE | 5.90 cm | Full water level reference |
| calibrationFactor | 7.7167 | Flow rate calculation |
| pulsesPerLiter | 463.0 | Water volume calculation |

These values are used to convert raw
sensor measurements into monitoring data.

---

## 7. Firmware Initialization

The initialization stage prepares the
ESP32 and its required services.

The major initialization operations
include:

1. Initialize serial communication.
2. Configure sensor GPIO pins.
3. Configure water flow pulse detection.
4. Establish Wi-Fi connectivity.
5. Synchronize the system clock.
6. Configure secure network communication.
7. Initialize Firebase authentication.
8. Configure the Realtime Database.
9. Initialize local HTTP endpoints.
10. Begin continuous sensor monitoring.

The Serial Monitor operates at a baud
rate of 115200.

---

## 8. Ultrasonic Sensor Implementation

### 8.1 Distance Acquisition

The ESP32 sends a trigger signal through
GPIO25 and receives the echo signal
through GPIO26.

The echo duration is used to calculate
the distance between the sensor and
the water surface.

The general distance calculation is:

Distance (cm) = (Echo Duration x 0.0343) / 2

The firmware accepts distances within
the configured range of 2 to 400 cm.

The echo measurement timeout is
30000 microseconds.

### 8.2 Water Level Processing

The measured distance is converted into
a water level percentage using the
configured reference distances.

Water Level (%) =

((22.16 - Distance) / (22.16 - 5.90)) x 100

The calculated percentage is constrained
to a range of 0% to 100%.

### 8.3 Invalid Measurement Handling

Invalid distance measurements are
identified when the echo measurement
fails or the measured distance is
outside the accepted range.

Invalid measurements are represented
as unavailable rather than being
treated as a valid empty water level.

---

## 9. Water Flow Sensor Implementation

### 9.1 Pulse Detection

The YF-S201 generates electrical pulses
when water passes through the sensor.

The ESP32 uses interrupt-based pulse
counting to detect the sensor output.

The firmware maintains a volatile
pulse counter:

```cpp
volatile unsigned long pulseCount = 0;
```

The pulse counter is protected using
a critical-section synchronization
mechanism.

This helps prevent inconsistent access
to the counter during interrupt-based
measurement and data processing.

### 9.2 Flow Rate Processing

The recorded pulse count and elapsed
measurement time are used to calculate
the pulse frequency.

Pulse Frequency (Hz) =

Pulse Count / Elapsed Time (s)

Flow Rate (L/min) =

Pulse Frequency / 7.7167

### 9.3 Accumulated Water Volume

The firmware estimates accumulated
water volume using the calibrated
pulses-per-liter value.

Total Water Volume (L) =

Accumulated Pulses / 463.0

The accumulated water volume is
maintained during the current
operating session.

It resets when the ESP32 restarts.

### 9.4 Flow Status Processing

The firmware determines the flow
condition based on the detected
water flow rate.

| Condition | Output Status |
|---|---|
| Positive detected flow | FLOWING |
| Zero detected flow | NO FLOW |

The flow status describes the detected
water movement and does not independently
identify the cause of a no-flow condition.

---

## 10. Firmware Variables

| Variable | Purpose |
|---|---|
| pulseCount | Stores detected flow sensor pulses |
| previousMillis | Tracks sensor measurement timing |
| previousFirebaseMillis | Tracks Firebase upload timing |
| firebaseInterval | Defines the intended upload interval |
| flowRate | Stores the calculated flow rate |
| totalLiters | Stores accumulated water volume |
| waterLevel | Stores calculated water level percentage |
| distance | Stores ultrasonic distance |
| firebaseReady | Tracks Firebase readiness |
| hasReading | Indicates availability of sensor readings |
| uploadPending | Tracks an ongoing database upload |

These variables support sensor processing,
timing, and communication management.

---

## 11. Measurement and Upload Scheduling

The firmware uses elapsed-time scheduling
to manage sensor measurements and
Firebase data transmission.

| Operation | Configured Interval |
|---|---|
| Sensor Measurement | 1000 milliseconds |
| Firebase Upload | 5000 milliseconds |

The Firebase transmission interval is
defined as:

```cpp
const unsigned long firebaseInterval = 5000;
```

Sensor measurements are processed
approximately every second.

The latest available measurements are
scheduled for Firebase transmission
approximately every five seconds.

The actual upload timing depends on
network availability, authentication,
and database operation status.

---

## 12. Wi-Fi Implementation

### 12.1 WiFiManager Configuration

The firmware uses WiFiManager to
configure and manage wireless
network connectivity.

| Configuration | Value |
|---|---|
| Setup Access Point | AgriMonitor-Setup |
| Wi-Fi Mode | Station Mode |
| Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| Automatic Reconnection | Enabled |

### 12.2 Connection Management

The ESP32 attempts to connect to a
previously configured Wi-Fi network.

If the connection cannot be established
during startup, WiFiManager provides
a configuration access point.

The user can connect to the access
point and configure a compatible
wireless network.

The firmware restarts the ESP32 if
the WiFiManager connection procedure
fails.

### 12.3 Credential Management

The shared firmware uses placeholders
for sensitive configuration values.

Actual wireless network credentials
and device account passwords must not
be published in the repository.

---

## 13. Secure Communication Implementation

### 13.1 Network Time Synchronization

The ESP32 synchronizes its system
clock using NTP.

The configured time servers are:

- time.google.com
- pool.ntp.org

Correct system time is required for
reliable TLS certificate verification.

The firmware restarts the ESP32 if
valid system time cannot be obtained
within the configured 60-second
synchronization period.

### 13.2 TLS Certificate Verification

The firmware uses WiFiClientSecure
for secure cloud communication.

Trusted Google Trust Services root
certificates are included in the
firmware certificate configuration.

The certificate bundle includes:

- GTS Root R1
- GTS Root R2
- GTS Root R3
- GTS Root R4

The trusted certificate bundle is
assigned to the secure client using:

```cpp
ssl_client.setCACert(ROOT_CA);
```

This configuration enables server
certificate verification during
secure Firebase communication.

The public root certificates are
not private authentication credentials.

---

## 14. Firebase Authentication Implementation

The firmware uses FirebaseClient to
authenticate the ESP32 through a
dedicated device account.

The shared configuration contains
the following placeholders:

```cpp
#define API_KEY "YOUR_FIREBASE_API_KEY"
#define USER_EMAIL "YOUR_EMAIL"
#define USER_PASSWORD "YOUR_PASSWORD"
```

The Firebase authentication object
is configured using:

```cpp
UserAuth user_auth(
  API_KEY,
  USER_EMAIL,
  USER_PASSWORD,
  3000
);
```

The actual device account must have
the appropriate database permissions.

The device account password must
remain confidential.

---

## 15. Firebase Database Implementation

### 15.1 Database Configuration

| Configuration | Description |
|---|---|
| Firebase Project | agrimonitor-iot |
| Database | Firebase Realtime Database |
| Region | asia-southeast1 |
| Primary Node | /sensorData |
| Communication Protocol | HTTPS/TLS |
| Authentication | Dedicated device account |

### 15.2 Database Upload Conditions

The firmware attempts to transmit
sensor information when:

- Wi-Fi connectivity is available.
- Firebase authentication is ready.
- Sensor readings are available.
- The configured upload interval is reached.
- No previous database upload is pending.

These conditions help manage database
communication and prevent overlapping
upload operations.

### 15.3 Database Payload

The transmitted monitoring data
contains the following fields:

| Field | Data Type | Description |
|---|---|---|
| distance | Number or null | Ultrasonic distance |
| waterLevel | Number or null | Water level percentage |
| flowRate | Number | Current flow rate |
| totalWater | Number | Accumulated water volume |
| status | String | Current flow condition |
| lastUpdated | Number | Firebase server timestamp |

Invalid ultrasonic measurements are
represented using null values in
the database payload.

Firebase Realtime Database may omit
or remove fields assigned null values.

The lastUpdated field uses a Firebase
server-generated timestamp.

### 15.4 Data Storage Behavior

The firmware updates the existing
sensorData node with the latest
monitoring information.

It does not create a separate
permanent database record for
every measurement.

---

## 16. Local Web Server Implementation

The firmware includes a local HTTP
server operating on port 80.

```cpp
WebServer server(80);
```

The local server provides the
following endpoints:

| Endpoint | Method | Description |
|---|---|---|
| / | GET | Device availability |
| /data | GET | Current sensor readings in JSON |

### 16.1 Root Endpoint

The root endpoint returns the
following message:

```text
AgriMonitor ESP32 is Online!
```

This endpoint helps verify whether
the ESP32 local server is accessible.

### 16.2 Sensor Data Endpoint

The /data endpoint provides the
current sensor readings in JSON format.

The endpoint supports local monitoring
and technical troubleshooting.

The local endpoint does not use
Firebase Authentication and permits
cross-origin requests.

It must only be used within a trusted
local network and should not be exposed
directly to the public internet.

---

## 17. Firmware Main Operation

The firmware continuously manages
sensor acquisition, local server
requests, Firebase authentication,
and database communication.

The simplified operational sequence is:

1. Check communication services.
2. Process incoming local HTTP requests.
3. Maintain Firebase communication.
4. Check the sensor measurement interval.
5. Read and process sensor measurements.
6. Update the latest local readings.
7. Check the Firebase transmission interval.
8. Verify database upload conditions.
9. Transmit the latest available readings.
10. Continue monitoring.

The firmware uses elapsed-time scheduling
rather than requiring a continuous
five-second blocking delay between
measurements.

---

## 18. Firmware Implementation Flowchart

```mermaid
flowchart TD
    A([Power On]) --> B[Initialize Hardware]
    B --> C[Connect to Wi-Fi]
    C --> D{Connection Successful?}
    D -->|No| E[Configuration or Restart]
    E --> C
    D -->|Yes| F[Synchronize System Time]
    F --> G{Valid System Time?}
    G -->|No| R[Restart ESP32]
    R --> A
    G -->|Yes| H[Configure TLS and Firebase]
    H --> I[Initialize Local HTTP Server]
    I --> J[Process Network Services]
    J --> K{Sensor Measurement Due?}
    K -->|Yes| L[Read and Process Sensors]
    K -->|No| M{Firebase Upload Due?}
    L --> M
    M -->|No| J
    M -->|Yes| N{Upload Conditions Met?}
    N -->|No| J
    N -->|Yes| O[Upload Latest Sensor Data]
    O --> J

    classDef start fill:#166534,color:#ffffff,stroke:#14532d
    classDef process fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef decision fill:#fef3c7,color:#78350f,stroke:#d97706
    classDef network fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef recovery fill:#fee2e2,color:#991b1b,stroke:#dc2626

    class A start
    class B,I,L process
    class D,G,K,M,N decision
    class C,F,H,J,O network
    class E,R recovery
```

The flowchart represents the simplified
logical behavior of the implemented
firmware.

---

## 19. Firmware Error Handling

| Condition | Implemented Behavior |
|---|---|
| Startup Wi-Fi connection failure | Configuration portal or device restart |
| Invalid system time | Restart after synchronization timeout |
| Invalid ultrasonic reading | Represent measurement as unavailable |
| No detected flow | Report zero flow and NO FLOW status |
| Firebase not ready | Defer database upload |
| Previous upload pending | Prevent overlapping upload requests |
| Network unavailable | Defer cloud transmission |
| ESP32 restart | Reinitialize firmware and accumulated volume |

The firmware includes basic recovery
and communication management mechanisms.

These mechanisms do not guarantee
uninterrupted operation under all
network or hardware conditions.

---

## 20. Firmware and Dashboard Integration

The firmware provides processed
monitoring information to the
Firebase Realtime Database.

The web application retrieves
the available database information
and displays it through the
AgriMonitor dashboard.

The dashboard is responsible for
presenting monitoring information,
recent readings, and web-based alerts.

The firmware does not directly
control a water pump or valve.

---

## 21. Firmware Deployment Procedure

1. Install Arduino IDE.
2. Install the ESP32 board package.
3. Install WiFiManager and FirebaseClient.
4. Open the AgriMonitor firmware.
5. Configure the required local credentials.
6. Verify the sensor GPIO assignments.
7. Select the appropriate ESP32 board.
8. Select the correct COM port.
9. Compile the firmware.
10. Upload the firmware to the ESP32.
11. Open the Serial Monitor at 115200 baud.
12. Configure Wi-Fi connectivity if required.
13. Verify Firebase authentication.
14. Verify sensor measurements.
15. Confirm database and dashboard updates.

After successful deployment, the
ESP32 may be powered using the
compatible USB power adapter.

---

## 22. Firmware Testing Requirements

| Test | Expected Result |
|---|---|
| Firmware compilation | No compilation errors |
| Firmware upload | Successful ESP32 programming |
| Sensor initialization | Sensors available for measurement |
| Ultrasonic measurement | Valid distance and water level |
| Flow pulse detection | Pulses detected during water movement |
| Wi-Fi configuration | Successful network connection |
| Time synchronization | Valid system time obtained |
| Firebase authentication | Authorized device connection |
| Database transmission | Latest sensorData record updated |
| Local HTTP server | Accessible monitoring endpoints |
| Independent power operation | ESP32 operates without laptop connection |
| Network recovery | Communication resumes when connectivity is restored |

The table defines firmware verification
requirements and expected results.

Actual testing outcomes and supporting
evidence are maintained separately in
the testing and evaluation documentation.

---

## 23. Firmware Security Practices

The following practices are applied
or recommended:

- Use Firebase Authentication.
- Restrict database write permissions.
- Verify cloud server certificates.
- Protect device account passwords.
- Exclude sensitive credentials from GitHub.
- Use placeholders in shared firmware.
- Review Firebase API key restrictions.
- Avoid public exposure of local HTTP endpoints.
- Maintain backups of working firmware.
- Review dependencies before updating them.

The public firmware requires valid
local configuration before operation.

---

## 24. Firmware Limitations

The current firmware has the
following limitations:

- Requires continuous electrical power.
- Requires Wi-Fi for cloud-based monitoring.
- Does not include permanent offline storage.
- Does not automatically preserve accumulated
  water volume after a restart.
- Does not maintain a permanent database
  record of every sensor measurement.
- Supports one water level sensor and
  one water flow sensor.
- Does not include automatic pump control.
- Does not include automatic valve control.
- Does not implement authenticated local
  HTTP endpoints.
- Cloud update timing may vary depending
  on network and authentication conditions.

---

## 25. Future Firmware Improvements

Possible future enhancements include:

- Offline data buffering.
- Persistent accumulated water volume.
- Multiple sensor monitoring points.
- Improved device diagnostics.
- Authenticated local monitoring endpoints.
- Secure external credential configuration.
- Over-the-air firmware updates.
- Improved network recovery mechanisms.
- Additional actuator control capabilities.

These enhancements are not included
in the current operating firmware.

---

## 26. Related Documentation

- [Microcontroller Documentation](../03-hardware-documentation/microcontroller-documentation.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [Firmware Source Code](https://github.com/josielderosa-mabini/agrimonitor/blob/main/firmware/AgriMonitor/AgriMonitor.ino)
- [AgriMonitor System Repository](https://github.com/josielderosa-mabini/agrimonitor)

---

## 27. Conclusion

The AgriMonitor firmware integrates
sensor measurement, data processing,
wireless connectivity, secure cloud
communication, and database transmission
within the ESP32 microcontroller.

The implementation enables the physical
irrigation monitoring prototype to
communicate with the web-based dashboard.

The firmware provides the embedded
software foundation required to support
water level monitoring, water flow
monitoring, and web-based alerts for
small-scale irrigation applications.
