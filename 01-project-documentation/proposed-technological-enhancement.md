# AgriMonitor Proposed Technological Enhancement

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Introduction

AgriMonitor introduces an Internet of Things (IoT)
based technological enhancement to traditional
manual irrigation monitoring.

The enhancement integrates physical sensors,
embedded processing, wireless communication,
cloud services, and a web-based application.

It aims to improve access to irrigation water
level and flow information while reducing
dependence on repeated physical inspection.

## 3. Selected Technology

The primary technology selected for the project
is the Internet of Things (IoT).

IoT technology allows physical devices to collect,
process, and exchange information through a
network connection.

AgriMonitor applies this technology by connecting
water monitoring sensors to an ESP32 microcontroller
that transmits processed measurements to a
cloud-based database.

The monitoring information is then made available
through a web-based application.

## 4. Purpose of the Technological Enhancement

The technological enhancement aims to:

- Introduce sensor-based irrigation monitoring.
- Provide numerical water level measurements.
- Provide numerical water flow measurements.
- Monitor accumulated water volume.
- Enable remote access to irrigation information.
- Provide web-based warning and critical alerts.
- Present monitoring information through a
  centralized dashboard.
- Support informed irrigation management decisions.

The enhancement focuses on monitoring and
information accessibility rather than automatic
irrigation control.

## 5. Selected Technologies and Their Functions

| Technology | Function |
|---|---|
| Internet of Things | Connects physical monitoring devices to an online platform |
| ESP32 | Processes sensor readings and transmits data |
| HC-SR04 | Measures the distance between the sensor and water surface |
| YF-S201 | Measures water flow through pulse signals |
| Logic Level Converter | Provides signal voltage compatibility |
| Wi-Fi | Enables wireless network communication |
| WiFiManager | Simplifies wireless network configuration |
| Firebase Realtime Database | Stores and synchronizes the latest sensor readings |
| Firebase Authentication | Supports authenticated system access |
| HTML | Provides web application structure |
| CSS | Provides visual design and responsive layout |
| JavaScript | Handles web application functionality |
| GitHub Pages | Hosts the web application |

## 6. Technical Justification

### 6.1 Sensor-Based Monitoring

Sensors provide numerical measurements that can
be processed and displayed digitally.

This approach reduces the need to rely entirely
on visual inspection when determining water
level and flow conditions.

### 6.2 Embedded Processing

The ESP32 provides the processing capabilities
required to interpret sensor signals and calculate
monitoring values.

Its built-in Wi-Fi capability also supports
wireless communication with the cloud database.

### 6.3 Wireless Connectivity

Wi-Fi allows the monitoring device to transmit
sensor information without requiring a direct
wired connection to the user's computer.

WiFiManager provides a configurable connection
method for compatible wireless networks.

### 6.4 Cloud-Based Data Integration

Firebase Realtime Database provides a centralized
platform for storing the latest sensor readings
and making them available to the web application.

This allows monitoring information to be accessed
through an internet-connected device.

### 6.5 Web-Based Accessibility

The web application provides a practical interface
for accessing irrigation monitoring information.

Users can access the application through compatible
desktop and mobile browsers without installing
a dedicated native mobile application.

### 6.6 Automated Alert Generation

Web-based alerts allow the application to notify
users when sensor readings meet predefined
monitoring conditions.

These alerts support awareness of low water levels
and absence of detected water flow.

## 7. Integration into the Existing Process

AgriMonitor enhances traditional irrigation
monitoring by introducing digital measurement
and remote monitoring capabilities.

### 7.1 Water Level Monitoring Integration

The HC-SR04 ultrasonic sensor is
positioned above the prototype
water container.

The sensor measures the distance
between its position and the
water surface.

The ESP32 converts the measured
distance into a water level
percentage using established
calibration values.

| Calibration Parameter | Configured Value |
|---|---|
| Empty Container Distance | 22.16 cm |
| Full Container Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |

Valid calculated water level
values are constrained to a
range of 0% to 100%.

