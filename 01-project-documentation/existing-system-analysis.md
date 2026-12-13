# AgriMonitor Existing System Analysis

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Introduction

This document presents an analysis of the existing
manual irrigation monitoring process considered in
the development of AgriMonitor.

The analysis identifies existing functions, monitoring
practices, technological limitations, and areas
requiring improvement.

It serves as a basis for introducing an IoT-based
irrigation monitoring solution.

## 3. Description of the Existing System

The existing process considered in this project
is traditional manual irrigation monitoring.

In this process, farmers or agricultural workers
physically inspect water sources, storage containers,
and irrigation pipes to determine water availability
and flow conditions.

Monitoring activities depend on direct observation
and the availability of the person responsible
for irrigation.

The existing process may not provide continuous
digital measurements or remote access to irrigation
monitoring information.

## 4. Existing System Ownership

Traditional irrigation monitoring
is generally managed by farm
owners, small-scale farmers,
and agricultural workers
responsible for irrigation
activities.

These individuals are responsible
for checking water availability,
identifying irrigation problems,
and performing necessary
corrective actions.

The existing process considered
in this project represents a
general manual irrigation
monitoring approach rather
than an information system
owned by a specific organization.

No specific farm owner,
agricultural organization,
or external deployment partner
was identified in the documented
project implementation.

AgriMonitor was developed by
Computer Science students of
Mabini Colleges, Inc. as an
academic IoT monitoring prototype.

The current implementation
demonstrates the technological
enhancement of traditional
irrigation monitoring under
controlled testing conditions.

---

## 5. Existing System Functionalities

### 5.1 Manual Water Level Monitoring

Farmers physically inspect water sources or
storage containers to determine the available
water supply.

### 5.2 Manual Water Flow Monitoring

Farmers observe water movement through irrigation
pipes or outlets to determine whether water
is flowing.

### 5.3 Irrigation Condition Assessment

Farmers evaluate irrigation conditions based on
physical observations and practical experience.

### 5.4 Problem Identification

Water shortages, interrupted flow, and other
irrigation concerns are identified through
manual inspection.

### 5.5 Manual Response

When an irrigation problem is identified, the
responsible person performs the necessary
corrective action.

## 6. Current Technologies and Implementation

The traditional monitoring process may involve
the following equipment and methods:

| Equipment or Method | Purpose |
|---|---|
| Water storage container or reservoir | Stores irrigation water |
| Irrigation pipes or hoses | Distributes water |
| Visual inspection | Determines visible water conditions |
| Manual measuring tools | Estimates water level or volume when available |
| Physical observation | Determines whether water is flowing |
| Manual intervention | Addresses identified irrigation problems |

These represent general examples of traditional
irrigation monitoring practices rather than
verified equipment from a specific farm.

## 7. Existing System Workflow

The general manual monitoring process can be
represented as follows:

    Start
      |
      v
    Farmer Inspects Water Source
      |
      v
    Farmer Checks Water Level
      |
      v
    Farmer Inspects Water Flow
      |
      v
    Farmer Evaluates Water Conditions
      |
      v
    Is a Problem Identified?
      |
      +--- Yes ---> Perform Manual Corrective Action
      |
      +--- No ----> Continue Irrigation Monitoring

The process is repeated whenever monitoring
or inspection is required.

## 8. Identified Problems and Limitations

### 8.1 Dependence on Physical Inspection

The existing process requires the responsible
person to visit the irrigation source or
water outlet to determine its condition.

### 8.2 Limited Continuous Monitoring

Changes in water level and water flow may
not be observed immediately when no person
is monitoring the irrigation system.

### 8.3 Limited Numerical Measurements

Visual inspection may not provide precise
water level percentages or numerical flow
rate measurements.

### 8.4 Delayed Problem Identification

Low water levels or interrupted water flow
may remain unnoticed until the next
physical inspection.

### 8.5 Lack of Remote Monitoring

A purely manual monitoring process does not
provide an internet-accessible interface for
viewing irrigation conditions remotely.

### 8.6 Lack of Automated Alerts

Users may not receive automatic notifications
when irrigation water conditions reach
predefined warning levels.

### 8.7 Limited Digital Records

Manual monitoring may not provide organized
digital records of recent water level and
water flow measurements.

### 8.8 Time and Effort Requirements

Repeated physical inspection may require
additional time and effort from farmers
and agricultural workers.

## 9. Areas Requiring Technological Improvement

The identified limitations of
traditional manual irrigation
monitoring provide opportunities
for technological improvement.

