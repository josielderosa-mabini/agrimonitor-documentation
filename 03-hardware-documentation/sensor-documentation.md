# Sensor Documentation

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

AgriMonitor uses two sensors to monitor the
water level and water flow of a selected
irrigation water source.

The sensors provide measurement data to the
ESP32 microcontroller for processing and
transmission to the Firebase Realtime Database.

The processed readings are displayed through
the AgriMonitor web-based dashboard.

---

## 2. Sensor Overview

| Sensor | Model | Function | Quantity |
|---|---|---|---:|
| Ultrasonic Sensor | HC-SR04 | Water level measurement | 1 |
| Water Flow Sensor | YF-S201 | Water flow and volume measurement | 1 |

Both sensors are connected to the ESP32
microcontroller and operate as part of
the integrated monitoring system.

---

## 3. HC-SR04 Ultrasonic Sensor

### 3.1 Description

The HC-SR04 is a non-contact ultrasonic distance
sensor used to determine the distance between
the sensor and the water surface.

It is installed above the water container
to monitor changes in water level without
direct contact with the water.

### 3.2 Technical Specifications

| Specification | Description |
|---|---|
| Model | HC-SR04 |
| Operating Voltage | 5V DC |
| Typical Operating Current | 15 mA |
| Ultrasonic Frequency | 40 kHz |
| Typical Measuring Range | 2-400 cm |
| Typical Measuring Angle | 15 degrees |
| Output Signal | Digital echo pulse |
| Measurement Method | Ultrasonic time of flight |
| Application | Water level monitoring |

The listed specifications represent typical
HC-SR04 module characteristics.

### 3.3 Pin Configuration

| Sensor Pin | Connection | Function |
|---|---|---|
| VCC | 5V supply | Power input |
| TRIG | ESP32 GPIO25 | Trigger signal |
| ECHO | ESP32 GPIO26 through logic level converter | Echo signal |
| GND | Common GND | Ground connection |

The logic level converter reduces the echo
signal voltage to a level suitable for the
ESP32 input.

### 3.4 Operating Principle

The ultrasonic sensor operates through
the following process:

1. The ESP32 sends a trigger signal to
   the ultrasonic sensor.
2. The sensor emits an ultrasonic sound wave.
3. The sound wave travels toward the water surface.
4. The sound wave reflects from the water surface.
5. The sensor receives the reflected signal.
6. The ESP32 measures the echo duration.
7. The measured duration is converted into distance.
8. The distance is converted into a water
   level percentage.

### 3.5 Distance Measurement Formula

The ultrasonic distance is calculated
using the measured echo duration.

```text
d = (t x 0.0343) / 2
```

Where:

- d = Measured distance in centimeters.
- t = Echo duration in microseconds.
- 0.0343 = Approximate speed of sound
  in centimeters per microsecond.

Division by two accounts for
the round-trip travel of the
ultrasonic sound wave.

The firmware uses a configured
echo measurement timeout of
30,000 microseconds.

The accepted ultrasonic distance
range is 2 cm to 400 cm.

Actual measurement performance
may be affected by temperature,
sensor positioning, surface
movement, and environmental
conditions.

---

### 3.6 Water Level Calibration

The following calibration parameters
are configured in the AgriMonitor
firmware:

| Calibration Parameter | Value |
|---|---:|
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |

The calibrated distance span
is calculated as follows:

```text
DS = DE - DF

DS = 22.16 - 5.90

DS = 16.26 cm
```

Where:

- DS = Calibrated distance span.
- DE = Empty reference distance.
- DF = Full reference distance.

These parameters represent
the configured reference
distances of the prototype
water container.

The calibrated distance span
does not necessarily represent
the complete physical height
of the container.

The calibration parameters
must be reviewed whenever
the sensor position or
container configuration changes.

Detailed raw measurements used
to establish the original
ultrasonic reference distances
are unavailable.

Subsequent ultrasonic distance
comparison results are documented
in the Sensor Accuracy Testing
document.

---

### 3.7 Water Level Percentage Formula

The ESP32 calculates the relative
water level using the configured
reference distances.

```text
WL = ((DE - d) / (DE - DF)) x 100
```

Where:

- WL = Calculated water level percentage.
- DE = Empty reference distance.
- DF = Full reference distance.
- d = Measured ultrasonic distance.

Using the configured calibration
parameters:

