# System Integration Documentation

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

System integration is the process of connecting
the individual hardware and software components
of AgriMonitor into a unified IoT-based
irrigation monitoring system.

The integration combines sensor measurements,
microcontroller processing, wireless communication,
cloud database services, and web-based monitoring.

Each component performs a specific function
that contributes to the overall operation
of the system.

---

## 2. System Integration Objectives

The system integration aims to:

- Connect the water level and water flow
  sensors to the ESP32 microcontroller.
- Process raw sensor measurements.
- Apply the configured calibration parameters.
- Establish wireless network connectivity.
- Transmit monitoring information to Firebase.
- Connect the cloud database to the web application.
- Display updated monitoring information.
- Provide web-based warning notifications.
- Support desktop and mobile monitoring.
- Enable independent prototype operation
  using a USB power adapter.

---

## 3. Integrated System Components

| Component | Technology | Integration Purpose |
|---|---|---|
| Water Level Sensor | HC-SR04 | Water surface distance measurement |
| Water Flow Sensor | YF-S201 | Water flow pulse detection |
| Microcontroller | ESP32 | Sensor processing and communication |
| Logic Level Converter | Four-channel HV/LV converter | Signal voltage compatibility |
| Breadboard | Single breadboard | Electrical connections |
| Power Supply | USB power adapter | Independent device operation |
| Embedded Software | Arduino C/C++ | Hardware control and data processing |
| Network Configuration | WiFiManager | Wireless connection management |
| Authentication | Firebase Authentication | Controlled database access |
| Cloud Database | Firebase Realtime Database | Monitoring data storage and synchronization |
| Web Application | HTML, CSS, JavaScript | User-facing monitoring interface |
| Web Hosting | GitHub Pages | Online application accessibility |

---

## 4. System Integration Architecture

```mermaid
flowchart TD
    subgraph A["Physical Monitoring Layer"]
        A1[Water Container]
        A2[HC-SR04 Ultrasonic Sensor]
        A3[Water Outlet and Hose]
        A4[YF-S201 Water Flow Sensor]

        A1 --> A2
        A3 --> A4
    end

    subgraph B["Embedded Processing Layer"]
        B1[Logic Level Converter]
        B2[ESP32 Microcontroller]
        B3[Sensor Data Processing]
        B4[USB Power Adapter]

        B1 --> B2
        B4 --> B2
        B2 --> B3
    end

    subgraph C["Communication Layer"]
        C1[WiFiManager]
        C2[Wi-Fi Router or Hotspot]
        C3[Internet Connection]
        C4[HTTPS and TLS]

        C1 --> C2
        C2 --> C3
        C3 --> C4
    end

    subgraph D["Cloud Services Layer"]
        D1[Firebase Authentication]
        D2[Firebase Realtime Database]
        D3[sensorData]

        D1 -.-> D2
        D2 --> D3
    end

    subgraph E["Application Layer"]
        E1[GitHub Pages]
        E2[AgriMonitor Web Application]
        E3[Dashboard and Monitoring]
        E4[Monitoring History]
        E5[Web-Based Alerts]
        E6[System Information]

        E1 --> E2
        E2 --> E3
        E2 --> E4
        E2 --> E5
        E2 --> E6
    end

    subgraph F["User Layer"]
        F1[Small-Scale Farmers]
        F2[Farm Owners]
        F3[Agricultural Workers]
    end

    A2 --> B1
    A4 --> B1
    B3 --> C1
    C4 --> D2
    D1 -.-> B2
    D1 -.-> E2
    D3 --> E2

    E2 --> F1
    E2 --> F2
    E2 --> F3

    classDef physical fill:#fef3c7,color:#78350f,stroke:#d97706
    classDef embedded fill:#166534,color:#ffffff,stroke:#14532d
    classDef network fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef cloud fill:#e0e7ff,color:#3730a3,stroke:#6366f1
    classDef application fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef user fill:#f3e8ff,color:#581c87,stroke:#9333ea

    class A1,A2,A3,A4 physical
    class B1,B2,B3,B4 embedded
    class C1,C2,C3,C4 network
    class D1,D2,D3 cloud
    class E1,E2,E3,E4,E5,E6 application
    class F1,F2,F3 user
```

The diagram represents the logical integration
of the major system components.