| Existing Limitation | Required Improvement | AgriMonitor Implementation |
|---|---|---|
| Manual water level inspection | Sensor-based water level measurement | HC-SR04 ultrasonic sensor |
| Manual flow observation | Digital water flow measurement | YF-S201 water flow sensor |
| Limited numerical information | Calculated monitoring values | ESP32 data processing |
| Limited water volume information | Accumulated volume measurement | Pulse-based volume calculation |
| Dependence on physical presence | Remote web-based monitoring | Firebase and web application |
| Delayed problem identification | Updated monitoring information | Scheduled sensor measurements and cloud updates |
| Lack of automated notifications | Threshold-based web alerts | Low water level warning and no-flow monitoring |
| Limited digital monitoring records | Recent reading visualization | Web-based monitoring history |
| Separate monitoring activities | Centralized monitoring interface | AgriMonitor dashboard |

The implemented technologies
address the identified monitoring
limitations within the defined
prototype scope.

However, physical inspection,
equipment maintenance, and
manual corrective actions
remain necessary.

The technological enhancement
does not completely replace
traditional irrigation management
activities.

---

## 10. Existing and Enhanced System Comparison

The following comparison
presents the general differences
between traditional manual
irrigation monitoring and
the developed AgriMonitor
prototype.

### 10.1 Functional Comparison

| Feature | Existing Manual Process | AgriMonitor |
|---|---|---|
| Water Level Monitoring | Physical inspection | HC-SR04 ultrasonic sensor |
| Water Flow Monitoring | Manual observation | YF-S201 water flow sensor |
| Water Level Information | Visual or manual estimate | Calibrated water level percentage |
| Flow Rate Information | Manual observation or measurement | Calculated liters per minute |
| Water Volume Monitoring | Manual measurement when required | Estimated accumulated volume in liters |
| Data Processing | Human observation | ESP32 microcontroller |
| Monitoring Interface | Physical inspection | Web-based dashboard |
| Remote Monitoring | Not available in a purely manual process | Internet-enabled monitoring |
| Sensor Measurement | During manual inspection | One-second configured interval |
| Cloud Data Updates | Not available in a purely manual process | Five-second configured interval |
| Alerts | Manual problem identification | Threshold-based web alerts |
| Data Storage | Manual records when available | Latest monitoring record in Firebase |
| Monitoring History | Manual records when available | Recent reading visualization |
| Device Connection Status | Not applicable to a purely manual process | Disconnection and reconnection monitoring |
| Access Control | Depends on physical access arrangements | Firebase Authentication and database security rules |
| Corrective Action | Manual intervention | Manual intervention |
| Automatic Pump Control | Manual operation when applicable | Not implemented |
| Automatic Valve Control | Manual operation when applicable | Not implemented |

### 10.2 Enhanced System Boundaries

The AgriMonitor prototype provides
digital monitoring capabilities
that are not available in a
purely manual monitoring process.

However, the enhanced system:

- Requires stable electrical power.
- Requires compatible Wi-Fi and
  internet connectivity for
  remote monitoring.
- Depends on sensor installation
  and calibration.
- Maintains the latest available
  monitoring record in Firebase.
- Does not maintain permanent
  historical sensor records.
- Resets accumulated water volume
  when the ESP32 restarts.
- Does not automatically operate
  irrigation pumps or valves.

The configured sensor measurement
and cloud upload intervals
represent firmware scheduling
rather than independently measured
communication performance.

### 10.3 Comparison Interpretation

The comparison demonstrates
the technological differences
between the general manual
monitoring process and the
developed IoT prototype.

It does not represent a
controlled comparative field
experiment involving actual
agricultural operations.

Verified reductions in manual
monitoring time, water consumption,
labor costs, and agricultural
expenses have not been established.

---

## 11. Proposed Direction for Improvement

AgriMonitor introduces sensor-based
monitoring to improve access
to irrigation water information.

### 11.1 Hardware Enhancement

The developed prototype integrates:

- ESP32 development board.
- HC-SR04 ultrasonic sensor.
- YF-S201 water flow sensor.
- 4-channel HV/LV logic level converter.
- One breadboard and jumper wires.
- USB cable.
- 5V 2.4A USB power adapter.
- 5-liter water container.
- PVC hose and fittings.

The USB power adapter supports
prototype operation independently
of the development computer.

### 11.2 Software Enhancement

The developed system uses:

- ESP32 firmware developed
  through Arduino IDE.
- WiFiManager for wireless
  network configuration.
- Firebase Authentication.
- Firebase Realtime Database.
- HTTPS/TLS cloud communication.
- HTML, CSS, and JavaScript.
- GitHub Pages for web deployment.

