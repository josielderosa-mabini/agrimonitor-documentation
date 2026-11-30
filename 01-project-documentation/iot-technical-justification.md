# AgriMonitor IoT Technical Justification

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. IoT Classification

AgriMonitor is classified as an Internet of Things
(IoT) system because it integrates physical sensors,
a connected microcontroller, wireless communication,
cloud-based data processing and storage, and a
web-based monitoring application.

The system collects information from the physical
environment and makes the processed measurements
available through an internet-connected platform.

Unlike traditional standalone monitoring devices,
AgriMonitor allows users to access irrigation
monitoring information through a web browser
without requiring direct physical access to the
monitoring device.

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

The HC-SR04 is used to monitor the water level
inside the prototype water container.

The sensor sends an ultrasonic signal and measures
the time required for the reflected signal to return.

The ESP32 uses this information to calculate the
distance between the sensor and the water surface.

The measured distance is converted into a water
level percentage using established calibration values.

The ultrasonic sensor was selected because it allows
water level measurement without requiring direct
contact with the water.

Its measurement performance depends on proper
installation, calibration, and environmental conditions.

### 4.3 YF-S201 Water Flow Sensor

The YF-S201 measures water movement through a
compatible pipe or hose.

The sensor contains a rotating mechanism and a
Hall-effect sensing component that generates electrical
pulses as water passes through it.

The ESP32 counts these pulses and calculates:

- Water flow rate in liters per minute.
- Accumulated water volume in liters.
- Water flow status.

The sensor was selected because its pulse-based
output can be processed by the ESP32 and calibrated
using measured reference water volumes.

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

The ESP32 and connected sensors require a suitable
and stable power supply.

During development, the ESP32 was connected to a
computer through a USB cable for programming,
serial monitoring, and sensor testing.

The prototype can operate independently of the
development computer using a suitable USB power
adapter.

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

WiFiManager is used to simplify wireless network
configuration.

When the ESP32 cannot connect to a previously
configured network, it can provide a configuration
access point named AgriMonitor-Setup.

Users can configure a compatible Wi-Fi network
through the configuration portal.

This approach reduces the need to modify and
reupload the firmware whenever the monitoring
device is transferred to a different network.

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

| Data Field | Description |
|---|---|
| waterLevel | Calculated water level percentage |
| distance | Ultrasonic distance measurement in centimeters |
| flowRate | Water flow rate in liters per minute |
| totalWater | Accumulated water volume in liters |
| status | FLOWING or NO FLOW |
| lastUpdated | Firebase server timestamp of the latest successful update |

The current database structure maintains the latest
available sensor readings rather than a permanent
archive of all historical measurements.

### 6.3 Firebase Authentication

Firebase Authentication supports authenticated
communication between the system components and
the cloud database.

Database security rules restrict access to sensor
information and limit sensor data modification
to the authorized device account.

These mechanisms help protect the integrity of
the monitoring data.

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

AgriMonitor provides web-based alerts when sensor
readings meet predefined monitoring conditions.

The alert mechanism is intended to notify users
about conditions such as:

- Low irrigation water level.
- Absence of detected water flow.

The alerts are displayed through the web application.

Users remain responsible for determining the actual
cause of the condition and taking appropriate action.

The system does not automatically activate a pump
or operate an irrigation valve when an alert occurs.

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
| Sensor Reading | Every 1 second |
| Firebase Upload | Every 5 seconds |
| Wireless Communication | Wi-Fi |
| Cloud Communication | HTTPS |
| Local Device Interface | HTTP |
| Serial Monitoring | 115200 baud |

The five-second Firebase upload interval applies
under normal operating conditions when the device
has a working network connection, valid authentication,
and available sensor data.

Actual data availability may vary depending on
network conditions and cloud service availability.

## 12. Technology Selection Criteria

### 12.1 Cost

The selected components provide a relatively
affordable platform for developing an academic
IoT monitoring prototype.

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

The effectiveness of the selected technologies
depends on:

- Proper sensor installation and calibration.
- Stable electrical power.
- Available Wi-Fi connectivity.
- Firebase service availability.
- Appropriate database security configuration.
- Compatible web browsers.
- Environmental and water flow conditions.

The system does not guarantee uninterrupted
monitoring, complete measurement accuracy, or
automatic prevention of irrigation problems.

Further testing is required to establish actual
measurement accuracy and long-term reliability.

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

AgriMonitor demonstrates the integration of
physical sensors, embedded processing, wireless
communication, cloud services, and web-based
monitoring.

The selected technologies provide a practical
foundation for developing an IoT-based irrigation
water level and flow monitoring prototype for
small-scale agricultural applications.

## 16. Reference

The IoT technical justification is based on the
original AgriMonitor project proposal for
Academic Year 2026-2027.

The hardware, software, communication methods,
and technical configurations have been updated
to reflect the current prototype implementation.
