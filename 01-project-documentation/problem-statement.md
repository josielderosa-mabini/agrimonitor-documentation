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

| Stakeholder | Potential Concern |
|---|---|
| Small-Scale Farmers | Time and effort required for manual monitoring |
| Farm Owners | Limited access to updated irrigation information |
| Farm Workers | Dependence on physical inspection |
| Irrigation Personnel | Difficulty identifying water supply interruptions |

These stakeholders represent the
intended users and potential
beneficiaries of AgriMonitor.

The identified concerns are based
on the general characteristics
of traditional manual irrigation
monitoring.

They do not represent findings
from formal stakeholder interviews
or surveys.

No specific farm owner or external
agricultural deployment partner
was identified in the documented
prototype implementation.

Further stakeholder evaluation
is necessary to establish actual
user needs, satisfaction, and
agricultural effectiveness.

---

## 6. Proposed Solution

AgriMonitor introduces an IoT-based
irrigation monitoring system that
integrates sensors, a microcontroller,
wireless communication, cloud
services, and a web-based application.

### 6.1 Hardware Solution

| Component | Function |
|---|---|
| ESP32 Development Board | Sensor data processing and wireless communication |
| HC-SR04 Ultrasonic Sensor | Water level monitoring |
| YF-S201 Water Flow Sensor | Water flow and accumulated volume measurement |
| 4-Channel HV/LV Logic Level Converter | Signal voltage compatibility |
| Breadboard and Jumper Wires | Temporary electrical connections |
| 5V 2.4A USB Power Adapter | Independent prototype operation |
| Water Container, PVC Hose, and Fittings | Controlled irrigation monitoring environment |

The current prototype uses one
breadboard for hardware integration.

### 6.2 Software Solution

| Technology | Function |
|---|---|
| Arduino IDE | ESP32 firmware development |
| WiFiManager | Wireless network configuration |
| Firebase Authentication | Device and user authentication |
| Firebase Realtime Database | Cloud data integration |
| HTML, CSS, and JavaScript | Web-based monitoring and alerts |
| GitHub Pages | Web application hosting |
| HTTPS/TLS | Secure cloud communication |

### 6.3 Monitoring Configuration

| Parameter | Configured Value |
|---|---|
| Sensor Measurement Interval | 1 second |
| Firebase Upload Interval | 5 seconds |
| Empty Container Distance | 22.16 cm |
| Full Container Distance | 5.90 cm |
| Flow Calibration Factor | 7.7167 Hz per (L/min) |
| Pulses per Liter | 463.0 |
| Low Water Level Warning | Below 25% |
| No-Flow Monitoring Condition | 0 L/min |

The ESP32 processes sensor
measurements and transmits the
latest available monitoring
information to Firebase.

Firebase transmission attempts
are scheduled approximately every
five seconds when the required
network, authentication, sensor
data, and database operation
conditions are satisfied.

Users can access monitoring
information through the AgriMonitor
web application using a compatible
internet-enabled device.

The configured intervals describe
firmware scheduling rather than
independently measured communication
performance.

The system provides monitoring
information and alerts without
automatically controlling irrigation
pumps or valves.

---

## 7. Problem and Solution Mapping

| Identified Problem | AgriMonitor Solution | Implementation Boundary |
|---|---|---|
| Dependence on manual inspection | Sensor-based monitoring | Physical inspection may still be necessary |
| Limited water level information | Calibrated water level percentage display | Depends on sensor calibration and installation |
| Difficulty monitoring water flow | Flow rate measurement in liters per minute | Independent flow rate accuracy remains unverified |
| Limited water volume information | Estimated accumulated water volume | Resets when the ESP32 restarts |
| Lack of automated alerts | Threshold-based web alerts | Depends on available monitoring data |
| Limited remote access | Internet-enabled web dashboard | Requires network connectivity |
| Limited digital monitoring records | Recent monitoring history visualization | Permanent historical storage is not implemented |
| Limited awareness of device connectivity | Device connection status monitoring | Actual detection and recovery timing remain unverified |

The proposed solutions address
the identified monitoring concerns
within the defined prototype scope.

AgriMonitor supports access to
irrigation information but does
not completely eliminate the
need for physical inspection,
maintenance, or manual intervention.

