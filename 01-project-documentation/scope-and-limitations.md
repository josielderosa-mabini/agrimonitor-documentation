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

| Hardware Component | Quantity |
|---|---|
| ESP32 Development Board | 1 |
| HC-SR04 Ultrasonic Sensor | 1 |
| YF-S201 Water Flow Sensor | 1 |
| 4-Channel HV/LV Logic Level Converter | 1 |
| Breadboard | 1 |
| Jumper Wires | As required |
| USB Cable | 1 |
| 5V 2.4A USB Power Adapter | 1 |
| 5-Liter Water Container | 1 |
| PVC Hose and Fittings | 1 set |

The hardware prototype is designed
for controlled testing and academic
demonstration of irrigation monitoring.

The ESP32 operates independently
of the development computer using
a USB power adapter.

The power adapter rating represents
its labeled output capacity rather
than measured system current consumption.

The current hardware implementation
does not include automatic water
pumps, relay modules, or automatic
irrigation valves.

---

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

The HC-SR04 ultrasonic sensor measures
the distance between the sensor
and the water surface.

The ESP32 converts the measured
distance into a water level percentage
using the calibration values
established for the prototype container.

| Calibration Parameter | Configured Value |
|---|---|
| Empty Container Distance | 22.16 cm |
| Full Container Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |

Valid calculated water level values
are constrained to a range of
0% to 100%.

The calculated percentage represents
the calibrated water height range
rather than a direct measurement
of total container volume.

Functional water level monitoring
was successfully demonstrated.

Independent water level percentage
accuracy remains unverified.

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

The ESP32 connects to a compatible
2.4 GHz Wi-Fi network using WiFiManager.

The device synchronizes its network
time and establishes secure Firebase
communication.

Sensor measurements are performed
at a configured interval of one second.

Firebase transmission attempts are
scheduled approximately every five
seconds when the required network,
authentication, sensor data, and
database operation conditions
are satisfied.

The system uses HTTPS/TLS for
secure cloud communication.

Successful Firebase data transmission
and remote dashboard monitoring were
demonstrated during prototype testing.

Actual transmission intervals,
end-to-end latency, and packet loss
were not formally measured.

The configured intervals do not
guarantee exact communication timing.

### 5.5 Web-Based Monitoring

The AgriMonitor web application provides an interface
for viewing irrigation monitoring information through
a compatible web browser.

### 5.6 Web-Based Alerts

The system provides web-based alerts
when available sensor readings meet
configured monitoring conditions.

| Monitoring Condition | System Response |
|---|---|
| Valid water level below 25% | Low Water Level Warning |
| Water flow rate of 0 L/min | No-Flow Alert Condition |
| No configured warning condition detected | Normal Monitoring |

A low water level warning was
successfully demonstrated at a
recorded water level of 23.75%.

No-flow detection was demonstrated
through a recorded flow rate of
0 L/min and a NO FLOW status.

A no-flow condition does not
necessarily indicate equipment
failure because irrigation may
have been intentionally stopped.

Complete no-flow notification
behavior, threshold boundary testing,
simultaneous alerts, and invalid
measurement handling remain
unverified.

The alerts are intended to inform
users about monitoring conditions
that may require attention.

The system does not automatically
perform corrective irrigation
actions in response to alerts.

### 5.7 Monitoring History

The web application includes
visualization of recent monitoring
readings.

The current Firebase sensorData
structure maintains the latest
available monitoring record.

Each successful upload replaces
the previous monitoring record.

Permanent historical storage of
every sensor measurement is not
implemented.

The current firmware does not
permanently buffer or automatically
retransmit every missed measurement
during network interruptions.

The accumulated water volume is
maintained during the current
ESP32 operating session and resets
when the device restarts.

Complete history visualization
and long-duration data retention
behavior remain unverified.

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

The achievement of these criteria
must be supported by actual testing
results and observations.

### 7.1 MVP Functional Verification