```text
WL = ((22.16 - d) / 16.26) x 100
```

Valid calculated values are
limited to the range of
0% to 100%.

#### Illustrative Water Level Values

| Reference Distance | Calculated Water Level |
|---|---:|
| 22.160 cm | 0% |
| 18.095 cm | 25% |
| 14.030 cm | 50% |
| 9.965 cm | 75% |
| 5.900 cm | 100% |

The values in the table
represent theoretical calculations
based on the configured
reference distances.

They do not represent additional
physical testing trials.

The calculated percentage
represents relative water height
within the calibrated range.

It does not necessarily
represent the percentage
of total water volume
in the container.

Independent water level percentage
accuracy has not been established.

---

### 3.8 Invalid Measurements

Ultrasonic measurements may
be considered invalid when:

- No echo signal is received.
- The echo measurement times out.
- The measured distance is below 2 cm.
- The measured distance exceeds 400 cm.

Obstructions, unstable mounting,
and excessive water surface
movement may also produce
incorrect measurements.

An incorrect measurement may
still fall within the accepted
distance range.

Invalid ultrasonic measurements
are represented as unavailable
by the firmware.

The Firebase payload may contain
null distance and water level
values when ultrasonic measurements
are invalid.

Firebase Realtime Database
may remove fields assigned
null values.

Missing or unavailable readings
must not be interpreted as
a valid zero water level.

A valid distance outside the
calibrated container range
may produce a calculated
percentage limited to 0%
or 100%.

Complete end-to-end invalid
measurement handling remains
NOT VERIFIED.

---

### 3.9 Installation Requirements

- Install the sensor above the water surface.
- Position the sensor facing downward.
- Maintain a stable mounting position.
- Avoid obstacles within the measurement area.
- Keep the sensor within its measuring range.
- Protect the electronic components from water.
- Avoid excessive water surface movement.

### 3.10 Sensor Limitations

- The standard HC-SR04 is not waterproof.
- Water surface movement may affect readings.
- Temperature may influence distance measurements.
- Obstructions may cause incorrect reflections.
- Improper positioning may reduce accuracy.
- Calibration depends on the container dimensions.

---

## 4. YF-S201 Water Flow Sensor

### 4.1 Description

The YF-S201 is a Hall-effect water flow sensor
used to measure the rate of water passing
through a connected hose or pipe.

The sensor contains an internal rotor that
rotates when water passes through its body.

The Hall-effect sensing mechanism produces
electrical pulses that are processed by
the ESP32 microcontroller.

### 4.2 Technical Specifications

| Specification | Description |
|---|---|
| Model | YF-S201 |
| Prototype Supply Voltage | 5V DC |
| Sensor Type | Hall-effect flow sensor |
| Typical Flow Range | 1-30 L/min |
| Nominal Connection Size | 1/2 inch |
| Output Signal | Digital pulses |
| Measurement Unit | Liters per minute |
| Application | Water flow monitoring |

The listed specifications represent typical
YF-S201 characteristics. Actual measurement
performance depends on calibration and
installation conditions.

### 4.3 Wire Configuration

| Wire Color | Connection | Function |
|---|---|---|
| Red | 5V supply | Power input |
| Black | Common GND | Ground connection |
| Yellow | ESP32 GPIO27 through logic level converter | Pulse signal |

The signal connection uses voltage conversion
to protect the ESP32 input from incompatible
signal voltage levels.

### 4.4 Operating Principle

The water flow sensor operates through
the following process:

1. Water enters the sensor inlet.
2. Water movement rotates the internal rotor.
3. The Hall-effect sensor generates pulses.
4. The ESP32 detects and counts the pulses.
5. Pulse frequency is calculated.
6. The frequency is converted into flow rate.
7. Accumulated pulses are converted into
   estimated total water volume.
8. The processed readings are transmitted
   to the monitoring platform.

### 4.5 Flow Rate Calibration

#### 4.5.1 Calibration Parameters

| Calibration Parameter | Value |
|---|---:|
| Nominal Calibration Factor | 7.5 Hz per (L/min) |
| Updated Calibration Factor | 7.7167 Hz per (L/min) |
| Calibrated Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Accumulated Volume Unit | L |

The updated calibration parameters
were obtained through three
recorded one-liter calibration
trials.

#### 4.5.2 Recorded Calibration Results

