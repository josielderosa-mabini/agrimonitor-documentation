# AgriMonitor Project Overview

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Project Information

| Information | Details |
|---|---|
| System Name | AgriMonitor |
| Project Classification | Internet of Things (IoT) |
| Priority Area | Agriculture |
| Institution | Mabini Colleges, Inc. |
| Academic Program | Bachelor of Science in Computer Science |
| Project Output | IoT-Based Monitoring Prototype |

## 3. Project Background

Water is an important resource in agricultural activities,
particularly in irrigation. Small-scale farmers need to
monitor their water supply to support the proper growth
and maintenance of crops.

Traditional irrigation monitoring may require farmers
to physically inspect water containers, water sources,
and irrigation lines. This process requires time and
continuous attention.

Without an accessible monitoring system, farmers may
have difficulty identifying low water levels, interrupted
water flow, and other irrigation conditions that require
immediate attention.

AgriMonitor was developed to address these concerns
through the integration of Internet of Things technology,
sensor-based monitoring, wireless communication,
cloud services, and a web-based application.

## 4. Project Purpose

The purpose of AgriMonitor is to provide
an accessible and convenient way of
monitoring irrigation water levels
and water flow.

The system collects sensor readings
using an ESP32 microcontroller and
transmits the processed information
to Firebase Realtime Database.

Users can access monitoring information
through a web-based dashboard,
including:

- Water level percentage.
- Water flow rate in liters per minute.
- Estimated accumulated water volume.
- Water flow status.
- Latest monitoring update information.
- Device connection status.
- Web-based monitoring alerts.

The system provides visual warnings
when configured monitoring conditions
are detected.

The project demonstrates how IoT
technology can support irrigation
monitoring and agricultural water
management.

AgriMonitor focuses on monitoring
and information accessibility rather
than automatic irrigation control.

## 5. Existing System

The existing process considered in this project is
traditional manual irrigation monitoring.

This process generally involves:

- Physical inspection of available water.
- Manual checking of irrigation water flow.
- Observation of water containers and irrigation lines.
- Manual identification of water supply interruptions.
- Direct intervention when irrigation problems occur.

The proposed system focuses on enhancing this manual
process through sensor-based monitoring and digital
access to irrigation information.
## 6. Existing System Ownership

Traditional irrigation monitoring
is generally managed by farm owners,
farmers, and individuals responsible
for agricultural irrigation activities.

The existing process considered
in this project represents a
general manual irrigation monitoring
approach rather than an information
system owned by a specific organization.

AgriMonitor was developed by
Computer Science students of
Mabini Colleges, Inc. as an
academic IoT prototype intended
for small-scale agricultural
applications.

No specific farm owner, external
deployment partner, or agricultural
organization was identified in
the documented prototype implementation.

The current project demonstrates
the technological enhancement of
traditional irrigation monitoring
under controlled testing conditions.

## 7. Identified Problems

The project addresses the following potential problems
associated with manual irrigation monitoring:

- Dependence on physical inspection.
- Limited access to updated water level information.
- Difficulty identifying interrupted water flow.
- Lack of automated monitoring notifications.
- Limited access to digital monitoring information.
- Additional time and effort required for manual checking.

## 8. Proposed Technological Solution

AgriMonitor introduces an IoT-based
monitoring system that integrates
hardware and software technologies.

### 8.1 Hardware Components

| Component | Function |
|---|---|
| ESP32 Development Board | Sensor data processing and wireless communication |
| HC-SR04 Ultrasonic Sensor | Water level monitoring |
| YF-S201 Water Flow Sensor | Water flow and accumulated volume measurement |
| 4-Channel HV/LV Logic Level Converter | Signal voltage compatibility |
| Breadboard and Jumper Wires | Temporary electrical connections |
| 5V 2.4A USB Power Adapter | Independent prototype operation |
| 5-Liter Water Container | Water level testing environment |
| PVC Hose and Fittings | Water flow testing environment |

The current prototype uses one
breadboard for hardware integration.

### 8.2 Software Technologies

| Technology | Function |
|---|---|
| Arduino IDE | ESP32 firmware development |
| WiFiManager | Wireless network configuration |
| Firebase Authentication | Device and user authentication |
| Firebase Realtime Database | Cloud data storage and synchronization |
| HTML | Web application structure |
| CSS | Web application design |
| JavaScript | Monitoring and alert functionality |
| GitHub Pages | Web application hosting |

### 8.3 System Configuration

| Parameter | Configured Value |
|---|---|
| Ultrasonic Trigger Pin | GPIO25 |
| Ultrasonic Echo Pin | GPIO26 |
| Water Flow Signal Pin | GPIO27 |
| Empty Container Distance | 22.16 cm |
| Full Container Distance | 5.90 cm |
| Flow Calibration Factor | 7.7167 Hz per (L/min) |
| Pulses per Liter | 463.0 |
| Sensor Measurement Interval | 1 second |
| Firebase Upload Interval | 5 seconds |
| Low Water Level Warning | Below 25% |
| Cloud Communication | HTTPS/TLS |

