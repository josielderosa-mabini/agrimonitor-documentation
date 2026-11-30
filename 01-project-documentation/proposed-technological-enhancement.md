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

The HC-SR04 ultrasonic sensor is positioned above
the prototype water container.

The sensor measures the distance between its
position and the water surface.

The ESP32 converts the measured distance into
a water level percentage using established
calibration values.

### 7.2 Water Flow Monitoring Integration

The YF-S201 water flow sensor is installed along
a compatible water flow path.

As water passes through the sensor, electrical
pulses are generated.

The ESP32 counts these pulses to calculate
water flow rate and accumulated water volume.

### 7.3 Microcontroller Integration

The ESP32 receives signals from both sensors.

The logic level converter provides appropriate
signal voltage compatibility where required.

The microcontroller processes the sensor signals
and prepares the monitoring information for
transmission.

### 7.4 Network and Database Integration

The ESP32 connects to a compatible Wi-Fi network
using WiFiManager.

Sensor readings are collected every second.

The latest available readings are uploaded to
Firebase every five seconds under normal
connectivity and authentication conditions.

### 7.5 Web Application Integration

The AgriMonitor web application accesses the
latest available sensor readings from Firebase.

The monitoring interface presents the processed
information in an organized and understandable
format.

### 7.6 Alert Integration

The web application evaluates the configured
monitoring conditions and displays appropriate
alerts when those conditions are detected.

Users remain responsible for inspecting the
actual irrigation conditions and performing
necessary corrective actions.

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

Provides a visual representation of recent
monitoring readings.

The current cloud database maintains the latest
sensor readings rather than a permanent archive
of all measurements.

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

The current AgriMonitor prototype incorporates
the following technical enhancements:

| Enhancement | Current Implementation |
|---|---|
| Sensor Integration | HC-SR04 and YF-S201 connected to ESP32 |
| Embedded Processing | Sensor measurement and calculation firmware |
| Water Level Calibration | Distance-based water level percentage calculation |
| Flow Sensor Calibration | Pulse-based flow rate and volume calculation |
| Wireless Connectivity | ESP32 Wi-Fi connection through WiFiManager |
| Cloud Integration | Firebase Realtime Database |
| Cloud Update Interval | Five-second upload configuration |
| Web Application | HTML, CSS, and JavaScript |
| Web Deployment | GitHub Pages |
| Access Control | Firebase Authentication and database security rules |
| Power Configuration | USB power adapter for independent prototype operation |

The actual performance of these enhancements
must be evaluated through documented testing
procedures and results.

## 13. Limitations of the Enhancement

The technological enhancement does not eliminate
all limitations associated with irrigation
monitoring.

The current prototype:

- Requires a stable power supply.
- Requires internet connectivity for remote monitoring.
- Depends on proper sensor installation and calibration.
- Monitors one water source and one flow measurement point.
- Does not automatically control water pumps.
- Does not automatically operate irrigation valves.
- Does not provide automated irrigation scheduling.
- Does not maintain permanent historical sensor records.
- Requires further evaluation for outdoor farm deployment.

The system does not guarantee water savings,
increased agricultural productivity, or prevention
of irrigation problems.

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

AgriMonitor introduces an IoT-based technological
enhancement to traditional manual irrigation
monitoring.

Through sensor integration, embedded processing,
wireless communication, cloud services, and
web-based monitoring, the system provides a
practical approach to accessing irrigation
water level and flow information.

The enhancement demonstrates the potential of
Internet of Things technology to support
small-scale agricultural water management
while maintaining manual responsibility for
irrigation operations.

## 16. Reference

The proposed technological enhancement is based
on the original AgriMonitor project proposal
for Academic Year 2026-2027.

Specific hardware components, software technologies,
and communication configurations have been updated
to reflect the current prototype implementation.
