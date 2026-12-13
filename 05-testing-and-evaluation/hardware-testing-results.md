# Hardware Testing Results

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

Hardware testing was conducted to evaluate
the functionality of the physical components
used in the AgriMonitor prototype.

The testing activities focused on sensor
operation, electrical connections, ESP32
processing, calibration, power supply,
and hardware integration.

This document presents recorded observations,
identified hardware issues, corrective actions,
and available functional testing results.

Functional testing results are distinguished
from independent measurement accuracy results.

---

## 2. Hardware Testing Objectives

The hardware testing activities aim to:

- Verify ESP32 microcontroller operation.
- Verify firmware compilation and uploading.
- Evaluate sensor functionality.
- Verify electrical connections.
- Establish appropriate signal voltage levels.
- Evaluate water level measurement behavior.
- Evaluate water flow measurement behavior.
- Verify sensor calibration parameters.
- Evaluate independent power operation.
- Identify hardware issues and limitations.
- Verify hardware and firmware integration.

---

## 3. Testing Environment

Hardware development and testing were
conducted using a controlled prototype
setup in Daet, Camarines Norte.

| Testing Resource | Description |
|---|---|
| Microcontroller | ESP32 development board |
| Water Level Sensor | HC-SR04 ultrasonic sensor |
| Water Flow Sensor | YF-S201 |
| Logic Level Converter | Four-channel HV/LV converter |
| Breadboard | One breadboard in the final prototype |
| Power Supply | 5V USB power adapter |
| Water Container | Prototype water storage container |
| Hose | PVC transparent hose |
| Measuring Equipment | Multimeter, ruler, measuring container, and timer |
| Development Software | Arduino IDE |
| Monitoring Tool | Arduino Serial Monitor |
| Serial Baud Rate | 115200 |
| Cloud Monitoring | Firebase Realtime Database |
| Web Monitoring | AgriMonitor web application |

The testing environment represents
controlled prototype conditions rather
than an operational agricultural field.

---

## 4. Hardware Development and Testing Stages

Hardware testing was conducted through
several development stages.

### Stage 1: ESP32 Preparation

- Installation of ESP32 board support.
- Verification of Arduino IDE configuration.
- Initial firmware compilation.
- Firmware uploading.
- Serial communication verification.

### Stage 2: Initial Sensor Testing

- Analog water level sensor testing.
- Water flow sensor testing.
- Electrical connection verification.
- Sensor signal observation.

### Stage 3: Hardware Improvements

- Improvement of jumper wire connections.
- Integration of the logic level converter.
- Adoption of the HC-SR04 ultrasonic sensor.
- Finalization of GPIO assignments.

### Stage 4: Sensor Calibration

- Establishment of ultrasonic reference distances.
- Water flow calibration using reference volumes.
- Integration of calibration parameters.

### Stage 5: Integrated Hardware Operation

- Connection of sensors to the ESP32.
- Wireless network communication.
- Firebase data transmission.
- Web dashboard monitoring.
- Independent USB power operation.

These stages summarize the major development
activities rather than an exact dated activity log.

---

## 5. ESP32 Microcontroller Testing

### 5.1 Testing Purpose

To verify that the ESP32 can execute
the firmware, process sensor information,
and communicate with monitoring services.

### 5.2 Testing Procedure

1. Connect the ESP32 to the development computer.
2. Open Arduino IDE.
3. Select the appropriate ESP32 board.
4. Select the available communication port.
5. Compile the firmware.
6. Upload the firmware.
7. Open the Serial Monitor.
8. Set the baud rate to 115200.
9. Observe device initialization and sensor output.

### 5.3 Recorded Results

| Test | Observed Result | Status |
|---|---|---|
| ESP32 power operation | Device powered on | PASS |
| Firmware compilation | Firmware compiled successfully | PASS |
| Firmware uploading | Firmware uploaded successfully | PASS |
| Serial communication | Readable serial output was displayed | PASS |
| Sensor data processing | Distance and flow measurements were processed | PASS |
| Wireless communication | ESP32 established Wi-Fi connectivity | PASS |

The recorded results demonstrate
functional ESP32 operation during
prototype development.

---

## 6. Firmware Compilation Results

The secure firmware compilation record
reported the following resource usage:

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| Program Storage | 1,174,790 bytes | 1,310,720 bytes | 89.6% |
| Dynamic Memory | 52,156 bytes | 327,680 bytes | 15.9% |

