# AgriMonitor Deployment Record

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

---

## 2. Introduction

This document presents the deployment records of
the AgriMonitor IoT-based irrigation monitoring
prototype.

It describes the deployment environment, hardware
configuration, firmware installation, cloud service
configuration, web application hosting, and recorded
operational verification.

The deployment was conducted for controlled prototype
testing and academic demonstration.

---

## 3. Deployment Objectives

The deployment activities were conducted to:

- Establish an operational IoT monitoring prototype.
- Integrate the ESP32 and water monitoring sensors.
- Establish wireless network connectivity.
- Enable authenticated Firebase communication.
- Deploy the web-based monitoring application.
- Enable remote access to sensor information.
- Demonstrate independent prototype operation.
- Verify essential monitoring functions.
- Identify remaining deployment limitations.

---

## 4. Deployment Information

| Information | Description |
|---|---|
| System Name | AgriMonitor |
| System Classification | Internet of Things (IoT) |
| Application Area | Agriculture |
| Institution | Mabini Colleges, Inc. |
| Academic Year | 2026-2027 |
| Development and Testing Period | October 23 to November 29, 2026 |
| Deployment Type | Controlled prototype deployment |
| Development and Testing Location | Daet, Camarines Norte |
| Hardware Platform | ESP32 |
| Cloud Platform | Firebase |
| Web Hosting Platform | GitHub Pages |
| Deployment Status | Operational prototype with verification limitations |

The recorded development and testing period
does not represent continuous system operation
throughout the entire period.

The prototype was not permanently installed
at an operational agricultural farm.

---

## 5. Deployment Environment

### 5.1 Physical Environment

The prototype was assembled and tested in a
controlled residential development environment
in Daet, Camarines Norte.

The environment supported:

- Water level sensor testing.
- Water flow sensor calibration.
- Reference water volume measurements.
- Hardware integration.
- Wireless communication testing.
- Web application verification.
- Prototype preparation for academic demonstration.

### 5.2 Network Environment

The system was tested using available
internet-connected networks.

These included:

- Residential Wi-Fi connectivity.
- Mobile hotspot connectivity.
- Separate internet connections for remote monitoring.

### 5.3 Deployment Boundary

The deployment represents a controlled
academic prototype rather than a commercial
or permanent agricultural installation.

No external agricultural deployment partner
was documented.

---

## 6. Deployed System Architecture

```mermaid
flowchart LR
    A[HC-SR04 Ultrasonic Sensor]
    B[YF-S201 Water Flow Sensor]
    C[Logic Level Converter]
    D[ESP32]
    E[Wi-Fi and Internet]
    F[Firebase Cloud Services]
    G[GitHub Pages Web Application]
    H[Authorized Monitoring User]
    P[5V 2.4A USB Power Adapter]

    A -->|Echo Signal| C
    B -->|Pulse Signal| C
    C --> D
    D -->|Trigger Signal| A
    P --> D
    D --> E
    E -->|Authenticated HTTPS Communication| F
    F -->|Monitoring Data| G
    G --> H

    classDef sensor fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef device fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef network fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef cloud fill:#ede9fe,stroke:#7c3aed,color:#4c1d95

    class A,B sensor
    class C,D,P device
    class E network
    class F,G,H cloud
```

The architecture illustrates the logical
deployment configuration.

It does not represent the exact physical
placement of hardware components.

---

## 7. Hardware Deployment Configuration

### 7.1 Installed Hardware Components

| Component | Quantity | Deployment Function |
|---|---:|---|
| ESP32 Development Board | 1 | Sensor processing and communication |
| HC-SR04 Ultrasonic Sensor | 1 | Water level monitoring |
| YF-S201 Water Flow Sensor | 1 | Water flow monitoring |
| Four-Channel Logic Level Converter | 1 | Signal voltage conversion |
| Breadboard | 1 | Electrical integration |
| Jumper Wires | As required | Hardware connections |
| USB Cable | 1 | Power delivery |
| USB Power Adapter | 1 | Independent power supply |
| Water Container | 1 | Water level monitoring environment |
| PVC Hose and Fittings | As required | Water flow pathway |

### 7.2 GPIO Configuration

