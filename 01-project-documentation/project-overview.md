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

The purpose of AgriMonitor is to provide an accessible
and convenient way of monitoring irrigation water levels
and water flow.

The system collects sensor readings using an ESP32
microcontroller and transmits the processed information
to Firebase Realtime Database.

Users can access the monitoring information through
a web-based dashboard and receive visual alerts when
configured irrigation conditions are detected.

The project aims to demonstrate how IoT technology
can support irrigation monitoring and agricultural
water management.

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

Traditional irrigation monitoring is generally managed
by farm owners, farmers, and individuals responsible
for agricultural irrigation activities.

AgriMonitor is developed as an academic prototype
intended for small-scale agricultural applications.

A specific farm owner or partner organization is not
identified in this document unless supported by
confirmed project records.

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

AgriMonitor introduces an IoT-based monitoring system
that integrates hardware and software technologies.

The proposed solution consists of:

- ESP32 microcontroller for data processing.
- HC-SR04 ultrasonic sensor for water level monitoring.
- YF-S201 water flow sensor for flow measurement.
- Logic level converter for signal voltage compatibility.
- WiFiManager for wireless network configuration.
- Firebase Realtime Database for cloud data integration.
- Web-based dashboard for monitoring information.
- Web-based alerts for identified irrigation conditions.

The system reads sensor measurements every second and
uploads the latest available readings to Firebase every
five seconds under normal connectivity and
authentication conditions.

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

- Convenient access to irrigation monitoring information.
- Reduced dependence on continuous physical inspection.
- Improved awareness of water level conditions.
- Identification of water flow interruptions.
- Accessible web-based monitoring and alerts.
- Support for informed irrigation decisions.
- Demonstration of IoT technology in agriculture.

## 15. Current Prototype Status

The current prototype integrates an ESP32 microcontroller,
an ultrasonic sensor, a water flow sensor, wireless
communication, Firebase Realtime Database, and a
web-based monitoring application.

The system focuses on monitoring and alerts.

Automatic water pump control is not included in the
current implementation.

The prototype is intended to demonstrate the technical
feasibility of IoT-based irrigation monitoring before
potential larger-scale agricultural deployment.

## 16. Conclusion

AgriMonitor demonstrates how Internet of Things technology
can be applied to irrigation water level and flow
monitoring.

Through sensor integration, wireless communication,
cloud-based data exchange, and web-based monitoring,
the project aims to provide a practical technological
solution that supports small-scale agricultural
water management.
