# Communication and Connectivity Documentation

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

Communication and connectivity are essential
components of the AgriMonitor IoT system.

The system uses wireless communication
to transmit processed sensor measurements
from the ESP32 microcontroller to the
Firebase Realtime Database.

The web application retrieves the available
monitoring information through an internet
connection and presents it to the users.

The communication implementation supports
remote monitoring without requiring the
user to remain physically beside the
irrigation prototype.

---

## 2. Communication Objectives

The communication implementation aims to:

- Establish wireless network connectivity.
- Transmit processed sensor measurements.
- Connect the ESP32 to Firebase services.
- Provide updated monitoring information.
- Support remote web-based monitoring.
- Simplify wireless network configuration.
- Support secure cloud communication.
- Manage network connection interruptions.
- Provide local device monitoring capabilities.

---

## 3. Communication Technologies

| Technology | Purpose |
|---|---|
| Wi-Fi | Wireless network connectivity |
| WiFiManager | Network configuration and connection management |
| Internet | Communication with cloud services |
| HTTPS | Secure cloud-based communication |
| TLS | Encryption and server certificate verification |
| HTTP | Local device monitoring |
| NTP | Network time synchronization |
| JSON | Structured sensor data representation |
| Firebase Realtime Database | Cloud-based data synchronization |
| Firebase Authentication | Device and user authentication |

These technologies establish communication
between the physical monitoring device,
cloud platform, and web application.

---

## 4. Communication Architecture

```mermaid
flowchart TD
    A[HC-SR04 Ultrasonic Sensor] --> C[ESP32 Microcontroller]
    B[YF-S201 Water Flow Sensor] --> C

    C --> D[WiFiManager]
    D --> E[Wi-Fi Router or Mobile Hotspot]
    E --> F[Internet Connection]
    F --> G[Secure HTTPS/TLS Communication]
    G --> H[Firebase Realtime Database]

    I[Firebase Authentication] -.-> C
    I -.-> J[AgriMonitor Web Application]

    H --> J
    K[GitHub Pages] --> J

    J --> L[Desktop or Laptop]
    J --> M[Mobile Phone]

    C -.-> N[Local HTTP Monitoring]

    classDef sensor fill:#fef3c7,color:#78350f,stroke:#d97706
    classDef device fill:#166534,color:#ffffff,stroke:#14532d
    classDef network fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef application fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef user fill:#f3e8ff,color:#581c87,stroke:#9333ea

    class A,B sensor
    class C device
    class D,E,F,G,H,I network
    class J,K,N application
    class L,M user
```

The architecture illustrates the logical
communication relationships between
the hardware, network, cloud services,
and user-facing application.

---

## 5. Wireless Communication

### 5.1 Wi-Fi Technology

The ESP32 uses its built-in Wi-Fi
capability to establish wireless
network connectivity.

| Configuration | Description |
|---|---|
| Wireless Technology | Wi-Fi |
| Frequency Band | 2.4 GHz |
| Operating Mode | Station Mode |
| Network Configuration | WiFiManager |
| Internet Requirement | Required for cloud monitoring |
| Automatic Reconnection | Enabled |

The ESP32 connects to a compatible
wireless network to communicate
with Firebase services.

A separate external Wi-Fi module
is not required.

### 5.2 Station Mode

Station Mode allows the ESP32 to
connect to an existing wireless
network as a client device.

The firmware uses:

```cpp
WiFi.mode(WIFI_STA);
WiFi.setAutoReconnect(true);
```

This configuration supports normal
wireless network operation and
automatic reconnection attempts.

---

## 6. WiFiManager Implementation

### 6.1 Purpose

WiFiManager is used to simplify
the configuration of wireless
network credentials.

It allows the user to configure
a compatible Wi-Fi network without
manually modifying the firmware
each time the network changes.

### 6.2 Configuration Parameters

| Parameter | Configured Value |
|---|---|
| Configuration Access Point | AgriMonitor-Setup |
| Access Point Password | Privately configured |
| Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| Automatic Reconnection | Enabled |

### 6.3 Firmware Configuration

```cpp
WiFiManager wifiManager;

const char* setupAPName = "AgriMonitor-Setup";
const char* setupAPPassword = "YOUR_AP_PASSWORD";
```

The actual configuration access
point password is excluded from
the public repository.

The connection settings include:

```cpp
wifiManager.setConnectTimeout(20);
wifiManager.setConfigPortalTimeout(180);
```

### 6.4 Automatic Connection

The firmware attempts to connect
using previously configured
wireless network credentials.