The firmware compiled within the
available program storage and
dynamic memory limits.

The relatively high program storage
utilization should be considered
when adding future firmware features.

These values correspond to a recorded
secure firmware compilation and may
change when the firmware is modified.

The compilation memory figures do not
represent measured peak runtime memory usage.

---

## 7. Electrical Connection Testing

### 7.1 Testing Purpose

To verify the electrical connections
required for sensor and ESP32 operation.

### 7.2 Testing Activities

- Verification of ground connections.
- Inspection of jumper wire connections.
- Verification of ESP32 supply voltage.
- Continuity checking.
- Inspection of sensor signal connections.
- Verification of logic level converter references.

### 7.3 Recorded Observations

| Test | Observation |
|---|---|
| ESP32 3.3V output | Approximately 3.3V was observed using a multimeter |
| Ground connections | Common ground connections were checked |
| Jumper wire connections | Connection issues were identified and improved |
| Continuity testing | Conducted during hardware troubleshooting |
| Logic level converter | Integrated into the sensor signal connections |
| Sensor signal operation | Water flow pulses were successfully detected after connection improvements |

The available records demonstrate
electrical troubleshooting and functional
signal detection.

Complete voltage waveform measurements
and detailed electrical test records
were not available for every connection.

---

## 8. Initial Analog Water Level Sensor Testing

### 8.1 Testing Purpose

The analog water level sensor was
evaluated during the initial hardware
development stage.

The purpose was to determine whether
the sensor could detect changes in
water immersion.

### 8.2 Initial Configuration

| Parameter | Configuration |
|---|---|
| Sensor Type | Analog water level sensor |
| ESP32 Input | GPIO34 |
| Supply Voltage | 3.3V |
| Output Type | Analog signal |

### 8.3 Recorded Sensor Readings

The following values were observed
during initial sensor testing.

| Testing Condition | Recorded ADC Readings |
|---|---|
| Sensor immersed in water | 1796, 1721, 1646, 1613, 1584 |
| Water level reduced | 1175, 1116, 1109, 1104, 1104 |
| Water added again | 1492, 1475, 1469, 1473, 1492 |
| Sensor completely dry | 0 |

### 8.4 Testing Observations

The analog sensor readings changed
according to the sensor's immersion
condition.

Higher readings were observed when
the sensor was exposed to more water.

Lower readings were observed when
the water immersion was reduced.

A zero reading was observed when
the sensor was completely removed
from the water.

### 8.5 Development Outcome

The analog sensor demonstrated
functional response to water exposure.

However, the final prototype adopted
the HC-SR04 ultrasonic sensor to
provide a non-contact, distance-based
water level measurement approach.

The analog sensor is documented as
part of the initial development process
and is not included in the final
operational hardware configuration.

---

## 9. HC-SR04 Ultrasonic Sensor Testing

### 9.1 Testing Purpose

To verify the ability of the ultrasonic
sensor to detect the distance between
the sensor and water surface.

### 9.2 Final Configuration

| Parameter | Configuration |
|---|---|
| Sensor | HC-SR04 |
| Trigger Pin | GPIO25 |
| Echo Pin | GPIO26 |
| Signal Protection | Appropriate voltage conversion |
| Measurement Method | Ultrasonic distance measurement |
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Range | 16.26 cm |

### 9.3 Testing Procedure

1. Position the ultrasonic sensor above
   the water container.
2. Establish the required sensor connections.
3. Power on the ESP32.
4. Open the Serial Monitor.
5. Observe the measured distance.
6. Add water to the container.
7. Observe the change in distance.
8. Remove water from the container.
9. Observe the corresponding change.
10. Verify the calculated water level percentage.
11. Compare the available readings with
    the monitoring interface.

### 9.4 Recorded Functional Observations

| Testing Condition | Recorded Observation |
|---|---|
| Different water levels | Water level readings changed |
| Dashboard observation 1 | 25.75% water level |
| Dashboard observation 2 | 71.21% water level |
| Recorded startup distance | 20.55 cm |
| Recorded startup water level | 9.93% |
| Configured low-water threshold | Below 25% |
| Recorded low-water condition | 23.75% |
| Low-water warning | Warning popup successfully displayed |

### 9.5 Functional Testing Result

Status: PASS

The ultrasonic sensor demonstrated
functional distance measurement and
water level monitoring.