| Connection | Configuration |
|---|---|
| HC-SR04 TRIG | GPIO25 |
| HC-SR04 Converted ECHO | GPIO26 |
| YF-S201 Converted Pulse Signal | GPIO27 |
| Sensor Power Supply | 5V |
| Logic Level Converter HV | 5V |
| Logic Level Converter LV | 3.3V |
| Ground Connections | Common ground |

### 7.3 Power Supply Configuration

| Parameter | Configuration |
|---|---|
| Power Source | USB Power Adapter |
| Rated Output Voltage | 5V DC |
| Rated Output Current | 2.4A |
| Connection | ESP32 USB port |

The adapter rating is based on its
manufacturer label.

Actual prototype current consumption
was not formally measured.

### 7.4 Independent Operation

During initial development, the ESP32
was powered through a laptop USB connection.

The final prototype uses an independent
USB power adapter.

Successful sensor transmission and remote
dashboard monitoring were demonstrated while
the development laptop was turned off.

---

## 8. Firmware Deployment

### 8.1 Firmware Environment

| Parameter | Configuration |
|---|---|
| Development Environment | Arduino IDE |
| Microcontroller Family | ESP32 |
| Detected Chip | ESP32-D0WD-V3 |
| Programming Language | C/C++ |
| Serial Monitor Baud Rate | 115200 |
| Network Configuration Library | WiFiManager |
| Firebase Communication Library | FirebaseClient |

### 8.2 Firmware Source

The firmware is maintained in the
AgriMonitor System Repository.

Source file:

```text
firmware/AgriMonitor/AgriMonitor.ino
```

Repository:

https://github.com/josielderosa-mabini/agrimonitor

### 8.3 Firmware Deployment Procedure

1. Prepare the Arduino IDE environment.
2. Install the required ESP32 board package.
3. Install compatible external libraries.
4. Open the AgriMonitor firmware.
5. Configure required private deployment values.
6. Select the appropriate ESP32 board and port.
7. Compile the firmware.
8. Upload the firmware to the ESP32.
9. Open Serial Monitor.
10. Verify startup and sensor processing.
11. Verify network and Firebase connectivity.
12. Connect the independent power supply.

The procedure represents the technical
deployment workflow.

Private configuration values must not
be published in the repository.

### 8.4 Recorded Compilation Results

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| Program Storage | 1,174,790 bytes | 1,310,720 bytes | 89.63% |
| Dynamic Memory | 52,156 bytes | 327,680 bytes | 15.92% |

The recorded values correspond to the
documented secure firmware build.

---

## 9. Sensor Deployment Configuration

### 9.1 Ultrasonic Sensor Parameters

| Parameter | Configured Value |
|---|---:|
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Minimum Accepted Distance | 2 cm |
| Maximum Accepted Distance | 400 cm |
| Echo Timeout | 30,000 microseconds |

The ultrasonic sensor is positioned above
the water surface.

The calculated water level percentage
represents relative water height within
the calibrated measurement range.

### 9.2 Water Flow Sensor Parameters

| Parameter | Configured Value |
|---|---:|
| Flow Calibration Factor | 7.7167 |
| Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Accumulated Water Unit | Liters |

The updated calibration factor was obtained
from three recorded one-liter calibration
trials.

### 9.3 Deployment Measurement Intervals

| Operation | Configured Behavior |
|---|---|
| Sensor Processing | 1-second interval |
| Firebase Upload | 5-second interval |
| Dashboard Synchronization | Based on database updates |
| Stale-Data Detection | Approximately 20 seconds as documented |

These intervals represent configured or
documented system behavior.

They do not establish independently measured
communication latency or guaranteed update
performance.

---

## 10. Wireless Network Deployment

### 10.1 Network Configuration

| Parameter | Configuration |
|---|---|
| Wireless Frequency | 2.4 GHz |
| Operating Mode | Station Mode |
| Configuration Access Point | AgriMonitor-Setup |
| Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| Automatic Reconnection | Enabled |

### 10.2 Network Deployment Procedure

1. Power on the ESP32.
2. Allow the device to attempt a saved network connection.
3. Configure a compatible wireless network when required.
4. Verify internet connectivity.
5. Observe network startup messages.
6. Verify Firebase communication.
7. Confirm dashboard data availability.

### 10.3 Recorded Connectivity Verification

