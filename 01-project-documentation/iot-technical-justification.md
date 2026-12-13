# AgriMonitor IoT Technical Justification

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. IoT Classification

AgriMonitor is classified as an
Internet of Things (IoT) system
because it integrates physical
sensors, embedded data processing,
wireless communication, cloud-based
data storage and synchronization,
and a web-based monitoring
application.

The system collects information
from the physical environment
through connected sensors.

The ESP32 processes the sensor
signals and calculates irrigation
monitoring values before transmitting
the information to Firebase
Realtime Database.

The web application retrieves
the available monitoring information
and presents it to authorized users.

Unlike traditional standalone
monitoring devices, AgriMonitor
allows users to access irrigation
monitoring information through
an internet-connected web browser
without requiring direct physical
access to the monitoring device.

AgriMonitor is classified as
a monitoring-oriented IoT system
rather than an automated
irrigation control system.

---

## 3. IoT System Components

| IoT Component | AgriMonitor Implementation |
|---|---|
| Sensors | HC-SR04 and YF-S201 |
| Processing Device | ESP32 Microcontroller |
| Signal Conditioning | 4-Channel HV/LV Logic Level Converter |
| Network Connectivity | Wi-Fi |
| Network Configuration | WiFiManager |
| Data Platform | Firebase Realtime Database |
| Authentication | Firebase Authentication |
| Application Interface | AgriMonitor Web Dashboard |
| Notification Mechanism | Web-Based Alerts |
| Actuators | Not included in the current prototype |

## 4. Hardware Components and Technical Justification

### 4.1 ESP32 Microcontroller

The ESP32 serves as the main processing and
communication device of AgriMonitor.

Its primary functions include:

- Receiving sensor signals.
- Processing ultrasonic distance measurements.
- Counting water flow sensor pulses.
- Calculating water level percentage.
- Calculating water flow rate.
- Calculating accumulated water volume.
- Establishing wireless network connectivity.
- Transmitting processed readings to Firebase.

The ESP32 was selected because it provides built-in
Wi-Fi connectivity, programmable input and output
pins, sufficient processing capabilities, and
compatibility with commonly available sensors.

It also provides a practical and affordable platform
for developing an academic IoT prototype.

### 4.2 HC-SR04 Ultrasonic Sensor

The HC-SR04 is used to monitor
the water level inside the
prototype water container.

The sensor sends an ultrasonic
signal and measures the time
required for the reflected
signal to return.

The ESP32 uses this information
to calculate the distance between
the sensor and the water surface.

The measured distance is converted
into a water level percentage
using established calibration
values.

#### Hardware Configuration

| Parameter | Configuration |
|---|---|
| Operating Supply | 5V |
| Trigger Pin | GPIO25 |
| Echo Pin | GPIO26 through logic level conversion |
| Empty Container Distance | 22.16 cm |
| Full Container Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Calculated Water Level Range | 0% to 100% |

#### Technical Justification

The ultrasonic sensor was selected
because it allows water level
measurement without requiring
direct contact with the water.

Its measurement performance
depends on proper installation,
calibration, water surface
conditions, and environmental
factors.

#### Recorded Measurement Performance

| Evaluation | Recorded Result |
|---|---|
| Reference Distance Comparison | Six trials |
| Mean Measurement Agreement - All Trials | 95.26% |
| Mean Measurement Agreement - Within Calibrated Range | 97.40% across five trials |
| Functional Water Level Monitoring | PASS |
| Independent Water Level Percentage Accuracy | NOT VERIFIED |

The calculated water level
percentage represents the
calibrated water height range
rather than a direct measurement
of total container volume.

The recorded distance measurement
agreement does not establish
independently verified water
level percentage accuracy.

### 4.3 YF-S201 Water Flow Sensor

The YF-S201 measures water
movement through a compatible
pipe or hose.

The sensor contains a rotating
mechanism and a Hall-effect
sensing component that generates
electrical pulses as water
passes through it.

The ESP32 counts these pulses
and calculates:

- Water flow rate in liters per minute.
- Estimated accumulated water volume.
- Water flow status.

#### Hardware Configuration

