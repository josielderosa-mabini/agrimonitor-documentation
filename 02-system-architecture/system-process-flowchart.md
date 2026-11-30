# AgriMonitor System Process Flowchart

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Introduction

This document presents the operational flowcharts
of the AgriMonitor system.

The flowcharts describe device initialization,
network configuration, sensor measurement,
data processing, cloud transmission, dashboard
monitoring, and web-based alert generation.

## 3. Overall System Process Flowchart

```mermaid
flowchart TD

    A([Start]) --> B["Power On ESP32"]
    B --> C["Initialize Hardware and Software"]
    C --> D["Connect to Wi-Fi Using WiFiManager"]

    D --> E{"Wi-Fi Connected?"}

    E -->|No| F["Open Wi-Fi Configuration Portal"]
    F --> G["Configure Network Credentials"]
    G --> H{"Connection Successful?"}
    H -->|No| I["Restart Device After Connection Failure"]
    I --> B
    H -->|Yes| J["Synchronize Network Time"]
    E -->|Yes| J

    J --> K{"Valid Network Time?"}
    K -->|No| I
    K -->|Yes| L["Initialize Secure Firebase Connection"]

    L --> M["Read HC-SR04 and YF-S201 Sensors"]
    M --> N["Process Sensor Measurements"]

    N --> O["Calculate Water Level, Flow Rate and Total Volume"]
    O --> P["Determine Water Flow Status"]

    P --> Q{"Firebase Upload Due and Ready?"}

    Q -->|Yes| R["Upload Latest Readings to Firebase"]
    Q -->|No| S["Continue Device Operation"]

    R --> S
    S --> M

    R -.-> T["Firebase Realtime Database"]
    T -.-> U["AgriMonitor Web Application"]
    U --> V["Display Monitoring Information"]
    V --> W["Evaluate Alert Conditions"]
    W --> X["Display Applicable Alerts"]
    X --> Y["Continue Dashboard Monitoring"]
    Y --> U

    classDef terminal fill:#E8F5E9,stroke:#388E3C,color:#1B5E20
    classDef process fill:#E3F2FD,stroke:#1976D2,color:#0D47A1
    classDef decision fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    classDef cloud fill:#FFF8E1,stroke:#F9A825,color:#795548
    classDef alert fill:#FCE4EC,stroke:#C62828,color:#B71C1C

    class A terminal
    class B,C,D,F,G,I,J,L,M,N,O,P,R,S,U,V,Y process
    class E,H,K,Q,W decision
    class T cloud
    class X alert
```

## 4. Device Initialization Process

The system begins when electrical power is
supplied to the ESP32.

During initialization, the ESP32 prepares
the required hardware and software components.

These include:

- GPIO pin configuration.
- Ultrasonic sensor configuration.
- Water flow pulse detection.
- Serial communication.
- Wi-Fi configuration.
- Firebase communication components.
- Local HTTP web server.

The device prepares these components before
performing its regular monitoring operations.

## 5. Wi-Fi Connection Process

AgriMonitor uses WiFiManager to establish
a wireless network connection.

The ESP32 attempts to connect to a previously
configured Wi-Fi network.

If a connection cannot be established,
the device may provide a configuration
access point named AgriMonitor-Setup.

Users can configure a compatible wireless
network through the configuration portal.

The device restarts if the connection
configuration process fails.

After establishing a network connection,
the ESP32 synchronizes its network time
to support secure cloud communication.

## 6. Sensor Measurement Process

### 6.1 Water Level Measurement

```mermaid
flowchart TD

    A([Start Measurement])
    A --> B["Send Trigger Signal through GPIO25"]
    B --> C["Receive Echo Signal through GPIO26"]
    C --> D["Calculate Distance in Centimeters"]
    D --> E{"Distance Measurement Valid?"}

    E -->|Yes| F["Apply Water Level Calibration"]
    F --> G["Calculate Water Level Percentage"]
    G --> H["Limit Percentage to 0-100%"]

    E -->|No| I["Mark Distance and Water Level as Unavailable"]

    H --> J["Prepare Water Level Data"]
    I --> J
    J --> K([Complete Measurement])

    classDef process fill:#E3F2FD,stroke:#1976D2,color:#0D47A1
    classDef decision fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    classDef terminal fill:#E8F5E9,stroke:#388E3C,color:#1B5E20
    classDef invalid fill:#FFEBEE,stroke:#C62828,color:#B71C1C

    class A,K terminal
    class B,C,D,F,G,H,J process
    class E decision
    class I invalid
```

The HC-SR04 measures the distance between
the sensor and the water surface.

The ESP32 converts the measured distance
into a water level percentage using the
configured calibration values.

### Water Level Calibration

