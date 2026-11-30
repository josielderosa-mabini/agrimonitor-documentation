# AgriMonitor Scope and Limitations

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Project Scope

AgriMonitor focuses on the development of an IoT-based
monitoring system for irrigation water levels and
water flow in small-scale agricultural applications.

The prototype is designed to monitor one irrigation
water source and one selected pipe or water outlet.

The system integrates sensors, an ESP32 microcontroller,
wireless communication, a cloud database, and a
web-based monitoring application.

## 3. Hardware Scope

The hardware implementation includes:

- ESP32 development board.
- HC-SR04 ultrasonic water level sensor.
- YF-S201 water flow sensor.
- 4-channel HV/LV logic level converter.
- Breadboards and jumper wires.
- USB cable and suitable power supply.
- Water container, tubing, and appropriate fittings.

The hardware prototype is designed for controlled
testing and demonstration of irrigation monitoring.

## 4. Software Scope

The software implementation includes:

- ESP32 firmware developed using Arduino IDE.
- Sensor reading and data processing.
- Water level percentage calculation.
- Water flow rate calculation.
- Accumulated water volume calculation.
- WiFiManager for wireless network configuration.
- Firebase Authentication.
- Firebase Realtime Database.
- Web application using HTML, CSS, and JavaScript.
- Web-based monitoring and alerts.
- Web application deployment through GitHub Pages.

## 5. Major System Functions

### 5.1 Water Level Monitoring

The HC-SR04 ultrasonic sensor measures the distance
between the sensor and the water surface.

The ESP32 converts the measured distance into a
water level percentage using calibration values
established for the prototype container.

### 5.2 Water Flow Monitoring

The YF-S201 water flow sensor generates pulse signals
when water passes through the sensor.

The ESP32 processes these signals to calculate the
water flow rate in liters per minute.

### 5.3 Accumulated Water Volume

The system calculates the accumulated volume of
water passing through the flow sensor in liters.

The accumulated volume resets when the ESP32 restarts.

### 5.4 Wireless Data Transmission

The ESP32 connects to a compatible Wi-Fi network
using WiFiManager.

Sensor measurements are collected every second,
while the latest available readings are uploaded
to Firebase every five seconds under normal
operating conditions.

### 5.5 Web-Based Monitoring

The AgriMonitor web application provides an interface
for viewing irrigation monitoring information through
a compatible web browser.

### 5.6 Web-Based Alerts

The system provides visual alerts when sensor readings
meet predefined warning or critical conditions.

These alerts are intended to inform users about
conditions that may require attention.

The system does not automatically perform corrective
actions in response to alerts.

### 5.7 Monitoring History

The web application provides a visualization of
recent monitoring readings.

The current Firebase sensorData structure stores
the latest sensor readings rather than a permanent
archive of all measurements.

### 5.8 User Authentication

Firebase Authentication and database security rules
are used to support authorized access to monitoring
information and restrict sensor data modification.

## 6. Minimum Viable Product (MVP)

The Minimum Viable Product is the simplest functional
version of AgriMonitor that demonstrates the essential
irrigation monitoring functions.

The essential MVP functions are:

- Water level measurement.
- Water flow measurement.
- Wireless transmission of sensor readings.
- Display of current readings on a web dashboard.
- Web-based low water level alerts.
- Web-based abnormal flow alerts.
- Display of the latest received readings or
  connection status.
- Availability of basic readings for testing and review.

## 7. MVP Completion Criteria

The MVP is considered functional when:

1. Both sensors provide usable measurements.
2. The ESP32 successfully processes sensor readings.
3. Sensor data is transmitted through Wi-Fi.
4. The dashboard displays the received readings.
5. Alerts activate under the defined test conditions.

The achievement of these criteria must be supported
by actual testing results and observations.

## 8. Project Limitations

### 8.1 Limited Monitoring Coverage

The prototype monitors only one water source and
one selected water flow measurement point.

It does not manage multiple irrigation locations
or a complete farm irrigation network.

### 8.2 Internet and Network Dependency

Remote web monitoring requires an available Wi-Fi
connection and access to Firebase services.

Sensor data transmission and web-based alerts may
be delayed or interrupted when connectivity is lost.

### 8.3 Power Supply Dependency

The ESP32 and sensors require a suitable and stable
power supply.

Monitoring operations may stop when the power
supply is disconnected or interrupted.

### 8.4 Water Level Measurement Limitations

Ultrasonic sensor measurements may be affected by:

- Water surface movement.
- Sensor mounting position.
- Container dimensions.
- Physical obstructions.
- Sensor measurement range.

The water level calibration values are specific
to the prototype container and may require
adjustment for other installations.

### 8.5 Water Flow Measurement Limitations

Water flow measurements may be affected by:

- Sensor calibration.
- Water pressure and flow conditions.
- Pipe and hose configuration.
- Sensor installation.
- Air bubbles and other flow disturbances.

Measurement accuracy must be evaluated using
appropriate reference measurements.

### 8.6 Limited Historical Data Storage

The current cloud database implementation maintains
the latest sensor readings.

Permanent historical data storage and advanced
long-term reporting are not included in the
current implementation.

### 8.7 Alert Limitations

Alerts depend on the availability of sensor data,
configured thresholds, and communication services.

A no-flow condition does not necessarily indicate
a malfunction because irrigation may be intentionally
stopped.

Users must interpret alerts according to the actual
irrigation conditions.

### 8.8 Environmental Limitations

The prototype is intended for controlled testing
and academic demonstration.

Its suitability for prolonged outdoor operation,
weather exposure, and actual farm installation
requires further evaluation.

### 8.9 Limited Field Validation

The prototype demonstrates the technical application
of IoT-based irrigation monitoring.

Actual effectiveness in agricultural environments,
water savings, economic benefits, and long-term
reliability require further field testing.

## 9. Excluded Features

The following features are not included in the
current project implementation:

- Automatic water pump activation and deactivation.
- Automatic irrigation valve control.
- Automated irrigation scheduling.
- Monitoring of multiple farm locations.
- Complete farm irrigation network management.
- Advanced predictive analytics.
- Weather-based irrigation automation.
- Soil moisture monitoring.
- Permanent historical sensor data archiving.

These features may be considered for future
development and system enhancement.

## 10. Expected Project Outputs

The expected project outputs include:

- Functional ESP32-based monitoring prototype.
- Integrated water level and water flow sensors.
- Wireless sensor data transmission.
- Firebase Realtime Database integration.
- Web-based monitoring dashboard.
- Web-based warning and critical alerts.
- System source code and firmware.
- Hardware and software configuration guides.
- Testing procedures and documented results.
- User and technical manuals.
- Academic and technical project documentation.

## 11. Future Enhancement Opportunities

Possible future improvements include:

- Automatic water pump control.
- Automatic irrigation valve control.
- Multiple water source monitoring.
- Permanent historical data storage.
- Advanced monitoring reports.
- Improved outdoor hardware protection.
- Additional notification methods.
- Expanded agricultural field testing.

These improvements are outside the scope of the
current prototype.

## 12. Reference

The project scope, limitations, and MVP definition
are based on the original AgriMonitor project
proposal for Academic Year 2026-2027.

Technical details have been updated to reflect
the current prototype implementation.