| Parameter | Configuration |
|---|---|
| Operating Supply | 5V |
| Signal Input Pin | GPIO27 through logic level conversion |
| Flow Calibration Factor | 7.7167 Hz per (L/min) |
| Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Accumulated Volume Unit | Liters |

#### Technical Justification

The sensor was selected because
its pulse-based output can be
processed by the ESP32 and
calibrated using measured
reference water volumes.

Three one-liter calibration
trials were conducted to
establish the configured
calibration values.

#### Recorded Measurement Performance

| Evaluation | Recorded Result |
|---|---|
| Calibration Trials | 3 |
| Independent Volume Comparison Trials | 5 |
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Mean Measurement Agreement | 90.86% |
| Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |
| Functional Water Flow Detection | PASS |
| Independent Flow Rate Accuracy | NOT VERIFIED |

The recorded measurement agreement
describes accumulated water
volume comparison results.

Independent flow rate accuracy
using timed reference measurements
was not established.

The accumulated water volume
resets when the ESP32 restarts.

### 4.4 Logic Level Converter

The 4-channel HV/LV logic level converter provides
signal voltage compatibility between the sensors
and the ESP32.

The ESP32 operates using 3.3V logic, while the
selected sensors operate using a 5V power supply.

The logic level converter is used to reduce the
risk of exposing ESP32 input pins to incompatible
signal voltage levels.

### 4.5 Power Supply

The ESP32 and connected sensors
require a suitable and stable
electrical power supply.

During development, the ESP32
was connected to a computer
through a USB cable for
programming, serial monitoring,
calibration, and sensor testing.

The final prototype operates
independently of the development
computer using a USB power
adapter.

| Parameter | Configuration |
|---|---|
| Power Source | USB Power Adapter |
| Rated Output Voltage | 5V |
| Rated Output Current | 2.4A |
| Power Connection | USB Cable |
| Breadboard Quantity | 1 |

Independent prototype operation
was successfully demonstrated
while the development computer
was turned off.

The ESP32 continued transmitting
monitoring information to Firebase
without requiring a direct
computer connection.

The power adapter rating represents
its labeled output capacity
rather than measured system
current consumption.

Actual electrical current consumption
and long-duration power stability
were not formally measured.

---

## 5. Network Connectivity

### 5.1 Wi-Fi Communication

Wi-Fi serves as the primary communication method
between the ESP32 and the cloud database.

It allows sensor information to be transmitted
without requiring a wired network connection
between the monitoring device and the server.

Wi-Fi was selected because it is commonly available,
supported by the ESP32, and suitable for the
prototype's data transmission requirements.

### 5.2 WiFiManager

WiFiManager is used to simplify
wireless network configuration.

The ESP32 operates in Wi-Fi
station mode and connects to
a compatible 2.4 GHz wireless
network.

When a previously configured
network is unavailable during
startup, the firmware can
provide a configuration access
point named AgriMonitor-Setup.

Users can configure a compatible
Wi-Fi network through the
configuration portal.

| Parameter | Configuration |
|---|---|
| Wireless Network | 2.4 GHz Wi-Fi |
| Wi-Fi Mode | Station Mode |
| Configuration Access Point | AgriMonitor-Setup |
| Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| Automatic Reconnection | Enabled |

This approach reduces the need
to modify and reupload the
firmware whenever the monitoring
device is transferred to a
different network.

Successful Wi-Fi connectivity
and monitoring through different
network environments were
demonstrated during prototype
testing.

Complete configuration portal
behavior, saved credential
recovery, and actual reconnection
timing remain unverified.

---

## 6. Cloud Database and Data Integration

### 6.1 Firebase Realtime Database

Firebase Realtime Database serves as the cloud-based
data platform of AgriMonitor.

It receives the processed sensor measurements
transmitted by the ESP32 and makes the latest
available readings accessible to the web application.

Firebase was selected because it supports:

- Cloud-based data storage.
- Updated data synchronization.
- Integration with web applications.
- Authentication and database access controls.
- Remote access through internet connectivity.

The current implementation stores the latest
sensor readings under the sensorData database path.