| Parameter | Configured Value |
|---|---|
| Empty Container Distance | 22.16 cm |
| Full Container Distance | 5.90 cm |
| Minimum Water Level | 0% |
| Maximum Water Level | 100% |

The water level percentage is calculated using:

Water Level (%) =
((Empty Distance - Measured Distance) /
(Empty Distance - Full Distance)) x 100

The calculated percentage is limited to
a range of 0% to 100%.

Invalid ultrasonic measurements are treated
as unavailable rather than automatically
interpreted as an empty water container.

### 6.2 Water Flow Measurement

```mermaid
flowchart TD

    A([Start Measurement])
    A --> B["Detect YF-S201 Pulses through GPIO27"]
    B --> C["Count Pulses During Measurement Interval"]
    C --> D["Apply Flow Calibration"]
    D --> E["Calculate Flow Rate in L/min"]
    E --> F["Update Accumulated Water Volume"]
    F --> G{"Water Flow Detected?"}

    G -->|Yes| H["Set Status to FLOWING"]
    G -->|No| I["Set Status to NO FLOW"]

    H --> J["Prepare Water Flow Data"]
    I --> J
    J --> K([Complete Measurement])

    classDef process fill:#E3F2FD,stroke:#1976D2,color:#0D47A1
    classDef decision fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    classDef terminal fill:#E8F5E9,stroke:#388E3C,color:#1B5E20
    classDef warning fill:#FFEBEE,stroke:#C62828,color:#B71C1C

    class A,K terminal
    class B,C,D,E,F,J process
    class G decision
    class H terminal
    class I warning
```

The YF-S201 generates electrical pulses
as water passes through the sensor.

The ESP32 counts the pulses and calculates
water flow rate and accumulated water volume.

### Flow Calibration

| Parameter | Configured Value |
|---|---|
| Flow Calibration Factor | 7.7167 |
| Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Accumulated Volume Unit | Liters |

The accumulated water volume is calculated
using the configured pulses-per-liter value.

The accumulated volume resets when the
ESP32 restarts.

## 7. Firebase Data Transmission Process

```mermaid
flowchart TD

    A([Check Upload Conditions])
    A --> B{"Five-Second Upload Interval Reached?"}

    B -->|No| H["Continue Sensor Monitoring"]
    B -->|Yes| C{"Network and Firebase Ready?"}

    C -->|No| H
    C -->|Yes| D{"Sensor Data Available and No Pending Upload?"}

    D -->|No| H
    D -->|Yes| E["Prepare Sensor Data in JSON Format"]

    E --> F["Submit Data through HTTPS"]
    F --> G["Handle Firebase Upload Result"]
    G --> H
    H --> A

    classDef process fill:#E3F2FD,stroke:#1976D2,color:#0D47A1
    classDef decision fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    classDef terminal fill:#E8F5E9,stroke:#388E3C,color:#1B5E20

    class A terminal
    class B,C,D decision
    class E,F,G,H process
```

The ESP32 collects sensor readings every
one second.

Firebase uploads are configured to occur
every five seconds when the required
network, authentication, and sensor data
conditions are satisfied.

The uploaded information includes:

- distance
- waterLevel
- flowRate
- totalWater
- status
- lastUpdated

Firebase Realtime Database maintains the
latest available sensor readings under
the sensorData database path.

The lastUpdated field uses a Firebase
server timestamp.

## 8. Web Application Process

```mermaid
flowchart TD

    A([Open AgriMonitor Website])
    A --> B{"Authenticated Session Available?"}

    B -->|No| C["Complete Required Authentication"]
    C --> D{"Authentication Successful?"}
    D -->|No| C
    D -->|Yes| E["Access Monitoring Dashboard"]

    B -->|Yes| E

    E --> F["Retrieve Latest Firebase Sensor Data"]
    F --> G{"Monitoring Data Available?"}

    G -->|No| H["Handle Unavailable Monitoring Data"]
    H --> F

    G -->|Yes| I["Display Water Level and Flow Information"]
    I --> J["Update Recent Reading Visualization"]
    J --> K["Evaluate Alert Conditions"]
    K --> L["Display Applicable Monitoring Alerts"]
    L --> M["Continue Dashboard Monitoring"]
    M --> F

    classDef process fill:#E3F2FD,stroke:#1976D2,color:#0D47A1
    classDef decision fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    classDef terminal fill:#E8F5E9,stroke:#388E3C,color:#1B5E20
    classDef warning fill:#FFEBEE,stroke:#C62828,color:#B71C1C

    class A terminal
    class B,D,G decision
    class C,E,F,I,J,K,M process
    class H,L warning
```

The AgriMonitor web application provides
the user-facing monitoring interface.

Firebase Authentication and database security
rules support authorized access to sensor data.

The application retrieves available monitoring
information and presents it through the
dashboard and supported monitoring modules.

