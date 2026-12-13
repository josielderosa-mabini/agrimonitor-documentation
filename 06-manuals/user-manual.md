# AgriMonitor User Manual

## 1. Introduction

AgriMonitor is an IoT-based irrigation water level
and flow monitoring system designed to help
small-scale farmers monitor water conditions
through a web-based application.

The system provides water level information,
water flow measurements, accumulated water volume,
device connection status, and web-based alerts.

This manual provides instructions for operating
the prototype and interpreting monitoring information.

---

## 2. Project Information

| Information | Description |
|---|---|
| System Name | AgriMonitor |
| Project Title | Development of an IoT-Based Irrigation Water Level and Flow Monitoring System with Web-Based Alerts for Small-Scale Farms |
| System Classification | Internet of Things (IoT) |
| Application Area | Agriculture |
| Institution | Mabini Colleges, Inc. |
| Program | Bachelor of Science in Computer Science |
| Academic Year | 2026-2027 |

---

## 3. Intended Users

The system is intended for:

- Small-scale farmers.
- Farm owners.
- Agricultural workers.
- Irrigation monitoring personnel.
- Authorized system operators.

Users do not require advanced programming
knowledge to operate the monitoring dashboard.

---

## 4. System Requirements

### 4.1 Hardware Requirements

- Assembled AgriMonitor prototype.
- ESP32 development board.
- HC-SR04 ultrasonic sensor.
- YF-S201 water flow sensor.
- Logic level converter.
- Breadboard and connecting wires.
- Water container.
- PVC hose and compatible fittings.
- USB power adapter rated at 5V and 2.4A.

### 4.2 User Device Requirements

Users may access the web application using:

- Smartphone.
- Tablet.
- Laptop.
- Desktop computer.

### 4.3 Network Requirements

- Compatible 2.4 GHz Wi-Fi network for the ESP32.
- Active internet connection.
- Web browser.
- Authorized application account.

The monitoring device and the user's device
do not need to be connected to the same
network when using the cloud-based dashboard.

---

## 5. Safety Precautions

Before operating the prototype:

- Ensure that all electrical connections are secure.
- Keep electronic components away from water.
- Do not immerse the ultrasonic sensor in water.
- Inspect hoses and fittings for possible leakage.
- Use an appropriate USB power supply.
- Disconnect electrical power before modifying wiring.
- Do not pull or disconnect jumper wires during operation.
- Avoid operating the prototype in exposed outdoor conditions.

The current prototype is not certified as waterproof
or suitable for permanent outdoor installation.

---

## 6. Preparing the System

### 6.1 Hardware Preparation

1. Place the prototype on a stable surface.
2. Ensure that the water container is properly positioned.
3. Check the ultrasonic sensor mounting.
4. Check the water flow sensor and hose connections.
5. Ensure that the water pathway is unobstructed.
6. Confirm that electronic components are protected
   from possible water leakage.

### 6.2 Powering the System

1. Connect the USB cable to the ESP32.
2. Connect the USB cable to the power adapter.
3. Plug the adapter into an appropriate electrical outlet.
4. Allow the ESP32 to initialize.
5. Wait for the device to establish network connectivity.

The development laptop is not required during
normal prototype monitoring.

---

## 7. Connecting the System to Wi-Fi

### 7.1 Previously Configured Network

The ESP32 attempts to connect to a previously
configured wireless network during startup.

If the network is available, the device can
proceed with cloud communication.

### 7.2 Configuring a New Network

When network configuration is required:

1. Open the Wi-Fi settings of a smartphone or computer.
2. Locate the AgriMonitor-Setup wireless network.
3. Connect using the authorized configuration password.
4. Open the WiFiManager configuration portal.
5. Select an available 2.4 GHz Wi-Fi network.
6. Enter the correct network password.
7. Save the network configuration.
8. Allow the ESP32 to establish connectivity.

Contact the system administrator if the configuration
password or network setup information is unavailable.

Complete configuration portal behavior under all
network conditions has not been independently verified.

---

## 8. Accessing the Web Application

### 8.1 Application Address

The AgriMonitor web application is available at:

https://josielderosa-mabini.github.io/agrimonitor/index.html

### 8.2 Access Procedure

