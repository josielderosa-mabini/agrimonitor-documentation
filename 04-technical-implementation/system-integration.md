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
serial monitoring, and sensor calibration.

The final prototype uses a USB
power adapter for independent
device operation.

| Configuration | Description |
|---|---|
| Power Source | USB power adapter |
| Rated Output Voltage | 5V |
| Rated Output Current | 2.4A |
| Power Connection | ESP32 USB port |
| Operating Configuration | Independent of laptop connection |

The voltage and current ratings
are based on the power adapter
label.

The actual electrical current
consumption of the integrated
prototype was not formally measured.

Independent power operation
was successfully demonstrated
while the development laptop
was turned off.

The ESP32 continued transmitting
monitoring information to Firebase,
allowing remote dashboard access.

Verification Status: PASS

Long-duration power stability
and electrical consumption
remain unverified.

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

### 9.1 Configured Calibration Parameters

| Sensor | Parameter | Value |
|---|---|---:|
| HC-SR04 | Empty Reference Distance | 22.16 cm |
| HC-SR04 | Full Reference Distance | 5.90 cm |
| HC-SR04 | Calibrated Distance Span | 16.26 cm |
| YF-S201 | Calibration Factor | 7.7167 Hz per (L/min) |
| YF-S201 | Pulses per Liter | 463.0 |

The ultrasonic reference distances
are used to calculate the relative
water level percentage.

The water flow calibration parameters
are based on three recorded
one-liter calibration trials.

### 9.2 Water Flow Calibration Results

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

K = 7.7167
```

The calculated parameters
are incorporated into the
firmware processing functions.

### 9.3 Recorded Measurement Evaluation

| Evaluation | Recorded Result |
|---|---|
| Ultrasonic Distance Comparison | Six reference measurement trials |
| Mean Distance Measurement Agreement | 95.26% |
| Within-Calibrated-Range Agreement | 97.40% across five trials |
| Flow Sensor Calibration | Three one-liter trials |
| Independent Volume Comparison | Five reference volume trials |
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Mean Volume Measurement Agreement | 90.86% |
| Volume Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |

### 9.4 Calibration Interpretation

The recorded results demonstrate
the integration of configured
sensor calibration parameters
into the ESP32 firmware.

The ultrasonic distance comparison
does not independently establish
water level percentage accuracy.

The accumulated water volume
comparison does not independently
establish flow rate accuracy
in liters per minute.

The reported measurement
agreement values must not
be combined into a single
overall system accuracy rating.

Detailed measurements are
documented in the Sensor
Calibration and Sensor Accuracy
Testing documents.

---

## 10. Sensor Data Processing

### 10.1 Water Level Calculation

The ESP32 calculates the relative
water level using the configured
ultrasonic reference distances.

```text
WL = ((DE - d) / (DE - DF)) x 100
```

Where:

- WL = Water level percentage.
- DE = Empty reference distance.
- DF = Full reference distance.
- d = Measured ultrasonic distance.

Using the configured values:

```text
WL = ((22.16 - d) / (22.16 - 5.90)) x 100

