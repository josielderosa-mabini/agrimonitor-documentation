# Database Implementation Documentation

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

AgriMonitor uses Firebase Realtime Database
as its cloud-based data storage and
communication platform.

The database receives processed sensor
measurements from the ESP32 microcontroller
and makes the latest monitoring information
available to the web application.

Firebase Authentication and database security
rules are used to manage access to the
monitoring information.

---

## 2. Database Information

| Information | Description |
|---|---|
| Database Platform | Firebase |
| Database Service | Firebase Realtime Database |
| Database Type | NoSQL |
| Data Format | JSON |
| Project ID | agrimonitor-iot |
| Database Region | asia-southeast1 |
| Authentication Service | Firebase Authentication |
| Communication Protocol | HTTPS/TLS |
| Primary Monitoring Node | /sensorData |
| Hosting Environment | Cloud-Based |

Database URL:

https://agrimonitor-iot-default-rtdb.asia-southeast1.firebasedatabase.app

---

## 3. Database Objectives

The database implementation aims to:

- Receive processed sensor measurements.
- Store the latest monitoring information.
- Provide data to the web-based dashboard.
- Support remote irrigation monitoring.
- Maintain the latest database update timestamp.
- Support authenticated database access.
- Restrict unauthorized sensor data modification.
- Establish communication between the
  physical prototype and web application.

---

## 4. Database Technology Selection

Firebase Realtime Database was selected
because it provides cloud-based data
storage and synchronization capabilities.

### 4.1 Real-Time Synchronization

Firebase allows connected applications
to receive updates when monitored
database values change.

### 4.2 Cloud Accessibility

The monitoring information can be
accessed through an authorized web
application with internet connectivity.

### 4.3 ESP32 Compatibility

The ESP32 communicates with Firebase
using the FirebaseClient library.

### 4.4 Web Application Integration

Firebase provides client-side services
that can be integrated with JavaScript
applications.

### 4.5 Authentication Support

Firebase Authentication provides
identity verification for connected
devices and application users.

### 4.6 Development Convenience

Firebase reduces the need to develop
and maintain a separate custom database
server for the prototype.

---

## 5. Database Architecture

```mermaid
flowchart TD
    A[HC-SR04 Ultrasonic Sensor] --> C[ESP32]
    B[YF-S201 Water Flow Sensor] --> C

    C --> D[Wi-Fi and Internet]
    D --> E[Firebase Authentication]
    E --> F[Firebase Realtime Database]

    F --> G[sensorData Node]
    G --> H[AgriMonitor Web Application]
    I[User Authentication] --> H

    H --> J[Dashboard]
    H --> K[Monitoring History]
    H --> L[Web-Based Alerts]
    H --> M[System Information]

    classDef sensor fill:#fef3c7,color:#78350e,stroke:#d97706
    classDef device fill:#166534,color:#ffffff,stroke:#14532d
    classDef cloud fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef application fill:#dcfce7,color:#14532d,stroke:#16a34a

    class A,B sensor
    class C device
    class D,E,F,G,I cloud
    class H,J,K,L,M application
```

The database acts as the communication
layer between the ESP32 microcontroller
and the monitoring application.

The diagram represents the logical
data and authentication relationships.

---

## 6. Database Structure

Firebase Realtime Database organizes
information using a hierarchical
JSON-based structure.

The observed database structure
contains the following nodes:

```text
agrimonitor-iot-default-rtdb
├── sensorData
│   ├── distance
│   ├── flowRate
│   ├── lastUpdated
│   ├── status
│   ├── totalWater
│   └── waterLevel
└── waterLevel
```

The sensorData node serves as the
primary monitoring data structure
used by the current ESP32 firmware.

The separate root-level waterLevel
node was observed in the existing
database configuration.

It is not updated by the current
ESP32 firmware and may be associated
with an earlier implementation.

Its continued use by the web
application must be verified before
modifying or removing it.

---

## 7. Database Data Dictionary

| Field Name | Data Type | Unit | Description |
|---|---|---|---|
| distance | Number | cm | Distance between ultrasonic sensor and water surface |
| flowRate | Number | L/min | Current detected water flow rate |
| lastUpdated | Number | Milliseconds since Unix epoch | Firebase server-generated update timestamp |
| status | String | None | Current detected flow condition |
| totalWater | Number | L | Estimated accumulated water volume during the operating session |
| waterLevel | Number | % | Calculated water level percentage |

The distance and waterLevel fields
may be unavailable when the ultrasonic
measurement is invalid.

Invalid ultrasonic measurements are
represented as null in the transmitted
JSON payload.

Firebase Realtime Database does not
retain null values as ordinary
stored fields.