The recorded dashboard values
demonstrate that the system responded
to changing water levels.

These observations do not independently
establish measurement accuracy.

Detailed reference-distance comparisons
are documented separately in the
sensor accuracy testing records.

---

## 10. Ultrasonic Sensor Calibration

The ultrasonic sensor uses the following
reference distances:

| Calibration Parameter | Value |
|---|---:|
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Range | 16.26 cm |

### Calibrated Distance Range

```text
Range = Empty Distance - Full Distance

Range = 22.16 - 5.90

Range = 16.26 cm
```

### Water Level Calculation

```text
WL = ((22.16 - d) / 16.26) × 100
```

Where:

- WL = Calculated water level (%)
- d = Measured distance (cm)
- 22.16 = Empty reference distance (cm)
- 5.90 = Full reference distance (cm)
- 16.26 = Calibrated distance span (cm)

For valid distance measurements, the
calculated water level is constrained
to a range of 0% to 100%.

The calculated percentage represents
the calibrated water height range
rather than a direct measurement
of the container's total water volume.

Detailed distance comparison results
are documented in
[sensor-accuracy-testing.md](sensor-accuracy-testing.md).

---

## 11. YF-S201 Water Flow Sensor Testing

### 11.1 Testing Purpose

To verify the ability of the water
flow sensor to detect water movement
and generate measurable electrical pulses.

### 11.2 Final Configuration

| Parameter | Configuration |
|---|---|
| Sensor | YF-S201 |
| Sensor Type | Hall-effect water flow sensor |
| Power Supply | 5V |
| Signal Pin | GPIO27 |
| Signal Protection | Logic level converter |
| Calibration Factor | 7.7167 |
| Pulses per Liter | 463.0 |

### 11.3 Testing Procedure

1. Connect the water flow sensor to
   the monitored water outlet.
2. Verify the direction of water flow.
3. Establish the sensor power and
   signal connections.
4. Power on the ESP32.
5. Open the Serial Monitor.
6. Allow water to pass through the sensor.
7. Observe the detected pulse count.
8. Observe the calculated flow rate.
9. Observe the accumulated water volume.
10. Stop the water flow.
11. Verify the zero-flow condition.

### 11.4 Initial Testing Observations

During initial development, the sensor
reported zero flow despite water
passing through the monitored outlet.

Electrical connections, power supply,
ground connections, and the sensor
signal path were reviewed.

After connection improvements and
logic level converter integration,
the ESP32 successfully detected
water flow pulses.

### 11.5 Functional Testing Result

Status: PASS

The YF-S201 demonstrated functional
pulse detection and water flow
measurement during controlled testing.

---

## 12. Water Flow Sensor Calibration Results

Three calibration trials were conducted
using a nominal reference water
volume of one liter per trial.

### 12.1 Recorded Calibration Data

| Trial | Reference Volume (L) | Duration (s) | Total Pulses | Pulses per Liter | Reference Flow Rate (L/min) |
|---|---:|---:|---:|---:|---:|
| 1 | 1.00 | 59.22 | 454 | 454 | 1.01 |
| 2 | 1.00 | 38.97 | 470 | 470 | 1.54 |
| 3 | 1.00 | 47.22 | 465 | 465 | 1.27 |
| Mean | 1.00 | 48.47 | 463 | 463 | 1.27 |

The mean reference flow rate is
the arithmetic mean of the three
individual trial flow rates.

### 12.2 Pulses per Liter Calculation

```text
PPL = (454 + 470 + 465) / 3

PPL = 463 pulses/L
```

Where:

- PPL = Mean pulses per liter
- 454, 470, and 465 = Recorded pulse counts
- 3 = Number of calibration trials

### 12.3 Calibration Factor Calculation

```text
K = PPL / 60

K = 463 / 60

K = 7.7167 Hz per (L/min)
```

Where:

- K = Flow sensor calibration factor
- PPL = Mean pulses per liter
- 60 = Number of seconds per minute

### 12.4 Calibration Outcome

The recorded calibration trials
were used to establish the following
firmware parameters:

- Calibration Factor: 7.7167
- Pulses per Liter: 463.0

The calibration trials demonstrate
the establishment of sensor
conversion parameters.

They must not be treated as
independent post-calibration
accuracy validation trials.

---

## 13. Recorded Water Flow Measurements

The following measurements were
recorded during prototype operation.

