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
| Calibrated Distance Span | 16.26 cm |
| Minimum Water Level | 0% |
| Maximum Water Level | 100% |

The water level percentage is calculated using:

```text
WL = ((22.16 - d) / (22.16 - 5.90)) × 100

WL = ((22.16 - d) / 16.26) × 100
```

Where:

- WL = Calculated water level (%)
- d = Measured distance (cm)
- 22.16 = Empty reference distance (cm)
- 5.90 = Full reference distance (cm)
- 16.26 = Calibrated distance span (cm)

For valid distance measurements, the
calculated percentage is constrained
to a range of 0% to 100%.

The calculated percentage represents
the calibrated water height range
rather than a direct measurement
of total container volume.

Invalid ultrasonic measurements are
treated as unavailable rather than
automatically interpreted as an
empty water container.

Functional water level monitoring
was successfully demonstrated.

Independent water level percentage
accuracy and complete invalid data
handling remain unverified.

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
| Flow Calibration Factor | 7.7167 Hz per (L/min) |
| Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Accumulated Volume Unit | Liters |

### Flow Rate Calculation

```text
Frequency (Hz) = Pulse Count / Elapsed Time (s)

Flow Rate (L/min) = Frequency / 7.7167
```

### Accumulated Water Volume Calculation

```text
Total Water Volume (L) = Accumulated Pulses / 463.0
```

The calibration values were obtained
from three one-liter calibration trials.

The accumulated water volume is
maintained during the current
ESP32 operating session.

The accumulated volume resets when
the ESP32 restarts.

Functional water flow detection
was successfully demonstrated.

Independent accumulated water volume
comparison testing produced a mean
measurement agreement of 90.86%.

This result does not establish
independently verified flow rate
accuracy.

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

The ESP32 performs sensor measurements
at a configured interval of one second.

Firebase upload attempts are scheduled
approximately every five seconds when
the required network, authentication,
sensor data, and database operation
conditions are satisfied.

The uploaded information includes:

- distance
- waterLevel
- flowRate
- totalWater
- status
- lastUpdated

Firebase Realtime Database maintains
the latest available monitoring record
under the /sensorData database path.

The lastUpdated field uses a Firebase
server-generated timestamp expressed
in milliseconds since the Unix epoch.

Invalid ultrasonic measurements are
represented as null in the transmitted
payload.

Successful Firebase data transmission
was demonstrated during prototype testing.

However, actual transmission intervals,
end-to-end latency, and packet loss
were not formally measured.

The configured five-second interval
does not guarantee that every successful
database update occurs exactly five
seconds apart.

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

Firebase Authentication and database
security rules support authorized
access to sensor data.

The application retrieves available
monitoring information and presents
it through the dashboard and supported
monitoring modules.

### 8.1 Application Process Verification

| Application Process | Verification Status |
|---|---|
| Website accessibility | PASS |
| Water level monitoring | PASS |
| Water flow monitoring | PASS |
| Firebase data synchronization | PASS |
| Remote monitoring | PASS |
| Authenticated dashboard access | PARTIALLY VERIFIED |
| Complete navigation behavior | PARTIALLY VERIFIED |
| Recent reading visualization | NOT VERIFIED |
| Complete authentication workflow | NOT VERIFIED |
| Invalid measurement handling | NOT VERIFIED |

The flowchart represents the logical
application workflow.

The available functional observations
demonstrate the primary monitoring
capabilities of the prototype.

Complete application behavior remains
subject to additional source code
review and functional testing.

## 9. Web-Based Alert Process