| Trial | Reference Volume | Recorded Pulses | Duration | Reference Flow Rate | Calibration Factor |
|---|---:|---:|---:|---:|---:|
| 1 | 1.000 L | 454 | 59.22 s | 1.01 L/min | 7.5667 |
| 2 | 1.000 L | 470 | 38.97 s | 1.54 L/min | 7.8333 |
| 3 | 1.000 L | 465 | 47.22 s | 1.27 L/min | 7.7500 |
| Average | 1.000 L | 463 | 48.47 s | 1.27 L/min | 7.7167 |

#### 4.5.3 Average Pulses per Liter

```text
PPL = (454 + 470 + 465) / 3

PPL = 463 pulses/L
```

#### 4.5.4 Updated Calibration Factor

```text
K = PPL / 60

K = 463 / 60

K = 7.7167
```

Where:

- PPL = Average pulses per liter.
- K = Flow rate calibration factor.
- 60 = Number of seconds per minute.

#### 4.5.5 Calibration Interpretation

The updated calibration factor
and pulses-per-liter parameter
are incorporated into the
ESP32 firmware.

These parameters are used
to estimate water flow rate
and accumulated water volume.

The calibration trials establish
the configured measurement
parameters for the prototype.

They do not independently
establish flow rate accuracy
across the complete operating
range of the sensor.

Calibration Status: COMPLETED

---

### 4.6 Flow Rate Formula

#### Pulse Frequency Calculation

```text
f = P / t
```

Where:

- f = Pulse frequency in Hz.
- P = Number of detected pulses.
- t = Elapsed measurement time in seconds.

#### Flow Rate Calculation

```text
Q = f / K
```

Using the configured calibration
factor:

```text
Q = f / 7.7167
```

Where:

- Q = Calculated flow rate in L/min.
- f = Pulse frequency in Hz.
- K = Configured calibration factor.

#### Illustrative Calculation

Assume that the sensor produces
35 pulses within one second.

```text
f = 35 / 1

f = 35 Hz

Q = 35 / 7.7167

Q = approximately 4.54 L/min
```

This example illustrates the
calculation method and does
not represent an additional
physical testing result.

Functional flow rate calculation
was demonstrated during prototype
testing.

Independent flow rate accuracy
remains NOT VERIFIED.

---

### 4.7 Total Water Volume Formula

The ESP32 estimates accumulated
water volume using the total
number of detected pulses.

```text
V = PT / PPL
```

Using the configured pulses-per-liter
parameter:

```text
V = PT / 463.0
```

Where:

- V = Estimated accumulated water volume in liters.
- PT = Total accumulated pulse count.
- PPL = Calibrated pulses per liter.

#### Illustrative Calculation

If the accumulated pulse count
is 463:

```text
V = 463 / 463.0

V = 1.00 L
```

This example illustrates the
configured calculation method.

#### Recorded Volume Comparison Results

| Evaluation | Recorded Result |
|---|---:|
| Number of Reference Volume Trials | 5 |
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Total Absolute Volume Difference | 0.276 L |
| Mean Measurement Agreement | 90.86% |
| Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |

The recorded results demonstrate
functional accumulated water
volume measurement.

The accumulated water volume
represents the estimated amount
of water passing through the
sensor during the current
ESP32 operating session.

The accumulated value resets
when the ESP32 restarts.

The volume comparison results
must not be interpreted as
independently established flow
rate accuracy in liters
per minute.

Volume Comparison Status: COMPLETED

---

### 4.8 Flow Status

| Condition | Status |
|---|---|
| Positive detected flow rate | FLOWING |
| Zero detected flow rate | NO FLOW |

A NO FLOW status indicates that no measurable
water flow was detected during the reading period.

It does not automatically indicate a sensor
failure or irrigation system malfunction.

### 4.9 Installation Requirements

- Follow the flow direction arrow on the sensor.
- Use compatible hose fittings.
- Secure all hose connections.
- Prevent water leakage.
- Avoid unnecessary hose restrictions.
- Keep electrical connections dry.
- Maintain a stable power supply.
- Ensure a common ground connection.

### 4.10 Sensor Limitations

- Very low flow rates may not be detected accurately.
- Air bubbles may affect rotor movement.
- Debris may obstruct the internal rotor.
- Water pressure and turbulence may affect readings.
- Incorrect installation may reduce accuracy.
- Measurement performance depends on calibration.

---