| Reading | Flow Rate (L/min) | Accumulated Water (L) |
|---|---:|---:|
| 1 | 2.59 | 0.143 |
| 2 | 2.46 | 0.352 |
| 3 | 2.46 | 0.564 |
| 4 | 2.59 | 0.778 |
| 5 | 2.59 | 0.989 |
| 6 | 2.46 | 1.197 |
| 7 | 2.46 | 1.400 |
| 8 | 2.46 | 1.598 |

### 13.1 Flow Rate Summary

| Measurement | Recorded Value |
|---|---:|
| Number of Readings | 8 |
| Minimum Flow Rate | 2.46 L/min |
| Maximum Flow Rate | 2.59 L/min |
| Mean Flow Rate | 2.51 L/min |
| Flow Rate Range | 0.13 L/min |
| Initial Recorded Accumulated Water | 0.143 L |
| Final Recorded Accumulated Water | 1.598 L |

### 13.2 Mean Flow Rate Calculation

```text
Mean = Sum of Flow Rate Readings / Number of Readings

Mean = (2.59 + 2.46 + 2.46 + 2.59
      + 2.59 + 2.46 + 2.46 + 2.46) / 8

Mean = 20.07 / 8

Mean = 2.50875 L/min

Rounded Mean = 2.51 L/min
```

The calculated mean represents the
average of the eight recorded
flow rate measurements.

It does not represent an independently
verified reference flow rate.

### 13.3 Testing Interpretation

The recorded measurements demonstrate
that the water flow sensor detected
water movement and that the accumulated
water volume increased during operation.

The flow readings remained within
a range of 2.46 to 2.59 L/min
during the recorded observation.

The readings demonstrate functional
response and short-term consistency.

They do not establish absolute
measurement accuracy because an
independent reference flow rate
was not recorded for this series.

---

## 14. No-Flow Condition Testing

### 14.1 Testing Purpose

To verify the system response when
water movement through the monitored
outlet is stopped.

### 14.2 Testing Procedure

1. Allow water to pass through
   the water flow sensor.
2. Observe the detected flow rate.
3. Close the manual water outlet.
4. Wait for the next sensor update.
5. Observe the calculated flow rate.
6. Observe the accumulated water volume.
7. Verify the reported flow status.

### 14.3 Recorded Results

| Measurement | Observed Result |
|---|---|
| Flow Rate | 0.00 L/min |
| Flow Status | NO FLOW |
| Accumulated Water Volume | 1.758 L |
| Accumulated Volume Behavior | Remained stable after flow stopped |

### 14.4 Functional Testing Result

Status: PASS

The system detected the absence
of measurable water flow and
reported the corresponding
NO FLOW status.

The accumulated water volume
remained stable during the
recorded no-flow condition.

A no-flow condition does not
necessarily indicate equipment
failure because the water outlet
may be intentionally closed.

---

## 15. Logic Level Converter Testing

### 15.1 Testing Purpose

To establish appropriate signal
voltage compatibility between
the connected sensors and ESP32.

### 15.2 Configuration

| Connection | Configuration |
|---|---|
| High-Voltage Reference | 5V |
| Low-Voltage Reference | 3.3V |
| Ground | Common GND |
| Sensor Signal Input | High-voltage side |
| ESP32 Signal Input | Low-voltage side |

### 15.3 Testing Observations

The logic level converter was
integrated during hardware
development to support appropriate
sensor signal interfacing.

Successful water flow pulse
detection was observed after
the electrical connection
improvements.

The final firmware uses GPIO26
for the ultrasonic echo input
and GPIO27 for the water flow input.

### 15.4 Testing Status

Status: PARTIALLY VERIFIED

Functional sensor signal detection
was successfully demonstrated after
electrical connection improvements
and logic level converter integration.

However, complete input and output
voltage measurements and signal
waveform verification were not
documented.

The exact physical converter channel
assignments and ultrasonic echo
conditioning connections require
additional verification against
the final hardware assembly.

Successful functional operation
does not independently establish
complete electrical verification.

---

## 16. Independent Power Supply Testing

### 16.1 Testing Purpose

To verify whether the AgriMonitor
prototype can operate without
remaining connected to a laptop.

### 16.2 Power Supply Configuration

| Parameter | Recorded Information |
|---|---|
| Power Supply Type | USB charger |
| Rated Output Voltage | 5V |
| Rated Output Current | 2.4A |
| Connection | ESP32 USB port |

