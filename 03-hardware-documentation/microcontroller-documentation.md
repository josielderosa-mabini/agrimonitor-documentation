# Microcontroller Documentation

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

The ESP32 serves as the main processing and
communication device of the AgriMonitor system.

It receives signals from the ultrasonic sensor
and water flow sensor, processes the measurements,
and transmits the resulting information to
the Firebase Realtime Database through Wi-Fi.

The ESP32 allows the physical monitoring
components to communicate with the web-based
dashboard.

---

## 2. Microcontroller Information

| Information | Description |
|---|---|
| Microcontroller | ESP32 Development Board |
| Chip Model | ESP32-D0WD-V3 |
| Quantity | 1 |
| Manufacturer | Espressif Systems |
| Programming Environment | Arduino IDE |
| Programming Language | Arduino C/C++ |
| Primary Function | Sensor processing and wireless communication |
| Communication Method | Wi-Fi |

---

## 3. Technical Specifications

| Specification | Description |
|---|---|
| Processor | Dual-core Xtensa LX6 |
| Maximum CPU Frequency | Up to 240 MHz |
| Operating Logic Voltage | 3.3V |
| Prototype Power Input | 5V through USB |
| Wireless Connectivity | 2.4 GHz Wi-Fi |
| Bluetooth Support | Available but not utilized |
| Digital Input and Output | GPIO pins |
| Analog Input Support | Available |
| Communication Interfaces | UART, SPI, I2C |
| Serial Monitor Baud Rate | 115200 |

The specifications represent the general
capabilities of the identified ESP32 chip.

Development board specifications may vary
depending on the board manufacturer and model.

---

## 4. Purpose of the ESP32

The ESP32 performs the following functions
within the AgriMonitor system:

- Receives ultrasonic sensor signals.
- Detects water flow sensor pulses.
- Calculates water surface distance.
- Calculates water level percentage.
- Calculates water flow rate.
- Calculates accumulated water volume.
- Determines the current flow status.
- Establishes Wi-Fi connectivity.
- Authenticates with Firebase.
- Transmits processed sensor readings.
- Provides local HTTP monitoring endpoints.
- Supports automatic network reconnection.

---

## 5. Technical Justification

The ESP32 was selected because it provides
the processing capabilities and wireless
connectivity required by the proposed system.

### 5.1 Built-in Wi-Fi

The ESP32 supports wireless communication
without requiring a separate Wi-Fi module.

### 5.2 Sensor Compatibility

The available GPIO pins support the digital
signals required by the HC-SR04 ultrasonic
sensor and YF-S201 water flow sensor.

### 5.3 Processing Capability

The ESP32 can perform sensor measurements,
pulse counting, mathematical calculations,
network communication, and data transmission.

### 5.4 Cost Effectiveness

The ESP32 provides multiple hardware and
communication functions within a relatively
affordable development board.

### 5.5 Development Support

The ESP32 is supported by Arduino IDE and
software libraries that simplify firmware
development and hardware integration.

---

## 6. GPIO Pin Configuration

| ESP32 Pin | Connected Component | Function |
|---|---|---|
| GPIO25 | HC-SR04 TRIG | Ultrasonic trigger output |
| GPIO26 | HC-SR04 ECHO | Ultrasonic echo input |
| GPIO27 | YF-S201 Signal | Water flow pulse input |
| 3.3V | Logic Level Converter LV | Low-voltage reference |
| 5V Supply | Sensors and Converter HV | High-voltage power supply |
| GND | Common Ground | Electrical reference |
| USB Port | USB Cable | Programming and power supply |

The ultrasonic echo and water flow signals
are connected through the logic level converter
to maintain voltage compatibility.

---

## 7. Hardware Integration

The ESP32 is integrated with the following
hardware components:

| Component | Quantity | Purpose |
|---|---:|---|
| HC-SR04 Ultrasonic Sensor | 1 | Water level measurement |
| YF-S201 Water Flow Sensor | 1 | Water flow measurement |
| Four-Channel Logic Level Converter | 1 | Signal voltage conversion |
| Breadboard | 1 | Circuit connections |
| Jumper Wires | As required | Electrical connections |
| USB Cable | 1 | Programming and power |
| USB Power Adapter | 1 | Independent power supply |