## 5. Logic Level Converter

### 5.1 Converter Configuration

A four-channel HV/LV logic
level converter is used
to provide signal voltage
compatibility between the
sensors and ESP32.

| Converter Connection | Voltage or Function |
|---|---|
| HV | 5V reference |
| LV | 3.3V reference |
| GND | Common ground |
| High-Voltage Signal Side | Sensor output signals |
| Low-Voltage Signal Side | ESP32 input signals |

### 5.2 Signal Integration

| Sensor Signal | ESP32 Connection |
|---|---|
| HC-SR04 ECHO | GPIO26 through voltage conversion |
| YF-S201 Pulse Signal | GPIO27 through voltage conversion |

The ultrasonic echo and water
flow pulse signals use separate
conversion channels.

The converter helps prevent
incompatible signal voltage
levels from reaching the
ESP32 input pins.

### 5.3 Verification Status

| Evaluation | Status |
|---|---|
| Converter Integration | PASS |
| Functional Ultrasonic Signal Detection | PASS |
| Functional Flow Pulse Detection | PASS |
| 3.3V Reference Supply Verification | PASS |
| Complete Signal Voltage Verification | NOT VERIFIED |
| Signal Waveform Verification | NOT VERIFIED |

Functional sensor readings were
observed after integrating the
required signal connections.

However, complete electrical
signal characteristics were
not formally measured.

Exact converter channel assignments
and physical breadboard row
positions were not separately
recorded.

Overall Signal Voltage
Compatibility Verification:

PARTIALLY VERIFIED

---

## 6. Integrated Sensor Configuration

| Component | ESP32 Pin | Function |
|---|---|---|
| HC-SR04 TRIG | GPIO25 | Ultrasonic trigger |
| HC-SR04 ECHO | GPIO26 | Echo measurement |
| YF-S201 Signal | GPIO27 | Flow pulse detection |

The sensors are integrated using one breadboard,
jumper wires, a logic level converter, and
a common ground connection.

---

## 7. Sensor Data Processing

The ESP32 performs the following operations:

1. Reads the ultrasonic distance measurement.
2. Calculates the water level percentage.
3. Counts the water flow sensor pulses.
4. Calculates the current flow rate.
5. Calculates the accumulated water volume.
6. Determines the current flow status.
7. Prepares the processed sensor data.
8. Transmits the data to Firebase.

---

## 8. Measurement and Transmission Intervals

### 8.1 Configured Timing Parameters

| Operation | Configured Behavior |
|---|---|
| Sensor Measurement | 1-second configured interval |
| Sensor Data Processing | 1-second configured interval |
| Firebase Data Transmission | 5-second configured interval |
| Dashboard Update | Based on available database changes |

Sensor measurements are processed
locally by the ESP32 before
being transmitted to Firebase.

Firebase upload attempts are
scheduled approximately every
five seconds when the required
network, authentication, reading
availability, and database
operation conditions are satisfied.

### 8.2 Timing Verification

| Evaluation | Status |
|---|---|
| Functional Sensor Measurement | PASS |
| Functional Sensor Processing | PASS |
| Successful Firebase Transmission | PASS |
| Dashboard Monitoring Updates | PASS |
| Exact Sensor Measurement Interval | NOT VERIFIED |
| Exact Firebase Upload Interval | NOT VERIFIED |
| End-to-End Communication Latency | NOT VERIFIED |

The configured intervals represent
firmware operating parameters
rather than independently
measured communication performance.

Actual transmission timing may
be affected by network conditions,
authentication, database operations,
and cloud service availability.

---

## 9. Sensor Data Output

### 9.1 Monitoring Data Dictionary

| Data Field | Data Type | Description | Unit |
|---|---|---|---|
| distance | Number | Distance from sensor to water surface | cm |
| waterLevel | Number | Calculated relative water height | % |
| flowRate | Number | Calculated water flow rate | L/min |
| totalWater | Number | Estimated accumulated session water volume | L |
| status | String | FLOWING or NO FLOW | Text |
| lastUpdated | Number | Firebase server-generated update timestamp | Milliseconds since Unix epoch |

### 9.2 Data Transmission

The processed sensor data
is transmitted to the
/sensorData node of Firebase
Realtime Database.

Each successful firmware upload
replaces the previous monitoring
record.

The current database configuration
maintains the latest available
monitoring information rather
than a permanent archive
of every sensor reading.