Consequently, these fields may be
absent from the stored monitoring record.

The waterLevel field represents the
calibrated water height percentage
rather than a direct measurement
of the total container volume.

The totalWater field represents
estimated accumulated water volume
during the current ESP32 operating
session.

---


## 8. Recorded Database Sample

The following sample represents
an observed sensorData record
during prototype monitoring:

```json
{
  "sensorData": {
    "distance": 20.87,
    "flowRate": 0,
    "lastUpdated": 1795968876854,
    "status": "NO FLOW",
    "totalWater": 2.086,
    "waterLevel": 7.92
  },
  "waterLevel": 10
}
```

### 8.1 Sample Data Interpretation

| Field | Recorded Value | Interpretation |
|---|---|---|
| distance | 20.87 cm | Measured distance to the water surface |
| flowRate | 0 L/min | No measurable water flow |
| status | NO FLOW | Current detected flow condition |
| totalWater | 2.086 L | Estimated accumulated water volume |
| waterLevel | 7.92% | Calculated water level percentage |
| lastUpdated | 1795968876854 | Recorded database update timestamp |

The sample demonstrates the structure
of monitoring information stored
in Firebase.

It represents a previously observed
database record and does not represent
the current live readings.

The sample alone does not establish
sensor measurement accuracy.

---

## 9. Database Field Validation

The following values describe the
expected monitoring data:

| Field | Expected Value or Range |
|---|---|
| distance | 2-400 cm when valid |
| waterLevel | 0-100% when valid |
| flowRate | Non-negative numerical value |
| totalWater | Non-negative numerical value |
| status | FLOWING or NO FLOW |
| lastUpdated | Valid server timestamp |

These expected values are based
on the firmware processing logic.

The current database security rules
control access permissions but do
not independently enforce all field
types and numerical ranges.

Additional database validation rules
may be implemented in future versions.

---

## 10. ESP32 Database Integration

The ESP32 uses FirebaseClient to
communicate with Firebase services.

The firmware enables the required
authentication and database features.

```cpp
#define ENABLE_USER_AUTH
#define ENABLE_DATABASE

#include <FirebaseClient.h>
#include <WiFiClientSecure.h>
```

The firmware initializes the Firebase
application, secure network client,
authentication configuration, and
Realtime Database service.

The ESP32 processes sensor measurements
before transmitting the resulting
monitoring information.

---

## 11. Database Configuration

The shared firmware contains the
following configuration structure:

```cpp
#define API_KEY "YOUR_FIREBASE_API_KEY"

#define DATABASE_URL "https://agrimonitor-iot-default-rtdb.asia-southeast1.firebasedatabase.app"

#define USER_EMAIL "YOUR_EMAIL"
#define USER_PASSWORD "YOUR_PASSWORD"
```

Actual device authentication credentials
must be configured privately before
firmware deployment.

The public repository uses placeholders
to prevent exposure of private device
account information.

---

## 12. Database Authentication

### 12.1 ESP32 Device Authentication

The ESP32 uses a dedicated Firebase
account to authenticate before
writing monitoring information.

The device account is authorized
through Firebase Authentication
and the configured database rules.

### 12.2 Web Application Authentication

The web application uses Firebase
Authentication to establish authorized
access to monitoring information.

Authenticated application users
can retrieve data according to
the configured database permissions.

### 12.3 Authentication Separation

The device account is responsible
for transmitting sensor information.

Application users are responsible
for viewing monitoring information
through the web interface.

The device account password must
not be shared with ordinary users.

---

## 13. Database Security Rules