The ESP32 processes sensor measurements
and transmits the latest available
monitoring information to Firebase
Realtime Database.

The web application retrieves the
available readings and presents
them through a monitoring dashboard.

The configured measurement and
upload intervals describe the
intended firmware scheduling.

Actual communication timing may
vary depending on network conditions,
authentication readiness, and
cloud service availability.

The system supports monitoring
and web-based alerts without
automatically controlling irrigation
pumps or valves.

---

## 9. Intended Users and Beneficiaries

### Small-Scale Farmers

The primary intended users who may benefit from
accessible irrigation monitoring information.

### Farm Owners

Individuals responsible for managing agricultural
resources and irrigation activities.

### Farm Workers

Individuals who assist in monitoring and maintaining
irrigation operations.

### Students and Researchers

Individuals interested in agricultural technology,
embedded systems, and Internet of Things applications.

### Future Developers

Individuals who may use the project as a reference
for developing improved agricultural monitoring
and automation systems.

## 10. Relevance to Agriculture

AgriMonitor supports agricultural activities by providing
updated information about irrigation water levels
and water flow.

The system may help farmers identify water supply
conditions and make more informed irrigation decisions.

It demonstrates the potential application of digital
technology in agricultural resource management.

## 11. Relevance to Economy

The system may help reduce the time and effort required
for manual irrigation monitoring.

Improved access to irrigation information may also
support better water resource management and help
identify potential water supply interruptions.

Actual economic savings have not yet been established
through field evaluation.

## 12. Relevance to Education

The project demonstrates the practical application of:

- Internet of Things technology.
- Microcontroller programming.
- Sensor integration and calibration.
- Wireless network communication.
- Cloud database integration.
- Web application development.
- System testing and technical documentation.

It provides an academic learning opportunity for
students studying computer science and related
technology fields.

## 13. Sustainable Development Goal Alignment

The project supports the objectives of Sustainable
Development Goal 2: Zero Hunger, particularly through
its potential contribution to sustainable agriculture
and improved agricultural resource management.

It also relates to responsible water management under
Sustainable Development Goal 6: Clean Water and Sanitation.

These alignments describe the intended contribution
of the prototype rather than verified development
outcomes.

## 14. Expected Project Benefits

AgriMonitor is intended to provide
the following potential benefits:

- Convenient access to irrigation
  monitoring information.

- Reduced dependence on continuous
  physical inspection.

- Improved awareness of water
  level conditions.

- Easier identification of water
  flow interruptions.

- Accessible web-based monitoring
  and alerts.

- Support for informed irrigation
  decisions.

- Demonstration of IoT technology
  in agriculture.

### 14.1 Demonstrated Technical Benefits

The following technical capabilities
were demonstrated during controlled
prototype testing:

- Digital water level monitoring.
- Digital water flow monitoring.
- Successful wireless sensor
  data transmission.
- Cloud-based monitoring through
  Firebase Realtime Database.
- Remote monitoring through
  separate internet-connected networks.
- Low water level warning generation.
- Device disconnection and
  reconnection status monitoring.
- Independent operation using
  a USB power adapter.

### 14.2 Expected Agricultural Benefits

Potential agricultural benefits
include improved access to water
monitoring information, reduced
manual checking, and better
awareness of irrigation conditions.

However, actual water savings,
economic benefits, reduced labor
requirements, and improvements
in agricultural productivity
were not independently established.

These benefits require further
evaluation through actual
agricultural field deployment.

---

## 15. Current Prototype Status

The current AgriMonitor prototype
integrates an ESP32 microcontroller,
HC-SR04 ultrasonic sensor, YF-S201
water flow sensor, logic level
converter, wireless communication,
Firebase Realtime Database, and
a web-based monitoring application.

The prototype has undergone
controlled hardware, software,
sensor measurement, connectivity,
and integration testing.

### 15.1 Implemented System Functions

| System Function | Implementation Status |
|---|---|
| Water Level Monitoring | Implemented |
| Water Flow Monitoring | Implemented |
| Accumulated Water Volume | Implemented |
| Wireless Data Transmission | Implemented |
| Firebase Database Integration | Implemented |
| Web-Based Dashboard | Implemented |
| Web-Based Monitoring Alerts | Implemented |
| Device Connection Status | Implemented |
| Recent Monitoring History | Implemented |
| Firebase Authentication | Implemented |
| Independent USB Power Operation | Implemented |
| Automatic Water Pump Control | Not Implemented |
| Automatic Irrigation Valve Control | Not Implemented |
| Permanent Historical Data Storage | Not Implemented |

Implementation status indicates
the availability of a system
function and does not necessarily
represent complete functional
verification.

### 15.2 Functional Testing Results

