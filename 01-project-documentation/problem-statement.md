# AgriMonitor Problem Statement and Justification

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Background of the Problem

Irrigation plays an important role in agricultural
production because crops require an adequate water
supply for proper growth and development.

Small-scale farmers may rely on traditional methods
of monitoring irrigation water levels and water flow.
These methods often involve physical inspection of
water containers, water sources, and irrigation lines.

Manual monitoring requires time, effort, and regular
attention from the person responsible for irrigation.

Without an accessible monitoring system, farmers may
not immediately identify low water levels, interrupted
water flow, or other conditions that require attention.

These concerns provide an opportunity to introduce
a sensor-based monitoring system that makes irrigation
information more accessible through digital technology.

## 3. General Problem Statement

Traditional manual irrigation monitoring requires
physical inspection to determine water availability
and water flow conditions.

The lack of accessible and updated monitoring information
may make it difficult for small-scale farmers to identify
irrigation problems promptly and manage their water
resources conveniently.

## 4. Specific Problems

### 4.1 Dependence on Manual Monitoring

Farmers may need to physically inspect water containers
and irrigation lines to determine their current condition.

This process requires additional time and effort.

### 4.2 Limited Water Level Information

Traditional monitoring may not provide continuous
numerical information about the available water level.

Without updated measurements, users may have difficulty
determining when the water supply is becoming insufficient.

### 4.3 Difficulty Monitoring Water Flow

Manual observation may not provide accurate numerical
information about the rate of water passing through
an irrigation line.

Water flow interruptions may also remain unnoticed
until a physical inspection is performed.

### 4.4 Lack of Automated Alerts

Traditional irrigation monitoring may not include
automated notifications for low water levels or
interrupted water flow.

Users may need to rely on direct observation to
identify conditions that require attention.

### 4.5 Limited Remote Monitoring

Manual monitoring requires the responsible person
to be physically present near the irrigation system.

Without network-based monitoring, users cannot
conveniently access updated irrigation information
from another location.

### 4.6 Limited Digital Monitoring Records

Traditional monitoring may not provide an organized
digital representation of recent water level and
water flow readings.

This may limit the user's ability to observe changes
in irrigation conditions over time.

## 5. Affected Stakeholders

| Stakeholder | Identified Concern |
|---|---|
| Small-Scale Farmers | Time and effort required for manual monitoring |
| Farm Owners | Limited access to updated irrigation information |
| Farm Workers | Dependence on physical inspection |
| Irrigation Personnel | Difficulty identifying water supply interruptions |

These stakeholders represent the intended users
and potential beneficiaries of the proposed system.

## 6. Proposed Solution

AgriMonitor introduces an IoT-based irrigation monitoring
system that integrates sensors, a microcontroller,
wireless communication, cloud services, and a
web-based application.

The system uses the following components:

- HC-SR04 ultrasonic sensor for water level monitoring.
- YF-S201 water flow sensor for flow rate measurement.
- ESP32 microcontroller for sensor data processing.
- Logic level converter for signal voltage compatibility.
- WiFiManager for wireless network configuration.
- Firebase Realtime Database for cloud data integration.
- Web-based dashboard for monitoring information.
- Web-based alerts for identified irrigation conditions.

The ESP32 reads sensor measurements every second and
uploads the latest available readings to Firebase every
five seconds under normal operating conditions.

Users can access the monitoring information through
the AgriMonitor web application using a compatible
internet-enabled device.

## 7. Problem and Solution Mapping

| Identified Problem | AgriMonitor Solution |
|---|---|
| Dependence on manual inspection | Sensor-based monitoring |
| Limited water level information | Water level percentage display |
| Difficulty monitoring water flow | Flow rate measurement in liters per minute |
| Limited water volume information | Accumulated water volume monitoring |
| Lack of automated alerts | Web-based alert notifications |
| Limited remote access | Internet-enabled web dashboard |
| Limited digital monitoring records | Recent monitoring history visualization |

## 8. Justification of the Proposed System

AgriMonitor was developed to demonstrate how Internet
of Things technology can improve access to irrigation
monitoring information.

The integration of sensors allows the system to collect
measurements without requiring continuous manual
inspection.

The ESP32 provides processing and wireless communication
capabilities, allowing sensor information to be
transmitted to an online database.

Firebase Realtime Database provides a centralized
location for the latest sensor readings.

The web-based application allows authorized users to
view monitoring information through compatible devices.

Web-based alerts help users identify configured water
level and water flow conditions that require attention.

The combination of these technologies provides a
practical approach to developing an accessible
irrigation monitoring prototype.

## 9. Technical Justification

### ESP32 Microcontroller

The ESP32 was selected because it supports sensor
integration, data processing, and built-in Wi-Fi
communication.

### HC-SR04 Ultrasonic Sensor

The ultrasonic sensor measures the distance between
the sensor and the water surface without requiring
direct contact with the water.

### YF-S201 Water Flow Sensor

The water flow sensor produces pulse signals that
allow the ESP32 to calculate water flow rate and
accumulated water volume.

### Firebase Realtime Database

Firebase provides cloud-based data integration,
authentication, and access to updated sensor readings.

### Web-Based Application

A web-based application allows users to access
monitoring information through a browser without
requiring a separate native mobile application.

### WiFiManager

WiFiManager allows the ESP32 to connect to different
compatible wireless networks without requiring
Wi-Fi credentials to be hardcoded in the firmware.

## 10. Expected Benefits

The proposed system is expected to provide the
following potential benefits:

- More convenient irrigation monitoring.
- Reduced dependence on continuous manual inspection.
- Improved awareness of water availability.
- Easier identification of water flow interruptions.
- Accessible monitoring information through a web browser.
- Automated web-based alerts.
- Support for informed irrigation decisions.
- Practical application of IoT technology in agriculture.

## 11. Supporting Evidence and Validation

The identified problems are based on the general
characteristics of traditional manual irrigation
monitoring.

The project includes prototype development, sensor
testing, calibration, wireless communication testing,
and cloud database integration.

Actual testing procedures, measurements, and supporting
evidence are maintained separately in the Testing and
Evaluation section of the Documentation Repository.

Claims regarding farmer satisfaction, water savings,
economic benefits, and agricultural productivity
require further stakeholder evaluation or field testing.

## 12. Scope of the Proposed Intervention

AgriMonitor focuses on irrigation water level monitoring,
water flow monitoring, accumulated water volume
measurement, and web-based alerts.

The current prototype does not include automatic
water pump control or automated irrigation scheduling.

Users remain responsible for taking appropriate action
based on the monitoring information and alerts.

## 13. Conclusion

The identified limitations of manual irrigation monitoring
provide a justification for developing an IoT-based
monitoring system.

AgriMonitor integrates sensor technology, wireless
communication, cloud services, and a web-based
application to provide accessible irrigation information.

The project demonstrates the potential of IoT technology
to support irrigation monitoring and water resource
management for small-scale agricultural applications.