1. Connect the user's device to the internet.
2. Open a web browser.
3. Enter the AgriMonitor application address.
4. Complete the authentication process if required.
5. Open the monitoring dashboard.
6. Check the available sensor information.

Only authorized accounts should be used to access
protected monitoring information.

Do not share account passwords with unauthorized users.

---

## 9. Application Navigation

The AgriMonitor web application includes the
following main sections.

| Section | Purpose |
|---|---|
| Dashboard | Displays the main monitoring information |
| Monitoring | Provides sensor monitoring information |
| History | Presents available recent monitoring information |
| Alerts | Displays available warning notifications |
| System | Provides system-related information |

The application also contains account-related
interfaces for login, registration, profile,
and settings.

Complete verification of all account-related
operations and navigation functions remains limited.

---

## 10. Understanding the Dashboard

### 10.1 Water Level

The water level is displayed as a percentage
between 0% and 100%.

| Water Level | General Interpretation |
|---|---|
| 0% | At or below the calibrated empty reference |
| 25% | Approximately one-quarter of the calibrated height range |
| 50% | Approximately half of the calibrated height range |
| 75% | Approximately three-quarters of the calibrated height range |
| 100% | At or above the calibrated full reference |

The displayed percentage represents relative
water height within the calibrated container range.

It does not necessarily represent the exact
percentage of total water volume.

### 10.2 Water Flow Rate

Water flow rate is displayed in liters per minute
(L/min).

A positive flow rate indicates detected water movement.

A reading of 0.00 L/min indicates that no flow
was detected during the measurement interval.

### 10.3 Accumulated Water Volume

Accumulated water volume represents the estimated
amount of water that has passed through the
flow sensor during the current operating session.

The accumulated volume is displayed in liters.

The accumulated volume resets when the ESP32 restarts.

### 10.4 Flow Status

| Status | Meaning |
|---|---|
| FLOWING | Water flow is detected |
| NO FLOW | No water flow is detected |

A NO FLOW status does not automatically indicate
equipment failure.

Water flow may have been intentionally stopped.

### 10.5 Device Connection Status

The connection status helps users determine
whether monitoring information is being updated.

If the device appears disconnected, users should
check the device power supply, network connection,
and available update information.

A disconnected status does not identify the
exact cause of the interruption.

---

## 11. Understanding System Alerts

### 11.1 Low Water Level Warning

The configured low water level warning threshold
is below 25%.

When the water level falls below this threshold,
the web application is intended to display a warning.

A low water level warning was successfully
observed at a recorded water level of 23.75%.

Recommended user actions:

1. Check the actual water level.
2. Determine whether additional water is required.
3. Inspect the water source.
4. Take appropriate manual action.
5. Observe the updated dashboard information.

### 11.2 No-Flow Condition

A flow rate of 0.00 L/min indicates that
no water flow was detected.

Recommended user actions:

1. Determine whether water flow was intentionally stopped.
2. Check the water supply.
3. Inspect the hose for possible restrictions.
4. Check manually operated valves, if applicable.
5. Contact the system administrator if the condition persists.

Complete verification of all no-flow alert
notification behaviors remains unavailable.

### 11.3 Alert Limitations

The system provides web-based monitoring
information and warnings.

It does not automatically activate a water pump
or operate an irrigation valve.

Users remain responsible for irrigation decisions
and corrective actions.

---

## 12. Monitoring Water Conditions

### 12.1 Monitoring Water Level

1. Open the AgriMonitor dashboard.
2. Check the displayed water level percentage.
3. Observe changes when water is added or removed.
4. Check for low water level warnings.
5. Confirm unusual readings through physical inspection.

### 12.2 Monitoring Water Flow

1. Allow water to pass through the flow sensor.
2. Observe the displayed flow rate.
3. Check the current flow status.
4. Observe the accumulated water volume.
5. Stop water flow manually when necessary.
6. Confirm that the flow rate returns to zero.

### 12.3 Monitoring Data Updates

The ESP32 uses a configured one-second
sensor processing interval.

Firebase upload attempts use a configured
five-second interval.

The dashboard displays available database updates.

Actual update timing may vary depending on
network conditions and cloud communication.