The calculated percentage represents
the calibrated water height range
rather than a direct measurement
of total container volume.

Functional water level monitoring
was successfully demonstrated
during prototype testing.

Independent water level percentage
accuracy remains unverified.

### 7.2 Water Flow Monitoring Integration

The YF-S201 water flow sensor is
installed along a compatible
water flow path.

As water passes through the
sensor, electrical pulses
are generated.

The ESP32 counts these pulses
to calculate water flow rate
and accumulated water volume.

| Calibration Parameter | Configured Value |
|---|---|
| Flow Calibration Factor | 7.7167 Hz per (L/min) |
| Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Accumulated Volume Unit | Liters |

The calibration values were
obtained from three one-liter
calibration trials.

Functional water flow detection
was successfully demonstrated
during prototype testing.

Independent accumulated water
volume comparison testing produced
a mean measurement agreement
of 90.86%.

This result does not establish
independently verified flow
rate accuracy.

The accumulated water volume
resets when the ESP32 restarts.
### 7.3 Microcontroller Integration

The ESP32 receives signals from both sensors.

The logic level converter provides appropriate
signal voltage compatibility where required.

The microcontroller processes the sensor signals
and prepares the monitoring information for
transmission.

### 7.4 Network and Database Integration

The ESP32 connects to a compatible
2.4 GHz Wi-Fi network using
WiFiManager.

The device synchronizes its
network time before establishing
secure Firebase communication.

Firebase Authentication and
HTTPS/TLS communication support
authorized sensor data transmission.

Sensor measurements are performed
at a configured interval of
one second.

Firebase transmission attempts
are scheduled approximately every
five seconds when the required
network, authentication, sensor
data, and database operation
conditions are satisfied.

Firebase Realtime Database maintains
the latest available monitoring
record under the /sensorData path.

Successful cloud data transmission,
dashboard synchronization, and
remote monitoring were demonstrated
during prototype testing.

Actual transmission intervals,
end-to-end latency, and packet loss
were not formally measured.

The configured intervals do not
guarantee exact communication timing.

### 7.5 Web Application Integration

The AgriMonitor web application accesses the
latest available sensor readings from Firebase.

The monitoring interface presents the processed
information in an organized and understandable
format.

### 7.6 Alert Integration

The web application evaluates
available sensor readings against
configured monitoring conditions.

| Monitoring Condition | System Response |
|---|---|
| Valid water level below 25% | Low Water Level Warning |
| Water flow rate of 0 L/min | No-Flow Alert Condition |
| No configured warning condition detected | Normal Monitoring |

During prototype testing, a low
water level warning was successfully
displayed at a recorded water
level of 23.75%.

No-flow detection was demonstrated
through a recorded flow rate of
0 L/min and a NO FLOW status.

A no-flow condition does not
necessarily indicate equipment
failure because water flow may
have been intentionally stopped.

Complete no-flow notification
behavior, threshold boundary testing,
simultaneous alerts, and invalid
measurement handling remain
unverified.

Users remain responsible for
inspecting actual irrigation
conditions and performing necessary
corrective actions.

Automatic water pump and irrigation
valve control are not implemented.

## 8. Enhanced System Workflow

The enhanced monitoring process follows the
workflow below:

    Irrigation Water Source and Flow Path
                     |
                     v
           Water Monitoring Sensors
             HC-SR04 and YF-S201
                     |
                     v
             ESP32 Microcontroller
               Data Processing
                     |
                     v
                Wi-Fi Network
                     |
                     v
          Firebase Realtime Database
                     |
                     v
           AgriMonitor Web Application
                     |
                     v
          Monitoring and Web-Based Alerts
                     |
                     v
              User Decision-Making
                     |
                     v
          Manual Corrective Action
               When Necessary

## 9. Major Enhanced System Features

### 9.1 Water Level Monitoring

Displays the calculated water level percentage
of the prototype water container.

### 9.2 Water Flow Monitoring

Provides water flow measurements in liters
per minute.