```mermaid
flowchart TD

    A([Receive Monitoring Data])
    A --> B{"Valid Water Level Available?"}

    B -->|Yes| C{"Water Level Below 25%?"}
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

The alert mechanism evaluates available
sensor readings against configured
monitoring conditions.

The primary alert conditions include:

| Condition | Monitoring Alert |
|---|---|
| Valid water level below 25% | Low Water Level Warning |
| No detected water flow (0 L/min) | No-Flow Alert Condition |
| No configured warning condition detected | Normal Monitoring |

Both low water level and no-flow
conditions may occur at the same time.

### 9.1 Alert Process Verification

| Evaluation | Recorded Result | Status |
|---|---|---|
| Low water level warning | Warning displayed at 23.75% water level | PASS |
| No-flow detection | 0 L/min and NO FLOW status observed | PASS |
| No-flow alert notification | Separate notification behavior not fully documented | NOT VERIFIED |
| Exact threshold boundary at 25% | Dedicated boundary testing unavailable | NOT VERIFIED |
| Simultaneous alert conditions | Complete testing unavailable | NOT VERIFIED |
| Invalid measurement alert handling | Complete testing unavailable | NOT VERIFIED |
| Repeated alert handling | Complete testing unavailable | NOT VERIFIED |

A no-flow condition does not necessarily
indicate equipment failure because
irrigation may have been intentionally
stopped.

Users must inspect the actual irrigation
conditions before taking corrective action.

The system provides monitoring information
and alerts but does not automatically
activate pumps or irrigation valves.

Complete alert behavior remains subject
to additional functional testing.

## 10. Continuous Monitoring Process

The ESP32 repeatedly performs sensor
measurements and data processing
while the device remains powered
and operational.

| Operation | Configuration |
|---|---|
| Sensor Measurement | 1-second configured interval |
| Firebase Upload | 5-second configured interval |
| Serial Communication | 115200 baud |
| Cloud Communication | HTTPS/TLS |
| Local Web Server | HTTP Port 80 |
| Dashboard Data Freshness Threshold | Approximately 20 seconds as documented |

The web application displays the
latest available cloud data.

The sensor measurement interval
and Firebase upload interval
are separate operations.

Actual update timing depends on
network availability, authentication
readiness, and database operation status.

The configured intervals do not
represent independently measured
communication performance.

The system does not guarantee that
every individual sensor measurement
is permanently stored in the
cloud database.

Long-duration continuous monitoring
reliability was not formally evaluated.

## 11. Error Handling and Recovery

| Condition | Implemented or Expected System Behavior |
|---|---|
| Wi-Fi connection failure during setup | Configuration portal or device restart |
| Network time synchronization failure | Device restart after configured timeout |
| Invalid ultrasonic measurement | Distance and water level treated as unavailable |
| No detected water flow | Flow status indicates NO FLOW |
| Firebase not ready | Upload is skipped until required conditions are satisfied |
| Internet interruption | Cloud updates may become unavailable or delayed |
| Outdated monitoring data | Dashboard indicates unavailable or disconnected device communication |
| Network connectivity restored | Transmission resumes when required conditions are satisfied |
| Power interruption | Device operation stops |
| Device restart | Initialization resumes and accumulated volume resets |

### 11.1 Recovery Process Verification

| Evaluation | Recorded Result | Status |
|---|---|---|
| Normal Wi-Fi connection | Successful connection established | PASS |
| Normal NTP synchronization | Valid system time obtained | PASS |
| No-flow detection | Zero flow rate and NO FLOW status observed | PASS |
| Network interruption | Disconnected status displayed | PASS |
| Network recovery | Monitoring resumed after reconnection | PASS |
| Dashboard status update | Status changed without manual browser refresh | PASS |
| Independent power operation | Monitoring continued using USB charger | PASS |
| WiFiManager configuration portal | Complete functional verification unavailable | NOT VERIFIED |
| NTP timeout recovery | Dedicated failure testing unavailable | NOT VERIFIED |
| Invalid ultrasonic data handling | Complete end-to-end testing unavailable | NOT VERIFIED |
| Actual disconnection detection duration | Formal timing measurements unavailable | NOT VERIFIED |
| Actual network recovery duration | Formal timing measurements unavailable | NOT VERIFIED |
| Controlled power interruption and recovery | Complete verification unavailable | NOT VERIFIED |
| Long-duration system reliability | Formal continuous operation testing unavailable | NOT VERIFIED |

The recorded observations demonstrate
functional monitoring and recovery
under the tested prototype conditions.

However, automatic recovery is not
guaranteed under every possible
network or power failure condition.

The current firmware does not
permanently buffer or retransmit
every missed measurement.

The listed observations overlap with
existing system testing records and
must not be counted as additional
independent experiments.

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
## 13. Process Limitations

The current AgriMonitor system process
has the following limitations:

- Continuous operation requires stable
  electrical power.

- Remote monitoring requires internet
  connectivity.

- Normal firmware startup requires
  successful network time synchronization.

- Sensor accuracy depends on calibration,
  installation, and measurement conditions.

- Invalid measurements may result in
  unavailable monitoring values.

- Cloud updates may be delayed during
  network interruptions.

- Permanent historical data storage
  is not implemented.

- Permanent offline measurement
  buffering is not implemented.

- Missed measurements are not
  automatically retransmitted.

- Accumulated water volume resets
  after a device restart.

- Web-based alerts depend on available
  monitoring information.

- Independent water level percentage
  accuracy was not established.

- Independent flow rate accuracy
  was not established.

- Actual communication intervals,
  latency, and packet loss were
  not formally measured.

- Complete invalid measurement
  handling remains unverified.

- Comprehensive security verification
  remains incomplete.

- Long-duration system reliability
  was not formally evaluated.

- Actual agricultural field operation
  remains unverified.

- Corrective irrigation actions
  remain manual.

- Automatic pump and valve control
  are not implemented.

The process flowcharts describe the
logical operation of the current
controlled AgriMonitor prototype.

The available functional results
must be interpreted within these
implementation and testing limitations.

## 14. Related Technical Resources

System Repository:

https://github.com/josielderosa-mabini/agrimonitor

Deployed Web Application:

https://josielderosa-mabini.github.io/agrimonitor/index.html

Related Documentation:

- [System Architecture](system-architecture.md)
- [Data Flow Diagram](data-flow-diagram.md)
- [Hardware Wiring Diagram](hardware-wiring-diagram.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)
  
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

The process flowcharts are based on
the following project resources:

- Original AgriMonitor project proposal
  for Academic Year 2026-2027.

- Current ESP32 firmware implementation.

- Documented hardware configuration.

- Sensor calibration records.

- Actual system implementation records.

- Hardware and software testing results.

- Sensor accuracy testing records.

- Integration testing results.

- Connectivity and reliability
  testing records.

The flowcharts represent simplified
logical system processes rather than
an exact representation of every
firmware instruction or application event.

Implemented processes and recorded
functional observations are distinguished
from expected behavior that requires
additional verification.

Complete application-specific behavior
remains subject to further source code
review and system testing.
Application-specific behavior must be confirmed
through source code review and system testing.