### 9.3 Measurement Availability

Invalid ultrasonic measurements
may produce null distance
and water level values.

Firebase may remove fields
assigned null values.

Unavailable readings must not
be interpreted as valid
zero measurements.

### 9.4 Data Freshness

The lastUpdated field represents
the Firebase server-generated
database update timestamp.

It does not independently
represent the original sensor
measurement time.

During communication interruptions,
previously uploaded readings
may remain available.

The accumulated water volume
resets when the ESP32 restarts.

Permanent offline buffering
and automatic retransmission
of missed historical measurements
are not implemented.

---

## 10. Sensor Verification Procedures and Results

### 10.1 Ultrasonic Sensor Verification Procedures

- Observe readings at the calibrated empty level.
- Observe readings at the calibrated full level.
- Compare intermediate readings with reference distances.
- Check the response when water is added or removed.
- Observe measurement stability.
- Check invalid measurement handling.

### 10.2 Water Flow Sensor Verification Procedures

- Observe readings without water flow.
- Allow water to pass through the sensor.
- Check whether electrical pulses are detected.
- Compare measured volume with a reference container.
- Observe readings at different flow rates.
- Verify accumulated water volume.
- Check the status when water flow stops.

### 10.3 Recorded Ultrasonic Distance Comparison

| Trial | Reference Distance | Mean Measured Distance | Measurement Agreement |
|---|---:|---:|---:|
| 1 | 15.00 cm | 15.378 cm | 97.48% |
| 2 | 12.00 cm | 12.293 cm | 97.56% |
| 3 | 9.70 cm | 9.210 cm | 94.95% |
| 4 | 19.00 cm | 19.267 cm | 98.60% |
| 5 | 3.90 cm | 3.297 cm | 84.53% |
| 6 | 6.00 cm | 5.907 cm | 98.44% |

| Evaluation | Recorded Result |
|---|---:|
| Total Distance Comparison Trials | 6 |
| Mean Measurement Agreement | 95.26% |
| Mean Absolute Percentage Error | 4.74% |
| Trials Within Calibrated Distance Range | 5 |
| Within-Range Mean Measurement Agreement | 97.40% |
| Within-Range Mean Absolute Percentage Error | 2.60% |

Trial 5 was conducted outside
the configured container
calibration range of 5.90 cm
to 22.16 cm.

The trial is retained in
the complete measurement
comparison results.

The recorded agreement values
represent ultrasonic distance
measurement comparisons.

They do not independently
establish water level percentage
accuracy.

### 10.4 Recorded Water Volume Comparison

| Trial | Reference Volume | Measured Volume | Absolute Error | Measurement Agreement |
|---|---:|---:|---:|---:|
| 1 | 500 mL | 438 mL | 62 mL | 87.60% |
| 2 | 500 mL | 467 mL | 33 mL | 93.40% |
| 3 | 500 mL | 460 mL | 40 mL | 92.00% |
| 4 | 500 mL | 454 mL | 46 mL | 90.80% |
| 5 | 1000 mL | 905 mL | 95 mL | 90.50% |
| Total | 3000 mL | 2724 mL | 276 mL | - |

| Evaluation | Recorded Result |
|---|---:|
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Mean Measurement Agreement | 90.86% |
| Mean Absolute Percentage Error | 9.14% |
| Mean Absolute Volume Error | 55.2 mL |
| Aggregate Volume Error | 9.20% |
| Aggregate Volume Agreement | 90.80% |

The water flow sensor
under-recorded the reference
volume in all five trials.

The recorded results establish
a descriptive volume comparison
under the documented testing
conditions.

Independent flow rate accuracy
in liters per minute was
not established.

### 10.5 Recorded Functional Observations

| Evaluation | Recorded Result |
|---|---|
| Water Level Change | 25.75% and 71.21% observed |
| Functional Flow Rate | 2.46-2.59 L/min |
| Mean of Eight Flow Readings | Approximately 2.51 L/min |
| No-Flow Condition | 0.00 L/min |
| Flow Status | NO FLOW when water movement stopped |
| Accumulated Volume After Flow Stopped | Stable at 1.758 L during the recorded observation |
| Low Water Level Warning | Displayed at 23.75% |
| Firebase Data Transmission | Successful uploads demonstrated |
| Independent Power Operation | Monitoring continued with laptop turned off |