The following sanitized configuration
represents the current database
access control structure:

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "waterLevel": {
      ".read": "auth != null",
      ".write": false
    },
    "sensorData": {
      ".read": "auth != null",
      ".write": "auth != null && auth.uid === 'YOUR_DEVICE_AUTH_UID'"
    }
  }
}
```

The actual device authentication UID
is replaced with a placeholder
in the shared repository.

The sanitized rules must not be
deployed directly to the operational
Firebase project without configuring
the authorized device UID.

### 13.1 Access Control Explanation

| Database Location | Read Permission | Write Permission |
|---|---|---|
| Root | Denied by default | Denied by default |
| /waterLevel | Authenticated users | Denied |
| /sensorData | Authenticated users | Authorized device account only |

The configured client database rules
allow authenticated users to retrieve
monitoring information.

Only the designated device account
is authorized to modify the
sensorData node through these rules.

The current rules do not distinguish
between different authenticated
viewer roles.

Successful authenticated device
uploads were demonstrated during
system testing.

However, complete negative permission
testing and unauthorized access
verification were not independently
documented.

Overall access control verification
status: PARTIALLY VERIFIED.

The configured permissions must not
be interpreted as independently
verified protection against all
unauthorized access attempts.

---

## 14. Database Write Implementation

The ESP32 transmits processed
monitoring information to the
following database path:

```text
/sensorData
```

The database upload includes:

- Ultrasonic distance.
- Water level percentage.
- Current water flow rate.
- Accumulated water volume.
- Current flow status.
- Firebase server timestamp.

The firmware updates the latest
monitoring record instead of
creating a separate permanent
record for every measurement.

---

## 15. Database Upload Conditions

The ESP32 attempts a database
upload when the following
conditions are satisfied:

1. Wi-Fi connectivity is available.
2. Firebase authentication is ready.
3. Sensor readings are available.
4. The configured upload interval
   has been reached.
5. No previous upload is pending.

These conditions help manage
database communication and
prevent overlapping upload requests.

If the required conditions are
not satisfied, cloud transmission
is deferred.

---

## 16. Database Update Frequency

| Operation | Configured Interval |
|---|---|
| Sensor Measurement | 1 second |
| Firebase Data Upload | 5 seconds |
| Dashboard Update | Based on available database changes |

The ESP32 processes sensor measurements
approximately every second.

The latest available measurements are
scheduled for Firebase transmission
approximately every five seconds.

Actual database updates may be
affected by:

- Wireless network availability.
- Internet connectivity.
- Firebase authentication readiness.
- Database operation status.
- Communication delays.
- Completion of previous upload requests.

### 16.1 Update Frequency Verification

| Evaluation | Recorded Result | Status |
|---|---|---|
| Sensor measurement interval | Configured at 1 second | Configured |
| Firebase upload interval | Configured at 5 seconds | Configured |
| Successful database transmission | Sensor data uploads demonstrated | PASS |
| Dashboard synchronization | Monitoring values successfully displayed | PASS |
| Actual upload interval measurement | Formal timing measurements unavailable | NOT VERIFIED |
| End-to-end transmission latency | Formal latency measurements unavailable | NOT VERIFIED |
| Packet-loss measurement | Formal measurement records unavailable | NOT VERIFIED |

The five-second interval represents
the intended firmware upload schedule.

It does not guarantee that every
database update or dashboard refresh
occurs exactly five seconds apart.

---

## 17. Timestamp Implementation

The lastUpdated field records
the latest database update time.

The firmware uses a Firebase
server-generated timestamp rather
than relying solely on a manually
configured local clock value.

The timestamp is represented as
milliseconds since the Unix epoch.

The timestamp supports:

- Identification of the latest update.
- Monitoring data freshness.
- Connectivity troubleshooting.
- Detection of potentially outdated
  monitoring information.

The timestamp alone does not guarantee
that the physical sensor is operating
correctly.

---

## 18. Web Application Database Integration

The web application uses Firebase
client-side services to retrieve
monitoring information.

The general integration process is:

1. Initialize the Firebase application.
2. Establish authenticated access.
3. Connect to Firebase Realtime Database.
4. Reference the sensorData node.
5. Receive available monitoring values.
6. Validate the retrieved measurements.
7. Update the dashboard interface.
8. Evaluate applicable warning conditions.

The database provides the latest
monitoring information to the
application without requiring
a separate custom backend server.

---

## 19. Database Communication Flow

```mermaid
flowchart TD
    A[Acquire Sensor Measurements] --> B[Process Data Using ESP32]
    B --> C{Wi-Fi Available?}
    C -->|No| D[Defer Cloud Upload]
    C -->|Yes| E{Firebase Ready?}
    E -->|No| D
    E -->|Yes| F{Upload Due and No Pending Request?}
    F -->|No| D
    F -->|Yes| G[Prepare JSON Payload]
    G --> H[Apply Database Security Rules]
    H --> I{Write Authorized?}
    I -->|No| J[Reject Database Write]
    I -->|Yes| K[Update sensorData Node]
    K --> L[Record Server Timestamp]
    L --> M[Authorized Web Application Receives Data]
    M --> N[Update Dashboard and Alerts]
    D --> A
    J --> A
    N --> A

    classDef process fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef decision fill:#fef3c7,color:#78350e,stroke:#d97706
    classDef cloud fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef error fill:#fee2e2,color:#991b1b,stroke:#dc2626

    class A,B,G,N process
    class C,E,F,I decision
    class H,K,L,M cloud
    class D,J error