| Network Evaluation | Status |
|---|---|
| Residential Wi-Fi Connection | PASS |
| Mobile Hotspot Connection | PASS |
| Firebase Communication | PASS |
| Remote Dashboard Access | PASS |
| Observed Device Disconnection | PASS |
| Observed Monitoring Recovery | PASS |
| Complete Configuration Portal Testing | NOT VERIFIED |
| Exact Network Recovery Duration | NOT VERIFIED |

The recorded results demonstrate functional
connectivity under the documented conditions.

They do not establish guaranteed operation
across all wireless network environments.

---

## 11. Cloud Service Deployment

### 11.1 Firebase Configuration

| Parameter | Configuration |
|---|---|
| Cloud Platform | Firebase |
| Project ID | agrimonitor-iot |
| Database Type | Realtime Database |
| Database Region | asia-southeast1 |
| Authentication Method | Email and Password |
| Primary Monitoring Node | /sensorData |
| Communication Protocol | HTTPS/TLS |

Database URL:

https://agrimonitor-iot-default-rtdb.asia-southeast1.firebasedatabase.app

### 11.2 Cloud Deployment Components

The cloud configuration includes:

- Firebase Authentication.
- Firebase Realtime Database.
- Authorized device account.
- Authenticated database read access.
- Restricted device write access.
- Secure ESP32 communication.
- Web application database synchronization.

### 11.3 Database Deployment Structure

The primary monitoring record contains
the following fields:

| Field | Description |
|---|---|
| distance | Ultrasonic distance in centimeters |
| waterLevel | Relative water level percentage |
| flowRate | Water flow rate in L/min |
| totalWater | Accumulated water volume in liters |
| status | FLOWING or NO FLOW |
| lastUpdated | Firebase server timestamp |

The current firmware updates the latest
monitoring record under /sensorData.

Permanent historical storage is not
implemented.

### 11.4 Cloud Deployment Verification

| Evaluation | Status |
|---|---|
| Device Authentication | PASS |
| Normal TLS Communication | PASS |
| Sensor Data Upload | PASS |
| Dashboard Data Retrieval | PASS |
| Database Access Control Configuration | PARTIALLY VERIFIED |
| Unauthorized Access Testing | NOT VERIFIED |
| Negative TLS Certificate Testing | NOT VERIFIED |

---

## 12. Web Application Deployment

### 12.1 Hosting Information

| Parameter | Configuration |
|---|---|
| Hosting Platform | GitHub Pages |
| Repository Owner | josielderosa-mabini |
| Repository Name | agrimonitor |
| Application Type | Web-based monitoring application |
| Main Application File | index.html |
| Access Method | Web browser |

### 12.2 Deployed Application Address

https://josielderosa-mabini.github.io/agrimonitor/index.html

### 12.3 Deployment Procedure

1. Prepare the web application source files.
2. Configure the Firebase web application integration.
3. Upload the application files to the System Repository.
4. Configure GitHub Pages hosting.
5. Verify the published application address.
6. Access the deployed web application.
7. Complete authorized authentication requirements.
8. Verify Firebase monitoring information.
9. Test the essential dashboard functions.
10. Document the deployment configuration.

The existing application address should be
preserved when reorganizing repository files.

### 12.4 Deployed Application Sections

| Section | Function |
|---|---|
| Dashboard | Main monitoring information |
| Monitoring | Sensor monitoring information |
| History | Available recent monitoring information |
| Alerts | Available warning notifications |
| System | System-related information |

Account-related interfaces are also included
in the application source.

Complete verification of all account-related
operations and application sections remains
incomplete.

### 12.5 Remote Access

The deployed application supports monitoring
through compatible internet-connected devices.

Remote dashboard access was successfully
demonstrated using separate network connections.

The monitoring device and the user's device
do not need to use the same wireless network
for cloud-based monitoring.

---

## 13. Secure Communication Deployment

### 13.1 Network Time Configuration

| Parameter | Configuration |
|---|---|
| Primary Time Server | time.google.com |
| Secondary Time Server | pool.ntp.org |
| Synchronization Timeout | 60 seconds |
| Failure Response | ESP32 restart |

### 13.2 Secure Firebase Communication

The firmware uses WiFiClientSecure and
trusted root certificates for Firebase
communication.

Network time synchronization supports
TLS certificate validity verification.

### 13.3 Recorded Secure Startup