### 6.2 Sensor Data Structure

The ESP32 transmits the latest
available monitoring information
to Firebase Realtime Database
under the /sensorData path.

| Data Field | Data Type | Description |
|---|---|---|
| waterLevel | Number | Calculated water level percentage based on the calibrated water height range |
| distance | Number | Ultrasonic distance measurement in centimeters |
| flowRate | Number | Calculated water flow rate in liters per minute |
| totalWater | Number | Estimated accumulated water volume during the current operating session |
| status | String | FLOWING or NO FLOW |
| lastUpdated | Number | Firebase server-generated timestamp in milliseconds since Unix epoch |

#### Data Management Behavior

The current database structure
maintains the latest available
monitoring record rather than
a permanent archive of all
historical measurements.

Each successful upload replaces
the previous monitoring record.

The accumulated water volume
resets when the ESP32 restarts.

Invalid ultrasonic measurements
may produce unavailable distance
and water level values.

Firebase Realtime Database may
remove fields assigned null values.

During network interruptions,
Firebase may retain the last
successfully uploaded record.

The retained record does not
necessarily represent the current
physical irrigation condition.

Permanent offline measurement
buffering and automatic
retransmission of every missed
measurement are not implemented.

### 6.3 Firebase Authentication

Firebase Authentication supports
authenticated device communication
and authorized user access
to monitoring information.

Firebase Realtime Database
security rules determine the
permitted read and write
operations.

#### Database Access Configuration

| Database Location | Read Permission | Write Permission |
|---|---|---|
| Root | Denied by default | Denied by default |
| /waterLevel | Authenticated users | Denied |
| /sensorData | Authenticated users | Authorized device account only |

The /sensorData write permission
is restricted to the designated
device account.

The current implementation does
not distinguish between separate
authenticated viewer roles.

#### Security Verification

| Evaluation | Verification Status |
|---|---|
| Successful Device Authentication | PASS |
| Authorized Sensor Data Transmission | PASS |
| Normal Secure Cloud Communication | PASS |
| Complete Database Access Control | PARTIALLY VERIFIED |
| Unauthorized Read Testing | NOT VERIFIED |
| Unauthorized Write Testing | NOT VERIFIED |
| Negative TLS Certificate Testing | NOT VERIFIED |
| Comprehensive Security Testing | NOT VERIFIED |

These mechanisms support the
protection and integrity of
monitoring information.

However, comprehensive database
field validation and complete
security verification remain
incomplete.

Firebase API key configuration
requires continued security review.

Private account credentials
must not be exposed in public
source code or documentation.

### 6.4 Secure Cloud Communication

The ESP32 uses secure HTTPS communication when
connecting to Firebase.

TLS certificate verification and network time
synchronization are implemented to support
secure communication with the cloud service.

Private credentials and device account passwords
must not be exposed in public source code or
technical documentation.

## 7. Web-Based Monitoring Application

The AgriMonitor web application serves as the
user-facing interface of the IoT system.

The application is developed using:

- HTML for webpage structure.
- CSS for visual design and responsive layout.
- JavaScript for application functionality.
- Firebase services for cloud data integration.
- GitHub Pages for web application deployment.

The web-based approach was selected because users
can access the monitoring interface through a
compatible browser without installing a dedicated
mobile application.

The application provides monitoring information,
recent reading visualization, system information,
and web-based alerts.

## 8. Alert Mechanism

AgriMonitor provides web-based
alerts when available sensor
readings meet configured
monitoring conditions.

### 8.1 Monitoring Conditions

| Monitoring Condition | System Response |
|---|---|
| Valid water level below 25% | Low Water Level Warning |
| Water flow rate of 0 L/min | No-Flow Alert Condition |
| No configured warning condition detected | Normal Monitoring |

### 8.2 Recorded Alert Verification

| Evaluation | Recorded Result | Status |
|---|---|---|
| Low Water Level Warning | Warning displayed at 23.75% water level | PASS |
| No-Flow Detection | 0 L/min and NO FLOW status demonstrated | PASS |
| Complete No-Flow Notification Behavior | Dedicated verification unavailable | NOT VERIFIED |
| Threshold Boundary Testing | Formal testing unavailable | NOT VERIFIED |
| Simultaneous Alert Conditions | Formal testing unavailable | NOT VERIFIED |
| Invalid Measurement Alert Handling | Formal testing unavailable | NOT VERIFIED |