The current rating represents
the charger's supply capacity
rather than measured ESP32
current consumption.

### 16.3 Testing Procedure

1. Prepare the integrated prototype.
2. Connect the ESP32 to the USB charger.
3. Establish wireless connectivity.
4. Verify Firebase data transmission.
5. Open the AgriMonitor web application.
6. Verify available monitoring information
   without relying on the laptop for power.

### 16.4 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| ESP32 powered using USB charger | Device remained operational |
| Development laptop turned off | Remote monitoring continued |
| Firebase communication | Monitoring uploads remained available |
| Web application monitoring | Monitoring information remained accessible |

### 16.5 Functional Testing Result

Status: PASS

The prototype demonstrated
independent operation using
a USB power adapter.

The ESP32 did not require
continuous laptop connection
for normal monitoring operation.

Actual electrical power consumption
and long-duration power stability
were not formally measured.

---

## 17. Integrated Hardware Startup Test

### 17.1 Recorded Test Date

November 26, 2026

### 17.2 Recorded Serial Monitor Output

```text
WiFi Connected Successfully!
Synchronizing time...
Time synchronized!
TLS certificate verification enabled.
Firebase Event: ready
Firebase Connected Successfully!
Distance: 20.55 cm
Water Level: 9.93 %
Pulse Count: 0 | Flow Rate: 0.00 L/min
Sensor data uploaded to Firebase!
```

### 17.3 Recorded Observations

The startup record demonstrates:

- Successful wireless connectivity.
- Successful network time synchronization.
- TLS certificate verification configuration.
- Firebase readiness.
- Ultrasonic distance processing.
- Water level percentage calculation.
- Zero-flow detection.
- Successful sensor data transmission.

### 17.4 Functional Testing Result

Status: PASS

The recorded startup demonstrates
normal integrated operation of
the secure firmware and connected
monitoring components.

Negative certificate testing and
formal security validation were
not established by this startup record.

---

## 18. Hardware Testing Results Summary

| Test ID | Test Description | Recorded Result | Status |
|---|---|---|---|
| HW-01 | ESP32 power verification | Device successfully powered on | PASS |
| HW-02 | Firmware compilation | Compilation completed successfully | PASS |
| HW-03 | Firmware uploading | Firmware uploaded successfully | PASS |
| HW-04 | Serial communication | Readable sensor and system output displayed | PASS |
| HW-05 | Ultrasonic sensor operation | Distance and water level readings obtained | PASS |
| HW-06 | Water flow sensor operation | Flow pulses and calculated readings obtained | PASS |
| HW-07 | Logic level converter verification | Functional signal detection demonstrated; complete electrical verification unavailable | PARTIALLY VERIFIED |
| HW-08 | Electrical connection verification | Functional connections established; final inspection record incomplete | PARTIALLY VERIFIED |
| HW-09 | Independent power operation | Monitoring continued using USB charger | PASS |
| HW-10 | Hose and fitting inspection | Formal leakage inspection not documented | NOT VERIFIED |

### 18.1 Testing Status Summary

| Status | Number of Test Cases |
|---|---:|
| Total Listed Hardware Test Cases | 10 |
| PASS | 7 |
| PARTIALLY VERIFIED | 2 |
| NOT VERIFIED | 1 |
| Recorded Final FAIL | 0 |

The summary distinguishes demonstrated
hardware functionality from activities
requiring additional verification.

Earlier development failures are
documented in the issue records.

Unverified test cases do not
necessarily indicate hardware failure.

The absence of recorded final
failures does not establish that
the prototype is free from defects.

No overall hardware accuracy
or reliability percentage is
derived from this table.

---

## 19. Identified Hardware Issues and Resolutions

| Identified Issue | Corrective Action | Observed Outcome |
|---|---|---|
| Limited breadboard connection space | Improved circuit arrangement | Required connections became accessible |
| Loose jumper wire connections | Used compatible jumper wires | Improved physical connectivity |
| Initial zero-flow readings | Checked power, ground, and signal connections | Water flow pulses were detected |
| Sensor voltage compatibility concerns | Integrated logic level converter | Functional signal detection was established |
| Flow measurement variation | Conducted three calibration trials | Calibration parameters were established |
| Initial analog water level sensing limitations | Adopted HC-SR04 ultrasonic sensor | Non-contact distance measurement implemented |
| ESP32 communication port issue | Reconnected device and selected available port | Firmware uploading resumed |
| Dependence on laptop power | Used USB power adapter | Independent monitoring operation observed |