All connected components must maintain
a common ground reference.

---

## 8. Power Supply Configuration

### 8.1 Development Stage

During the development and testing stages,
the ESP32 was connected to a laptop through
a USB cable.

The USB connection was used for:

- Firmware uploading.
- Microcontroller power supply.
- Serial monitoring.
- Sensor calibration.
- Hardware troubleshooting.

### 8.2 Final Prototype Configuration

The current prototype uses a USB power
adapter to supply power to the ESP32.

This configuration allows the monitoring
device to operate without remaining
connected to a laptop.

The power adapter must provide a compatible
and stable USB power supply.

### 8.3 Power Requirements

- Maintain a stable power supply.
- Use a compatible USB cable and adapter.
- Maintain a common ground connection.
- Avoid exposing ESP32 GPIO pins directly
  to incompatible voltage levels.
- Disconnect power before modifying wiring.

---

## 9. Firmware Development Environment

| Development Tool | Purpose |
|---|---|
| Arduino IDE | Firmware development and uploading |
| ESP32 Board Package | Microcontroller development support |
| Serial Monitor | Debugging and measurement verification |
| WiFiManager | Wireless network configuration |
| FirebaseClient | Firebase authentication and database communication |

The firmware is written using Arduino C/C++
and uploaded to the ESP32 through a USB
connection.

---

## 10. Firmware Libraries

| Library | Purpose |
|---|---|
| WiFi.h | ESP32 Wi-Fi connectivity |
| WiFiManager.h | Wireless network configuration portal |
| WebServer.h | Local HTTP server |
| WiFiClientSecure.h | Secure network communication |
| FirebaseClient.h | Firebase authentication and database operations |
| time.h | Network time synchronization |

These libraries support sensor integration,
network management, local monitoring,
and cloud communication.

---

## 11. Firmware Organization

The firmware contains the following
major functional components:

### 11.1 Configuration

Defines GPIO assignments, sensor calibration
parameters, network settings, and Firebase
connection requirements.

### 11.2 System Initialization

Initializes the serial connection, GPIO pins,
sensor processing, Wi-Fi connectivity,
and Firebase services.

### 11.3 Sensor Measurement

Collects ultrasonic distance measurements
and water flow sensor pulses.

### 11.4 Data Processing

Converts sensor measurements into water
level percentage, flow rate, accumulated
water volume, and flow status.

### 11.5 Network Communication

Manages wireless connectivity and secure
communication with Firebase.

### 11.6 Local Web Server

Provides local HTTP endpoints for checking
device availability and sensor readings.

### 11.7 Continuous Operation

Repeats sensor measurements, processes
network requests, and transmits updated
monitoring information.

---

## 12. Sensor Processing Configuration

### 12.1 Ultrasonic Sensor Parameters

| Parameter | Value |
|---|---:|
| Trigger Pin | GPIO25 |
| Echo Pin | GPIO26 |
| Empty Distance | 22.16 cm |
| Full Distance | 5.90 cm |
| Minimum Accepted Distance | 2 cm |
| Maximum Accepted Distance | 400 cm |
| Echo Timeout | 30000 microseconds |

The ESP32 converts the measured ultrasonic
distance into a water level percentage
using the configured calibration values.

### 12.2 Water Flow Sensor Parameters

| Parameter | Value |
|---|---:|
| Signal Pin | GPIO27 |
| Calibration Factor | 7.7167 |
| Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Total Water Unit | L |

The ESP32 counts electrical pulses generated
by the water flow sensor and converts them
into estimated flow rate and water volume.

---

## 13. Wi-Fi Connectivity

The ESP32 uses WiFiManager to simplify
wireless network configuration.

### 13.1 Configuration Access Point

| Parameter | Configuration |
|---|---|
| Access Point Name | AgriMonitor-Setup |
| Wi-Fi Operating Mode | Station Mode |
| Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| Automatic Reconnection | Enabled |

The configuration access point is used
when the device requires wireless network
configuration.

### 13.2 Connection Procedure

1. Power on the ESP32.
2. The device attempts to connect to a
   previously configured Wi-Fi network.