```cpp
bool connected = wifiManager.autoConnect(
  setupAPName,
  setupAPPassword
);
```

If a connection cannot be established
during startup, WiFiManager may
provide a configuration portal.

If the connection procedure fails,
the firmware restarts the ESP32.

---

## 7. Wi-Fi Configuration Procedure

The following procedure describes
the wireless network setup process:

1. Connect the ESP32 to its power supply.
2. Allow the device to initialize.
3. Wait for the device to attempt
   connection to a saved network.
4. If configuration is required,
   open the Wi-Fi settings of a phone
   or laptop.
5. Locate the AgriMonitor-Setup network.
6. Connect using the configured
   access point password.
7. Open the WiFiManager configuration
   portal.
8. Select the intended Wi-Fi network.
9. Enter the correct network password.
10. Save the network configuration.
11. Allow the ESP32 to establish
    connectivity.
12. Verify the connection through
    the monitoring application.

The selected wireless network must
provide internet access for
Firebase-based monitoring.

---

## 8. Supported Network Configurations

### 8.1 Wi-Fi Router

The ESP32 can connect to a compatible
2.4 GHz Wi-Fi router with internet access.

This configuration supports continuous
cloud-based monitoring when the network
and power supply remain available.

### 8.2 Mobile Hotspot

The ESP32 can also connect to a
compatible mobile hotspot.

This provides an alternative
network connection when a regular
Wi-Fi router is unavailable.

The mobile hotspot must support
the ESP32's 2.4 GHz Wi-Fi requirements.

Mobile data availability and signal
strength may affect communication
performance.

### 8.3 Network Configuration Summary

| Network Type | Application |
|---|---|
| Residential Wi-Fi | Development and prototype operation |
| Mobile Hotspot | Alternative internet connectivity |
| Farm Wi-Fi | Potential future field deployment |
| Cellular Module | Not implemented |
| LoRa Communication | Not implemented |
| Ethernet Connection | Not implemented |

Residential Wi-Fi and mobile hotspot
connectivity were used during
prototype development and testing.

Actual farm network coverage has
not been independently validated.

---

## 9. Internet Connectivity Requirements

The ESP32 requires internet access
to communicate with Firebase.

The web application also requires
internet connectivity to retrieve
cloud-based monitoring information.

The following conditions support
successful communication:

- Compatible wireless network.
- Correct network credentials.
- Stable internet connection.
- Available Firebase services.
- Valid device authentication.
- Appropriate database permissions.
- Successful system time synchronization.

The ESP32 and the user's viewing
device do not need to be connected
to the same Wi-Fi network when
using cloud-based monitoring.

Both devices must have the required
internet access and authorization.

---

## 10. Network Time Synchronization

### 10.1 Purpose

Network time synchronization is
used to establish a valid system
clock on the ESP32.

Correct system time supports
TLS certificate verification
during secure cloud communication.

### 10.2 NTP Servers

The firmware uses the following
network time servers:

| NTP Server | Purpose |
|---|---|
| time.google.com | Network time synchronization |
| pool.ntp.org | Alternative time synchronization |

### 10.3 Synchronization Timeout

The firmware allows approximately
60 seconds to obtain valid
system time.

If valid system time cannot be
obtained within the configured
period, the ESP32 restarts.

The synchronized system clock
supports secure communication,
while the database update timestamp
is generated separately by Firebase.

---

## 11. Secure Cloud Communication

### 11.1 HTTPS

HTTPS provides secure communication
between the ESP32 and Firebase
cloud services.

It helps protect transmitted
information from unauthorized
interception or modification
during network communication.

### 11.2 TLS Certificate Verification

The firmware uses the
WiFiClientSecure library.

```cpp
#include <WiFiClientSecure.h>

WiFiClientSecure ssl_client;
```

The secure client is configured
with trusted root certificates.

```cpp
ssl_client.setCACert(ROOT_CA);
```

### 11.3 Trusted Root Certificates

The firmware includes Google Trust
Services root certificates:

- GTS Root R1
- GTS Root R2
- GTS Root R3
- GTS Root R4

These certificates support
verification of the cloud
server's identity.

Public root certificates are not
private authentication credentials.

### 11.4 Communication Security

Secure cloud communication depends
on valid certificates, correct
system time, appropriate authentication,
and properly configured access
control rules.

---

## 12. Firebase Communication

### 12.1 Firebase Configuration

| Configuration | Description |
|---|---|
| Firebase Project | agrimonitor-iot |
| Database Service | Realtime Database |
| Database Region | asia-southeast1 |
| Communication Protocol | HTTPS/TLS |
| Authentication | Email and Password |
| Primary Data Node | /sensorData |

