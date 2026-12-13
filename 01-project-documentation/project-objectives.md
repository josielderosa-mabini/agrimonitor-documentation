# AgriMonitor Project Objectives

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. General Objective

To develop an IoT-based irrigation water level and flow
monitoring system with web-based alerts for small-scale farms.

## 3. Specific Objectives

1. To measure the water level of a selected irrigation
   water source using a suitable sensor.

2. To measure water flow through a selected irrigation
   pipe using a flow sensor.

3. To transmit sensor readings to a web-based monitoring
   interface through Wi-Fi.

4. To display water level and flow readings in a clear
   dashboard.

5. To provide web-based alerts when readings reach
   predefined warning conditions.

6. To evaluate the system's measurement performance,
   data transmission, and reliability.

## 4. Implementation of Project Objectives

The AgriMonitor prototype implements
the approved project objectives
through the following hardware
and software technologies:

| Objective | System Implementation |
|---|---|
| Objective 1: Water level measurement | HC-SR04 ultrasonic sensor and calibrated water level percentage calculation |
| Objective 2: Water flow measurement | YF-S201 water flow sensor and pulse-based flow rate calculation |
| Objective 3: Wireless data transmission | ESP32, WiFiManager, HTTPS/TLS, and Firebase Realtime Database |
| Objective 4: Dashboard development | HTML, CSS, and JavaScript web application hosted through GitHub Pages |
| Objective 5: Web-based alerts | Low water level warning and no-flow monitoring conditions |
| Objective 6: System evaluation | Sensor calibration, measurement comparison, functional testing, integration testing, and connectivity evaluation |

The implemented technologies support
the original project objectives
without changing the approved
project scope.

Additional technical functions,
including accumulated water volume
calculation, authentication, and
device connection status monitoring,
support the primary irrigation
monitoring capabilities.

---

## 5. Current Technical Implementation

The AgriMonitor prototype integrates
hardware and software technologies
to support the original project
objectives.

### 5.1 Hardware Technologies

- ESP32 development board.
- HC-SR04 ultrasonic sensor.
- YF-S201 water flow sensor.
- 4-channel HV/LV logic level converter.
- One breadboard and jumper wires.
- USB cable.
- 5V 2.4A USB power adapter.
- 5-liter water container.
- PVC hose and fittings.

### 5.2 Software Technologies

- Arduino IDE.
- ESP32 firmware.
- WiFiManager.
- Firebase Authentication.
- Firebase Realtime Database.
- HTML.
- CSS.
- JavaScript.
- GitHub Pages.

### 5.3 Technical Configuration

| Parameter | Configured Value |
|---|---|
| Ultrasonic Trigger Pin | GPIO25 |
| Ultrasonic Echo Pin | GPIO26 |
| Water Flow Signal Pin | GPIO27 |
| Empty Container Distance | 22.16 cm |
| Full Container Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Flow Calibration Factor | 7.7167 Hz per (L/min) |
| Pulses per Liter | 463.0 |
| Sensor Measurement Interval | 1 second |
| Firebase Upload Interval | 5 seconds |
| Low Water Level Warning | Below 25% |
| Cloud Communication | HTTPS/TLS |
| Wireless Connectivity | 2.4 GHz Wi-Fi |

Sensor measurements are performed
at a configured interval of
one second.

Firebase transmission attempts
are scheduled approximately every
five seconds when the required
network, authentication, sensor
data, and database operation
conditions are satisfied.

The configured intervals describe
the intended firmware scheduling
rather than independently measured
communication performance.

---

## 6. Objective Evaluation Criteria

The project objectives are evaluated
through documented measurements,
functional observations, sensor
calibration, and system testing.

### 6.1 Evaluation Criteria

| Objective | Evaluation Criteria |
|---|---|
| Objective 1: Water level measurement | Sensor readings respond to water level changes and measured distances are compared with reference measurements |
| Objective 2: Water flow measurement | Water flow is detected and accumulated volume is compared with reference measurements |
| Objective 3: Wireless transmission | Sensor readings are successfully transmitted through Wi-Fi and Firebase |
| Objective 4: Dashboard display | Current water level and flow readings are successfully displayed |
| Objective 5: Alert functionality | Web-based alerts respond to predefined monitoring conditions |
| Objective 6: System evaluation | Measurement performance, connectivity, interruptions, and recovery behavior are documented |

### 6.2 Objective 1 - Water Level Measurement

The HC-SR04 ultrasonic sensor
successfully measured the distance
between the sensor and the
water surface.

The ESP32 converted the measured
distance into a calibrated
water level percentage.

| Evaluation | Recorded Result |
|---|---|
| Functional Water Level Monitoring | Successfully demonstrated |
| Ultrasonic Distance Comparison | Six reference measurement trials |
| Mean Measurement Agreement - All Trials | 95.26% |
| Mean Measurement Agreement - Within Calibrated Range | 97.40% across five trials |
| Independent Water Level Percentage Accuracy | NOT VERIFIED |