### 11.3 Technical Configuration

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
| No-Flow Monitoring Condition | 0 L/min |
| Wireless Connectivity | 2.4 GHz Wi-Fi |
| Cloud Communication | HTTPS/TLS |

### 11.4 Enhanced Monitoring Process

The ESP32 processes sensor
measurements and calculates
water level percentage, water
flow rate, and accumulated
water volume.

Firebase transmission attempts
are scheduled approximately every
five seconds when the required
network, authentication, sensor
data, and database operation
conditions are satisfied.

The web application retrieves
the latest available monitoring
information from Firebase.

The dashboard presents the
monitoring values and evaluates
configured warning conditions.

Actual transmission intervals
and end-to-end communication
latency were not formally
measured.

The enhancement focuses on
improving monitoring capabilities
rather than replacing the
farmer's responsibility for
irrigation management.

---

## 12. Expected Improvements

### 12.1 Intended Improvements

The technological enhancement
is expected to provide:

- More accessible irrigation
  monitoring information.

- Reduced dependence on repeated
  physical inspection.

- Numerical water level and
  flow measurements.

- Improved awareness of
  irrigation conditions.

- Remote access to monitoring
  information.

- Automated web-based warnings
  for configured conditions.

- A centralized monitoring
  interface.

- Support for informed irrigation
  decisions.

### 12.2 Demonstrated Technical Improvements

The developed AgriMonitor
prototype underwent controlled
hardware, software, sensor
measurement, connectivity,
and integration testing.

| Technical Improvement | Recorded Result | Status |
|---|---|---|
| Digital water level monitoring | Functional ultrasonic measurements demonstrated | PASS |
| Digital water flow monitoring | Functional flow sensor pulse detection demonstrated | PASS |
| Embedded data processing | Calculated monitoring values generated | PASS |
| Accumulated volume monitoring | Functional volume calculation demonstrated | PASS |
| Wireless data transmission | Successful Wi-Fi communication demonstrated | PASS |
| Cloud database integration | Successful Firebase data uploads recorded | PASS |
| Centralized dashboard | Water level and flow readings displayed | PASS |
| Remote monitoring | Separate-network access demonstrated | PASS |
| Low water level warning | Warning displayed at 23.75% water level | PASS |
| No-flow detection | 0 L/min and NO FLOW status demonstrated | PASS |
| Device connection monitoring | Disconnection and reconnection status demonstrated | PASS |
| Independent power operation | Prototype operated without laptop connection | PASS |
| Complete alert functionality | Low water warning demonstrated; additional testing required | PARTIALLY VERIFIED |
| Complete security verification | Normal authorized communication demonstrated | PARTIALLY VERIFIED |
| Complete monitoring history behavior | Dedicated functional testing unavailable | NOT VERIFIED |
| Long-duration system reliability | Formal continuous operation testing unavailable | NOT VERIFIED |

### 12.3 Functional Verification Summary

| Verification Status | Number of Listed Evaluations |
|---|---:|
| Total Listed Evaluations | 16 |
| PASS | 12 |
| PARTIALLY VERIFIED | 2 |
| NOT VERIFIED | 2 |
| Recorded Final FAIL | 0 |

The listed evaluations summarize
existing project testing records
and do not represent additional
independent experiments.

The absence of recorded final
failures does not establish
that the system is free from
technical defects.

### 12.4 Recorded Sensor Measurement Performance

| Evaluation | Recorded Result |
|---|---|
| Ultrasonic Distance Comparison | Six reference measurement trials |
| Mean Measurement Agreement - All Trials | 95.26% |
| Mean Measurement Agreement - Within Calibrated Range | 97.40% across five trials |
| Water Flow Sensor Calibration | Three one-liter calibration trials |
| Average Pulses per Liter | 463 |
| Independent Accumulated Volume Comparison | Five reference volume trials |
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Mean Volume Measurement Agreement | 90.86% |
| Volume Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |

The recorded measurement agreement
values describe the results
of controlled prototype testing.

Independent water level percentage
accuracy and independent flow
rate accuracy were not established.

The results do not represent
certified measurement accuracy
or overall system reliability.

### 12.5 Expected Agricultural Improvements

The demonstrated technical
capabilities indicate the
potential of IoT technology
to support irrigation monitoring.

However, the following expected
improvements remain unverified:

- Actual reduction in manual
  monitoring time.

- Reduced agricultural labor
  requirements.

- Improved irrigation efficiency.

- Reduced water consumption.

- Increased agricultural
  productivity.

- Reduced agricultural operating
  expenses.

- Improved farmer satisfaction.

Further stakeholder evaluation
and agricultural field testing
are necessary to establish
these potential benefits.