The following messages were recorded during
secure firmware startup testing on
November 26, 2026.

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

These messages demonstrate normal startup,
sensor processing, and authenticated
cloud communication.

Comprehensive negative security testing
remains incomplete.

---

## 14. Deployment Activity Record

| Activity | Recorded Outcome | Status |
|---|---|---|
| Hardware Preparation | Required prototype components assembled | Completed |
| Initial Sensor Testing | Sensor responses observed | Completed |
| Hardware Configuration Refinement | Ultrasonic sensor and logic level converter integrated | Completed |
| Flow Sensor Calibration | Three one-liter trials recorded | Completed |
| Firmware Development | Sensor processing and communication implemented | Completed |
| Firmware Compilation | Successful compilation recorded | Completed |
| Firmware Uploading | Successful ESP32 uploading recorded | Completed |
| Wireless Network Integration | Wi-Fi and hotspot connectivity demonstrated | Completed |
| Firebase Integration | Authenticated sensor uploads demonstrated | Completed |
| Web Application Deployment | GitHub Pages application made accessible | Completed |
| Secure Communication | NTP synchronization and normal TLS operation demonstrated | Completed |
| Independent Power Configuration | USB adapter operation demonstrated | Completed |
| Sensor Measurement Comparison | Distance and volume comparison trials recorded | Completed |
| Remote Monitoring | Separate-network monitoring demonstrated | Completed |
| Repository Documentation | System and documentation repositories prepared | Ongoing |

The activities summarize documented project
development and deployment records.

The exact completion date of every activity
was not recorded in the available documentation.

---

## 15. Deployment Verification Results

### 15.1 Functional Deployment Verification

| Evaluation ID | Deployment Evaluation | Status |
|---|---|---|
| DEP-01 | Hardware assembly and integration | PASS |
| DEP-02 | Firmware compilation | PASS |
| DEP-03 | Firmware uploading | PASS |
| DEP-04 | Ultrasonic sensor operation | PASS |
| DEP-05 | Water flow sensor operation | PASS |
| DEP-06 | Wireless network connectivity | PASS |
| DEP-07 | Network time synchronization | PASS |
| DEP-08 | Normal TLS communication | PASS |
| DEP-09 | Firebase authentication | PASS |
| DEP-10 | Firebase sensor data transmission | PASS |
| DEP-11 | Deployed website accessibility | PASS |
| DEP-12 | Dashboard monitoring synchronization | PASS |
| DEP-13 | Low water level warning | PASS |
| DEP-14 | Remote dashboard monitoring | PASS |
| DEP-15 | Independent USB power operation | PASS |
| DEP-16 | Observed disconnection and recovery | PASS |
| DEP-17 | Complete electrical signal verification | PARTIALLY VERIFIED |
| DEP-18 | Comprehensive database access verification | PARTIALLY VERIFIED |
| DEP-19 | Complete web application functionality | PARTIALLY VERIFIED |
| DEP-20 | Exact communication timing | NOT VERIFIED |
| DEP-21 | Long-duration deployment reliability | NOT VERIFIED |
| DEP-22 | Complete environmental durability | NOT VERIFIED |
| DEP-23 | Comprehensive security testing | NOT VERIFIED |
| DEP-24 | Permanent agricultural field deployment | NOT VERIFIED |

### 15.2 Verification Status Distribution

| Verification Status | Number of Listed Evaluations |
|---|---:|
| Total Listed Evaluations | 24 |
| PASS | 16 |
| PARTIALLY VERIFIED | 3 |
| NOT VERIFIED | 5 |
| Recorded Final FAIL | 0 |

The deployment evaluation identifiers
summarize existing project testing records.

They do not represent 24 additional
independent experiments.

### 15.3 Overall Deployment Verification

Overall Deployment Verification:

PARTIALLY VERIFIED

The prototype demonstrated essential
monitoring and communication functions.

Complete deployment reliability, environmental
durability, security verification, and
agricultural field validation remain incomplete.

---

## 16. Recorded Deployment Performance

### 16.1 Ultrasonic Distance Measurement

| Evaluation | Recorded Result |
|---|---:|
| Distance Comparison Trials | 6 |
| Mean Measurement Agreement | 95.26% |
| Mean Absolute Percentage Error | 4.74% |
| Trials Within Calibrated Range | 5 |
| Within-Range Measurement Agreement | 97.40% |
| Within-Range Mean Absolute Percentage Error | 2.60% |