| MVP Function | Recorded Result | Status |
|---|---|---|
| Water level measurement | Functional ultrasonic measurements demonstrated | PASS |
| Water flow measurement | Functional water flow pulse detection demonstrated | PASS |
| Embedded data processing | Calculated monitoring values displayed | PASS |
| Wireless data transmission | Successful Wi-Fi and Firebase communication | PASS |
| Web dashboard monitoring | Water level and flow readings displayed | PASS |
| Low water level alert | Warning displayed at 23.75% | PASS |
| Abnormal flow alert | No-flow detection demonstrated; complete notification behavior unverified | PARTIALLY VERIFIED |
| Latest received readings | Firebase monitoring values successfully displayed | PASS |
| Device connection status | Disconnection and reconnection status demonstrated | PASS |
| Basic readings for testing and review | Serial Monitor and dashboard readings recorded | PASS |

### 7.2 MVP Verification Summary

| Status | Number of Listed Functions |
|---|---:|
| Total Listed MVP Functions | 10 |
| PASS | 9 |
| PARTIALLY VERIFIED | 1 |
| Recorded Final FAIL | 0 |

The available testing results
demonstrate the primary monitoring
capabilities of the AgriMonitor
prototype.

Complete verification of all alert
conditions remains necessary.

The listed results are based on
existing project testing records
and do not represent additional
independent experiments.

The functional MVP demonstration
does not establish commercial
readiness, certified measurement
accuracy, or long-term reliability.

---

## 8. Project Limitations

### 8.1 Limited Monitoring Coverage

The prototype monitors only one
water source and one selected
water flow measurement point.

It does not manage multiple
irrigation locations or a
complete farm irrigation network.

### 8.2 Internet and Network Dependency

Remote web monitoring requires
a compatible 2.4 GHz Wi-Fi network,
internet connectivity, and access
to Firebase services.

Normal firmware startup requires
successful network time synchronization.

Sensor data transmission and
web-based alerts may be delayed
or interrupted when connectivity
is lost.

Actual transmission intervals,
end-to-end latency, packet loss,
and network recovery duration
were not formally measured.

### 8.3 Power Supply Dependency

The ESP32 and sensors require
a suitable and stable power supply.

The current prototype uses a
5V 2.4A USB power adapter.

Monitoring operations stop when
the power supply is disconnected
or interrupted.

Actual electrical current consumption
and long-duration power stability
were not formally measured.

### 8.4 Water Level Measurement Limitations

Ultrasonic sensor measurements
may be affected by:

- Water surface movement.
- Sensor mounting position.
- Container dimensions.
- Physical obstructions.
- Sensor measurement range.
- Environmental conditions.

The water level calibration values
are specific to the prototype
container and may require adjustment
for other installations.

The recorded ultrasonic distance
comparison produced the following
results:

| Evaluation | Mean Measurement Agreement |
|---|---:|
| All six distance comparison trials | 95.26% |
| Five trials within the calibrated distance range | 97.40% |

These values describe the recorded
distance comparison results and do
not establish independently verified
water level percentage accuracy.

### 8.5 Water Flow Measurement Limitations

Water flow measurements may be
affected by:

- Sensor calibration.
- Water pressure and flow conditions.
- Pipe and hose configuration.
- Sensor installation.
- Air bubbles and other flow disturbances.

Independent accumulated water volume
comparison testing produced the
following results:

| Evaluation | Recorded Result |
|---|---|
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Mean Measurement Agreement | 90.86% |
| Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |

These results describe the recorded
accumulated volume comparison tests.

Independent flow rate accuracy
using timed reference measurements
was not established.

The recorded measurement agreement
values do not represent certified
sensor accuracy.

### 8.6 Limited Historical Data Storage

The current cloud database
implementation maintains the
latest available monitoring record.

Permanent historical data storage
and advanced long-term reporting
are not implemented.

The current firmware does not
permanently buffer or automatically
retransmit every missed measurement.