| Evaluation | Recorded Result | Status |
|---|---|---|
| Water level monitoring | Functional ultrasonic measurements demonstrated | PASS |
| Water flow monitoring | Functional flow sensor pulse detection demonstrated | PASS |
| Firebase data transmission | Successful sensor data uploads recorded | PASS |
| Web dashboard synchronization | Monitoring readings successfully displayed | PASS |
| Remote monitoring | Separate-network access demonstrated | PASS |
| Low water level warning | Warning displayed at 23.75% water level | PASS |
| No-flow detection | 0 L/min and NO FLOW status demonstrated | PASS |
| Network recovery | Monitoring resumed following reconnection | PASS |
| Independent power operation | Prototype operated without laptop connection | PASS |
| Normal secure cloud communication | Successful NTP synchronization and Firebase communication | PASS |
| Complete security verification | Normal authorized communication demonstrated; additional testing required | PARTIALLY VERIFIED |
| Complete responsive interface behavior | Basic desktop and mobile access demonstrated | PARTIALLY VERIFIED |
| Complete monitoring history behavior | Dedicated functional testing unavailable | NOT VERIFIED |
| Long-duration system reliability | Formal continuous operation testing unavailable | NOT VERIFIED |

The listed evaluations summarize
existing project testing records.

They do not represent additional
independent experiments.

### 15.3 Sensor Measurement Performance

| Evaluation | Recorded Result |
|---|---|
| Ultrasonic Distance Comparison - All Six Trials | 95.26% mean measurement agreement |
| Ultrasonic Distance Comparison - Five Trials Within Calibrated Range | 97.40% mean measurement agreement |
| Water Flow Sensor Calibration | 463 pulses per liter |
| Independent Accumulated Volume Comparison | 90.86% mean measurement agreement |
| Volume Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |

The recorded measurement agreement
values describe the results of
controlled prototype testing.

Independent water level percentage
accuracy and independent flow rate
accuracy were not established.

These results do not represent
certified sensor accuracy or
overall system reliability.

### 15.4 Project Development Cost

| Budget Classification | Amount |
|---|---:|
| Original Proposed Budget | PHP 950 - PHP 2,200 |
| Updated Estimated Budget | PHP 2,330 - PHP 2,830 |
| Recorded Actual Project Expenses | PHP 2,644 |
| Amount Below Updated Maximum Estimate | PHP 186 |

The recorded actual project expenses
include materials purchased during
prototype development and testing.

The total project expense remains
within the updated estimated
budget range.

### 15.5 Current Implementation Boundaries

The current prototype:

- Monitors one water source and
  one water flow measurement point.

- Requires a stable power supply
  and internet connectivity.

- Maintains the latest available
  monitoring record in Firebase.

- Does not maintain permanent
  historical sensor records.

- Does not automatically control
  water pumps or irrigation valves.

- Requires additional security
  and long-duration reliability
  testing.

- Requires further evaluation
  before permanent outdoor
  agricultural installation.

The prototype demonstrates the
technical feasibility of IoT-based
irrigation monitoring under
controlled testing conditions.

Actual agricultural field deployment
and formal stakeholder evaluation
results are not included in the
current documented testing records.

---

## 16. Conclusion

AgriMonitor demonstrates how
Internet of Things technology
can be applied to irrigation
water level and flow monitoring.

Through sensor integration,
embedded processing, wireless
communication, cloud-based data
exchange, and web-based monitoring,
the developed prototype provides
an accessible approach to viewing
irrigation monitoring information.

The recorded functional testing
results demonstrate successful
sensor operation, wireless data
transmission, Firebase integration,
dashboard monitoring, remote
access, and low water level
warning generation.

The prototype also demonstrates
independent operation using a
USB power adapter and monitoring
recovery following network
reconnection.

The project demonstrates the
potential of IoT technology
to support small-scale agricultural
water management.

However, the current implementation
remains an academic prototype
with documented measurement,
communication, security, and
deployment limitations.

Further testing is required to
establish long-term reliability,
actual agricultural effectiveness,
and suitability for permanent
farm installation.

AgriMonitor supports irrigation
monitoring and informed decision-making
while maintaining manual responsibility
for irrigation operations.

---

## 17. Related Documentation

### Project Documentation

- [Problem Statement](problem-statement.md)
- [Project Objectives](project-objectives.md)
- [Scope and Limitations](scope-and-limitations.md)
- [Existing System Analysis](existing-system-analysis.md)
- [IoT Technical Justification](iot-technical-justification.md)
- [Proposed Technological Enhancement](proposed-technological-enhancement.md)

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

- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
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

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Deployed Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

---

## 18. Reference

This project overview is based on
the original AgriMonitor project
proposal for Academic Year 2026-2027,
approved project objectives,
documented hardware and software
implementation, sensor calibration
records, project expense records,
and actual system testing results.

Technical details have been updated
to reflect the current prototype
implementation.

Expected agricultural benefits
are distinguished from demonstrated
technical capabilities and
recorded functional testing results.