### 16.2 Water Volume Measurement

| Evaluation | Recorded Result |
|---|---:|
| Flow Calibration Trials | 3 |
| Post-Calibration Volume Comparison Trials | 5 |
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Mean Measurement Agreement | 90.86% |
| Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |

### 16.3 Functional Monitoring Observations

| Monitoring Function | Recorded Observation |
|---|---|
| Water Level Changes | Dashboard readings of 25.75% and 71.21% |
| Water Flow Detection | Recorded readings between 2.46 and 2.59 L/min during a functional test |
| No-Flow Detection | 0.00 L/min and NO FLOW status |
| Low Water Level Warning | Warning observed at 23.75% |
| Remote Monitoring | Successfully demonstrated |
| Device Recovery | Monitoring resumed without manually refreshing the dashboard |
| Independent Operation | Demonstrated while the development laptop was turned off |

The measurement results describe separate
sensor evaluation procedures.

They do not establish certified measurement
accuracy or an overall system accuracy rating.

Independent water level percentage accuracy
and independent flow rate accuracy remain
unverified.

---

## 17. Local Monitoring Deployment

The ESP32 firmware includes a local
HTTP server for device monitoring.

| Parameter | Configuration |
|---|---|
| Protocol | HTTP |
| Port | 80 |
| Root Endpoint | / |
| Sensor Data Endpoint | /data |
| Authentication | Not implemented |
| HTTPS Encryption | Not implemented |

During earlier development, the local
server was accessed using the recorded
IP address 192.168.1.25.

The root endpoint returned:

```text
AgriMonitor ESP32 is Online!
```

The assigned IP address may change
depending on the network environment.

Complete final-version endpoint testing,
including the /data endpoint, remains
unverified.

The local server must not be exposed
directly to the public internet.

---

## 18. Deployment Security

### 18.1 Implemented Security Configuration

The deployment includes:

- Firebase Authentication.
- Restricted database write access.
- Authenticated database read access.
- TLS certificate verification.
- Network time synchronization.
- Sanitized public firmware configuration.
- Repository exclusion of selected sensitive files.

### 18.2 Outstanding Security Review

A GitHub secret scanning alert associated
with the Firebase API key was identified.

The API key was reported as shared
between the ESP32 firmware and web application.

The reviewed API key configuration
included multiple permitted APIs and
no application-level restriction.

The alert remains unresolved in the
documented security review.

Further review is required before
changing the shared API key configuration.

### 18.3 Deployment Security Limitations

- Comprehensive unauthorized access testing remains incomplete.
- Negative TLS certificate testing remains unverified.
- Local HTTP endpoints do not implement authentication.
- Local HTTP endpoints do not implement HTTPS.
- Complete repository credential exposure review remains incomplete.

Sensitive configuration information must
not be included in public deployment records.

---

## 19. Deployment Cost

| Budget Category | Amount (PHP) |
|---|---:|
| Original Preliminary Budget | 950-2,200 |
| Revised Estimated Budget | 2,330-2,830 |
| Recorded Actual Project Expenses | 2,644 |
| Amount Below Revised Maximum | 186 |

The recorded expenses include materials
used during development, calibration,
assembly, testing, and presentation.

The recorded expenses do not exclusively
represent installed deployment components.

Internet connectivity, electricity,
future maintenance, and commercial
deployment expenses are not included
in the current hardware BOM.

Supporting financial records should
be retained for expense verification.

---

## 20. Deployment Evidence

Deployment evidence may include:

- Actual prototype photographs.
- Hardware assembly photographs.
- ESP32 firmware uploading screenshots.
- Serial Monitor output.
- Sensor calibration photographs.
- Firebase monitoring records.
- GitHub Pages deployment screenshots.
- Live dashboard screenshots.
- Low water level warning screenshots.
- Device disconnection and recovery screenshots.
- Independent power operation evidence.
- Academic demonstration photographs.

Only actual available evidence should
be included in the repository.

Sensitive credentials and personal
information must be removed from
shared evidence.

Related evidence directory:

[Testing Evidence](../05-testing-and-evaluation/testing-evidence/)

---

## 21. Deployment Maintenance

The following activities are recommended
for maintaining the deployed prototype.