Detailed electrical connections are provided
in the hardware wiring documentation.

---

## 5. System Integration Layers

### 5.1 Physical Monitoring Layer

The physical monitoring layer consists
of the water container, water outlet,
hose, ultrasonic sensor, and water
flow sensor.

This layer provides the physical
measurements required by the system.

### 5.2 Embedded Processing Layer

The embedded processing layer consists
of the ESP32, logic level converter,
breadboard, and embedded firmware.

It receives sensor signals and converts
them into meaningful monitoring values.

### 5.3 Communication Layer

The communication layer establishes
wireless network connectivity and
secure communication with Firebase.

### 5.4 Cloud Services Layer

The cloud services layer provides
authentication, database access control,
and storage of the latest monitoring
information.

### 5.5 Application Layer

The application layer retrieves and
presents monitoring information through
the AgriMonitor web interface.

### 5.6 User Layer

The user layer represents the intended
users who access the monitoring system
through compatible desktop or mobile
web browsers.

---

## 6. Hardware Integration

### 6.1 Ultrasonic Sensor Integration

The HC-SR04 ultrasonic sensor is
positioned above the water container
to measure the distance between
the sensor and the water surface.

The ESP32 processes the measured
distance and converts it into a
water level percentage.

### 6.2 Water Flow Sensor Integration

The YF-S201 water flow sensor is
connected to the monitored water
outlet using compatible hoses
and fittings.

The sensor generates electrical
pulses when water passes through
its internal rotor.

The ESP32 processes these pulses
to calculate the flow rate and
estimated accumulated water volume.

### 6.3 Logic Level Converter Integration

The four-channel logic level converter
provides voltage compatibility between
the sensor output signals and the
ESP32 input pins.

The ultrasonic echo and water flow
signals require appropriate voltage
conversion before reaching the ESP32.

### 6.4 Breadboard Integration

The prototype uses one breadboard
to organize the required electrical
connections.

Jumper wires connect the sensors,
logic level converter, and ESP32.

All connected components must maintain
a common ground reference.

### 6.5 Power Supply Integration

During development, the ESP32 was
connected to a laptop for programming,
serial monitoring, and calibration.

The current prototype uses a USB
power adapter for independent
device operation.

---

## 7. Hardware Interface Configuration

| Component | ESP32 Connection | Function |
|---|---|---|
| HC-SR04 TRIG | GPIO25 | Trigger signal output |
| HC-SR04 ECHO | GPIO26 | Echo signal input through voltage conversion |
| YF-S201 Signal | GPIO27 | Flow pulse input through voltage conversion |
| Logic Level Converter LV | 3.3V | Low-voltage reference |
| Logic Level Converter HV | 5V Supply | High-voltage reference |
| Ground Connections | Common GND | Electrical reference |
| USB Power Adapter | ESP32 USB Port | Device power supply |

The hardware interface configuration
must remain consistent with the
GPIO definitions in the firmware.

---

## 8. Firmware Integration

The ESP32 firmware integrates the
following functional components:

- Hardware initialization.
- Ultrasonic distance acquisition.
- Interrupt-based flow pulse counting.
- Water level calculation.
- Flow rate calculation.
- Accumulated water volume calculation.
- Flow status determination.
- Wi-Fi configuration.
- Network time synchronization.
- Firebase authentication.
- Secure database communication.
- Local HTTP server operation.

These functions operate together
to support continuous monitoring.

---

## 9. Sensor Calibration Integration

The firmware uses the following
calibration parameters:

| Sensor | Parameter | Value |
|---|---|---:|
| HC-SR04 | Empty Reference Distance | 22.16 cm |
| HC-SR04 | Full Reference Distance | 5.90 cm |
| YF-S201 | Calibration Factor | 7.7167 |
| YF-S201 | Pulses per Liter | 463.0 |

The ultrasonic reference distances
are used to calculate the water
level percentage.

The water flow calibration parameters
are based on three recorded
one-liter calibration trials.

These parameters are incorporated
into the firmware data processing
functions.

---

## 10. Sensor Data Processing

### 10.1 Water Level Calculation

Water Level (%) =

((Empty Distance - Measured Distance) /
(Empty Distance - Full Distance)) x 100

The calculated water level is
restricted to a range of 0% to 100%.