Accumulated water volume resets
when the ESP32 restarts.

### 8.7 Alert Limitations

Alerts depend on available sensor
data, configured thresholds,
and communication services.

A no-flow condition does not
necessarily indicate a malfunction
because irrigation may be
intentionally stopped.

Users must interpret alerts
according to actual irrigation
conditions.

Complete threshold boundary testing,
simultaneous alert behavior,
repeated alerts, and invalid
measurement handling remain
unverified.

### 8.8 Environmental Limitations

The prototype is intended for
controlled testing and academic
demonstration.

The hardware uses one breadboard
and jumper wires for temporary
electrical connections.

The HC-SR04 ultrasonic sensor
requires protection from direct
water exposure.

The prototype does not include
a certified waterproof enclosure.

Its suitability for prolonged
outdoor operation, weather exposure,
and permanent agricultural
installation requires further
evaluation.

### 8.9 Limited Field Validation

The prototype demonstrates the
technical application of IoT-based
irrigation monitoring.

Actual agricultural field deployment
remains unverified.

Water savings, economic benefits,
and long-term agricultural
effectiveness were not independently
established.

Formal long-duration system
reliability testing was not
conducted.

### 8.10 Security Limitations

The system uses Firebase Authentication,
database security rules, and
HTTPS/TLS communication.

However:

- Separate authenticated viewer
  roles are not implemented.

- Comprehensive database field
  validation is not implemented.

- Complete unauthorized access
  testing remains unverified.

- The local HTTP interface does
  not implement authentication
  or HTTPS encryption.

- Negative TLS certificate
  testing remains unverified.

- Firebase API key configuration
  requires continued security review.

- Comprehensive penetration testing
  was not conducted.

Overall security verification
remains PARTIALLY VERIFIED.

### 8.11 Invalid Measurement Handling

Invalid ultrasonic measurements
may result in unavailable distance
and water level values.

Firebase Realtime Database may
remove fields assigned null values.

An unavailable measurement must
be distinguished from a valid
water level reading of 0%.

Complete end-to-end invalid
measurement handling remains
unverified.

### 8.12 Evaluation Limitations

The available testing results
are based on controlled prototype
testing and documented development
observations.

Formal measurement acceptance
tolerances were not established.

The recorded results do not
establish certified accuracy,
commercial readiness, or
long-term system reliability.

Formal stakeholder evaluation
results are not included in
the current documented testing
records.

---

## 9. Excluded Features

The following features are not
included in the current project
implementation:

- Automatic water pump activation
  and deactivation.
- Automatic irrigation valve control.
- Automated irrigation scheduling.
- Monitoring of multiple farm locations.
- Complete farm irrigation network
  management.
- Advanced predictive analytics.
- Weather-based irrigation automation.
- Soil moisture monitoring.
- Permanent historical sensor data
  archiving.
- Permanent offline measurement
  buffering.
- Automatic retransmission of
  every missed measurement.
- Persistent accumulated water volume
  across device restarts.
- Cellular communication.
- LoRa communication.
- Separate authenticated viewer roles.
- SMS and email alert notifications.
- Solar-powered operation.

These features may be considered
for future development and
system enhancement.

The current AgriMonitor prototype
focuses on irrigation monitoring,
wireless data transmission,
visualization, and web-based alerts
rather than automatic irrigation
control.

---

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

The project scope, limitations,
and MVP definition are based on
the following project resources:

- Original AgriMonitor project
  proposal for Academic Year
  2026-2027.
- Approved project objectives.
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

Technical details have been updated
to reflect the current prototype
implementation.

The original project scope and
MVP definition remain the basis
of the system development.

Recorded functional results are
distinguished from expected
behavior and functions requiring
additional verification.

### Related Documentation

- [Project Objectives](project-objectives.md)
- [Project Overview](project-overview.md)
- [IoT Technical Justification](iot-technical-justification.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Bill of Materials](../03-hardware-documentation/bill-of-materials.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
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
