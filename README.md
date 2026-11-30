# AgriMonitor — Project Documentation

### Development of an IoT-Based Irrigation Water Level and Flow Monitoring System with Web-Based Alerts for Small-Scale Farms

![Documentation](https://img.shields.io/badge/Repository-Documentation-blue)
![Technology](https://img.shields.io/badge/Technology-IoT-green)
![Priority](https://img.shields.io/badge/Priority-Agriculture-brightgreen)
![Status](https://img.shields.io/badge/Status-Prototype-orange)

## 1. Introduction

This repository contains the academic and technical
documentation of AgriMonitor, an Internet of Things
(IoT) based irrigation water level and flow monitoring
system designed for small-scale farms.

The documentation provides information about the project
background, objectives, system design, hardware components,
technical implementation, testing, deployment, and
system operation.

## 2. Project Information

| Information | Details |
|---|---|
| Project Name | AgriMonitor |
| Project Classification | Internet of Things (IoT) |
| Priority Area | Agriculture |
| Institution | Mabini Colleges, Inc. |
| Academic Program | Bachelor of Science in Computer Science |
| System Status | Working Prototype |
| Repository Type | Documentation Repository |

## 3. Project Overview

AgriMonitor is designed to support irrigation water
management by providing updated water level and water
flow information through a web-based monitoring system.

The system uses an ESP32 microcontroller, an HC-SR04
ultrasonic sensor, a YF-S201 water flow sensor, and
Firebase Realtime Database.

The collected sensor readings are transmitted through
a wireless internet connection and displayed on the
AgriMonitor web application.

The system also provides web-based alerts to help users
identify irrigation conditions that require attention.

## 4. Purpose of the Repository

This repository serves as the centralized location
for the project's academic and technical documentation.

Its main purposes are to:

- Document the project development process.
- Present the system architecture and hardware design.
- Explain the technical implementation of the system.
- Record testing procedures and actual results.
- Provide user and technical manuals.
- Maintain deployment and configuration records.
- Document encountered issues and implemented solutions.
- Record project improvements and recommendations.
- Support academic evaluation and final defense.

## 5. Planned Documentation Structure

| Directory | Description |
|---|---|
| 01-project-documentation | Project background, objectives, scope, and limitations |
| 02-system-architecture | System architecture, data flow, and hardware diagrams |
| 03-hardware-documentation | Hardware specifications, bill of materials, and sensor documentation |
| 04-technical-implementation | Firmware, software, database, and system integration |
| 05-testing-and-evaluation | Testing procedures, results, and supporting evidence |
| 06-manuals | User manual and technical manual |
| 07-deployment-records | Deployment procedures and configuration records |
| 08-stakeholder-feedback | Available user and stakeholder feedback |
| 09-issues-and-improvements | Encountered problems, solutions, and recommendations |
| 10-project-management | Development timeline, task assignments, and contributions |

## 6. System Technical Overview

| Component | Configuration |
|---|---|
| Microcontroller | ESP32 |
| Water Level Sensor | HC-SR04 Ultrasonic Sensor |
| Water Flow Sensor | YF-S201 |
| Voltage Compatibility | 4-Channel HV/LV Logic Level Converter |
| Wireless Communication | Wi-Fi |
| Network Configuration | WiFiManager |
| Cloud Database | Firebase Realtime Database |
| Authentication | Firebase Authentication |
| Sensor Reading Interval | 1 second |
| Firebase Upload Interval | 5 seconds |
| Web Technologies | HTML, CSS, and JavaScript |
| Web Deployment | GitHub Pages |

## 7. System Repository

The complete system source code, firmware, hardware
configuration, database structure, software dependencies,
and installation instructions are maintained in a
separate repository.

[AgriMonitor System Repository](https://github.com/josielderosa-mabini/agrimonitor)

## 8. Deployed Web Application

The AgriMonitor web application is available at:

[Open AgriMonitor](https://josielderosa-mabini.github.io/agrimonitor/index.html)

Live monitoring depends on the availability of the
ESP32 device, internet connection, Firebase services,
and authorized database access.

## 9. Documentation Guidelines

All documentation must be:

- Accurate and relevant to the actual system.
- Properly named and organized.
- Clear and understandable.
- Updated according to system improvements.
- Supported by actual development and testing evidence.
- Free from exposed passwords and private credentials.

Testing results and stakeholder feedback must reflect
actual activities and observations.

## 10. Repository Management

This repository is maintained for academic documentation,
project evaluation, and final defense requirements.

Project members are responsible for maintaining accurate
documentation and recording their actual contributions.

Commit histories should reflect the actual development
and documentation activities of the group.

Authorized instructors and project members must be
provided with appropriate repository access.

## 11. Project Limitations

The current AgriMonitor prototype focuses on irrigation
water level monitoring, water flow monitoring, and
web-based alerts.

Automatic water pump control is not implemented.

The system requires a stable power supply and internet
connection for remote monitoring.

Additional improvements may be considered for future
development.

## 12. Acknowledgment

This project is developed as part of the academic
requirements of the Bachelor of Science in Computer
Science program at Mabini Colleges, Inc.

---

**AgriMonitor**

Smart Irrigation Monitoring for Small-Scale Farms.