These configured intervals do not represent
guaranteed end-to-end response times.

---

## 13. Remote Monitoring

AgriMonitor supports remote monitoring through
Firebase Realtime Database.

To monitor the system remotely:

1. Ensure that the ESP32 is powered on.
2. Ensure that the ESP32 has internet connectivity.
3. Connect the user's device to the internet.
4. Open the AgriMonitor web application.
5. Complete authorized access requirements.
6. Observe the available monitoring information.

Remote monitoring was successfully demonstrated
using separate network connections during
prototype testing.

---

## 14. Viewing Recent Monitoring Information

The History section is intended to present
available recent monitoring information.

Users may refer to this section to observe
recent changes in sensor readings.

The current Firebase implementation maintains
the latest available monitoring record rather
than a permanent archive of every measurement.

The system does not provide:

- Permanent historical sensor storage.
- Guaranteed recovery of missed measurements.
- Permanent accumulated water volume records.
- Automatic retransmission of offline readings.

Complete history chart behavior and retention
across browser sessions remain unverified.

---

## 15. Network Disconnection and Recovery

When monitoring information stops updating:

1. Check the device connection status.
2. Check whether the ESP32 is powered on.
3. Verify the wireless network connection.
4. Check internet availability.
5. Allow the device to reconnect.
6. Observe whether new monitoring information appears.

The database may retain previously uploaded
information during communication interruptions.

Previously uploaded information must not be
treated as a confirmed current measurement.

The dashboard uses a documented stale-data
detection period of approximately 20 seconds.

The exact detection duration was not independently
measured.

Device disconnection and monitoring recovery
without manually refreshing the dashboard were
observed during prototype testing.

---

## 16. Troubleshooting Guide

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Device does not power on | Power supply or USB cable issue | Check the adapter and cable |
| Website does not load | Internet connection issue | Check internet access and application address |
| Unable to access protected information | Authentication issue | Verify authorized account credentials |
| Water level is unavailable | Invalid sensor measurement | Check sensor positioning and contact the administrator |
| Water level is unstable | Water surface movement or sensor positioning | Stabilize the water surface and sensor mounting |
| Flow rate remains zero while water is moving | Sensor or connection issue | Inspect the water pathway and contact the administrator |
| Flow rate is zero while water is stopped | Normal operating condition | No action is required if flow was intentionally stopped |
| Dashboard readings stop updating | Device or network interruption | Check power and connectivity |
| Device appears disconnected | Missing recent database updates | Check the device and network |
| Accumulated volume returns to zero | ESP32 restart | Recognize that volume accumulation is session-based |
| Low water warning appears | Water level below the configured threshold | Inspect the water source and take manual action |
| Water leakage is observed | Loose or damaged hose connection | Stop water flow and disconnect power safely |

Do not modify firmware, electrical connections,
or database security settings without appropriate
technical knowledge.

---

## 17. System Shutdown

To shut down the prototype safely:

1. Stop water flow manually.
2. Check the surrounding area for water leakage.
3. Record any monitoring information needed
   before shutdown.
4. Disconnect the USB power supply safely.
5. Keep the electronic components dry.
6. Store the prototype in a secure location.

The accumulated water volume resets when
the ESP32 is restarted.

Previously uploaded Firebase information may
remain available after shutdown.

---

## 18. Routine Maintenance

Users should regularly:

- Inspect the water container.
- Check hose connections.
- Keep electronic components dry.
- Check sensor positioning.
- Inspect the power cable and adapter.
- Observe unusual monitoring readings.
- Report recurring connection problems.
- Protect account credentials.

Sensor recalibration and firmware maintenance
should be performed by an authorized technical
operator.

---

## 19. User Privacy and Security

Users must observe the following practices:

- Use authorized application accounts.
- Keep passwords confidential.
- Avoid sharing device configuration credentials.
- Do not publish private network information.
- Use trusted internet connections when possible.
- Report suspected unauthorized access.
- Avoid exposing local device endpoints to the public internet.

The system uses Firebase Authentication and
database access controls.

Normal authenticated communication was demonstrated.

Comprehensive security verification remains incomplete.

---

## 20. System Limitations

Users should understand the following limitations:

- The prototype monitors one water level point.
- The prototype monitors one water flow point.
- Cloud monitoring requires internet connectivity.
- Continuous electrical power is required.
- The system does not include battery backup.
- Sensor measurements depend on installation
  and calibration conditions.
- Accumulated water volume resets after device restart.
- Permanent historical storage is not implemented.
- Independent water level percentage accuracy
  has not been established.
- Independent flow rate accuracy has not been established.
- Long-duration reliability remains unverified.
- Automatic water pump control is not implemented.
- Automatic irrigation valve control is not implemented.
- Permanent agricultural field deployment
  has not been established.

Users should physically verify unusual or
unexpected readings before making important
irrigation decisions.

---

## 21. Frequently Asked Questions

### Can I monitor the system using my smartphone?

Yes. The web application can be accessed using
a compatible smartphone browser with internet
connectivity.

### Does the ESP32 need to remain connected to a laptop?

No. The final prototype uses an independent
USB power adapter.

### Do the ESP32 and my smartphone need the same Wi-Fi?

No. Cloud-based monitoring supports access
through separate internet-connected networks.

### Does AgriMonitor automatically refill the water container?

No. The current prototype provides monitoring
and web-based warnings only.

### Does a zero flow rate mean the sensor is broken?

Not necessarily. A zero flow rate may indicate
that water flow has been intentionally stopped.

### What happens when the internet connection is lost?

Cloud updates may become unavailable until
connectivity is restored.

Previously uploaded information may remain visible.

### Does the system permanently save every reading?

No. The current implementation maintains the
latest available Firebase monitoring record.

### What happens to accumulated water volume after restart?

The accumulated water volume resets when
the ESP32 restarts.

### Can the prototype be permanently installed outdoors?

Permanent outdoor agricultural deployment
has not been validated.

Additional environmental protection and
technical testing are required.

---

## 22. Recorded Operational Verification

| User Operation | Verification Status |
|---|---|
| Accessing the web application | PASS |
| Viewing water level information | PASS |
| Viewing water flow information | PASS |
| Viewing accumulated water volume | PASS |
| Observing no-flow status | PASS |
| Receiving a low water level warning | PASS |
| Accessing the dashboard remotely | PASS |
| Basic smartphone access | PASS |
| Observing device disconnection | PASS |
| Observing monitoring recovery | PASS |
| Independent USB power operation | PASS |
| Complete application navigation | PARTIALLY VERIFIED |
| Complete account management operations | NOT VERIFIED |
| Complete history functionality | NOT VERIFIED |
| Complete Wi-Fi configuration portal operation | NOT VERIFIED |
| Formal stakeholder usability evaluation | NOT VERIFIED |

These classifications summarize existing
prototype testing records.

They do not represent additional independent
experiments or formal user acceptance results.

Overall User Operation Verification:

PARTIALLY VERIFIED

---

## 23. Technical Support

For technical concerns, users should contact
the authorized AgriMonitor project developers
or designated system administrator.

When reporting a problem, provide:

- Description of the problem.
- Date and approximate time of occurrence.
- Device connection status.
- Observed sensor readings.
- Available screenshots.
- Relevant operating conditions.

Do not include passwords, authentication tokens,
or confidential network credentials.

---

## 24. Related Documentation

### Project Documentation

- [Project Overview](../01-project-documentation/project-overview.md)
- [Project Objectives](../01-project-documentation/project-objectives.md)
- [Scope and Limitations](../01-project-documentation/scope-and-limitations.md)

### Hardware Documentation

- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)

### Technical Implementation

- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)

### Testing and Evaluation

- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

---

## 25. Conclusion

AgriMonitor provides a web-based monitoring
solution for observing irrigation water level,
water flow rate, accumulated water volume,
and available warning notifications.

The system supports local sensor processing,
wireless communication, cloud-based monitoring,
and remote access through compatible devices.

The current prototype is intended to assist
users in monitoring water conditions and
making informed manual irrigation decisions.

Proper operation, routine maintenance,
physical verification of unusual readings,
and responsible handling of the prototype
are necessary for effective monitoring.

Further usability evaluation, technical testing,
and agricultural field validation are recommended
before permanent agricultural deployment.