3. If configuration is required, the
   AgriMonitor-Setup access point becomes
   available.
4. Connect to the configuration access point.
5. Select the intended Wi-Fi network.
6. Enter the required network credentials.
7. Allow the ESP32 to establish connectivity.
8. Verify the connection through the
   monitoring system.

Actual network credentials are excluded
from the public source code and documentation.

---

## 14. Network Time Synchronization

The ESP32 synchronizes its system time
using Network Time Protocol (NTP).

The configured time servers include:

- time.google.com
- pool.ntp.org

Time synchronization supports secure
network communication and certificate
verification.

The firmware restarts the device if valid
system time cannot be obtained within
the configured synchronization period.

---

## 15. Firebase Integration

The ESP32 communicates with Firebase
Realtime Database to provide monitoring
information to the web application.

| Configuration | Description |
|---|---|
| Firebase Project | agrimonitor-iot |
| Database Type | Firebase Realtime Database |
| Database Region | asia-southeast1 |
| Authentication | Firebase Email and Password |
| Communication | HTTPS/TLS |
| Primary Database Node | /sensorData |

The firmware uses Firebase authentication
and secure network communication before
transmitting monitoring information.

The database security rules restrict
sensor data writing to the authorized
device account.

---

## 16. Data Transmission Configuration

| Operation | Configured Interval |
|---|---|
| Sensor Measurement | 1 second |
| Firebase Data Transmission | 5 seconds |

The ESP32 processes sensor measurements
locally before transmitting the latest
available readings to Firebase.

The configured transmission interval
represents the intended update frequency.

Actual updates may be delayed by network
conditions, authentication status,
or database communication errors.

---

## 17. Transmitted Data Structure

The ESP32 prepares the following
monitoring information:

| Data Field | Description | Unit |
|---|---|---|
| distance | Distance from sensor to water surface | cm |
| waterLevel | Calculated water level | % |
| flowRate | Current water flow rate | L/min |
| totalWater | Accumulated water volume | L |
| status | Current flow condition | Text |
| lastUpdated | Firebase server update timestamp | Milliseconds |

The firmware updates the sensorData node
with the latest monitoring information.

The primary database node does not
automatically maintain a permanent
record of every previous reading.

---

## 18. Local Web Server

The ESP32 includes a local HTTP server
for device monitoring and troubleshooting.

| Endpoint | Method | Purpose |
|---|---|---|
| / | GET | Device availability message |
| /data | GET | Current sensor readings in JSON format |

The root endpoint displays:

AgriMonitor ESP32 is Online!

The local data endpoint provides current
sensor information in a machine-readable
format.

The local server operates on port 80.

These endpoints are intended for use
within a trusted local network.

They do not implement the same authentication
controls as the Firebase database and
should not be exposed directly to the
public internet.

---

## 19. System Operation Flowchart

```mermaid
flowchart TD
    A([Power On]) --> B[Initialize ESP32 and Sensors]
    B --> C[Establish Wi-Fi Connection]
    C --> D{Wi-Fi Connected?}
    D -->|No| E[Wi-Fi Configuration or Recovery]
    E --> C
    D -->|Yes| F[Synchronize Network Time]
    F --> G[Initialize Firebase Authentication]
    G --> H[Read Ultrasonic Sensor]
    H --> I[Count Water Flow Pulses]
    I --> J[Process Sensor Measurements]
    J --> K[Update Local Sensor Data]
    K --> L{Firebase Ready and Upload Due?}
    L -->|Yes| M[Transmit Data to Firebase]
    L -->|No| N[Continue Monitoring]
    M --> N
    N --> H

    classDef start fill:#166534,color:#ffffff,stroke:#14532d
    classDef process fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef decision fill:#fef3c7,color:#78350f,stroke:#d97706
    classDef cloud fill:#dbeafe,color:#1e3a8a,stroke:#2563eb

    class A start
    class B,E,H,I,J,K,N process
    class D,L decision
    class C,F,G,M cloud
```

The flowchart represents the simplified
logical operation of the microcontroller.

Network communication and sensor processing
are managed continuously during operation.

---

## 20. Serial Monitoring and Debugging

The Arduino Serial Monitor is used to
observe the operation of the ESP32.