| Maintenance Activity | Recommended Schedule |
|---|---|
| Hardware Connection Inspection | Before operation |
| Water Leakage Inspection | Before and after operation |
| Sensor Position Verification | Before operation |
| Power Supply Inspection | Before operation |
| Calibration Review | Periodically and after hardware changes |
| Network Configuration Review | After network changes |
| Firebase Access Review | Periodically |
| Repository Security Review | Periodically |
| Firmware and Web Application Testing | After source code changes |
| Documentation Updates | After verified modifications |

These schedules represent recommended
maintenance practices.

They do not represent completed
maintenance activities.

---

## 22. Deployment Recovery Procedure

If the prototype becomes unavailable:

1. Identify the affected system component.
2. Verify the electrical power supply.
3. Inspect hardware connections safely.
4. Verify wireless network availability.
5. Review ESP32 startup messages.
6. Verify network time synchronization.
7. Verify Firebase authentication.
8. Check database monitoring records.
9. Check web application accessibility.
10. Restore the required verified configuration.
11. Conduct relevant functional tests.
12. Document the issue and recovery outcome.

Complete disaster recovery and backup
restoration testing remain unverified.

---

## 23. Deployment Limitations

The current deployment has the following
limitations:

- Supports one water level monitoring point.
- Supports one water flow monitoring point.
- Requires continuous electrical power.
- Requires internet connectivity for cloud monitoring.
- Does not include battery backup.
- Does not include automatic pump control.
- Does not include automatic irrigation valve control.
- Does not implement permanent historical storage.
- Does not automatically recover missed offline readings.
- Accumulated water volume resets after restart.
- Exact communication latency remains unverified.
- Long-duration reliability remains unverified.
- Complete environmental durability remains unverified.
- Comprehensive security verification remains incomplete.
- Permanent agricultural field deployment remains unverified.

The prototype is intended for controlled
monitoring and academic demonstration.

---

## 24. Deployment Readiness for Future Field Use

Before permanent agricultural deployment,
the following improvements are recommended:

- Provide suitable environmental protection.
- Replace temporary breadboard connections with secure electrical connections.
- Improve sensor mounting and cable protection.
- Conduct formal water leakage testing.
- Conduct electrical power consumption measurements.
- Evaluate long-duration system operation.
- Conduct controlled network interruption testing.
- Verify communication latency and recovery duration.
- Conduct comprehensive security testing.
- Improve historical data retention where required.
- Evaluate sensor performance under actual agricultural conditions.
- Conduct formal evaluation with intended users.

These recommendations represent future
deployment requirements rather than
implemented prototype features.

---

## 25. Related Documentation

### Project Documentation

- [Project Overview](../01-project-documentation/project-overview.md)
- [Project Objectives](../01-project-documentation/project-objectives.md)
- [Scope and Limitations](../01-project-documentation/scope-and-limitations.md)

### System Architecture

- [System Architecture](../02-system-architecture/system-architecture.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)

### Hardware Documentation

- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Bill of Materials](../03-hardware-documentation/bill-of-materials.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)

### Technical Implementation

- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)

### Testing and Evaluation

- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

### Manuals

- [User Manual](../06-manuals/user-manual.md)
- [Technical Manual](../06-manuals/technical-manual.md)

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Documentation Repository

https://github.com/josielderosa-mabini/agrimonitor-documentation

### Deployed Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

---

## 26. Conclusion

The AgriMonitor deployment integrates
sensor hardware, ESP32 firmware, wireless
communication, Firebase cloud services,
and a GitHub Pages web application.

The prototype demonstrated functional
water level monitoring, water flow
monitoring, authenticated cloud communication,
remote dashboard access, and independent
USB power operation.

The deployment verification summary
contains 24 grouped evaluation entries.

Sixteen evaluations were classified as
PASS, three as PARTIALLY VERIFIED,
and five as NOT VERIFIED.

Overall Deployment Verification:

PARTIALLY VERIFIED

The recorded actual project expenses
amounted to PHP 2,644, which remained
within the revised estimated budget.

The deployment demonstrates the functional
feasibility of the proposed IoT-based
irrigation monitoring solution under
controlled prototype conditions.

Further technical verification, environmental
protection, security evaluation, long-duration
testing, and agricultural field validation
are recommended before permanent deployment.