### 9.3 Accumulated Water Volume

Calculates the total volume of water passing
through the flow sensor during device operation.

### 9.4 Remote Monitoring

Allows authorized users to access monitoring
information through an internet-connected
web browser.

### 9.5 Web-Based Alerts

Provides visual notifications for configured
water level and water flow conditions.

### 9.6 Monitoring History

The web application includes a
visual representation of recent
monitoring readings.

The current Firebase Realtime
Database implementation maintains
the latest available monitoring
record.

Each successful upload replaces
the previous monitoring record.

Permanent historical storage of
every sensor measurement is
not implemented.

The current firmware does not
permanently buffer or automatically
retransmit every missed measurement
during network interruptions.

Complete history visualization
and long-duration data retention
behavior remain unverified.
### 9.7 Responsive Web Interface

Provides a web-based interface designed for
compatible desktop and mobile devices.

### 9.8 Authentication and Access Control

Uses Firebase Authentication and database
security rules to support authorized access
and restrict sensor data modification.

### 9.9 Configurable Wi-Fi Connectivity

Uses WiFiManager to configure compatible
wireless network connections without requiring
Wi-Fi credentials to be hardcoded in the firmware.

## 10. Existing and Enhanced System Comparison

| Aspect | Existing Manual Process | Enhanced AgriMonitor System |
|---|---|---|
| Water Level Monitoring | Physical inspection | Ultrasonic sensor measurement |
| Water Flow Monitoring | Manual observation | Electronic flow sensor measurement |
| Data Processing | Human observation | ESP32 microcontroller |
| Monitoring Frequency | During physical inspection | Scheduled sensor measurements |
| Information Access | On-site observation | Web-based monitoring |
| Data Transmission | No automatic transmission | Wi-Fi and Firebase integration |
| Alerts | Manual identification | Threshold-based web alerts |
| Data Representation | Visual estimates or manual records | Numerical values and charts |
| Data Storage | Manual records when available | Latest readings in Firebase |
| Irrigation Control | Manual | Manual |

## 11. Expected Improvements

The technological enhancement is expected to
provide the following potential improvements:

- More convenient access to irrigation information.
- Reduced dependence on repeated physical inspection.
- Improved availability of numerical measurements.
- Earlier awareness of low water level conditions.
- Easier identification of interrupted water flow.
- Centralized monitoring information.
- Remote monitoring through compatible devices.
- Support for informed irrigation decisions.

These improvements represent intended benefits
rather than verified agricultural outcomes.

## 12. Implemented Technological Enhancements

The current AgriMonitor prototype
incorporates the following
technological enhancements.

### 12.1 Current Implementation

| Enhancement | Current Implementation |
|---|---|
| Sensor Integration | HC-SR04 and YF-S201 connected to ESP32 |
| Embedded Processing | Sensor measurement and calculation firmware |
| Signal Voltage Conversion | 4-channel HV/LV logic level converter |
| Water Level Calibration | Empty distance of 22.16 cm and full distance of 5.90 cm |
| Flow Sensor Calibration | 463 pulses per liter and calibration factor of 7.7167 |
| Sensor Measurement Interval | One-second configured interval |
| Wireless Connectivity | ESP32 Wi-Fi connection through WiFiManager |
| Cloud Integration | Firebase Realtime Database |
| Cloud Update Interval | Five-second upload configuration |
| Secure Cloud Communication | HTTPS/TLS and network time synchronization |
| Web Application | HTML, CSS, and JavaScript |
| Web Deployment | GitHub Pages |
| Access Control | Firebase Authentication and database security rules |
| Web-Based Alerts | Low water level warning and no-flow monitoring conditions |
| Device Connection Monitoring | Disconnection and reconnection status |
| Hardware Integration | One breadboard and jumper wires |
| Power Configuration | 5V 2.4A USB power adapter |

### 12.2 Functional Verification