```

The flowchart illustrates the
simplified database communication
and access control process.

---

## 20. Data Storage and Retention

The current database implementation
maintains the latest available
sensorData record.

Each successful upload replaces
the previous monitoring record.

The current database structure
does not include:

- Permanent individual measurement records.
- Daily monitoring archives.
- Monthly irrigation reports.
- Long-term alert archives.
- Multiple irrigation location records.

The web application provides
recent monitoring information,
but this must not be interpreted
as permanent historical database storage.

The accumulated water volume is
maintained by the ESP32 during
the current operating session
and resets when the device restarts.

---

## 21. Invalid Data Handling

The firmware checks the validity
of ultrasonic sensor measurements.

When an ultrasonic measurement
is invalid, the corresponding
distance and waterLevel values
are represented as null in
the transmitted payload.

Firebase may remove or omit
fields containing null values.

The monitoring application should
distinguish unavailable measurements
from valid zero-value readings.

| Measurement Condition | Expected Representation |
|---|---|
| Valid distance measurement | Numerical distance in centimeters |
| Valid water level measurement | Numerical percentage from 0% to 100% |
| Valid empty water level | 0% |
| Invalid ultrasonic measurement | Null in the transmitted payload |
| Null database field | Field may be absent from the stored record |
| No detected water flow | 0 L/min and NO FLOW status |

A valid zero water level and an
unavailable water level measurement
represent different conditions.

### 21.1 Verification Status

| Evaluation | Status |
|---|---|
| Firmware invalid measurement handling | Implemented |
| Normal sensor data transmission | PASS |
| Invalid data transmission testing | NOT VERIFIED |
| Dashboard handling of missing fields | NOT VERIFIED |
| Complete end-to-end invalid data handling | NOT VERIFIED |

The expected invalid data behavior
is based on the documented firmware
implementation.

Complete independent testing of
invalid measurement handling was
not established in the available
system testing records.

---

## 22. Database Connectivity Limitations

When internet connectivity becomes
unavailable, the ESP32 cannot
successfully transmit new monitoring
information to Firebase.

The database may retain the last
successfully transmitted record.

Therefore, an existing database
record does not necessarily indicate
that the ESP32 is currently online.

The latest update timestamp should
be considered when evaluating
the freshness of monitoring data.

The current implementation does
not include permanent offline
data buffering or automatic
recovery of every missed measurement.

---

## 23. Database Security Considerations

The following security practices
are applied or recommended:

- Use Firebase Authentication.
- Deny unrestricted database access.
- Restrict sensor data writing.
- Use HTTPS/TLS communication.
- Verify cloud server certificates.
- Protect device account passwords.
- Exclude service account private keys
  from public repositories.
- Review Firebase API key restrictions.
- Maintain secure project account access.
- Review database permissions regularly.

The Firebase Web API key identifies
the Firebase project and does not
independently authorize access
to protected monitoring information.

Database security depends on
authentication, appropriate access
control rules, and secure configuration.

---

## 24. Database Testing and Verification Results

| Test ID | Database Test | Recorded Result | Status |
|---|---|---|---|
| DB-01 | Device authentication | ESP32 successfully authenticated with Firebase | PASS |
| DB-02 | Authorized database write | Successful sensorData uploads recorded | PASS |
| DB-03 | Unauthorized database write | Write restrictions configured; negative testing unavailable | NOT VERIFIED |
| DB-04 | Authenticated database read | Dashboard monitoring demonstrated; complete access testing unavailable | PARTIALLY VERIFIED |
| DB-05 | Unauthenticated database read | Read restrictions configured; negative testing unavailable | NOT VERIFIED |
| DB-06 | Sensor data structure | Expected fields observed in recorded database sample | PASS |
| DB-07 | Database update interval | Five-second upload interval configured; actual timing not formally measured | NOT VERIFIED |
| DB-08 | Timestamp verification | Server timestamp observed; repeated timestamp verification unavailable | PARTIALLY VERIFIED |
| DB-09 | Invalid sensor data handling | Firmware handling implemented; complete testing unavailable | NOT VERIFIED |
| DB-10 | Network interruption | Monitoring interruption and disconnected status observed | PASS |
| DB-11 | Network recovery | Monitoring resumed after connectivity restoration | PASS |
| DB-12 | Dashboard integration | Water level and flow readings successfully displayed | PASS |

### 24.1 Database Testing Status Summary

| Status | Number of Test Cases |
|---|---:|
| Total Listed Database Test Cases | 12 |
| PASS | 6 |
| PARTIALLY VERIFIED | 2 |
| NOT VERIFIED | 4 |
| Recorded Final FAIL | 0 |

The recorded results demonstrate
functional database communication
between the ESP32, Firebase,
and the AgriMonitor web application.

The classifications are based on
available development and system
implementation records.

The absence of recorded final
failures does not establish that
the database implementation is
free from defects or vulnerabilities.

These results must not be interpreted
as an overall database reliability
or security effectiveness percentage.

### 24.2 Additional Database Verification

| Evaluation | Status |
|---|---|
| Remote monitoring through separate networks | PASS |
| Normal secure Firebase communication | PASS |
| Complete database access control verification | PARTIALLY VERIFIED |
| Formal transmission latency measurement | NOT VERIFIED |
| Formal packet-loss measurement | NOT VERIFIED |
| Long-duration database reliability | NOT VERIFIED |
| Database field validation rules | Not implemented |
| Permanent historical database storage | Not implemented |

The observations in this section
overlap with firmware, software,
security, integration, and
connectivity testing records.

They must not be counted as
additional independent experiments.

---


## 25. Database Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Database not updating | ESP32 or network unavailable | Check device power and Wi-Fi |
| Authentication failed | Incorrect device credentials | Verify private Firebase configuration |
| Permission denied | Database security rule restriction | Verify authentication and authorized UID |
| Missing waterLevel field | Invalid ultrasonic measurement | Check sensor readings and calibration |
| Incorrect flowRate | Sensor processing issue | Check pulse detection and calibration |
| Outdated timestamp | No recent successful upload | Check Firebase communication |
| Dashboard data unavailable | Authentication or connectivity issue | Verify browser session and database access |
| TLS connection failure | Certificate or system time issue | Check NTP synchronization and trusted certificates |

---

## 26. Database Maintenance

The following maintenance procedures
are recommended:

- Review database security rules.
- Verify authorized device accounts.
- Monitor database usage.
- Maintain backups of configuration files.
- Review unexpected database changes.
- Verify monitoring field consistency.
- Protect authentication credentials.
- Review API key restrictions.
- Document database structure changes.
- Verify dashboard compatibility after
  database modifications.

Existing database nodes must not
be removed without checking their
relationship with the web application.

---

## 27. Database Limitations

## 27. Database Limitations

The current database implementation
has the following limitations:

- Requires internet connectivity.
- Depends on Firebase service availability.
- Stores the latest monitoring record
  instead of a complete historical archive.
- Does not include permanent offline storage.
- Does not automatically recover every
  missed measurement after network interruption.
- Does not preserve accumulated water
  volume across ESP32 restarts.
- Supports a single monitoring prototype.
- Does not implement separate viewer roles.
- Does not independently validate every
  sensor field through database rules.
- Complete unauthorized database access
  testing was not independently documented.
- Actual database update intervals
  were not formally measured.
- Formal end-to-end latency and
  packet-loss measurements were not established.
- Complete invalid sensor data handling
  was not independently verified.
- Long-duration database reliability
  was not formally evaluated.
- Comprehensive security verification
  remains incomplete.
- Does not provide automatic irrigation
  actuator control.

The current database implementation
supports the monitoring requirements
of the controlled AgriMonitor prototype.

The available functional results
must be interpreted within these
implementation and testing limitations.

---


## 28. Future Database Enhancements

Possible future improvements include:

- Timestamp-based historical records.
- Daily and monthly water usage summaries.
- Permanent alert history.
- Multiple irrigation monitoring locations.
- Role-based access control.
- Additional database validation rules.
- Device health monitoring records.
- Offline data synchronization.
- Downloadable monitoring reports.
- Persistent accumulated water volume.

These enhancements are proposed
improvements and are not included
as completed features of the
current database implementation.

---

## 29. Related Documentation

- [Firmware Implementation](firmware-implementation.md)
- [Web Application Implementation](web-application-implementation.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [Database Structure](https://github.com/josielderosa-mabini/agrimonitor/blob/main/database/database-structure.md)
- [Database Security Rules](https://github.com/josielderosa-mabini/agrimonitor/blob/main/database/database.rules.json)
- [AgriMonitor System Repository](https://github.com/josielderosa-mabini/agrimonitor)
- [Live Web Application](https://josielderosa-mabini.github.io/agrimonitor/index.html)
- [Communication and Connectivity](communication-and-connectivity.md)
- [System Integration](system-integration.md)
- [Security Implementation](security-implementation.md)
- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

---

## 30. Conclusion

Firebase Realtime Database serves
as the cloud-based communication
and data storage platform of
AgriMonitor.

The database receives processed
sensor measurements from the ESP32
and makes the latest monitoring
information available to the
web application.

Firebase Authentication, database
security rules, and secure network
communication support controlled
access to monitoring information.

The database implementation provides
the foundation for cloud-based
irrigation monitoring and web-based
alerts within the scope of the
AgriMonitor prototype.