These issues represent development
and troubleshooting activities
encountered during prototype construction.

---

## 20. Hardware Testing Evidence

The following evidence supports
the recorded hardware development
and testing activities:

| Evidence | Description |
|---|---|
| ESP32 Compilation Record | Firmware storage and memory utilization |
| Firmware Upload Record | Successful microcontroller programming |
| Serial Monitor Record | Sensor measurements and startup messages |
| Analog Sensor Test Record | Initial immersion-based sensor readings |
| Ultrasonic Sensor Record | Distance and water level measurements |
| Flow Calibration Record | Three one-liter calibration trials |
| Flow Monitoring Record | Eight recorded flow measurements |
| No-Flow Record | Zero flow and stable accumulated volume |
| Dashboard Record | Recorded water level values and alerts |
| Independent Power Record | USB charger operation without laptop power |
| Prototype Photographs | Physical hardware configuration |

Available original screenshots,
photographs, and measurement
records should be uploaded to
the testing-evidence directory.

Evidence filenames and references
must correspond to the actual
testing records.

---

## 21. Hardware Testing Limitations

The hardware testing activities
have the following limitations:

- Testing was conducted using
  a controlled small-scale prototype.
- Actual agricultural field conditions
  were not comprehensively evaluated.
- Complete electrical waveform
  measurements were not recorded.
- Independent device power consumption
  was not formally measured.
- Long-duration hardware reliability
  was not formally established.
- Weatherproof operation was not tested.
- Water flow calibration results
  do not establish independent accuracy.
- Ultrasonic readings may be affected
  by water movement and sensor alignment.
- Flow readings may be affected
  by pressure and installation conditions.
- Formal leakage inspection records
  remain incomplete.
- The prototype does not include
  automatic water pump or valve control.

---

## 22. Recommended Additional Hardware Testing

The following activities are
recommended for further evaluation:

- Independent water level accuracy testing.
- Independent post-calibration flow testing.
- Repeated measurement testing.
- Final electrical connection inspection.
- Logic level converter voltage verification.
- Hose and fitting leakage inspection.
- Continuous operation testing.
- Device current consumption measurement.
- Power interruption and recovery testing.
- Long-term sensor stability evaluation.
- Protective enclosure evaluation.
- Agricultural field testing.

These activities should be
documented using actual measurements
and supporting evidence.

---

## 23. Related Documentation

- [System Testing Plan](system-testing-plan.md)
- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Bill of Materials](../03-hardware-documentation/bill-of-materials.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Microcontroller Documentation](../03-hardware-documentation/microcontroller-documentation.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Sensor Accuracy Testing](sensor-accuracy-testing.md)
- [Software Testing Results](software-testing-results.md)
- [Integration Testing Results](integration-testing-results.md)
- [Connectivity and Reliability Testing](connectivity-and-reliability-testing.md)


---

## 24. Source Records

The hardware testing results were
compiled from the project's existing
development and implementation records.

The primary documentary sources include:

- AgriMonitor Implementation Documentation,
  Section B: Hardware and Device Documentation.

- AgriMonitor Implementation Documentation,
  Section C: Actual System Testing Records.

- AgriMonitor Final Implementation Report,
  Section C: Actual System Testing Records.

- Recorded Arduino Serial Monitor observations.

- Recorded water flow sensor calibration trials.

- Initial hardware development and
  electrical troubleshooting records.

Original supporting evidence should
be retained with the project documentation.

---

## 25. Conclusion

The hardware testing activities
demonstrated the functional operation
of the ESP32 microcontroller,
HC-SR04 ultrasonic sensor,
YF-S201 water flow sensor,
and integrated monitoring prototype.

The recorded measurements demonstrate
water level response, water flow
detection, accumulated water volume
monitoring, and independent
USB-powered operation.

The water flow calibration trials
established a mean calibration
value of 463 pulses per liter
and a frequency conversion factor
of 7.7167.

Hardware development issues were
identified and addressed through
electrical connection improvements,
sensor calibration, and hardware
configuration changes.

The available results support
the functional feasibility of
the AgriMonitor prototype.

Additional measurement accuracy,
electrical verification, reliability,
and field-based testing are necessary
to establish comprehensive system
performance.