### 10.6 Sensor Verification Summary

| Evaluation ID | Evaluation | Status |
|---|---|---|
| SEN-01 | Functional ultrasonic distance measurement | PASS |
| SEN-02 | Water level calculation | PASS |
| SEN-03 | Water level change detection | PASS |
| SEN-04 | Functional flow pulse detection | PASS |
| SEN-05 | Flow rate calculation | PASS |
| SEN-06 | Accumulated water volume calculation | PASS |
| SEN-07 | No-flow detection | PASS |
| SEN-08 | Low water level warning | PASS |
| SEN-09 | Firebase sensor data transmission | PASS |
| SEN-10 | Ultrasonic distance comparison | COMPLETED |
| SEN-11 | Water flow calibration | COMPLETED |
| SEN-12 | Independent volume comparison | COMPLETED |
| SEN-13 | Complete signal voltage verification | PARTIALLY VERIFIED |
| SEN-14 | Independent water level percentage accuracy | NOT VERIFIED |
| SEN-15 | Independent flow rate accuracy | NOT VERIFIED |
| SEN-16 | Complete invalid measurement handling | NOT VERIFIED |
| SEN-17 | Long-duration sensor reliability | NOT VERIFIED |

### 10.7 Verification Status Distribution

| Verification Status | Number of Listed Evaluations |
|---|---:|
| Total Listed Evaluations | 17 |
| PASS | 9 |
| COMPLETED | 3 |
| PARTIALLY VERIFIED | 1 |
| NOT VERIFIED | 4 |
| Recorded Final FAIL | 0 |

### 10.8 Verification Interpretation

PASS indicates that the specified
functional behavior was demonstrated.

COMPLETED indicates that the
measurement or calibration
procedure was performed and
recorded without an established
formal acceptance tolerance.

PARTIALLY VERIFIED indicates
that some required behavior
was demonstrated but complete
verification remains unavailable.

NOT VERIFIED indicates that
sufficient testing evidence
or measurements are unavailable.

The listed evaluations summarize
existing project observations
and measurement records.

They do not represent 17
additional independent experiments.

The reported measurement agreement
values must not be combined
into a single overall sensor
or system accuracy rating.

Overall Sensor Verification:

PARTIALLY VERIFIED

Detailed testing procedures,
individual measurements, and
supporting observations are
maintained in the Testing
and Evaluation documentation.

---

## 11. Sensor Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| No ultrasonic reading | Incorrect wiring or no echo | Check power, wiring, and sensor position |
| Unstable water level | Surface movement or obstruction | Stabilize the water surface and sensor |
| Incorrect water level percentage | Incorrect calibration | Verify empty and full reference distances |
| Zero flow during water movement | Signal or rotor problem | Check wiring, voltage conversion, and rotor movement |
| Incorrect flow rate | Calibration or installation issue | Verify calibration and hose connections |
| No dashboard update | Network or Firebase connection issue | Check Wi-Fi and database connectivity |

---

## 12. Sensor Maintenance and Safety

- Disconnect the power supply before rewiring.
- Keep electronic components away from water.
- Inspect hose connections for leakage.
- Check for loose jumper wires.
- Maintain proper sensor positioning.
- Remove debris that may obstruct water flow.
- Recalibrate sensors when installation conditions change.
- Replace damaged components when necessary.

---

## 13. Previous Sensor Configuration

During the initial development stage,
an analog water level sensor was evaluated
for water level monitoring.

The current prototype uses the HC-SR04
ultrasonic sensor instead.

The analog water level sensor is recorded
as a previous development component and
is not part of the current operating
sensor configuration.

---

## 14. System Limitations

### 14.1 Ultrasonic Measurement Limitations

- The standard HC-SR04 is not waterproof.
- Sensor positioning affects measurement performance.
- Water surface movement may affect readings.
- Temperature may influence ultrasonic measurements.
- Obstructions may cause incorrect reflections.
- Calibration depends on the container configuration.
- Independent water level percentage accuracy was not established.
- Complete invalid measurement handling remains unverified.

### 14.2 Water Flow Measurement Limitations

- Very low flow rates may not be detected accurately.
- Air bubbles may affect rotor movement.
- Debris may obstruct the internal rotor.
- Water pressure and turbulence may affect measurements.
- Measurement performance depends on calibration.
- All five recorded volume comparison trials under-recorded the reference volume.
- Independent flow rate accuracy was not established.
- Accumulated water volume resets when the ESP32 restarts.