Invalid ultrasonic measurements
are represented as unavailable.

### 10.2 Water Flow Calculation

Pulse Frequency (Hz) =

Pulse Count / Elapsed Time in Seconds

Flow Rate (L/min) =

Pulse Frequency / 7.7167

### 10.3 Accumulated Water Volume

Total Water Volume (L) =

Accumulated Pulse Count / 463.0

The accumulated water volume
represents the estimated volume
during the current operating session.

### 10.4 Flow Status

| Detected Condition | Status |
|---|---|
| Positive water flow rate | FLOWING |
| Zero detected water flow | NO FLOW |

The flow status indicates detected
water movement rather than the
specific cause of a flow condition.

---

## 11. Network Integration

The ESP32 uses its built-in Wi-Fi
capability to connect to a compatible
wireless network.

WiFiManager provides the configuration
mechanism for establishing wireless
connectivity.

| Configuration | Value |
|---|---|
| Wi-Fi Frequency | 2.4 GHz |
| Operating Mode | Station Mode |
| Configuration Access Point | AgriMonitor-Setup |
| Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| Automatic Reconnection | Enabled |

After establishing internet connectivity,
the ESP32 synchronizes its system time
and initializes secure communication
with Firebase services.

Actual network credentials are excluded
from public documentation.

---

## 12. Cloud Service Integration

### 12.1 Firebase Authentication

The ESP32 authenticates using a
dedicated device account.

The web application establishes
authorized access according to
the configured Firebase
authentication requirements.

### 12.2 Firebase Realtime Database

The Firebase Realtime Database
receives processed sensor information
from the ESP32.

| Configuration | Description |
|---|---|
| Project ID | agrimonitor-iot |
| Database Region | asia-southeast1 |
| Primary Data Node | /sensorData |
| Communication Protocol | HTTPS/TLS |
| Data Format | JSON |

The database provides the communication
layer between the monitoring device
and the web application.

### 12.3 Database Access Control

The current database rules restrict
sensorData writing to the authorized
device account.

Authenticated users are permitted
to retrieve monitoring information
according to the configured rules.

---

## 13. Integrated Data Structure

The ESP32 and web application
communicate through the following
monitoring data fields:

| Field | Data Source | Application Purpose |
|---|---|---|
| distance | HC-SR04 and ESP32 | Distance measurement information |
| waterLevel | ESP32 calculation | Water level monitoring |
| flowRate | YF-S201 and ESP32 | Water flow monitoring |
| totalWater | ESP32 pulse accumulation | Estimated water volume |
| status | ESP32 flow evaluation | Current flow condition |
| lastUpdated | Firebase server | Latest update information |

The primary database node stores
the latest available monitoring
record.

The database does not maintain
a permanent individual record
of every measurement.

---

## 14. Web Application Integration

The AgriMonitor web application
uses HTML, CSS, and JavaScript
to present monitoring information.

Firebase client-side services
provide access to the cloud
database.

The application is hosted using
GitHub Pages.

Application URL:

https://josielderosa-mabini.github.io/agrimonitor/index.html

The web application integrates
the following monitoring modules:

| Module | Integration Function |
|---|---|
| Dashboard | Presents monitoring overview |
| Monitoring | Displays water level and flow rate |
| History | Presents recent monitoring trends |
| Alerts | Displays applicable warning conditions |
| System | Presents system information |

The application source also includes
login, registration, profile,
and settings interfaces.

The availability of individual
account-related operations depends
on the deployed application version.

---

## 15. Alert Mechanism Integration

The alert mechanism uses the
available monitoring information
to identify predefined conditions.

| Monitoring Condition | Intended Application Response |
|---|---|
| Water level below 25% | Display low water level warning |
| Zero detected water flow | Display no-flow warning or status |
| Valid readings within normal conditions | Present normal monitoring information |
| Invalid or unavailable measurement | Indicate unavailable monitoring information |

The alert mechanism supports
user awareness and manual
irrigation decision-making.

A no-flow condition does not
necessarily indicate a system
failure because water flow
may be intentionally stopped.

The current prototype does not
automatically activate or deactivate
a water pump or irrigation valve.

---

## 16. System Update Intervals

| System Operation | Configured Interval |
|---|---|
| Sensor Data Acquisition | 1 second |
| Firebase Data Transmission | 5 seconds |
| Dashboard Update | Based on available database changes |
| Alert Evaluation | Based on received monitoring information |