The alert mechanism supports
awareness of irrigation monitoring
conditions that may require
attention.

A no-flow condition does not
necessarily indicate equipment
failure because irrigation may
have been intentionally stopped.

Users remain responsible for
determining the actual cause
of the monitoring condition
and taking appropriate action.

The system does not automatically
activate a water pump or operate
an irrigation valve when an
alert occurs.

---

## 9. Data Processing and Communication Flow

The AgriMonitor data flow follows these steps:

1. The HC-SR04 measures the distance between the
   sensor and the water surface.

2. The YF-S201 generates pulse signals as water
   passes through the flow sensor.

3. The ESP32 receives and processes the sensor signals.

4. The ESP32 calculates water level percentage,
   water flow rate, and accumulated water volume.

5. The ESP32 establishes a Wi-Fi connection.

6. The processed measurements are transmitted to
   Firebase Realtime Database.

7. The web application retrieves the latest
   available monitoring information.

8. The dashboard displays the sensor measurements.

9. The alert mechanism evaluates the configured
   monitoring conditions.

10. Users view the monitoring information and
    respond to alerts when necessary.

## 10. System Communication Architecture

    PHYSICAL IRRIGATION ENVIRONMENT
                  |
                  v
        HC-SR04 and YF-S201
                  |
                  v
       ESP32 Microcontroller
          Sensor Processing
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
       Monitoring Dashboard
          and Web-Based Alerts
                  |
                  v
           Authorized Users

## 11. Communication and Update Intervals

| Operation | Configuration |
|---|---|
| Sensor Measurement | 1-second configured interval |
| Firebase Upload | 5-second configured interval |
| Wireless Communication | 2.4 GHz Wi-Fi |
| Cloud Communication | HTTPS/TLS |
| Local Device Interface | HTTP on port 80 |
| Serial Monitoring | 115200 baud |
| Wi-Fi Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| Network Time Synchronization Timeout | 60 seconds |
| Dashboard Data Freshness Threshold | Approximately 20 seconds as documented |

Sensor measurements are performed
at a configured interval of
one second.

Firebase transmission attempts
are scheduled approximately every
five seconds when the required
network, authentication, sensor
data, and database operation
conditions are satisfied.

### 11.1 Communication Verification

| Evaluation | Verification Status |
|---|---|
| Wi-Fi Connectivity | PASS |
| Firebase Data Transmission | PASS |
| Dashboard Data Synchronization | PASS |
| Remote Monitoring | PASS |
| Network Disconnection Detection | PASS |
| Network Reconnection and Recovery | PASS |
| Network Time Synchronization | PASS |
| Normal HTTPS/TLS Communication | PASS |
| Local HTTP Root Endpoint | PASS |
| Local HTTP Sensor Data Endpoint | NOT VERIFIED |
| Actual Transmission Interval | NOT VERIFIED |
| End-to-End Latency | NOT VERIFIED |
| Packet-Loss Measurement | NOT VERIFIED |
| Actual Network Recovery Duration | NOT VERIFIED |
| Long-Duration Communication Reliability | NOT VERIFIED |

The configured intervals describe
the intended firmware scheduling
rather than independently measured
communication performance.

Actual data availability may
vary depending on network
conditions, authentication readiness,
database operation status, and
cloud service availability.

### 11.2 Local Communication Limitations

The ESP32 provides a local HTTP
interface for development and
technical troubleshooting.

The local interface does not
implement authentication or
HTTPS encryption.

It should only be accessed
through a trusted local network
and should not be directly
exposed to the public internet.

Normal firmware startup requires
successful network time
synchronization before secure
cloud communication is established.

---

## 12. Technology Selection Criteria

### 12.1 Cost

The selected components provide
a practical platform for developing
an academic IoT monitoring
prototype within a limited
development budget.