Database URL:

https://agrimonitor-iot-default-rtdb.asia-southeast1.firebasedatabase.app

### 12.2 Device Authentication

The ESP32 uses a dedicated Firebase
device account to establish
authenticated communication.

The authorized device account
is permitted to update the
sensorData node according to
the database security rules.

### 12.3 Web Application Communication

The AgriMonitor web application
uses Firebase client-side services
to retrieve monitoring information.

Authenticated access is required
according to the current
database security rules.

The application responds to
available database updates
and presents the monitoring
information to the user.

---

## 13. Sensor Data Communication

The ESP32 processes the sensor
measurements before transmitting
the resulting information.

The transmitted information includes:

| Data Field | Description | Unit |
|---|---|---|
| distance | Ultrasonic distance measurement | cm |
| waterLevel | Calculated water level | % |
| flowRate | Current water flow rate | L/min |
| totalWater | Accumulated water volume | L |
| status | Current flow condition | Text |
| lastUpdated | Firebase server timestamp | Milliseconds |

The monitoring data is represented
using a structured JSON format.

The ESP32 updates the primary
sensorData node in Firebase.

---

## 14. Communication Intervals

| Operation | Configured Interval |
|---|---|
| Sensor Measurement | 1 second |
| Firebase Data Transmission | 5 seconds |
| Web Dashboard Update | Based on available database changes |
| Wi-Fi Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| NTP Synchronization Timeout | 60 seconds |

The firmware defines the Firebase
upload interval as:

```cpp
const unsigned long firebaseInterval = 5000;
```

Sensor measurements are processed
approximately every second.

The ESP32 attempts to transmit
the latest available measurements
approximately every five seconds.

Actual communication timing may
vary depending on network conditions,
authentication readiness, and
pending database operations.

---

## 15. Communication Data Flow

```mermaid
sequenceDiagram
    participant S as Sensors
    participant E as ESP32
    participant W as Wi-Fi Network
    participant A as Firebase Auth
    participant F as Firebase Database
    participant D as Web Dashboard
    participant U as User

    E->>W: Establish network connection
    E->>E: Synchronize time and configure TLS
    E->>A: Authenticate device
    A-->>E: Authentication response
    U->>D: Open monitoring application
    D->>A: Establish authorized access
    A-->>D: Authentication response

    loop Continuous monitoring
        S->>E: Sensor signals
        E->>E: Process measurements
        Note over E: Measurement interval approximately 1 second
        E->>W: Send latest sensor data when upload is due
        W->>F: Secure cloud communication
        Note over E,F: Configured upload interval 5 seconds
        F-->>E: Database operation response
        F-->>D: Available database update
        D->>D: Update dashboard and evaluate alerts
        D-->>U: Display monitoring information
    end
```

The sequence diagram represents
the simplified logical communication
between the system components.

Sensor acquisition and database
transmission operate using
different configured intervals.

---

## 16. Local Network Communication

### 16.1 Local HTTP Server

The ESP32 includes a local HTTP
server for device monitoring
and technical troubleshooting.

The firmware initializes the
server using:

```cpp
WebServer server(80);
```

The local server operates
through HTTP on port 80.

### 16.2 Local Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| / | GET | Device availability verification |
| /data | GET | Current sensor readings in JSON format |

### 16.3 Device Availability Endpoint

The root endpoint returns
the following message:

```text
AgriMonitor ESP32 is Online!
```

This endpoint helps verify
whether the local device
server is accessible.

### 16.4 Sensor Data Endpoint

The /data endpoint provides
current sensor measurements
in JSON format.

The endpoint supports local
monitoring and troubleshooting.

### 16.5 Local Access Procedure

1. Connect the ESP32 to a network.
2. Connect the viewing device to
   a network that can reach the ESP32.
3. Identify the current ESP32 IP address.
4. Open a compatible web browser.
5. Enter the ESP32 local IP address.
6. Open the /data endpoint to
   inspect available sensor information.

Example address format:

```text
http://ESP32_IP_ADDRESS/
http://ESP32_IP_ADDRESS/data
```

The actual IP address depends
on the connected network.

The IP address may change when
the ESP32 reconnects or joins
a different wireless network.

---

## 17. Local and Cloud Communication Comparison