The ESP32 processes sensor
measurements approximately
every second.

The firmware attempts to upload
the latest available readings
approximately every five seconds.

The web application receives
available database updates.

Actual end-to-end communication
delays may vary depending on
network conditions and service
availability.

---

## 17. End-to-End System Operation

The integrated system operates
through the following sequence:

1. The USB power adapter supplies
   power to the ESP32.
2. The ESP32 initializes the
   connected hardware and firmware.
3. The ESP32 establishes Wi-Fi
   connectivity through WiFiManager.
4. Network time synchronization
   is performed.
5. Secure Firebase communication
   is initialized.
6. The ultrasonic sensor measures
   the distance to the water surface.
7. The water flow sensor generates
   pulses during water movement.
8. The ESP32 processes the
   collected sensor measurements.
9. The calculated monitoring
   values are prepared for transmission.
10. The ESP32 verifies the
    required upload conditions.
11. The latest sensor data is
    transmitted to Firebase.
12. Firebase applies the configured
    database access control rules.
13. The monitoring record is updated.
14. The authorized web application
    retrieves available monitoring data.
15. The dashboard presents the
    updated monitoring information.
16. Applicable warning conditions
    are evaluated and displayed.
17. The user observes the monitoring
    information and determines
    whether manual action is required.
18. The system continues monitoring.

---

## 18. End-to-End Integration Flowchart

```mermaid
flowchart TD
    A([Power On]) --> B[Initialize Hardware and Firmware]
    B --> C[Establish Wi-Fi Connection]
    C --> D{Connection Successful?}

    D -->|No| E[Configure Network or Restart]
    E --> C

    D -->|Yes| F[Synchronize Time and Initialize Firebase]
    F --> G[Acquire Sensor Measurements]
    G --> H[Process Water Level and Flow Data]
    H --> I[Update Local Monitoring Information]

    I --> J{Cloud Upload Due and Ready?}
    J -->|No| G
    J -->|Yes| K[Transmit Latest Data to Firebase]

    K --> L{Database Write Successful?}
    L -->|No| M[Continue Monitoring and Handle Failure]
    M --> G

    L -->|Yes| N[Update sensorData Record]
    N --> O[Web Application Receives Available Data]
    O --> P[Display Monitoring Information]
    P --> Q{Warning Condition Detected?}

    Q -->|Yes| R[Display Web-Based Alert]
    Q -->|No| S[Display Normal Monitoring Information]

    R --> T[User Observes System Condition]
    S --> T
    T --> G

    classDef start fill:#166534,color:#ffffff,stroke:#14532d
    classDef process fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef decision fill:#fef3c7,color:#78350e,stroke:#d97706
    classDef cloud fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef warning fill:#fee2e2,color:#991b1b,stroke:#dc2626

    class A start
    class B,G,H,I,P,S,T process
    class D,J,L,Q decision
    class C,F,K,N,O cloud
    class E,M,R warning
```

The flowchart illustrates the logical
end-to-end operation of AgriMonitor.

The ESP32 and web application operate
independently while exchanging information
through Firebase.

User interaction is not required
for every sensor measurement.

---

## 19. Local Monitoring Integration

The ESP32 includes a local HTTP
server for technical verification
and troubleshooting.

| Endpoint | Purpose |
|---|---|
| / | Device availability verification |
| /data | Current sensor information in JSON format |

The local server operates on port 80.

Local access requires network
reachability between the ESP32
and the viewing device.

The local monitoring interface
is separate from the hosted
AgriMonitor web application.

The local endpoints do not include
Firebase Authentication and must
not be directly exposed to the
public internet.

---

## 20. System Integration Development Stages

The following stages describe the
development and integration activities
of the AgriMonitor prototype.

### Stage 1: Initial Hardware Preparation

- Preparation of the ESP32.
- Preparation of sensors and wiring.
- Initial electrical connection checks.
- Verification of programming tools.

### Stage 2: Individual Sensor Development

- Initial water level sensor testing.
- Water flow sensor pulse detection.
- Identification of sensor signal issues.
- Evaluation of sensor readings.

### Stage 3: Hardware Configuration Improvement