---

## 13. Analysis Limitations

### 13.1 Existing System Analysis Limitations

The existing system analysis
is based on the general
characteristics of traditional
manual irrigation monitoring
described in the original
AgriMonitor project proposal.

The described monitoring practices
do not represent verified
observations from a specific
agricultural organization
or farm location.

Actual monitoring practices,
frequency of irrigation problems,
and specific farmer requirements
require further validation.

### 13.2 Comparative Evaluation Limitations

The comparison between traditional
manual monitoring and AgriMonitor
is based on their respective
monitoring functions and
technological characteristics.

A controlled comparative field
experiment between manual
irrigation monitoring and
AgriMonitor was not conducted.

Actual differences in monitoring
time, labor requirements, water
consumption, and operating costs
were not formally measured.

### 13.3 Technical Evaluation Limitations

The current prototype has
the following documented
technical limitations:

- Independent water level
  percentage accuracy was
  not established.

- Independent flow rate
  accuracy was not established.

- Formal measurement acceptance
  tolerances were not established.

- Actual communication latency,
  packet loss, and recovery
  duration were not formally
  measured.

- Complete alert behavior
  remains unverified.

- Complete monitoring history
  behavior remains unverified.

- Comprehensive security
  verification remains incomplete.

- Formal long-duration reliability
  testing was not conducted.

### 13.4 Deployment Limitations

The current prototype:

- Monitors one water source
  and one water flow measurement
  point.

- Requires stable electrical
  power and compatible network
  connectivity.

- Uses temporary breadboard
  and jumper wire connections.

- Does not include a certified
  waterproof electronics enclosure.

- Does not maintain permanent
  historical sensor records.

- Does not permanently buffer
  offline measurements.

- Does not automatically control
  irrigation pumps or valves.

The prototype is intended
for controlled testing and
academic demonstration.

### 13.5 Stakeholder and Agricultural Limitations

Formal stakeholder evaluation
results are not included in
the current documented records.

Actual agricultural field
deployment remains unverified.

No specific water savings,
productivity improvements,
farmer satisfaction, or
economic benefits are claimed
without supporting evidence.

Further technical evaluation,
stakeholder assessment, and
agricultural field testing
are required before permanent
farm deployment.

---

## 14. Conclusion

Traditional manual irrigation
monitoring generally depends
on physical inspection and
human observation.

AgriMonitor introduces an
IoT-based approach that
integrates physical sensors,
embedded processing, wireless
communication, cloud services,
and web-based monitoring.

The developed prototype
demonstrates functional water
level monitoring, water flow
monitoring, accumulated volume
calculation, wireless data
transmission, and remote
dashboard access.

The recorded testing results
also demonstrate low water
level warning generation,
device connection monitoring,
and independent USB-powered
operation.

These technical capabilities
provide an alternative approach
to accessing irrigation
monitoring information.

However, the comparison does
not establish that AgriMonitor
completely eliminates the
limitations of traditional
manual irrigation monitoring.

Actual reductions in monitoring
time, water consumption, labor
requirements, and agricultural
expenses require further
evaluation.

The current implementation
remains an academic IoT
prototype with documented
technical, measurement,
security, and deployment
limitations.

AgriMonitor demonstrates the
potential of IoT technology
to enhance irrigation monitoring
while maintaining manual
responsibility for actual
irrigation operations.

---
## 15. Reference

This existing system analysis
is based on the following
project resources:

- Original AgriMonitor project
  proposal for Academic Year
  2026-2027.
- Approved project objectives.
- Documented project scope
  and limitations.
- Proposed technological
  enhancement.
- Current ESP32 firmware
  implementation.
- Hardware specifications.
- Sensor calibration records.
- Actual system implementation
  records.
- Hardware and software
  testing results.
- Sensor accuracy testing
  records.
- Integration testing results.
- Connectivity and reliability
  testing records.
- Security implementation
  documentation.

The existing manual monitoring
process represents a general
description rather than a
verified case study of a
specific agricultural organization.

The enhanced system comparison
reflects the current AgriMonitor
prototype implementation and
documented functional testing
results.

Demonstrated technical capabilities
are distinguished from expected
agricultural improvements and
unverified economic benefits.

### Related Documentation

- [Project Overview](project-overview.md)
- [Problem Statement](problem-statement.md)
- [Project Objectives](project-objectives.md)
- [Scope and Limitations](scope-and-limitations.md)
- [IoT Technical Justification](iot-technical-justification.md)
- [Proposed Technological Enhancement](proposed-technological-enhancement.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [System Process Flowchart](../02-system-architecture/system-process-flowchart.md)
- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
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