The recorded results demonstrate
functional water level monitoring
and documented ultrasonic distance
measurement performance.

The measurement agreement values
do not establish independently
verified water level percentage
accuracy.

Objective Status: ACHIEVED within
the functional prototype scope.

### 6.3 Objective 2 - Water Flow Measurement

The YF-S201 water flow sensor
successfully generated pulse
signals during water flow.

The ESP32 processed these signals
to calculate flow rate and
accumulated water volume.

| Evaluation | Recorded Result |
|---|---|
| Functional Water Flow Detection | Successfully demonstrated |
| Flow Sensor Calibration | Three one-liter calibration trials |
| Average Pulses per Liter | 463 |
| Flow Calibration Factor | 7.7167 |
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Mean Measurement Agreement | 90.86% |
| Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |
| Independent Flow Rate Accuracy | NOT VERIFIED |

The recorded results demonstrate
functional water flow monitoring
and accumulated water volume
measurement.

Independent flow rate accuracy
using timed reference measurements
was not established.

Objective Status: ACHIEVED within
the functional prototype scope.

### 6.4 Objective 3 - Wireless Data Transmission

The ESP32 successfully transmitted
processed sensor readings through
Wi-Fi to Firebase Realtime Database.

| Evaluation | Verification Status |
|---|---|
| Wi-Fi Connectivity | PASS |
| Firebase Device Authentication | PASS |
| Sensor Data Transmission | PASS |
| Remote Monitoring Through Separate Networks | PASS |
| Normal HTTPS/TLS Communication | PASS |
| Actual Transmission Interval Measurement | NOT VERIFIED |
| End-to-End Latency Measurement | NOT VERIFIED |
| Packet-Loss Measurement | NOT VERIFIED |

The firmware uses a configured
sensor measurement interval of
one second and a Firebase upload
interval of five seconds.

Actual communication performance
was not formally measured.

Objective Status: ACHIEVED within
the functional prototype scope.

### 6.5 Objective 4 - Dashboard Display

The AgriMonitor web application
successfully displayed sensor
readings received from Firebase
Realtime Database.

| Evaluation | Verification Status |
|---|---|
| Water Level Display | PASS |
| Water Flow Display | PASS |
| Firebase Data Synchronization | PASS |
| Remote Dashboard Access | PASS |
| Basic Desktop and Mobile Access | PASS |
| Complete Responsive Interface Behavior | PARTIALLY VERIFIED |
| Complete Monitoring History Behavior | NOT VERIFIED |

The dashboard demonstrates the
primary monitoring functions
required by the approved objective.

Objective Status: ACHIEVED within
the functional prototype scope.

### 6.6 Objective 5 - Web-Based Alerts

The web application evaluates
available sensor readings against
configured monitoring conditions.

| Evaluation | Recorded Result | Status |
|---|---|---|
| Low Water Level Warning | Warning displayed at 23.75% | PASS |
| No-Flow Detection | 0 L/min and NO FLOW status demonstrated | PASS |
| Complete No-Flow Notification Behavior | Dedicated verification unavailable | NOT VERIFIED |
| Threshold Boundary Testing | Formal testing unavailable | NOT VERIFIED |
| Simultaneous Alert Conditions | Formal testing unavailable | NOT VERIFIED |
| Invalid Measurement Alert Handling | Formal testing unavailable | NOT VERIFIED |

The low water level warning
demonstrates the implementation
of threshold-based web alerts.

A no-flow condition does not
necessarily indicate equipment
failure because irrigation may
have been intentionally stopped.

Complete verification of all
configured alert conditions
remains necessary.

Objective Status: PARTIALLY ACHIEVED.

### 6.7 Objective 6 - System Evaluation

The AgriMonitor prototype underwent
controlled sensor calibration,
hardware testing, software testing,
integration testing, and connectivity
evaluation.

| Evaluation Area | Verification Status |
|---|---|
| Sensor Calibration | COMPLETED |
| Ultrasonic Distance Comparison | COMPLETED |
| Accumulated Water Volume Comparison | COMPLETED |
| Functional Hardware Operation | PASS |
| Primary Monitoring Functions | PASS |
| Wireless Data Transmission | PASS |
| Remote Monitoring | PASS |
| Network Disconnection Detection | PASS |
| Network Reconnection and Recovery | PASS |
| Independent USB Power Operation | PASS |
| Complete Security Verification | PARTIALLY VERIFIED |
| Independent Water Level Percentage Accuracy | NOT VERIFIED |
| Independent Flow Rate Accuracy | NOT VERIFIED |
| Formal Communication Performance Measurement | NOT VERIFIED |
| Long-Duration System Reliability | NOT VERIFIED |

The recorded testing results
provide evidence of the primary
functional capabilities and
measurement performance of
the prototype.

However, formal communication
performance measurements and
long-duration reliability testing
remain incomplete.

Objective Status: PARTIALLY ACHIEVED.