- Integration of the logic level converter.
- Improvement of electrical connections.
- Adoption of the HC-SR04 ultrasonic sensor.
- Finalization of the sensor GPIO assignments.

### Stage 4: Sensor Calibration

- Configuration of ultrasonic reference distances.
- Water flow calibration using reference volumes.
- Calculation of updated calibration parameters.
- Integration of calibration values into the firmware.

### Stage 5: Web Application Development

- Development of the monitoring dashboard.
- Creation of monitoring modules.
- Development of history visualization.
- Development of web-based alerts.
- Improvement of desktop and mobile layouts.

### Stage 6: Cloud and Network Integration

- Configuration of Wi-Fi connectivity.
- Integration of WiFiManager.
- Configuration of Firebase Authentication.
- Integration of Firebase Realtime Database.
- Configuration of secure cloud communication.

### Stage 7: End-to-End Integration

- Connection of sensor processing
  to the cloud database.
- Connection of database information
  to the web application.
- Verification of monitoring data availability.
- Preparation of independent power operation.

### Stage 8: Documentation and Evaluation

- Preparation of technical documentation.
- Organization of source code repositories.
- Preparation of testing procedures.
- Collection of available testing evidence.
- Preparation for final system demonstration.

These stages summarize the major
development activities rather than
an exact chronological activity log.

Detailed dates and individual group
contributions must be recorded in
the project management documentation.

---

## 21. Integration Issues and Resolutions

| Identified Issue | Resolution or Improvement |
|---|---|
| Limited breadboard connection space | Improved circuit arrangement and jumper wire connections |
| Loose electrical connections | Used compatible jumper wires |
| Water flow sensor initially reported zero readings | Checked power, ground, and signal connections |
| Sensor signal voltage compatibility | Integrated a logic level converter |
| Flow measurement differences | Conducted calibration trials and updated calibration parameters |
| Initial water level sensing limitations | Adopted an ultrasonic distance-based measurement approach |
| ESP32 upload and COM port issues | Reconnected the device and selected the available port |
| Wireless configuration requirements | Integrated WiFiManager |
| Dependence on laptop power | Adopted a compatible USB power adapter |
| Mobile dashboard layout requirements | Improved responsive navigation and card presentation |
| Cloud data access requirements | Integrated Firebase Authentication and database security rules |

The table summarizes previously
encountered development concerns
and corresponding improvements.

Detailed issue records and supporting
evidence are maintained separately.

---

## 22. Integration Testing Requirements

| Test ID | Integration Test | Expected Result |
|---|---|---|
| INT-01 | Ultrasonic sensor to ESP32 | Valid distance readings are processed |
| INT-02 | Flow sensor to ESP32 | Flow pulses are detected and processed |
| INT-03 | Sensor calibration integration | Configured calibration values are applied |
| INT-04 | ESP32 to Wi-Fi network | Wireless connection is established |
| INT-05 | ESP32 to Firebase Authentication | Authorized device session is established |
| INT-06 | ESP32 to Firebase Database | Latest sensorData record is updated |
| INT-07 | Firebase to web application | Available monitoring information is retrieved |
| INT-08 | Water level to dashboard | Water level percentage is displayed |
| INT-09 | Flow rate to dashboard | Current flow rate is displayed |
| INT-10 | Monitoring data to alerts | Applicable warning condition is displayed |
| INT-11 | Monitoring data to history | Recent readings are presented |
| INT-12 | USB adapter to ESP32 | Device operates without continuous laptop connection |
| INT-13 | Mobile browser integration | Monitoring interface remains accessible |
| INT-14 | Network interruption and recovery | Uploads resume when required conditions are restored |
| INT-15 | Unauthorized database access | Unauthorized operations are rejected |

The table defines the integration
verification requirements.

The expected results must not be
interpreted as completed or passed
test results without supporting
testing evidence.

---

## 23. Integration Acceptance Criteria

The integrated prototype should
satisfy the following criteria:

- Both sensors provide usable measurements.
- The ESP32 processes the measurements.
- Calibration parameters are applied.
- Wireless connectivity is established.
- Firebase receives monitoring information.
- The web application retrieves available data.
- Water level and flow rate are displayed.
- Predefined warning conditions are presented.
- The system supports independent USB power.
- The monitoring interface is accessible
  through compatible web browsers.