| Technological Enhancement | Recorded Result | Status |
|---|---|---|
| Ultrasonic sensor integration | Functional distance and water level measurements demonstrated | PASS |
| Water flow sensor integration | Functional pulse detection and flow measurements demonstrated | PASS |
| Embedded data processing | Calculated monitoring values successfully generated | PASS |
| Wireless connectivity | Successful Wi-Fi connection demonstrated | PASS |
| Cloud database integration | Successful Firebase data uploads recorded | PASS |
| Web-based monitoring | Water level and flow readings displayed | PASS |
| Remote monitoring | Monitoring through separate networks demonstrated | PASS |
| Low water level warning | Warning displayed at 23.75% water level | PASS |
| No-flow detection | 0 L/min and NO FLOW status demonstrated | PASS |
| Network recovery | Monitoring resumed after reconnection | PASS |
| Independent power operation | Prototype operated using USB power adapter without laptop connection | PASS |
| Normal secure cloud communication | Successful NTP synchronization and Firebase communication | PASS |
| Signal voltage conversion | Functional integration demonstrated; complete electrical measurements unavailable | PARTIALLY VERIFIED |
| Authentication and access control | Normal authorized communication demonstrated; complete permission testing unavailable | PARTIALLY VERIFIED |
| Complete responsive interface behavior | Basic desktop and mobile access demonstrated | PARTIALLY VERIFIED |
| Complete monitoring history behavior | Dedicated functional testing unavailable | NOT VERIFIED |
| Actual transmission interval | Formal timing measurements unavailable | NOT VERIFIED |
| Long-duration system reliability | Formal continuous operation testing unavailable | NOT VERIFIED |

### 12.3 Functional Verification Summary

| Status | Number of Listed Evaluations |
|---|---:|
| Total Listed Evaluations | 18 |
| PASS | 12 |
| PARTIALLY VERIFIED | 3 |
| NOT VERIFIED | 3 |
| Recorded Final FAIL | 0 |

The recorded observations demonstrate
the primary technological capabilities
of the AgriMonitor prototype.

The listed evaluations are based
on existing project testing records
and do not represent additional
independent experiments.

The absence of recorded final
failures does not establish
that the system is free from
technical defects.

### 12.4 Sensor Measurement Performance

| Evaluation | Recorded Result |
|---|---|
| Ultrasonic distance comparison across six trials | 95.26% mean measurement agreement |
| Ultrasonic distance comparison within calibrated range across five trials | 97.40% mean measurement agreement |
| Water flow sensor calibration | 463 pulses per liter |
| Independent accumulated water volume comparison | 90.86% mean measurement agreement |
| Mean absolute percentage error for volume comparison | 9.14% |
| Aggregate volume error | 9.20% |

The recorded measurement agreement
values describe the results of
controlled prototype testing.

Independent water level percentage
accuracy and independent flow rate
accuracy were not established.

The recorded results do not
represent certified measurement
accuracy, overall system reliability,
or verified agricultural effectiveness.

Additional testing is required
before permanent agricultural
deployment.

---

## 13. Limitations of the Enhancement

The technological enhancement does
not eliminate all limitations
associated with irrigation monitoring.

### 13.1 Hardware Limitations

- Requires a stable electrical
  power supply.

- Uses one breadboard and jumper
  wires for temporary electrical
  connections.

- Depends on proper sensor
  installation and calibration.

- Monitors one water source and
  one water flow measurement point.

- Requires protection from direct
  water exposure.

- Does not include a certified
  waterproof electronics enclosure.

- Complete electrical signal
  characterization was not
  independently documented.

### 13.2 Communication Limitations

- Requires compatible 2.4 GHz
  Wi-Fi connectivity.

- Requires internet connectivity
  for remote monitoring.

- Requires successful network
  time synchronization during
  normal firmware startup.

- Cloud updates may be delayed
  or interrupted.

- Actual transmission intervals,
  latency, packet loss, and
  recovery duration were not
  formally measured.

### 13.3 Data Management Limitations

- Maintains the latest available
  sensor readings in Firebase.

- Does not maintain permanent
  historical sensor records.