| Budget Classification | Amount |
|---|---:|
| Original Proposed Budget | PHP 950 - PHP 2,200 |
| Updated Estimated Budget | PHP 2,330 - PHP 2,830 |
| Recorded Actual Project Expenses | PHP 2,644 |
| Amount Above Original Maximum Estimate | PHP 444 |
| Amount Below Updated Maximum Estimate | PHP 186 |

The recorded project expenses
include hardware components,
supporting materials, and other
development expenses.

The actual project expenses
exceeded the original proposed
maximum budget but remained
within the updated estimated
budget range.

The selected hardware and
software technologies supported
the development of the intended
IoT monitoring prototype.

The recorded project expenses
represent prototype development
costs rather than verified
commercial deployment or
long-term operating costs.

Actual agricultural cost savings
and economic benefits were
not independently established.

### 12.2 Compatibility

The selected sensors can be integrated with the
ESP32 through appropriate wiring, signal voltage
conversion, and firmware configuration.

### 12.3 Processing Capability

The ESP32 provides sufficient processing capabilities
for sensor measurements, calculations, and
wireless data transmission.

### 12.4 Accessibility

The web-based interface allows users to access
monitoring information using compatible desktop
and mobile browsers.

### 12.5 Connectivity

Wi-Fi and Firebase provide a practical method
of connecting the physical monitoring device
to an internet-accessible application.

### 12.6 Maintainability

The system uses commonly available development
tools, programming libraries, and hardware
components that support troubleshooting and
future improvements.

### 12.7 Scalability

The current architecture may serve as a foundation
for future improvements, including additional
sensors, expanded monitoring locations, and
permanent historical data storage.

These expanded capabilities are not implemented
in the current prototype.

## 13. Technical Limitations

The effectiveness of the selected
technologies depends on proper
installation, calibration, electrical
power, network connectivity,
cloud service availability,
and environmental conditions.

### 13.1 Hardware Limitations

- Requires a stable electrical
  power supply.

- Uses one breadboard and jumper
  wires for temporary electrical
  connections.

- Depends on proper sensor
  installation and calibration.

- Supports one water level
  monitoring location and one
  water flow monitoring location.

- Does not include a certified
  waterproof electronics enclosure.

- Complete electrical signal
  characterization and long-duration
  power stability remain unverified.

### 13.2 Measurement Limitations

- Ultrasonic measurements may
  be affected by water surface
  movement and sensor positioning.

- Water flow measurements may
  be affected by pressure,
  installation, calibration,
  and flow disturbances.

- Independent water level
  percentage accuracy was not
  established.

- Independent flow rate accuracy
  was not established.

- Formal measurement acceptance
  tolerances were not established.

- Complete invalid measurement
  handling remains unverified.

### 13.3 Communication Limitations

- Requires compatible 2.4 GHz
  Wi-Fi connectivity.

- Requires internet connectivity
  for remote monitoring.

- Requires successful network
  time synchronization during
  normal firmware startup.

- Cloud data transmission may
  be delayed or interrupted.

- Actual transmission intervals,
  latency, packet loss, and
  recovery duration were not
  formally measured.

### 13.4 Data Management Limitations

- Maintains the latest available
  monitoring record in Firebase.

- Permanent historical sensor
  data storage is not implemented.

- Permanent offline measurement
  buffering is not implemented.

- Missed measurements are not
  automatically retransmitted.

- Accumulated water volume resets
  when the ESP32 restarts.

### 13.5 Security Limitations

- Separate authenticated viewer
  roles are not implemented.

- Comprehensive database field
  validation is not implemented.

- Complete unauthorized access
  testing remains unverified.

- Local HTTP endpoints do not
  implement authentication or
  HTTPS encryption.

- Firebase API key configuration
  requires continued security review.

- Comprehensive security verification
  remains incomplete.

### 13.6 Functional Limitations

- Automatic water pump control
  is not implemented.

- Automatic irrigation valve
  control is not implemented.

- Automated irrigation scheduling
  is not implemented.

- Complete alert behavior and
  monitoring history functionality
  require additional verification.

### 13.7 Deployment and Evaluation Limitations