This flowchart represents the intended
application workflow. The exact authentication,
error handling, and navigation behavior must
be verified against the deployed application.

## 9. Web-Based Alert Process

```mermaid
flowchart TD

    A([Receive Monitoring Data])
    A --> B{"Valid Water Level Available?"}

    B -->|Yes| C{"Below Configured Low-Level Threshold?"}
    B -->|No| E{"No Water Flow Detected?"}

    C -->|Yes| D["Display Low Water Level Warning"]
    C -->|No| E
    D --> E

    E -->|Yes| F["Display No-Flow Alert"]
    E -->|No| G["Continue Normal Monitoring"]

    F --> H["User Reviews Monitoring Condition"]
    G --> I["Wait for Updated Sensor Readings"]
    H --> I
    I --> A

    classDef process fill:#E3F2FD,stroke:#1976D2,color:#0D47A1
    classDef decision fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    classDef terminal fill:#E8F5E9,stroke:#388E3C,color:#1B5E20
    classDef warning fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    classDef critical fill:#FFEBEE,stroke:#C62828,color:#B71C1C

    class A,G terminal
    class B,C,E decision
    class H,I process
    class D warning
    class F critical
```

The alert mechanism is intended to evaluate
available sensor readings against configured
monitoring conditions.

The primary alert conditions include:

| Condition | Intended Alert |
|---|---|
| Water level below configured threshold | Low Water Level Warning |
| No detected water flow | No-Flow Alert |
| No configured warning condition detected | Normal Monitoring |

Both low water level and no-flow conditions
may occur at the same time.

A no-flow condition does not necessarily
indicate equipment failure because irrigation
may have been intentionally stopped.

Users must inspect the actual irrigation
conditions before taking corrective action.

The exact alert thresholds, severity levels,
and invalid-data handling must be verified
against the current web application source code.

## 10. Continuous Monitoring Process

The ESP32 repeatedly performs sensor measurements
and data processing while the device remains
powered and operational.

| Operation | Configuration |
|---|---|
| Sensor Measurement | Every 1 second |
| Firebase Upload | Every 5 seconds |
| Serial Communication | 115200 baud |
| Cloud Communication | HTTPS |
| Local Web Server | HTTP Port 80 |

The web application displays the latest
available cloud data.

The sensor measurement interval and Firebase
upload interval are separate operations.

The system does not guarantee that every
individual sensor measurement is permanently
stored in the cloud database.

## 11. Error Handling and Recovery

| Condition | System Behavior |
|---|---|
| Wi-Fi connection failure during setup | Configuration portal or device restart |
| Network time synchronization failure | Device restart after timeout |
| Invalid ultrasonic measurement | Distance and water level treated as unavailable |
| No detected water flow | Flow status indicates NO FLOW |
| Firebase not ready | Upload is skipped until conditions are satisfied |
| Internet interruption | Cloud updates may become unavailable or delayed |
| Power interruption | Device operation stops |
| Device restart | Initialization resumes and accumulated volume resets |

The actual recovery time and reliability
must be evaluated through system testing.

## 12. User Intervention Process

AgriMonitor provides monitoring information
and web-based alerts to support user decisions.

When an alert appears, users should:

1. Review the displayed monitoring information.
2. Check the latest available reading.
3. Inspect the physical irrigation conditions.
4. Determine the possible cause of the condition.
5. Perform the necessary corrective action manually.
6. Continue monitoring the system.

The current prototype does not automatically
activate water pumps or irrigation valves.

## 13. Process Limitations

- Continuous operation requires stable electrical power.
- Remote monitoring requires internet connectivity.
- Sensor accuracy depends on calibration and installation.
- Invalid measurements may result in unavailable values.
- Cloud updates may be delayed during network interruptions.
- Permanent historical data storage is not implemented.
- Accumulated water volume resets after a device restart.
- Web-based alerts depend on available monitoring data.
- Corrective irrigation actions remain manual.

## 14. Related Technical Resources

System Repository:

https://github.com/josielderosa-mabini/agrimonitor

Deployed Web Application:

https://josielderosa-mabini.github.io/agrimonitor/index.html

Related Documentation:

- [System Architecture](system-architecture.md)
- [Data Flow Diagram](data-flow-diagram.md)
- [Hardware Wiring Diagram](hardware-wiring-diagram.md)

## 15. Conclusion

The AgriMonitor system process demonstrates
the integration of hardware initialization,
sensor measurements, embedded processing,
wireless communication, cloud data transmission,
and web-based monitoring.

The continuous monitoring process supports
access to irrigation water level and flow
information while maintaining manual control
over irrigation operations.

## 16. Reference

The process flowcharts are based on the
AgriMonitor project proposal for Academic
Year 2026-2027 and the current prototype
hardware and software configuration.

Application-specific behavior must be confirmed
through source code review and system testing.