The implemented solutions do not
establish verified reductions in
labor, water consumption, or
agricultural operating costs.

---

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

Firebase Realtime Database provides
a centralized cloud platform for
storing and synchronizing the
latest available sensor readings.

The web application retrieves
monitoring information from the
database for presentation to
authorized users.

The current database implementation
maintains the latest monitoring
record rather than a permanent
archive of all sensor measurements.
### Web-Based Application

A web-based application allows users to access
monitoring information through a browser without
requiring a separate native mobile application.

### WiFiManager

WiFiManager allows the ESP32 to connect to different
compatible wireless networks without requiring
Wi-Fi credentials to be hardcoded in the firmware.

### Logic Level Converter

The 4-channel HV/LV logic level
converter supports signal voltage
compatibility between the sensors
and the ESP32.

The ESP32 uses 3.3V logic, while
the connected sensors operate
using a 5V power supply.

Voltage conversion helps prevent
incompatible sensor signals from
being connected directly to the
ESP32 input pins.

### Firebase Authentication

Firebase Authentication supports
authenticated device communication
and authorized user access.

Firebase Realtime Database security
rules restrict sensor data
modification to the designated
device account.

Complete unauthorized access
testing remains unverified.

### HTTPS/TLS Communication

HTTPS/TLS supports encrypted
communication between the ESP32
and Firebase cloud services.

Network time synchronization
supports TLS certificate validation
during normal firmware startup.

Successful secure cloud communication
was demonstrated during prototype
testing.

### GitHub Pages

GitHub Pages provides web hosting
for the AgriMonitor application.

The deployed application can be
accessed through compatible web
browsers without requiring a
dedicated native mobile application.

### Independent Power Supply

The prototype uses a 5V 2.4A
USB power adapter to support
operation independently of the
development computer.

Independent monitoring operation
was successfully demonstrated
while the development computer
was turned off.

The adapter rating represents
its labeled output capacity
rather than measured system
current consumption.

---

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

### 11.1 Basis of the Identified Problems

The identified problems are based
on the general characteristics
of traditional manual irrigation
monitoring and the original
AgriMonitor project proposal.

The identified concerns do not
represent findings from formal
farmer interviews, stakeholder
surveys, or agricultural field
observations.

The project addresses these
potential concerns through the
development of an IoT-based
monitoring prototype.

### 11.2 Functional Prototype Validation

The developed AgriMonitor prototype
underwent controlled hardware,
software, sensor measurement,
connectivity, and integration testing.

| Evaluation | Recorded Result | Status |
|---|---|---|
| Water level monitoring | Functional ultrasonic measurements demonstrated | PASS |
| Water flow monitoring | Functional pulse detection demonstrated | PASS |
| Embedded data processing | Calculated monitoring values successfully generated | PASS |
| Wireless data transmission | Successful Wi-Fi and Firebase communication | PASS |
| Web-based monitoring | Water level and flow readings displayed | PASS |
| Remote monitoring | Separate-network access demonstrated | PASS |
| Low water level warning | Warning displayed at 23.75% water level | PASS |
| No-flow detection | 0 L/min and NO FLOW status demonstrated | PASS |
| Device connection monitoring | Disconnection and reconnection status demonstrated | PASS |
| Network recovery | Monitoring resumed after reconnection | PASS |
| Independent power operation | Prototype operated without laptop connection | PASS |
| Complete alert behavior | Low water warning demonstrated; additional alert testing required | PARTIALLY VERIFIED |
| Complete security verification | Normal authorized communication demonstrated | PARTIALLY VERIFIED |
| Complete monitoring history behavior | Dedicated functional testing unavailable | NOT VERIFIED |
| Long-duration system reliability | Formal continuous operation testing unavailable | NOT VERIFIED |

The recorded observations demonstrate
the primary technical capabilities
of the AgriMonitor prototype.

The listed evaluations summarize
existing project testing records
and do not represent additional
independent experiments.

### 11.3 Sensor Measurement Validation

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
values describe the results of
controlled prototype testing.

Independent water level percentage
accuracy and independent flow rate
accuracy were not established.

These results do not represent
certified sensor accuracy or
overall system reliability.

### 11.4 Problem and Technical Validation