The current prototype is intended
for controlled testing and
academic demonstration.

Formal long-duration reliability
testing was not conducted.

Actual agricultural field deployment
remains unverified.

Formal stakeholder evaluation
results are not included in
the current documented records.

The system does not guarantee
uninterrupted monitoring, certified
measurement accuracy, water
savings, economic benefits,
or automatic prevention of
irrigation problems.

Further testing is required
before permanent agricultural
deployment.

---

## 14. Why AgriMonitor Qualifies as an IoT System

AgriMonitor satisfies the essential characteristics
of an IoT monitoring system through:

1. Physical sensing of environmental conditions.
2. Embedded processing of sensor measurements.
3. Wireless network connectivity.
4. Internet-based data transmission.
5. Cloud-based data integration.
6. User-accessible monitoring information.
7. Condition-based web alerts.

Although the current prototype does not include
actuators, it qualifies as an IoT system because
its connected devices collect, process, and
exchange information through a network.

## 15. Conclusion

AgriMonitor demonstrates the
integration of physical sensors,
embedded processing, wireless
communication, cloud services,
and web-based monitoring.

The selected technologies support
the essential characteristics
of an Internet of Things
monitoring system.

### 15.1 Demonstrated IoT Capabilities

| IoT Capability | Recorded Result | Status |
|---|---|---|
| Physical Sensing | Functional HC-SR04 and YF-S201 measurements | PASS |
| Embedded Processing | ESP32 monitoring calculations demonstrated | PASS |
| Wireless Connectivity | Successful Wi-Fi communication | PASS |
| Cloud Data Integration | Successful Firebase data uploads | PASS |
| User Interface | Web dashboard monitoring demonstrated | PASS |
| Remote Monitoring | Separate-network access demonstrated | PASS |
| Condition-Based Alerts | Low water level warning displayed | PASS |
| Connectivity Monitoring | Disconnection and reconnection status demonstrated | PASS |
| Independent Operation | USB-powered operation without laptop connection | PASS |
| Normal Secure Communication | Successful NTP synchronization and Firebase communication | PASS |
| Complete Security Verification | Additional security testing required | PARTIALLY VERIFIED |
| Complete Alert Behavior | Additional alert testing required | PARTIALLY VERIFIED |
| Long-Duration Reliability | Formal continuous operation testing unavailable | NOT VERIFIED |

The listed evaluations summarize
existing project testing records
and do not represent additional
independent experiments.

### 15.2 IoT Technical Justification

The developed prototype demonstrates
that physical irrigation conditions
can be measured, processed, and
communicated through an
internet-connected monitoring
platform.

The absence of automatic
actuators does not prevent
AgriMonitor from qualifying
as an IoT system.

The current implementation
focuses on sensing, connectivity,
data processing, information
accessibility, and web-based
alerts.

The recorded functional results
support the technical feasibility
of the selected IoT technologies
under controlled testing conditions.

However, the prototype retains
documented measurement, communication,
security, and deployment limitations.

Additional testing is required
to establish long-term reliability
and suitability for permanent
agricultural installation.

---

## 16. Reference

The IoT technical justification
is based on the following
project resources:

- Original AgriMonitor project
  proposal for Academic Year
  2026-2027.
- Approved project objectives.
- Documented project scope
  and limitations.
- Current ESP32 firmware
  implementation.
- Hardware specifications.
- Project expense records.
- Sensor calibration records.
- Firebase database configuration.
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

The hardware, software,
communication methods, technical
configurations, and functional
verification results have been
updated to reflect the current
prototype implementation.

Demonstrated IoT capabilities
are distinguished from functions
and performance characteristics
requiring additional verification.

### Related Documentation

- [Project Overview](project-overview.md)
- [Project Objectives](project-objectives.md)
- [Problem Statement](problem-statement.md)
- [Scope and Limitations](scope-and-limitations.md)
- [Proposed Technological Enhancement](proposed-technological-enhancement.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Bill of Materials](../03-hardware-documentation/bill-of-materials.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Microcontroller Documentation](../03-hardware-documentation/microcontroller-documentation.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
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