- Does not permanently buffer
  offline measurements.

- Does not automatically retransmit
  every missed measurement.

- Accumulated water volume resets
  after an ESP32 restart.

- Complete invalid measurement
  handling remains unverified.

### 13.4 Measurement and Evaluation Limitations

- Independent water level percentage
  accuracy was not established.

- Independent flow rate accuracy
  was not established.

- Formal measurement acceptance
  tolerances were not established.

- Long-duration system reliability
  was not formally evaluated.

- Formal stakeholder evaluation
  results are not included in
  the current documented records.

### 13.5 Security Limitations

- Separate authenticated viewer
  roles are not implemented.

- Comprehensive database field
  validation is not implemented.

- Complete unauthorized access
  testing remains unverified.

- The local HTTP interface does
  not implement authentication
  or HTTPS encryption.

- Firebase API key configuration
  requires continued security review.

- Comprehensive security verification
  remains incomplete.

### 13.6 Irrigation Control Limitations

The current prototype does not:

- Automatically activate water pumps.
- Automatically operate irrigation valves.
- Provide automated irrigation scheduling.
- Manage multiple agricultural locations.
- Perform automatic corrective actions.

Users remain responsible for
interpreting monitoring information
and managing irrigation operations.

### 13.7 Agricultural Deployment Limitations

The prototype is intended for
controlled testing and academic
demonstration.

Actual agricultural field deployment
remains unverified.

The system does not guarantee
water savings, increased agricultural
productivity, economic benefits,
or prevention of irrigation problems.

Further field testing and hardware
improvements are required before
permanent agricultural deployment.

---

## 14. Future Technological Enhancements

The current architecture may support future
improvements such as:

- Automatic water pump control.
- Automated irrigation valve operation.
- Soil moisture sensor integration.
- Multiple water source monitoring.
- Permanent historical data storage.
- Advanced monitoring reports and analytics.
- Additional notification methods.
- Improved weather-resistant hardware enclosure.
- Expanded agricultural field testing.

These features are proposed for future development
and are not part of the current prototype.

## 15. Conclusion

AgriMonitor introduces an IoT-based
technological enhancement to
traditional manual irrigation
monitoring.

Through sensor integration,
embedded processing, wireless
communication, cloud services,
and web-based monitoring, the
developed prototype provides
a practical approach to accessing
irrigation water level and
flow information.

The recorded functional testing
results demonstrate successful
sensor integration, data processing,
Firebase communication, remote
monitoring, and low water level
warning generation.

The prototype also demonstrates
independent operation using a
USB power adapter and monitoring
recovery following network
reconnection.

The technological enhancement
demonstrates the potential of
Internet of Things technology
to support small-scale agricultural
water management.

However, the current implementation
remains a controlled academic
prototype with documented technical,
measurement, security, and
deployment limitations.

Actual agricultural effectiveness
and long-term reliability require
further evaluation.

AgriMonitor supports monitoring
and informed decision-making
while maintaining manual
responsibility for irrigation
operations.

---

## 16. Reference

The proposed technological
enhancement is based on the
following project resources:

- Original AgriMonitor project
  proposal for Academic Year
  2026-2027.
- Approved project objectives.
- Documented project scope and
  limitations.
- Current ESP32 firmware implementation.
- Documented hardware configuration.
- Sensor calibration records.
- Firebase database configuration.
- Actual system implementation records.
- Hardware and software testing results.
- Sensor accuracy testing records.
- Integration testing results.
- Connectivity and reliability
  testing records.
- Security implementation documentation.

Specific hardware components,
software technologies, communication
configurations, and functional
verification results have been
updated to reflect the current
prototype implementation.

Expected agricultural benefits
are distinguished from recorded
technical testing results.

### Related Documentation

- [Project Overview](project-overview.md)
- [Project Objectives](project-objectives.md)
- [Existing System Analysis](existing-system-analysis.md)
- [Scope and Limitations](scope-and-limitations.md)
- [IoT Technical Justification](iot-technical-justification.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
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