| Feature | Local Communication | Cloud Communication |
|---|---|---|
| Communication Method | HTTP | HTTPS/TLS |
| Data Source | ESP32 local server | Firebase Realtime Database |
| Internet Required | Not inherently required | Yes |
| Network Requirement | Local network reachability | Internet connectivity |
| Authentication | Not implemented on local endpoints | Firebase Authentication |
| Remote Access | Limited to reachable local network | Available through authorized internet access |
| Primary Purpose | Device verification and troubleshooting | Web-based monitoring |

The local HTTP endpoints do not
provide the same authentication
and encryption protections as
Firebase cloud communication.

They should only be accessed
within a trusted local network.

The local endpoints must not be
directly exposed to the public
internet.

---

## 18. GitHub Pages Connectivity

The AgriMonitor web application
is hosted using GitHub Pages.

Application URL:

https://josielderosa-mabini.github.io/agrimonitor/index.html

GitHub Pages provides access
to the application's HTML,
CSS, and JavaScript files.

Firebase provides the separate
authentication and database services.

The hosted web application does
not require direct access to
the ESP32 local IP address for
normal cloud-based monitoring.

GitHub Pages does not receive
or store the sensor measurements
directly.

---

## 19. Remote Monitoring Implementation

Remote monitoring is supported
through the Firebase cloud
communication architecture.

The general monitoring procedure is:

1. Power on the ESP32.
2. Establish Wi-Fi and internet access.
3. Complete Firebase authentication.
4. Transmit processed sensor readings.
5. Open the AgriMonitor web application.
6. Establish authorized database access.
7. Retrieve available monitoring data.
8. Display current readings and alerts.

The user may access the hosted
monitoring application through
a compatible desktop or mobile
web browser.

The user does not need to remain
physically connected to the
ESP32 through a USB cable.

---

## 20. Network Interruption Handling

### 20.1 Wi-Fi Interruption

When wireless connectivity becomes
unavailable, the ESP32 cannot
successfully transmit new sensor
information to Firebase.

Automatic Wi-Fi reconnection
is enabled in the firmware.

### 20.2 Database Update Interruption

When cloud communication becomes
unavailable, Firebase may retain
the last successfully transmitted
monitoring record.

The retained record does not
necessarily represent the current
physical irrigation condition.

### 20.3 Data Freshness

The lastUpdated field provides
information about the latest
successful database update.

This timestamp supports the
identification of potentially
outdated monitoring information.

### 20.4 Connection Recovery

When network connectivity and
Firebase readiness are restored,
the ESP32 can resume transmission
of the latest available readings.

The current firmware does not
include permanent offline buffering
for every missed measurement.

Automatic reconnection does not
guarantee recovery under every
possible network failure condition.

---

## 21. Communication Recovery Flowchart

```mermaid
flowchart TD
    A([Start Monitoring]) --> B{Wi-Fi Connected?}
    B -->|Yes| C{Firebase Ready?}
    B -->|No| D[Defer Cloud Transmission]
    D --> E[Automatic Reconnection Attempt]
    E --> B

    C -->|No| F[Maintain Firebase Services]
    F --> C

    C -->|Yes| G{Upload Due and No Pending Request?}
    G -->|No| H[Continue Sensor Monitoring]
    G -->|Yes| I[Transmit Latest Sensor Data]

    I --> J{Upload Successful?}
    J -->|Yes| K[Update Firebase Record]
    J -->|No| L[Handle Communication Failure]

    K --> M[Dashboard Receives Available Update]
    M --> H
    L --> H
    H --> B

    classDef start fill:#166534,color:#ffffff,stroke:#14532d
    classDef process fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef decision fill:#fef3c7,color:#78350e,stroke:#d97706
    classDef recovery fill:#fee2e2,color:#991b1b,stroke:#dc2626
    classDef cloud fill:#dbeafe,color:#1e3a8a,stroke:#2563eb

    class A start
    class B,C,G,J decision
    class D,E,L recovery
    class F,H process
    class I,K,M cloud
```

The flowchart represents the
simplified communication recovery
behavior of the monitoring system.

---

## 22. Communication Security Practices

The following practices are
applied or recommended:

- Use secure HTTPS/TLS communication.
- Verify cloud server certificates.
- Use Firebase Authentication.
- Restrict database write permissions.
- Protect wireless network credentials.
- Protect the configuration access
  point password.
- Protect the device account password.
- Exclude private credentials from
  public repositories.
- Review Firebase API key restrictions.
- Avoid exposing local HTTP endpoints
  directly to the public internet.
- Use trusted wireless networks.
- Review project access permissions.

The public firmware and documentation
use placeholders for sensitive
device configuration values.

---

## 23. Communication Testing Requirements