### 14.3 Electrical and Hardware Limitations

- Requires a stable electrical power supply.
- Requires appropriate signal voltage conversion.
- Complete signal voltage characteristics were not formally measured.
- Signal waveform verification remains unavailable.
- Actual electrical current consumption was not formally measured.
- Backup power operation is not implemented.
- Agricultural environmental durability was not formally evaluated.

### 14.4 Communication and Data Limitations

- Requires Wi-Fi and internet connectivity for cloud monitoring.
- Depends on Firebase service availability.
- Actual communication latency was not formally measured.
- Exact sensor measurement and upload intervals were not independently established.
- Permanent historical sensor storage is not implemented.
- Permanent offline measurement buffering is not implemented.
- Missed historical readings are not automatically retransmitted.

### 14.5 Evaluation Limitations

- Formal measurement acceptance tolerances were not established.
- Certified measurement accuracy was not established.
- Long-duration sensor reliability was not formally evaluated.
- Complete agricultural field performance remains unverified.
- Formal stakeholder evaluation results are unavailable.

### 14.6 Operational Scope

The current sensor configuration
supports one water level
monitoring point and one
water flow monitoring point.

The prototype does not include:

- Automatic water pump control.
- Automatic irrigation valve operation.
- Multiple irrigation monitoring locations.
- Soil moisture monitoring.
- Automatic irrigation scheduling.

The system provides monitoring
information and web-based alerts
to support manual irrigation
decision-making.

The recorded sensor results
do not establish guaranteed
measurement accuracy or
uninterrupted operation under
all agricultural conditions.

Further technical verification
and agricultural field testing
are recommended.

---

## 15. Related Documentation

### Project Documentation

- [Project Overview](../01-project-documentation/project-overview.md)
- [Project Objectives](../01-project-documentation/project-objectives.md)
- [Scope and Limitations](../01-project-documentation/scope-and-limitations.md)
- [IoT Technical Justification](../01-project-documentation/iot-technical-justification.md)

### System Architecture

- [System Architecture](../02-system-architecture/system-architecture.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [System Process Flowchart](../02-system-architecture/system-process-flowchart.md)

### Hardware Documentation

- [Hardware Specifications](hardware-specifications.md)
- [Bill of Materials](bill-of-materials.md)
- [Microcontroller Documentation](microcontroller-documentation.md)
- [Sensor Calibration](sensor-calibration.md)

### Technical Implementation

- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
- [System Integration](../04-technical-implementation/system-integration.md)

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

## 16. Conclusion

The HC-SR04 ultrasonic sensor
and YF-S201 water flow sensor
serve as the primary measurement
devices of AgriMonitor.

The sensors are integrated
with the ESP32 microcontroller
through the configured hardware
connections and appropriate
signal voltage conversion.

The firmware processes ultrasonic
distance measurements and water
flow pulses to calculate
relative water level, flow
rate, accumulated water volume,
and flow status.

The processed information
is transmitted to Firebase
and presented through the
AgriMonitor web application.

The recorded ultrasonic distance
comparison produced a mean
measurement agreement of
95.26% across six trials.

The five trials within the
calibrated container distance
range produced a mean
measurement agreement of
97.40%.

The independent water volume
comparison produced a mean
measurement agreement of
90.86%, with a mean absolute
percentage error of 9.14%.

The water flow calibration
established an average of
463 pulses per liter and
a configured calibration
factor of 7.7167.

The recorded functional tests
demonstrate water level monitoring,
water flow detection, accumulated
volume calculation, no-flow
detection, cloud data transmission,
and low water level warning
generation.

The sensor verification summary
contains 17 grouped evaluation
entries.

Nine evaluations were classified
as PASS, three as COMPLETED,
one as PARTIALLY VERIFIED,
and four as NOT VERIFIED.

These classifications summarize
existing project records rather
than additional independent
experiments.

Overall Sensor Verification Status:

PARTIALLY VERIFIED

Independent water level percentage
accuracy, independent flow rate
accuracy, complete invalid
measurement handling, and
long-duration sensor reliability
require further evaluation.

The developed sensor configuration
demonstrates functional feasibility
within the defined academic
IoT prototype scope.

Proper installation, calibration,
maintenance, and additional
testing are necessary before
permanent agricultural deployment.