| Identified Concern | Demonstrated Technical Capability |
|---|---|
| Limited water level information | Digital water level monitoring |
| Difficulty monitoring water flow | Electronic flow detection and numerical readings |
| Limited remote access | Remote dashboard monitoring through separate networks |
| Lack of automated warnings | Successful low water level warning |
| Limited awareness of connectivity | Device disconnection and reconnection status |
| Dependence on a connected computer | Independent USB-powered prototype operation |

The demonstrated technical
capabilities provide evidence
that the proposed monitoring
approach is technically feasible
under controlled conditions.

They do not establish that the
identified agricultural problems
have been completely resolved
in actual farm environments.

### 11.5 Agricultural and Stakeholder Validation

The current documented testing
records do not establish:

- Actual farmer satisfaction.
- Reduced manual monitoring time.
- Reduced agricultural labor costs.
- Verified water savings.
- Improved crop productivity.
- Actual economic benefits.
- Long-term agricultural effectiveness.
- Suitability for permanent farm deployment.

Formal stakeholder evaluation
results are not included in the
current documented records.

Further stakeholder evaluation
and agricultural field testing
are necessary to establish
these potential benefits.

### 11.6 Supporting Testing Documentation

Detailed testing procedures,
measurements, calculations,
functional observations, and
verification limitations are
maintained in the Testing and
Evaluation section of the
Documentation Repository.

The available records support
the technical justification of
AgriMonitor as a controlled
academic IoT prototype.

---

## 12. Scope of the Proposed Intervention

AgriMonitor focuses on irrigation
water level monitoring, water
flow monitoring, accumulated
water volume measurement,
wireless data transmission,
and web-based alerts.

The current prototype:

- Monitors one irrigation water
  source.

- Monitors one selected water
  flow measurement point.

- Provides numerical monitoring
  information through a web-based
  dashboard.

- Provides threshold-based
  monitoring warnings.

- Supports remote monitoring
  through compatible internet-enabled
  devices.

- Maintains the latest available
  monitoring record in Firebase.

- Operates independently of
  the development computer
  using a USB power adapter.

The current intervention does
not include:

- Automatic water pump control.
- Automatic irrigation valve control.
- Automated irrigation scheduling.
- Multiple irrigation location
  management.
- Permanent historical sensor
  data storage.
- Permanent offline measurement
  buffering.
- Automatic corrective actions.

Users remain responsible for
interpreting monitoring information,
inspecting actual irrigation
conditions, and performing
necessary corrective actions.

The current implementation is
intended for controlled testing
and academic demonstration.

Actual agricultural deployment
requires additional technical,
environmental, security, and
stakeholder evaluation.

---

## 13. Conclusion

The identified limitations of
traditional manual irrigation
monitoring provide a justification
for developing an IoT-based
monitoring system.

AgriMonitor integrates sensor
technology, embedded processing,
wireless communication, cloud
services, and a web-based
application to provide accessible
irrigation monitoring information.

The developed prototype demonstrates
functional water level monitoring,
water flow monitoring, wireless
data transmission, remote dashboard
access, and low water level
warning generation.

The recorded testing results
support the technical feasibility
of the proposed monitoring approach
under controlled conditions.

However, the current prototype
has documented measurement,
communication, security, and
deployment limitations.

Actual water savings, economic
benefits, farmer satisfaction,
and agricultural effectiveness
require further evaluation.

AgriMonitor demonstrates the
potential of IoT technology
to support small-scale agricultural
water management while maintaining
manual responsibility for
irrigation operations.

---

## 14. Related Documentation

### Project Documentation

- [Project Overview](project-overview.md)
- [Project Objectives](project-objectives.md)
- [Scope and Limitations](scope-and-limitations.md)
- [Existing System Analysis](existing-system-analysis.md)
- [IoT Technical Justification](iot-technical-justification.md)
- [Proposed Technological Enhancement](proposed-technological-enhancement.md)

### System Architecture and Implementation

- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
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

## 15. Reference

This problem statement and
justification are based on the
original AgriMonitor project
proposal for Academic Year
2026-2027, approved project
objectives, documented system
implementation, sensor calibration
records, and actual prototype
testing results.

The identified problems describe
general concerns associated with
traditional manual irrigation
monitoring.

Demonstrated technical capabilities
are distinguished from expected
agricultural benefits and outcomes
requiring further stakeholder
evaluation or field testing.