| Test | Expected Result |
|---|---|
| Wi-Fi Connection | ESP32 connects to a compatible wireless network |
| WiFiManager Portal | Configuration portal becomes available when required |
| Saved Network Connection | ESP32 attempts to reconnect using saved credentials |
| Mobile Hotspot Connection | ESP32 connects to a compatible hotspot |
| NTP Synchronization | Valid system time is obtained |
| TLS Communication | Secure Firebase connection is established |
| Firebase Authentication | Authorized device authentication succeeds |
| Database Transmission | Latest sensorData record is updated |
| Upload Interval | Upload attempts follow the configured five-second interval |
| Local Root Endpoint | Device availability message is displayed |
| Local Data Endpoint | Current sensor information is returned |
| Remote Dashboard Access | Authorized monitoring data is accessible through the internet |
| Network Interruption | Cloud uploads are deferred when connectivity is unavailable |
| Network Recovery | Uploads resume when required communication conditions are restored |
| Independent Power Operation | Device communicates without a continuous laptop connection |

The table describes verification
requirements and expected outcomes.

Actual test results and supporting
evidence are documented separately
in the testing and evaluation records.

---

## 24. Communication Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| ESP32 cannot connect to Wi-Fi | Incorrect credentials or incompatible network | Verify credentials and 2.4 GHz support |
| Setup network unavailable | Device already connected or startup issue | Check device status and restart if necessary |
| Mobile hotspot connection fails | Incompatible frequency or hotspot settings | Enable compatible 2.4 GHz operation |
| Wi-Fi connected but Firebase unavailable | No internet access or authentication issue | Check internet connectivity and Firebase configuration |
| NTP synchronization fails | Network or time server unavailable | Verify internet connectivity |
| TLS connection fails | Incorrect system time or certificate issue | Check time synchronization and certificate configuration |
| Database permission denied | Unauthorized device account | Verify authentication and database rules |
| Dashboard not updating | Device or network interruption | Check the latest database timestamp |
| Local IP address unavailable | Incorrect IP or network isolation | Verify the current IP and network reachability |
| Intermittent communication | Weak Wi-Fi signal or unstable power | Improve network coverage and check power supply |
| Unexpected device restart | Connection timeout or power instability | Check Serial Monitor messages and power supply |

---

## 25. Communication Limitations

The current communication implementation
has the following limitations:

- Requires a compatible Wi-Fi network.
- Requires internet access for
  cloud-based monitoring.
- Depends on Firebase service availability.
- Wireless coverage may affect
  communication reliability.
- Actual transmission timing may
  vary under different network conditions.
- Does not include cellular communication.
- Does not include LoRa communication.
- Does not include permanent offline
  measurement buffering.
- Local HTTP endpoints are not authenticated.
- Does not guarantee uninterrupted
  remote monitoring.
- Actual farm network coverage
  remains unverified.

The current communication architecture
is intended for a controlled
small-scale irrigation prototype.

---

## 26. Future Communication Enhancements

Possible future improvements include:

- Cellular network connectivity.
- LoRa-based long-range communication.
- Offline data buffering.
- Automatic synchronization of
  missed monitoring records.
- Improved connection diagnostics.
- Network signal strength monitoring.
- Authenticated local HTTP endpoints.
- Improved network recovery mechanisms.
- Multiple monitoring device connections.
- Field-based wireless coverage evaluation.

These enhancements are proposed
improvements and are not included
as completed features of the
current prototype.

---

## 27. Related Documentation

- [Firmware Implementation](firmware-implementation.md)
- [Web Application Implementation](web-application-implementation.md)
- [Database Implementation](database-implementation.md)
- [Microcontroller Documentation](../03-hardware-documentation/microcontroller-documentation.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [Wi-Fi Configuration Guide](https://github.com/josielderosa-mabini/agrimonitor/blob/main/setup/wifi-configuration.md)
- [AgriMonitor System Repository](https://github.com/josielderosa-mabini/agrimonitor)
- [Live Web Application](https://josielderosa-mabini.github.io/agrimonitor/index.html)

---

## 28. Conclusion

The AgriMonitor communication
implementation integrates Wi-Fi,
WiFiManager, secure cloud communication,
Firebase services, and web-based
monitoring.

The ESP32 processes sensor measurements
and transmits the latest available
information through an internet
connection.

Firebase provides the communication
layer that allows authorized users
to retrieve monitoring information
through the web application.

The communication architecture
supports remote irrigation monitoring
and web-based alerts while maintaining
the defined limitations of the
current AgriMonitor prototype.