### 6.8 Summary of Objective Achievement

| Objective | Achievement Status |
|---|---|
| Objective 1 - Water Level Measurement | ACHIEVED |
| Objective 2 - Water Flow Measurement | ACHIEVED |
| Objective 3 - Wireless Data Transmission | ACHIEVED |
| Objective 4 - Dashboard Display | ACHIEVED |
| Objective 5 - Web-Based Alerts | PARTIALLY ACHIEVED |
| Objective 6 - System Evaluation | PARTIALLY ACHIEVED |

### 6.9 Objective Achievement Interpretation

| Status | Number of Objectives |
|---|---:|
| Total Approved Specific Objectives | 6 |
| ACHIEVED | 4 |
| PARTIALLY ACHIEVED | 2 |

The achievement classifications
represent the documented functional
progress of the approved project
objectives.

An ACHIEVED classification indicates
that the primary required function
was demonstrated within the
prototype scope.

A PARTIALLY ACHIEVED classification
indicates that relevant functions
or evaluation activities were
demonstrated but additional
verification remains necessary.

These classifications do not
represent certified measurement
accuracy, overall system reliability,
or commercial readiness.

The objective evaluation is based
on existing project testing records
and does not represent additional
independent experiments.

---

## 7. Expected Output

The expected project output is a
functional IoT-based irrigation
monitoring prototype with connected
sensors, an ESP32 controller,
wireless communication, a web-based
dashboard, and a configurable
alert mechanism.

### 7.1 Developed Prototype

The current AgriMonitor prototype
includes the following implemented
outputs:

- Integrated ESP32 monitoring device.
- HC-SR04 water level monitoring.
- YF-S201 water flow monitoring.
- Accumulated water volume calculation.
- Wireless sensor data transmission.
- Firebase Realtime Database integration.
- Firebase Authentication.
- Web-based monitoring dashboard.
- Low water level warning.
- No-flow condition monitoring.
- Device connection status monitoring.
- Independent USB power operation.
- System source code and firmware.

### 7.2 Supporting Project Documentation

The supporting project documentation
includes:

- Project overview and objectives.
- Scope and limitations.
- System architecture and diagrams.
- Hardware specifications.
- Bill of materials.
- Sensor and microcontroller documentation.
- Sensor calibration records.
- Technical implementation documentation.
- System testing procedures.
- Recorded testing results.
- Security implementation documentation.

User manuals, technical manuals,
deployment records, and other
required project documentation
form part of the expected final
documentation deliverables.

### 7.3 Prototype Evaluation

The developed prototype demonstrates
the technical feasibility of
IoT-based irrigation water level
and flow monitoring under
controlled testing conditions.

Additional testing is required
to establish complete alert
behavior, long-term reliability,
and suitability for permanent
agricultural deployment.

---

## 8. Project Boundaries

The project focuses on irrigation
water level and flow monitoring
rather than automatic irrigation
control.

The current AgriMonitor prototype:

- Monitors one water source.
- Monitors one water flow measurement point.
- Requires a suitable and stable
  electrical power supply.
- Requires compatible Wi-Fi and
  internet connectivity for
  remote monitoring.
- Maintains the latest available
  sensor readings in Firebase.
- Calculates accumulated water
  volume during the current
  ESP32 operating session.
- Provides web-based monitoring
  and alerts.

The following functions are
outside the current project scope:

- Automatic water pump activation
  and deactivation.
- Automatic irrigation valve control.
- Automated irrigation scheduling.
- Monitoring of multiple farm locations.
- Permanent historical sensor data
  storage.
- Permanent offline measurement
  buffering.
- Automatic retransmission of
  every missed measurement.
- Persistent accumulated water
  volume across device restarts.
- Advanced predictive analytics.

The prototype is intended for
controlled testing and academic
demonstration.

Actual agricultural field deployment,
water savings, economic benefits,
and long-term system reliability
were not independently established.

Users remain responsible for
interpreting monitoring information
and performing necessary irrigation
management actions.

---

## 9. Reference

The general and specific objectives
presented in this document are
based on the original AgriMonitor
project proposal for Academic
Year 2026-2027.

The approved objectives remain
unchanged.

Technical implementation details
and objective evaluation results
are based on the following
project resources:

- Current ESP32 firmware implementation.
- Documented hardware configuration.
- Sensor calibration records.
- Actual system implementation records.
- Hardware and software testing results.
- Sensor accuracy testing records.
- Integration testing results.
- Connectivity and reliability
  testing records.
- Security implementation documentation.

The objective achievement
classifications distinguish
demonstrated functional capabilities
from evaluation activities
requiring additional verification.

### Related Documentation

- [Project Overview](project-overview.md)
- [Problem Statement](problem-statement.md)
- [Scope and Limitations](scope-and-limitations.md)
- [IoT Technical Justification](iot-technical-justification.md)
- [Proposed Technological Enhancement](proposed-technological-enhancement.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)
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