Final acceptance must be supported
by documented verification results.

---

## 24. System Integration Security

The integrated system uses or
requires the following security
measures:

- Firebase Authentication.
- Restricted database write permissions.
- Secure HTTPS/TLS communication.
- Trusted root certificate verification.
- Protection of device account passwords.
- Protection of wireless network credentials.
- Sanitized public firmware configuration.
- Restricted access to project accounts.
- Review of Firebase API key restrictions.
- Protection of local HTTP endpoints
  from direct public internet exposure.

The security configuration must
be reviewed whenever the hardware,
firmware, database, or application
configuration changes.

---

## 25. Integration Failure Handling

| Failure Condition | System Behavior or Required Response |
|---|---|
| Invalid ultrasonic measurement | Represent measurement as unavailable |
| No detected flow | Report zero flow and NO FLOW status |
| Wi-Fi connection unavailable | Defer cloud transmission and attempt reconnection |
| Firebase authentication unavailable | Defer database upload |
| Unauthorized database write | Firebase rejects the operation |
| Database upload failure | Continue monitoring and handle communication failure |
| Outdated database information | Check the latest update timestamp |
| Power interruption | Device operation stops until power is restored |
| ESP32 restart | Reinitialize the system and accumulated water volume |

The current implementation includes
basic communication recovery and
sensor validation mechanisms.

These mechanisms do not guarantee
uninterrupted operation under all
possible failure conditions.

---

## 26. Integrated System Output

The AgriMonitor prototype provides
the following monitoring outputs:

- Water surface distance measurement.
- Calculated water level percentage.
- Current water flow rate.
- Estimated accumulated water volume.
- Current flow status.
- Latest database update timestamp.
- Web-based monitoring information.
- Recent monitoring visualization.
- Applicable web-based alerts.
- Local device monitoring endpoints.

These outputs support the intended
monitoring functions of the project.

The prototype does not provide
automatic irrigation actuator control.

---

## 27. System Integration Limitations

The current integrated prototype
has the following limitations:

- Supports one water level monitoring point.
- Supports one water flow monitoring point.
- Requires continuous electrical power.
- Requires Wi-Fi and internet connectivity
  for cloud-based monitoring.
- Depends on Firebase service availability.
- Does not include permanent offline storage.
- Does not maintain a complete historical
  database archive.
- Accumulated water volume resets after
  an ESP32 restart.
- Does not include automatic pump control.
- Does not include automatic valve control.
- Does not include SMS or email notifications.
- Requires additional long-term reliability
  and field-based evaluation.

The prototype is intended to demonstrate
the feasibility of IoT-based irrigation
monitoring within a controlled setup.

Actual agricultural field performance
has not yet been established through
comprehensive field testing.

---

## 28. Future System Integration Improvements

Possible future improvements include:

- Multiple water level and flow sensors.
- Automatic water pump integration.
- Automatic irrigation valve integration.
- Solar power and battery backup.
- Permanent historical data storage.
- Offline data buffering.
- Mobile push notifications.
- Configurable monitoring thresholds.
- Advanced device health monitoring.
- Multiple farm monitoring locations.
- Improved weather-resistant enclosure.
- Long-term agricultural field evaluation.

These improvements are proposed
future enhancements and are not
included as completed functions
of the current prototype.

---

## 29. Related Documentation

- [Firmware Implementation](firmware-implementation.md)
- [Web Application Implementation](web-application-implementation.md)
- [Database Implementation](database-implementation.md)
- [Communication and Connectivity](communication-and-connectivity.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [AgriMonitor System Repository](https://github.com/josielderosa-mabini/agrimonitor)
- [Live Web Application](https://josielderosa-mabini.github.io/agrimonitor/index.html)

---

## 30. Conclusion

The AgriMonitor system integration
combines physical sensors, ESP32
firmware, wireless communication,
Firebase services, and a web-based
monitoring application.

The integrated architecture allows
sensor measurements to be processed
and transmitted to a cloud database
for presentation through the
AgriMonitor web interface.

The system supports water level
monitoring, water flow monitoring,
and web-based warning conditions.

The integrated prototype provides
a technical foundation for accessible
irrigation monitoring and informed
decision-making for small-scale
agricultural applications.

Further testing and field evaluation
are necessary to establish the
long-term performance and reliability
of the system.