| Configuration | Value |
|---|---|
| Baud Rate | 115200 |
| Communication Interface | USB Serial |

Serial monitoring supports:

- Wi-Fi connection verification.
- IP address identification.
- Sensor measurement observation.
- Flow pulse verification.
- Calibration procedures.
- Firebase connection monitoring.
- Error identification.
- Firmware troubleshooting.

Actual serial output screenshots and
testing evidence are maintained separately
in the testing and evaluation documentation.

---

## 21. Security Considerations

The following security practices are
applied or recommended:

- Use authenticated Firebase communication.
- Restrict database write permissions.
- Use TLS certificate verification for
  cloud communication.
- Exclude actual Wi-Fi credentials from
  public repositories.
- Exclude device account passwords from
  public source code.
- Use placeholders in shared firmware.
- Avoid exposing local HTTP endpoints
  directly to the internet.
- Review Firebase API key restrictions
  and database security rules.
- Maintain secure access to project accounts.

The public firmware requires valid local
configuration before deployment.

---

## 22. Troubleshooting Guide

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| ESP32 does not power on | Power supply or USB cable issue | Check power source and cable |
| Firmware upload fails | Incorrect or unavailable COM port | Reconnect the board and select the correct port |
| No serial output | Incorrect baud rate | Set Serial Monitor to 115200 |
| Wi-Fi connection fails | Incorrect credentials or weak signal | Check network configuration |
| Configuration portal unavailable | Device state or connection issue | Restart and verify Wi-Fi configuration |
| Invalid water level | Sensor wiring or positioning issue | Check ultrasonic sensor and calibration |
| No detected flow | Wiring or pulse signal issue | Check sensor and logic level converter |
| Firebase authentication fails | Incorrect device credentials | Verify Firebase configuration |
| Database update fails | Network or permission issue | Check connectivity and database rules |
| Unexpected device restart | Power instability or firmware recovery | Check power supply and serial messages |

---

## 23. Microcontroller Limitations

The current ESP32 implementation has
the following limitations:

- Requires a continuous power supply.
- Depends on available Wi-Fi connectivity
  for cloud-based monitoring.
- Does not include battery backup.
- Does not include cellular connectivity.
- Does not maintain permanent offline
  monitoring records.
- Accumulated water volume resets when
  the device restarts.
- Supports one water level monitoring
  point and one water flow monitoring point.
- Does not provide automatic pump or
  valve control.

The current implementation focuses on
monitoring and data communication rather
than automatic irrigation control.

---

## 24. Maintenance Recommendations

- Inspect electrical connections regularly.
- Maintain stable power and Wi-Fi connectivity.
- Protect the ESP32 from water and moisture.
- Keep firmware backups.
- Document changes to GPIO assignments.
- Verify sensor calibration after hardware changes.
- Review database permissions periodically.
- Test the device after firmware modifications.

---

## 25. Future Microcontroller Enhancements

Possible future improvements include:

- Battery backup integration.
- Solar-powered operation.
- Offline data buffering.
- Persistent accumulated water records.
- Multiple sensor monitoring points.
- Improved device health monitoring.
- Secure local device authentication.
- Automatic irrigation control using
  additional actuator hardware.

These features are not included in the
current operating prototype.

---

## 26. Related Documentation

- [Hardware Specifications](hardware-specifications.md)
- [Sensor Documentation](sensor-documentation.md)
- [Bill of Materials](bill-of-materials.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [System Process Flowchart](../02-system-architecture/system-process-flowchart.md)
- [ESP32 Firmware Source Code](https://github.com/josielderosa-mabini/agrimonitor/blob/main/firmware/AgriMonitor/AgriMonitor.ino)
- [AgriMonitor System Repository](https://github.com/josielderosa-mabini/agrimonitor)

---

## 27. Conclusion

The ESP32 serves as the central processing
and communication component of AgriMonitor.

Its sensor processing capabilities, built-in
Wi-Fi connectivity, and compatibility with
Firebase allow the prototype to provide
water level and water flow monitoring
through a web-based application.

The microcontroller integrates the physical
hardware and software components required
to support the objectives of the proposed
IoT-based irrigation monitoring system.