WL = ((22.16 - d) / 16.26) x 100
```

Valid calculated values are
restricted to the range
of 0% to 100%.

Invalid ultrasonic measurements
are represented as unavailable.

The calculated percentage
represents relative water height
within the calibrated range.

It does not necessarily represent
the percentage of total
container water volume.

### 10.2 Water Flow Calculation

Pulse frequency is calculated
using the detected pulse count
and elapsed measurement time.

```text
f = P / t
```

Where:

- f = Pulse frequency in Hz.
- P = Detected pulse count.
- t = Elapsed measurement time in seconds.

The flow rate is calculated
using the configured calibration
factor.

```text
Q = f / 7.7167
```

Where:

- Q = Water flow rate in L/min.
- f = Pulse frequency in Hz.

### 10.3 Accumulated Water Volume

The estimated accumulated water
volume is calculated using
the configured pulses-per-liter
parameter.

```text
V = PT / 463.0
```

Where:

- V = Estimated accumulated water volume in liters.
- PT = Total accumulated pulse count.

The accumulated water volume
represents the estimated water
volume during the current
ESP32 operating session.

The accumulated volume resets
when the ESP32 restarts.

### 10.4 Flow Status

| Detected Condition | Status |
|---|---|
| Positive detected water flow | FLOWING |
| Zero detected water flow | NO FLOW |

The flow status indicates
detected water movement rather
than the specific cause of
a flow condition.

A no-flow condition does not
automatically indicate equipment
failure.

### 10.5 Processing Verification

| Evaluation | Status |
|---|---|
| Ultrasonic Distance Processing | PASS |
| Water Level Calculation | PASS |
| Flow Pulse Processing | PASS |
| Flow Rate Calculation | PASS |
| Accumulated Volume Calculation | PASS |
| No-Flow Detection | PASS |
| Independent Water Level Percentage Accuracy | NOT VERIFIED |
| Independent Flow Rate Accuracy | NOT VERIFIED |
| Complete Invalid Measurement Handling | NOT VERIFIED |

Functional processing verification
does not establish certified
measurement accuracy.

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

The Firebase Realtime Database
uses authentication-based access
control rules.

| Database Location | Read Access | Write Access |
|---|---|---|
| Root Database | Denied by default | Denied by default |
| /sensorData | Authenticated users | Designated device account only |
| /waterLevel | Authenticated users | Denied |

The /sensorData node represents
the primary monitoring record
used by the current firmware.

The separate /waterLevel node
exists in the database but
is not updated by the current
firmware implementation.

Sensor data writing is restricted
to the designated device
authentication UID.

Private device credentials and
the actual restricted UID are
excluded from public technical
documentation.

Normal authenticated communication
and successful sensor data
uploads were demonstrated.

Complete unauthorized read
and write testing remains
unverified.

Overall Database Access Control
Verification: PARTIALLY VERIFIED

---

## 13. Integrated Data Structure

### 13.1 Monitoring Data Dictionary

The ESP32 and web application
exchange monitoring information
through the /sensorData database
record.

| Field | Data Type | Data Source | Description | Unit |
|---|---|---|---|---|
| distance | Number | HC-SR04 and ESP32 | Ultrasonic distance | cm |
| waterLevel | Number | ESP32 calculation | Relative water height | % |
| flowRate | Number | YF-S201 and ESP32 | Calculated water flow rate | L/min |
| totalWater | Number | ESP32 pulse accumulation | Estimated session water volume | L |
| status | String | ESP32 flow evaluation | FLOWING or NO FLOW | Text |
| lastUpdated | Number | Firebase server | Database update timestamp | Milliseconds since Unix epoch |

### 13.2 Data Storage Behavior

Each successful firmware upload
replaces the previous monitoring
record under /sensorData.

The database maintains the
latest available monitoring
information rather than a
permanent archive of every
sensor measurement.

The current implementation
does not provide permanent
offline data buffering or
automatic recovery of missed
historical measurements.

### 13.3 Invalid Measurement Handling

Invalid ultrasonic measurements
may produce null distance
and water level values.

Firebase Realtime Database
may remove fields assigned
null values.

Missing or unavailable values
must not be interpreted as
valid zero measurements.

Complete end-to-end invalid
measurement handling remains
unverified.

### 13.4 Monitoring Data Freshness

The lastUpdated field represents
the Firebase server-generated
database update timestamp.

It does not independently
represent the original sensor
measurement time.

During communication interruptions,
the database may retain the
last successfully uploaded
monitoring record.

Previously uploaded information
may no longer represent the
current physical condition.

The accumulated water volume
resets when the ESP32 restarts.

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

### 15.1 Monitoring Conditions

The alert mechanism uses available
monitoring information to identify
predefined conditions.

| Monitoring Condition | Intended Application Response |
|---|---|
| Water level below 25% | Display low water level warning |
| Water level equal to or above 25% | Low water warning condition not met |
| Zero detected water flow | Display no-flow warning or status |
| Positive detected water flow | Indicate detected water movement |
| Invalid or unavailable measurement | Indicate unavailable monitoring information |
| Outdated monitoring information | Indicate disconnected or outdated condition |

### 15.2 Recorded Alert Verification

| Evaluation | Recorded Result | Status |
|---|---|---|
| Low Water Level Warning | Warning displayed at 23.75% | PASS |
| No-Flow Detection | 0.00 L/min and NO FLOW status | PASS |
| Device Disconnection Detection | Dashboard status changed | PASS |
| Device Reconnection | Monitoring operation resumed | PASS |
| Complete No-Flow Alert Presentation | Dedicated testing unavailable | NOT VERIFIED |
| Exact 25% Threshold Boundary | Dedicated testing unavailable | NOT VERIFIED |
| Simultaneous Alert Conditions | Dedicated testing unavailable | NOT VERIFIED |
| Invalid Measurement Alert Handling | Complete verification unavailable | NOT VERIFIED |
| Alert Response Time | Formal timing measurements unavailable | NOT VERIFIED |

### 15.3 Alert Interpretation

The recorded low water warning
demonstrates functional integration
between sensor measurements,
Firebase communication, and
web-based alert presentation.

Successful no-flow detection
does not independently establish
complete no-flow alert behavior.

A no-flow condition does not
necessarily indicate system
failure because water flow
may be intentionally stopped.

Overall Alert Mechanism
Verification: PARTIALLY VERIFIED

### 15.4 Operational Boundaries

The alert mechanism supports
user awareness and manual
irrigation decision-making.

The current prototype does not
automatically activate or
deactivate a water pump
or irrigation valve.

SMS alerts, email alerts,
and guaranteed background
push notifications are not
implemented.

Users remain responsible for
appropriate manual corrective
actions.

---

## 16. System Update Intervals

### 16.1 Configured Timing Parameters

| System Operation | Configured Behavior |
|---|---|
| Sensor Data Acquisition | 1-second configured interval |
| Sensor Data Processing | 1-second configured interval |
| Firebase Data Transmission | 5-second configured interval |
| Dashboard Update | Based on available database changes |
| Alert Evaluation | Based on received monitoring information |
| Stale-Data Detection | Approximately 20 seconds as documented |
| Wi-Fi Connection Timeout | 20 seconds |
| WiFiManager Portal Timeout | 180 seconds |
| Network Time Synchronization Timeout | 60 seconds |

The ESP32 processes sensor
measurements approximately
every second.

Firebase upload attempts are
scheduled approximately every
five seconds when the required
network, authentication, reading
availability, and database
operation conditions are satisfied.

The configured intervals do
not guarantee exact transmission
or dashboard update intervals.

### 16.2 Timing Verification

| Evaluation | Status |
|---|---|
| Functional Sensor Processing | PASS |
| Functional Firebase Upload | PASS |
| Dashboard Data Synchronization | PASS |
| Device Disconnection Detection | PASS |
| Device Reconnection | PASS |
| Exact Sensor Processing Interval | NOT VERIFIED |
| Exact Firebase Upload Interval | NOT VERIFIED |
| Exact Stale-Data Detection Duration | NOT VERIFIED |
| End-to-End Communication Latency | NOT VERIFIED |
| Exact Network Recovery Duration | NOT VERIFIED |
| Alert Response Time | NOT VERIFIED |

### 16.3 Timing Limitations

Actual communication performance
depends on network conditions,
authentication availability,
database operations, browser
connectivity, and cloud service
availability.

The documented timing parameters
represent configured operating
behavior rather than independently
measured performance results.

Formal latency, upload interval,
packet-loss, and recovery duration
measurements were not established.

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

### 19.1 Local HTTP Server Configuration

The ESP32 firmware includes
a local HTTP server for
technical verification and
troubleshooting.

| Configuration | Description |
|---|---|
| Communication Protocol | HTTP |
| Server Port | 80 |
| Access Requirement | Local network reachability |
| Authentication | Not implemented |
| HTTPS Encryption | Not implemented |

### 19.2 Available Endpoints

| Endpoint | Purpose |
|---|---|
| / | Device availability verification |
| /data | Current sensor information in JSON format |

The local root endpoint
provides the following response:

```text
AgriMonitor ESP32 is Online!
```

The /data endpoint is configured
to provide available sensor
information in JSON format.

### 19.3 Recorded Verification

| Evaluation | Recorded Result | Status |
|---|---|---|
| Local HTTP Root Endpoint | Successfully accessed during development | PASS |
| Local JSON Data Endpoint | Configured in firmware; dedicated verification unavailable | NOT VERIFIED |
| Complete Final-Version Local Server Testing | Complete testing records unavailable | NOT VERIFIED |

The local root endpoint was
successfully accessed during
earlier development testing.

The previously recorded local
IP address was 192.168.1.25.

This address is an example
from the development environment
and may change when the
ESP32 connects to another
network.

### 19.4 Local Monitoring Boundaries

The local monitoring interface
is separate from the hosted
AgriMonitor web application.

Local endpoints do not implement
Firebase Authentication or
HTTPS encryption.

The /data endpoint also
permits cross-origin requests
through its configured CORS
response header.

Local endpoints must be
restricted to trusted local
networks and must not be
directly exposed to the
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

## 22. Integration Testing and Verification

### 22.1 Recorded Integration Results

| Test ID | Integration Test | Recorded Result | Status |
|---|---|---|---|
| INT-01 | Ultrasonic sensor to ESP32 | Distance readings successfully processed | PASS |
| INT-02 | Flow sensor to ESP32 | Flow pulses successfully detected and processed | PASS |
| INT-03 | Sensor calibration integration | Configured calibration parameters applied | PASS |
| INT-04 | ESP32 to Wi-Fi network | Wireless connection established | PASS |
| INT-05 | ESP32 to Firebase Authentication | Authorized device communication demonstrated | PASS |
| INT-06 | ESP32 to Firebase Database | Latest monitoring record successfully updated | PASS |
| INT-07 | Firebase to web application | Dashboard received monitoring information | PASS |
| INT-08 | Water level to dashboard | Water level readings of 25.75% and 71.21% observed | PASS |
| INT-09 | Flow rate to dashboard | Positive and zero flow readings displayed | PASS |
| INT-10 | Monitoring data to alerts | Low water warning demonstrated at 23.75%; other alert conditions require testing | PARTIALLY VERIFIED |
| INT-11 | Monitoring data to history | Complete history behavior not independently verified | NOT VERIFIED |
| INT-12 | USB adapter to ESP32 | Monitoring continued with laptop turned off | PASS |
| INT-13 | Mobile browser integration | Remote mobile monitoring demonstrated | PASS |
| INT-14 | Network interruption and recovery | Functional disconnection and reconnection demonstrated; controlled network interruption testing incomplete | PARTIALLY VERIFIED |
| INT-15 | Unauthorized database access | Security rules configured; negative access testing unavailable | NOT VERIFIED |

### 22.2 Verification Status Distribution

| Verification Status | Number of Listed Evaluations |
|---|---:|
| Total Listed Evaluations | 15 |
| PASS | 11 |
| PARTIALLY VERIFIED | 2 |
| NOT VERIFIED | 2 |
| Recorded Final FAIL | 0 |

### 22.3 Verification Status Interpretation

| Status | Interpretation |
|---|---|
| PASS | The specified functional behavior was demonstrated |
| PARTIALLY VERIFIED | Some required behavior was demonstrated but complete verification remains unavailable |
| NOT VERIFIED | Sufficient testing evidence or measurements are unavailable |
| FAIL | An evaluated condition did not meet its expected result |
| NOT APPLICABLE | The evaluation does not apply to the implemented prototype scope |

### 22.4 Evaluation Boundaries

The test identifiers in this
document follow the integration
requirements defined in the
System Testing Plan.

The identifiers and evaluation
groupings differ from those
used in the dedicated Integration
Testing Results document.

The listed results summarize
existing development and
implementation observations.

They do not represent 15
additional independent experiments.

Some recorded observations
overlap with hardware,
software, connectivity,
and sensor testing records.

The verification distribution
must not be interpreted as
an overall system accuracy,
security, or reliability
percentage.

### 22.5 Overall Integration Verification

The recorded results demonstrate
functional integration between
the sensors, ESP32 firmware,
wireless network, Firebase,
and web application.

However, complete alert behavior,
history visualization, controlled
network interruption testing,
and unauthorized access testing
require further verification.

Overall System Integration
Verification: PARTIALLY VERIFIED

---

## 23. Integration Acceptance Criteria

### 23.1 Functional Acceptance Criteria

| Acceptance Criterion | Verification Status |
|---|---|
| Both sensors provide usable measurements | PASS |
| ESP32 processes sensor measurements | PASS |
| Configured calibration parameters are applied | PASS |
| Wireless connectivity is established | PASS |
| Firebase receives monitoring information | PASS |
| Web application retrieves available data | PASS |
| Water level and flow rate are displayed | PASS |
| Predefined warning conditions are presented | PARTIALLY VERIFIED |
| Independent USB power operation is supported | PASS |
| Compatible desktop and mobile browser access is supported | PASS |

### 23.2 Acceptance Interpretation

The recorded observations demonstrate
the primary functional integration
of the AgriMonitor prototype.

The sensors, ESP32 firmware,
wireless communication, Firebase,
and web application successfully
exchange monitoring information.

The recorded low water warning
also demonstrates functional
threshold-based alert integration.

However, complete verification
of every alert condition and
supporting application feature
remains necessary.

### 23.3 Additional Verification Requirements

Comprehensive system acceptance
requires additional evaluation of:

- Independent water level percentage accuracy.
- Independent flow rate accuracy.
- Complete history visualization.
- Complete alert functionality.
- Unauthorized database access restrictions.
- Controlled network interruption behavior.
- Quantitative communication performance.
- Long-duration system reliability.
- Formal IoT system evaluation.
- Agricultural field performance.

### 23.4 Acceptance Boundaries

The recorded results support
functional prototype feasibility
within the defined academic
project scope.

They do not establish formal
stakeholder acceptance,
certified measurement accuracy,
comprehensive system security,
or permanent agricultural
deployment readiness.

No official evaluator rating
or formal stakeholder acceptance
result is claimed without
supporting evaluation records.

---

## 24. System Integration Security

### 24.1 Implemented Security Mechanisms

The integrated system uses
the following security mechanisms:

- Firebase Authentication.
- Authenticated monitoring data access.
- Device-specific database write permissions.
- HTTPS/TLS cloud communication.
- Trusted root certificate verification.
- Network time synchronization.
- HTTPS web application hosting.
- Sanitized public firmware configuration.

### 24.2 Credential Protection

The following information must
not be exposed in public
source files or documentation:

- Device account passwords.
- Private user account passwords.
- Wireless network credentials.
- Configuration access point passwords.
- Authentication tokens.
- Service account private keys.
- Other confidential configuration values.

The public firmware uses
configuration placeholders
for sensitive account information.

### 24.3 Recorded Security Verification

| Evaluation | Status |
|---|---|
| ESP32 Firebase Authentication | PASS |
| Normal Secure Firebase Communication | PASS |
| Authorized Device Data Upload | PASS |
| Database Access Control Implementation | PARTIALLY VERIFIED |
| Public Repository Security Review | PARTIALLY VERIFIED |
| Firebase API Key Restriction Review | PARTIALLY VERIFIED |
| Invalid Authentication Testing | NOT VERIFIED |
| Unauthorized Database Read Testing | NOT VERIFIED |
| Unauthorized Database Write Testing | NOT VERIFIED |
| Negative TLS Certificate Testing | NOT VERIFIED |
| Comprehensive System Security Assessment | NOT VERIFIED |

### 24.4 Firebase API Key Review

A GitHub secret scanning alert
associated with the Firebase
API key in firebase.js was
identified during repository
security review.

The same API key was reported
as being used by the web
application and ESP32 firmware.

The reviewed key configuration
included multiple permitted
Google Cloud APIs and no
application-level restriction.

The alert remains unresolved
in the documented security
review.

The Firebase API key alone
does not grant authorization
to protected database records.

However, its permitted APIs
and application restrictions
require continued review.

No API key revocation or
restriction changes are claimed
as completed.

### 24.5 Local Communication Security

The local HTTP endpoints
do not implement authentication
or HTTPS encryption.

The endpoints must remain
restricted to trusted local
networks.

Direct public internet exposure
is not recommended.

### 24.6 Overall Security Verification

Overall System Security
Verification: PARTIALLY VERIFIED

Successful normal authenticated
communication does not establish
complete protection against
unauthorized access or other
security vulnerabilities.

Further security verification
is required whenever the
firmware, database, web
application, or network
configuration changes.

---

## 25. Integration Failure Handling

### 25.1 Failure Handling Configuration

| Failure Condition | Configured Behavior or Required Response |
|---|---|
| Invalid ultrasonic measurement | Represent distance and water level as unavailable |
| No detected water flow | Report zero flow and NO FLOW status |
| Wi-Fi connection unavailable | Defer cloud transmission and attempt reconnection |
| Initial Wi-Fi configuration failure | Restart according to firmware configuration |
| Network time synchronization failure | Restart after the configured timeout |
| Firebase authentication unavailable | Defer database upload |
| Unauthorized database write | Reject operation according to configured database rules |
| Database upload failure | Continue monitoring and handle communication failure |
| Outdated database information | Evaluate the latest update timestamp |
| Power interruption | Stop device operation until power is restored |
| ESP32 restart | Reinitialize the system and accumulated water volume |

### 25.2 Recorded Recovery Verification

| Evaluation | Recorded Result | Status |
|---|---|---|
| No-Flow Detection | Zero flow and NO FLOW status demonstrated | PASS |
| Device Disconnection Detection | Dashboard status changed | PASS |
| Device Reconnection | Monitoring resumed without manual page refresh | PASS |
| Normal Device Restart | Secure startup and Firebase upload demonstrated | PASS |
| Complete Invalid Measurement Handling | Dedicated verification unavailable | NOT VERIFIED |
| WiFiManager Failure Recovery | Complete controlled testing unavailable | NOT VERIFIED |
| Network Time Synchronization Failure | Dedicated failure testing unavailable | NOT VERIFIED |
| Invalid Authentication Recovery | Dedicated testing unavailable | NOT VERIFIED |
| Unauthorized Database Write Rejection | Negative testing unavailable | NOT VERIFIED |
| Exact Recovery Duration | Formal timing measurements unavailable | NOT VERIFIED |
| Repeated Recovery Reliability | Quantitative testing unavailable | NOT VERIFIED |

### 25.3 Data Recovery Limitations

The database maintains the
latest successfully uploaded
monitoring record during
communication interruptions.

The current implementation
does not provide permanent
offline measurement buffering
or automatic retransmission
of missed historical readings.

Accumulated water volume
resets when the ESP32 restarts.

### 25.4 Recovery Interpretation

The available testing records
demonstrate functional device
disconnection detection and
monitoring recovery.

However, complete failure
handling and recovery behavior
remain partially verified.

The implemented mechanisms
do not guarantee uninterrupted
operation under all possible
failure conditions.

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

### 27.1 Hardware Limitations

- Supports one water level monitoring point.
- Supports one water flow monitoring point.
- Requires continuous electrical power.
- Does not include backup power.
- Actual electrical current consumption was not measured.
- Agricultural environmental durability was not formally evaluated.

### 27.2 Measurement Limitations

- Sensor readings depend on installation and calibration.
- Independent water level percentage accuracy was not established.
- Independent flow rate accuracy was not established.
- Complete invalid measurement handling remains unverified.
- Formal measurement acceptance tolerances were not established.

### 27.3 Communication Limitations

- Requires compatible Wi-Fi and internet connectivity for cloud monitoring.
- Depends on Firebase service availability.
- Requires valid authentication for protected database operations.
- Exact sensor and upload intervals were not formally measured.
- End-to-end communication latency was not established.
- Packet-loss rate was not established.
- Exact network recovery duration was not measured.
- Complete controlled network interruption testing remains unverified.

### 27.4 Data Management Limitations

- Firebase maintains the latest available monitoring record.
- Permanent historical data storage is not implemented.
- Permanent offline measurement buffering is not implemented.
- Missed historical measurements are not automatically retransmitted.
- Accumulated water volume resets when the ESP32 restarts.
- Complete monitoring history visualization remains unverified.

### 27.5 Application and Alert Limitations

- Complete authentication workflow testing remains unavailable.
- Complete responsive layout verification remains incomplete.
- Complete profile and settings functionality remains unverified.
- Complete alert behavior remains partially verified.
- SMS and email notifications are not implemented.
- Guaranteed background push notifications are not implemented.

### 27.6 Security Limitations

- Complete unauthorized database access testing remains unverified.
- Negative authentication testing remains unverified.
- Negative TLS certificate testing remains unverified.
- Local HTTP endpoints do not implement authentication or HTTPS encryption.
- Firebase API key configuration requires continued review.
- Comprehensive system security assessment was not conducted.

### 27.7 Operational Limitations

- Automatic water pump control is not implemented.
- Automatic irrigation valve control is not implemented.
- Automated irrigation scheduling is not implemented.
- Multiple farm monitoring is not implemented.
- Users remain responsible for manual corrective actions.

### 27.8 Evaluation and Deployment Limitations

The prototype was developed
for controlled testing and
academic demonstration.

Formal long-duration reliability
testing was not established.

Formal stakeholder evaluation
results are unavailable.

Permanent agricultural field
deployment and actual farm
performance have not been
established.

The recorded functional results
do not establish guaranteed
water savings, agricultural
productivity improvements,
economic benefits, or
uninterrupted system operation.

Further technical verification,
IoT system evaluation, and
agricultural field testing
are recommended.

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

### Project Documentation

- [Project Overview](../01-project-documentation/project-overview.md)
- [Project Objectives](../01-project-documentation/project-objectives.md)
- [Problem Statement](../01-project-documentation/problem-statement.md)
- [Scope and Limitations](../01-project-documentation/scope-and-limitations.md)
- [IoT Technical Justification](../01-project-documentation/iot-technical-justification.md)
- [Existing System Analysis](../01-project-documentation/existing-system-analysis.md)
- [Proposed Technological Enhancement](../01-project-documentation/proposed-technological-enhancement.md)

### System Architecture

- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [System Process Flowchart](../02-system-architecture/system-process-flowchart.md)

### Hardware Documentation

- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Bill of Materials](../03-hardware-documentation/bill-of-materials.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Microcontroller Documentation](../03-hardware-documentation/microcontroller-documentation.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)

### Technical Implementation

- [Firmware Implementation](firmware-implementation.md)
- [Web Application Implementation](web-application-implementation.md)
- [Database Implementation](database-implementation.md)
- [Communication and Connectivity](communication-and-connectivity.md)
- [Security Implementation](security-implementation.md)

### Testing and Evaluation

- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Deployed Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

---

## 30. Conclusion

The AgriMonitor system integration
combines physical sensors,
ESP32 firmware, wireless
communication, Firebase services,
and a web-based monitoring
application.

The developed architecture
allows sensor measurements
to be processed and transmitted
to a cloud database for
presentation through the
AgriMonitor web interface.

The recorded implementation
and testing activities demonstrate:

- Functional ultrasonic water level monitoring.
- Functional water flow monitoring.
- Sensor calibration integration.
- Accumulated water volume calculation.
- Wireless network connectivity.
- Authenticated Firebase communication.
- Secure cloud data transmission.
- Web-based monitoring.
- Remote desktop and mobile access.
- Low water level warning generation.
- Device disconnection detection.
- Monitoring recovery.
- Independent USB power operation.

The ultrasonic distance comparison
produced a mean measurement
agreement of 95.26% across
six trials.

The five trials within the
calibrated distance range
produced a mean measurement
agreement of 97.40%.

The independent accumulated
water volume comparison
produced a mean measurement
agreement of 90.86%.

These results represent separate
sensor measurement evaluations
rather than an overall
system accuracy rating.

The integration verification
summary contains 15 grouped
evaluation entries.

Eleven evaluations were classified
as PASS, two were classified
as PARTIALLY VERIFIED, and
two remain NOT VERIFIED.

These classifications summarize
existing implementation and
testing observations rather
than additional independent
experiments.

Overall System Integration
Verification Status:

PARTIALLY VERIFIED

The developed prototype demonstrates
the functional feasibility
of integrating IoT hardware,
embedded software, wireless
communication, cloud services,
and web-based monitoring.

However, comprehensive measurement
accuracy, complete application
functionality, quantitative
communication performance,
security verification, and
long-duration reliability
require further evaluation.

The current implementation
supports irrigation monitoring
and manual decision-making
rather than automatic
irrigation control.

Further technical testing,
formal IoT system evaluation,
and agricultural field validation
are recommended before permanent
agricultural deployment.
