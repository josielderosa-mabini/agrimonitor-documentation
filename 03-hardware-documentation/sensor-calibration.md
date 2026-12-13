# Sensor Calibration Documentation

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

Sensor calibration is an important procedure
in the development of AgriMonitor.

It establishes reference values used to convert
raw sensor measurements into meaningful water
level, flow rate, and water volume information.

The calibration process supports measurement
consistency and helps reduce measurement errors
within the prototype setup.

---

## 2. Calibration Objectives

The sensor calibration procedures aim to:

- Establish the empty and full reference
  distances of the water container.
- Convert ultrasonic distance measurements
  into water level percentages.
- Determine the appropriate water flow
  calibration factor.
- Determine the number of pulses generated
  per liter of water.
- Improve the consistency of sensor readings.
- Establish measurement parameters for
  firmware implementation.

---

## 3. Calibration Materials and Equipment

| Material or Equipment | Purpose |
|---|---|
| ESP32 Development Board | Sensor data processing |
| HC-SR04 Ultrasonic Sensor | Distance measurement |
| YF-S201 Water Flow Sensor | Water flow measurement |
| Logic Level Converter | Signal voltage conversion |
| Breadboard | Circuit connections |
| Jumper Wires | Electrical connections |
| Water Container | Water level calibration |
| Measuring Container | Reference water volume |
| PVC Transparent Hose | Water flow testing |
| Measuring Tool | Reference distance measurement |
| Timer or Stopwatch | Flow duration measurement |
| Laptop | Programming and serial monitoring |
| Arduino IDE | Calibration program execution |
| Water Supply | Sensor testing |

---

## 4. HC-SR04 Ultrasonic Sensor Calibration

### 4.1 Calibration Purpose

The ultrasonic sensor measures the distance
between the sensor and the water surface.

Reference distances are required to convert
the measured distance into a percentage
representing the water level.

### 4.2 Calibration Procedure

The following procedure describes how
the ultrasonic sensor can be calibrated:

1. Install the ultrasonic sensor above
   the water container.
2. Maintain a fixed sensor position.
3. Establish the empty reference level.
4. Observe the corresponding distance reading.
5. Record the empty reference distance.
6. Fill the container to the intended
   maximum operating level.
7. Observe the corresponding distance reading.
8. Record the full reference distance.
9. Configure the reference values in
   the ESP32 firmware.
10. Verify the calculated percentage at
    different water levels.

### 4.3 Configured Calibration Values

The following calibration parameters
are implemented in the current
AgriMonitor firmware:

| Calibration Parameter | Value |
|---|---:|
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Minimum Calculated Water Level | 0% |
| Maximum Calculated Water Level | 100% |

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

These parameters represent the
configured reference distances
of the prototype water container.

The calibrated distance span
does not necessarily represent
the complete physical height
of the container.

Detailed raw measurement records
used to establish the original
empty and full reference
distances are unavailable.

Subsequent ultrasonic distance
comparison results are documented
separately in the Sensor
Accuracy Testing document.

---

### 4.4 Water Level Calculation

The ESP32 calculates the relative
water level using the configured
ultrasonic reference distances.

```text
WL = ((DE - d) / (DE - DF)) x 100
```

Where:

- WL = Calculated water level percentage.
- DE = Empty reference distance in centimeters.
- DF = Full reference distance in centimeters.
- d = Measured ultrasonic distance in centimeters.

Using the configured calibration
parameters:

```text
WL = ((22.16 - d) / (22.16 - 5.90)) x 100

WL = ((22.16 - d) / 16.26) x 100
```

Valid calculated values are
restricted to the range
of 0% to 100%.

The calculated percentage represents
relative water height within
the calibrated container range.

It does not necessarily represent
the percentage of total water
volume in the container.

Independent water level percentage
accuracy has not been established.

---

### 4.5 Sample Calculated Water Levels

| Distance (cm) | Calculated Water Level (%) |
|---:|---:|
| 22.160 | 0 |
| 18.095 | 25 |
| 14.030 | 50 |
| 9.965 | 75 |
| 5.900 | 100 |

These values are mathematical reference
examples based on the configured calibration
parameters.

They are not independent experimental
measurements or actual accuracy test results.

### 4.6 Invalid Reading Conditions

An ultrasonic measurement may
be considered invalid when:

- No echo signal is detected.
- The measurement exceeds the configured echo timeout.
- The measured distance is below 2 cm.
- The measured distance exceeds 400 cm.

The firmware uses a configured
echo timeout of 30,000
microseconds.

Obstructions, unstable mounting,
and water surface movement
may also produce incorrect
measurements.

An incorrect measurement may
still fall within the accepted
sensor distance range.

Invalid ultrasonic measurements
are represented as unavailable
by the firmware.

The Firebase payload may contain
null distance and water level
values when ultrasonic measurements
are invalid.

Firebase Realtime Database may
remove fields assigned null
values.

Missing or unavailable readings
must not be interpreted as
valid zero water level readings.

A valid ultrasonic distance
outside the calibrated container
range may produce a calculated
percentage limited to 0%
or 100%.

Complete end-to-end invalid
measurement handling remains
NOT VERIFIED.

---

### 4.7 Calibration Considerations

The ultrasonic sensor calibration depends on:

- Sensor mounting position.
- Container dimensions.
- Water surface movement.
- Environmental temperature.
- Measurement distance.
- Physical obstructions.

Recalibration may be required if the sensor
position or container configuration changes.

---

## 5. YF-S201 Water Flow Sensor Calibration

### 5.1 Calibration Purpose

The YF-S201 generates electrical pulses
when water passes through its internal rotor.

The calibration procedure determines the
relationship between the generated pulses
and the actual volume of water passing
through the sensor.

### 5.2 Initial Calibration Factor

The nominal calibration factor
used as the initial reference
was 7.5 Hz per (L/min).

The corresponding nominal pulses
per liter can be calculated
as follows:

```text
PPL = K x 60

PPL = 7.5 x 60

PPL = 450 pulses/L
```

Where:

- PPL = Pulses per liter.
- K = Flow rate calibration factor.
- 60 = Number of seconds per minute.

The nominal calibration factor
serves as an initial measurement
reference.

Actual pulse generation may
vary depending on sensor
characteristics, water pressure,
flow rate, rotor condition,
and installation configuration.

The prototype calibration procedure
was conducted to establish
a more appropriate calibration
factor for the installed
YF-S201 sensor.

---

### 5.3 Calibration Procedure

The water flow sensor calibration uses
a reference water volume and recorded
pulse counts.

The procedure consists of the following:

1. Connect the YF-S201 to the ESP32.
2. Verify the power and signal connections.
3. Upload the calibration program.
4. Prepare a reference measuring container.
5. Reset the pulse counter.
6. Allow water to pass through the sensor.
7. Collect one liter of water.
8. Record the total number of pulses.
9. Record the elapsed time.
10. Calculate the actual flow rate.
11. Calculate the pulses per liter.
12. Calculate the calibration factor.
13. Repeat the procedure for multiple trials.
14. Calculate the average calibration values.
15. Apply the updated values to the firmware.

---

## 6. Recorded Water Flow Calibration Results

### 6.1 Calibration Trial Configuration

Three calibration trials were
conducted using a reference
water volume of one liter
per trial.

The recorded pulse counts
and measurement durations were
used to calculate the
updated calibration parameters.

### 6.2 Recorded Calibration Measurements

| Trial | Reference Volume (L) | Duration (s) | Total Pulses | Reference Flow Rate (L/min) | Pulses per Liter | Calibration Factor |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 1.00 | 59.22 | 454 | 1.01 | 454 | 7.5667 |
| 2 | 1.00 | 38.97 | 470 | 1.54 | 470 | 7.8333 |
| 3 | 1.00 | 47.22 | 465 | 1.27 | 465 | 7.7500 |
| Average | 1.00 | 48.47 | 463 | 1.27 | 463 | 7.7167 |

### 6.3 Calibration Summary

| Evaluation | Recorded Result |
|---|---:|
| Number of Calibration Trials | 3 |
| Reference Volume per Trial | 1.000 L |
| Total Reference Volume | 3.000 L |
| Total Recorded Pulses | 1389 |
| Minimum Recorded Pulses per Liter | 454 |
| Maximum Recorded Pulses per Liter | 470 |
| Average Pulses per Liter | 463 |
| Mean Trial Duration | 48.47 s |
| Mean Reference Flow Rate | 1.27 L/min |
| Updated Calibration Factor | 7.7167 |

The mean reference flow rate
represents the arithmetic mean
of the individual trial
flow rates.

### 6.4 Calibration Interpretation

The recorded pulse counts
were used to determine the
updated calibration parameters
for the prototype water
flow sensor.

The calibration trials establish
the relationship between the
reference water volume and
the recorded pulse counts.

These trials were used to
derive the firmware calibration
parameters and must not be
treated as independent
post-calibration accuracy tests.

Calibration Procedure Status:

COMPLETED

Supporting serial monitor records
and available calibration evidence
should be maintained with
the Testing and Evaluation
documentation.

---

## 7. Calibration Computations

### 7.1 Reference Flow Rate

The reference flow rate is
calculated using the collected
water volume and elapsed time.

```text
QR = (VR / t) x 60
```

Where:

- QR = Reference flow rate in L/min.
- VR = Reference water volume in liters.
- t = Elapsed measurement time in seconds.

Trial 1:

```text
QR = (1.00 / 59.22) x 60

QR = approximately 1.01 L/min
```

Trial 2:

```text
QR = (1.00 / 38.97) x 60

QR = approximately 1.54 L/min
```

Trial 3:

```text
QR = (1.00 / 47.22) x 60

QR = approximately 1.27 L/min
```

### 7.2 Pulses per Liter

```text
PPL = P / VR
```

Where:

- PPL = Pulses per liter.
- P = Total recorded pulses.
- VR = Reference water volume in liters.

Trial 1:

```text
PPL = 454 / 1.00

PPL = 454 pulses/L
```

Trial 2:

```text
PPL = 470 / 1.00

PPL = 470 pulses/L
```

Trial 3:

```text
PPL = 465 / 1.00

PPL = 465 pulses/L
```

### 7.3 Average Pulses per Liter

```text
Mean PPL = (PPL1 + PPL2 + PPL3) / 3

Mean PPL = (454 + 470 + 465) / 3

Mean PPL = 1389 / 3

Mean PPL = 463 pulses/L
```

### 7.4 Individual Calibration Factors

The flow rate calibration factor
is calculated by dividing the
pulses per liter by 60.

```text
K = PPL / 60
```

Trial 1:

```text
K = 454 / 60

K = approximately 7.5667
```

Trial 2:

```text
K = 470 / 60

K = approximately 7.8333
```

Trial 3:

```text
K = 465 / 60

K = 7.7500
```

### 7.5 Average Calibration Factor

```text
Mean K = Mean PPL / 60

Mean K = 463 / 60

Mean K = approximately 7.7167
```

### 7.6 Mean Calibration Trial Duration

```text
Mean Duration = (59.22 + 38.97 + 47.22) / 3

Mean Duration = 145.41 / 3

Mean Duration = 48.47 seconds
```

### 7.7 Mean Reference Flow Rate

```text
Mean QR = ((60 / 59.22) + (60 / 38.97) + (60 / 47.22)) / 3

Mean QR = approximately 1.27 L/min
```

The mean reference flow rate
is calculated using the
individual trial flow rates.

It is different from calculating
one flow rate using the
combined reference volume and
combined measurement duration.

### 7.8 Final Computation Summary

| Computed Parameter | Result |
|---|---:|
| Total Recorded Pulses | 1389 |
| Average Pulses per Liter | 463 |
| Mean Trial Duration | 48.47 s |
| Mean Reference Flow Rate | 1.27 L/min |
| Average Calibration Factor | 7.7167 |

Calculated values are rounded
for documentation purposes.

The resulting calibration parameters
are used in the current
AgriMonitor firmware.

---

## 8. Final Water Flow Calibration Parameters

### 8.1 Calibration Parameter Comparison

| Parameter | Initial Reference | Updated Value |
|---|---:|---:|
| Calibration Factor | 7.5 | 7.7167 |
| Pulses per Liter | 450 | 463.0 |

### 8.2 Calibration Parameter Adjustment

Difference in pulses per liter:

```text
Difference = 463 - 450

Difference = 13 pulses/L
```

Percentage adjustment:

```text
Adjustment = ((463 - 450) / 450) x 100

Adjustment = approximately 2.89%
```

Difference in calibration factor:

```text
Difference = 7.7167 - 7.5

Difference = approximately 0.2167
```

### 8.3 Calibration Interpretation

The updated calibration parameters
are incorporated into the
AgriMonitor firmware.

The recorded average pulse
count was approximately 2.89%
higher than the nominal
reference value.

This percentage represents the
adjustment of the calibration
parameter.

It does not represent a
2.89% improvement in measurement
accuracy.

Independent post-calibration
verification is necessary to
evaluate actual measurement
performance.

---

## 9. Flow Rate and Volume Calculations

### 9.1 Pulse Frequency Calculation

```text
f = P / t
```

Where:

- f = Pulse frequency in Hz.
- P = Number of detected pulses.
- t = Elapsed measurement time in seconds.

### 9.2 Flow Rate Calculation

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

### 9.3 Illustrative Flow Rate Calculation

Assume that 35 pulses are
detected within one second.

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

### 9.4 Accumulated Water Volume Calculation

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

### 9.5 Illustrative Water Volume Calculation

If the accumulated pulse count
is 463:

```text
V = 463 / 463.0

V = 1.00 L
```

This example illustrates the
configured calculation method.

### 9.6 Operational Interpretation

The accumulated water volume
represents the estimated amount
of water passing through
the sensor during the current
ESP32 operating session.

The accumulated volume resets
when the ESP32 restarts.

Functional flow rate and
accumulated volume calculations
were demonstrated during
prototype testing.

Independent flow rate accuracy
in liters per minute remains
NOT VERIFIED.

---

## 10. Firmware Calibration Configuration

### 10.1 Configured Measurement Parameters

| Sensor | Parameter | Configured Value |
|---|---|---:|
| HC-SR04 | Empty Reference Distance | 22.16 cm |
| HC-SR04 | Full Reference Distance | 5.90 cm |
| HC-SR04 | Calibrated Distance Span | 16.26 cm |
| HC-SR04 | Accepted Sensor Distance | 2-400 cm |
| HC-SR04 | Echo Timeout | 30,000 microseconds |
| YF-S201 | Calibration Factor | 7.7167 Hz per (L/min) |
| YF-S201 | Pulses per Liter | 463.0 |

### 10.2 Integrated GPIO Configuration

| Sensor Connection | ESP32 Pin |
|---|---|
| HC-SR04 TRIG | GPIO25 |
| HC-SR04 ECHO | GPIO26 |
| YF-S201 Signal | GPIO27 |

The ultrasonic echo and water
flow pulse signals are connected
through appropriate signal
voltage conversion.

### 10.3 Configured Timing Parameters

| Operation | Configured Behavior |
|---|---|
| Sensor Measurement | 1-second configured interval |
| Sensor Data Processing | 1-second configured interval |
| Firebase Upload | 5-second configured interval |
| Dashboard Update | Based on available database changes |

Firebase upload attempts are
scheduled approximately every
five seconds when the required
network, authentication, reading
availability, and database
operation conditions are satisfied.

The configured timing parameters
do not represent independently
measured communication performance.

### 10.4 Configuration Verification

| Evaluation | Status |
|---|---|
| Ultrasonic Calibration Parameter Integration | PASS |
| Water Flow Calibration Parameter Integration | PASS |
| Functional Sensor Processing | PASS |
| Firebase Data Transmission | PASS |
| Exact Sensor Processing Interval | NOT VERIFIED |
| Exact Firebase Upload Interval | NOT VERIFIED |

The configured calibration values
are documented in the current
firmware implementation.

---

## 11. Calibration Verification

### 11.1 Water Level Verification Procedures

- Compare measured distances with reference distance measurements.
- Observe readings at empty and full levels.
- Observe readings at intermediate levels.
- Check the stability of repeated measurements.
- Verify invalid measurement handling.

### 11.2 Water Flow Verification Procedures

- Pass a known water volume through the sensor.
- Compare calculated volume with reference water volume.
- Observe readings at different flow rates.
- Verify accumulated water volume.
- Confirm the response when water flow stops.

### 11.3 Recorded Ultrasonic Distance Comparison

Six reference distance comparison
trials were documented during
prototype testing.

| Trial | Reference Distance | Mean Measured Distance | Measurement Agreement |
|---|---:|---:|---:|
| 1 | 15.00 cm | 15.378 cm | 97.48% |
| 2 | 12.00 cm | 12.293 cm | 97.56% |
| 3 | 9.70 cm | 9.210 cm | 94.95% |
| 4 | 19.00 cm | 19.267 cm | 98.60% |
| 5 | 3.90 cm | 3.297 cm | 84.53% |
| 6 | 6.00 cm | 5.907 cm | 98.44% |

### 11.4 Ultrasonic Measurement Summary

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

The trial remains included
in the complete measurement
comparison results.

The within-range summary is
reported separately to describe
measurement agreement within
the intended calibrated range.

These results describe ultrasonic
distance measurement agreement.

They do not independently
establish water level percentage
accuracy.

### 11.5 Recorded Post-Calibration Volume Comparison

Five reference volume comparison
trials were conducted separately
from the three trials used
to derive the flow sensor
calibration parameters.

| Trial | Reference Volume | Measured Volume | Absolute Error | Measurement Agreement |
|---|---:|---:|---:|---:|
| 1 | 500 mL | 438 mL | 62 mL | 87.60% |
| 2 | 500 mL | 467 mL | 33 mL | 93.40% |
| 3 | 500 mL | 460 mL | 40 mL | 92.00% |
| 4 | 500 mL | 454 mL | 46 mL | 90.80% |
| 5 | 1000 mL | 905 mL | 95 mL | 90.50% |
| Total | 3000 mL | 2724 mL | 276 mL | - |

### 11.6 Water Volume Measurement Summary

| Evaluation | Recorded Result |
|---|---:|
| Number of Reference Volume Trials | 5 |
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Total Volume Difference | 0.276 L |
| Mean Absolute Volume Error | 55.2 mL |
| Mean Measurement Agreement | 90.86% |
| Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |
| Aggregate Volume Agreement | 90.80% |

The measured water volume
was lower than the reference
volume in all five trials.

The recorded results describe
post-calibration volume measurement
performance under the documented
prototype testing conditions.

The volume comparison trials
do not independently establish
flow rate accuracy in
liters per minute.

### 11.7 Recorded Functional Observations

| Evaluation | Recorded Result |
|---|---|
| Water Level Change Detection | 25.75% and 71.21% observed |
| Functional Flow Rate Readings | 2.46-2.59 L/min |
| Mean of Eight Flow Readings | Approximately 2.51 L/min |
| No-Flow Condition | 0.00 L/min |
| Flow Status | NO FLOW |
| Accumulated Volume After Flow Stopped | Stable at 1.758 L during the recorded observation |
| Low Water Level Warning | Displayed at 23.75% |

### 11.8 Calibration Verification Summary

| Evaluation ID | Evaluation | Status |
|---|---|---|
| CAL-01 | Ultrasonic reference parameter configuration | PASS |
| CAL-02 | Functional water level calculation | PASS |
| CAL-03 | Flow calibration parameter integration | PASS |
| CAL-04 | Functional flow rate calculation | PASS |
| CAL-05 | Accumulated water volume calculation | PASS |
| CAL-06 | No-flow detection | PASS |
| CAL-07 | Three water flow calibration trials | COMPLETED |
| CAL-08 | Six ultrasonic distance comparison trials | COMPLETED |
| CAL-09 | Five post-calibration volume comparison trials | COMPLETED |
| CAL-10 | Independent water level percentage accuracy | NOT VERIFIED |
| CAL-11 | Independent flow rate accuracy | NOT VERIFIED |
| CAL-12 | Complete invalid measurement handling | NOT VERIFIED |
| CAL-13 | Formal measurement acceptance tolerance | NOT VERIFIED |
| CAL-14 | Long-duration calibration stability | NOT VERIFIED |

### 11.9 Verification Status Distribution

| Verification Status | Number of Listed Evaluations |
|---|---:|
| Total Listed Evaluations | 14 |
| PASS | 6 |
| COMPLETED | 3 |
| NOT VERIFIED | 5 |
| Recorded Final FAIL | 0 |

### 11.10 Verification Interpretation

PASS indicates that the specified
functional behavior was demonstrated.

COMPLETED indicates that the
calibration or measurement
comparison procedure was performed
and recorded.

NOT VERIFIED indicates that
sufficient testing evidence
or measurements are unavailable.

The listed evaluations summarize
existing calibration and testing
records.

They do not represent 14
additional independent experiments.

Formal measurement acceptance
tolerances were not established.

The measurement agreement values
must not be combined into
a single overall system
accuracy rating.

Overall Calibration and Measurement
Verification Status:

PARTIALLY VERIFIED

Detailed individual measurements,
error calculations, and testing
observations are documented in
the Sensor Accuracy Testing
document.

---

## 12. Measurement Error Calculation

### 12.1 Mean Measured Value

When multiple readings are
recorded for one reference
condition, the mean measured
value is calculated as follows:

```text
M = (M1 + M2 + ... + Mn) / n
```

Where:

- M = Mean measured value.
- M1 to Mn = Individual measured values.
- n = Number of recorded measurements.

### 12.2 Absolute Error

```text
AE = |M - R|
```

Where:

- AE = Absolute error.
- M = Measured value.
- R = Reference value.

Absolute error is expressed
using the same measurement
unit as the reference value.

### 12.3 Absolute Percentage Error

```text
APE = (|M - R| / |R|) x 100
```

Where:

- APE = Absolute percentage error.
- M = Measured value.
- R = Nonzero reference value.

For zero-reference conditions,
absolute error or direct
functional status verification
may be used.

### 12.4 Measurement Agreement

```text
MA = 100 - APE
```

Where:

- MA = Measurement agreement percentage.
- APE = Absolute percentage error.

Measurement agreement is used
as a descriptive comparison
metric in the project
documentation.

It does not represent certified
instrument accuracy.

### 12.5 Mean Absolute Percentage Error

```text
MAPE = (APE1 + APE2 + ... + APEn) / n
```

Where:

- MAPE = Mean absolute percentage error.
- APE1 to APEn = Individual trial percentage errors.
- n = Number of comparison trials.

### 12.6 Mean Measurement Agreement

```text
MMA = 100 - MAPE
```

Where:

- MMA = Mean measurement agreement.
- MAPE = Mean absolute percentage error.

This calculation assigns equal
weight to each comparison
trial.

### 12.7 Sample Ultrasonic Distance Computation

Using the recorded results
from ultrasonic comparison
Trial 1:

```text
R = 15.00 cm

M = 15.378 cm

AE = |15.378 - 15.00|

AE = 0.378 cm

APE = (0.378 / 15.00) x 100

APE = 2.52%

MA = 100 - 2.52

MA = 97.48%
```

### 12.8 Sample Water Volume Computation

Using the recorded results
from volume comparison Trial 1:

```text
R = 500 mL

M = 438 mL

AE = |438 - 500|

AE = 62 mL

APE = (62 / 500) x 100

APE = 12.40%

MA = 100 - 12.40

MA = 87.60%
```

### 12.9 Mean Volume Percentage Error

```text
MAPE = (12.40 + 6.60 + 8.00 + 9.20 + 9.50) / 5

MAPE = 45.70 / 5

MAPE = 9.14%
```

Mean measurement agreement:

```text
MMA = 100 - 9.14

MMA = 90.86%
```

### 12.10 Aggregate Water Volume Error

```text
Aggregate Error = (|2.724 - 3.000| / 3.000) x 100

Aggregate Error = (0.276 / 3.000) x 100

Aggregate Error = 9.20%
```

Aggregate volume agreement:

```text
Aggregate Agreement = 100 - 9.20

Aggregate Agreement = 90.80%
```

### 12.11 Measurement Error Interpretation

Mean absolute percentage error
assigns equal weight to the
individual comparison trials.

Aggregate volume error compares
the combined measured volume
with the combined reference
volume.

The two metrics describe
different aspects of measurement
performance and may produce
different results.

The calibration trials used
to derive measurement parameters
must be distinguished from
independent post-calibration
comparison trials.

The recorded results do not
establish certified measurement
accuracy or an overall
system accuracy percentage.

---

## 13. Factors Affecting Calibration

### 13.1 Ultrasonic Sensor

- Water surface movement.
- Sensor mounting position.
- Environmental temperature.
- Container geometry.
- Physical obstructions.
- Sensor measurement limitations.

### 13.2 Water Flow Sensor

- Water pressure.
- Flow rate variation.
- Air bubbles.
- Hose restrictions.
- Rotor condition.
- Sensor installation direction.
- Reference volume measurement accuracy.
- Timing and pulse counting accuracy.

---

## 14. Recalibration Requirements

Recalibration is recommended when:

- A sensor is replaced.
- The ultrasonic sensor position changes.
- A different water container is used.
- Hose or pipe configurations change.
- Significant measurement differences occur.
- Sensor performance becomes inconsistent.
- Hardware modifications affect measurements.

Updated calibration values must be recorded
and reflected in the firmware documentation.

---

## 15. Calibration Limitations

### 15.1 Ultrasonic Calibration Limitations

- The configured reference distances apply to the prototype container.
- Detailed raw records used to establish the original reference distances are unavailable.
- Sensor positioning and container geometry affect calibration.
- Water surface movement and temperature may affect measurements.
- One distance comparison trial was outside the calibrated container range.
- Independent water level percentage accuracy was not established.
- Complete invalid measurement handling remains unverified.

### 15.2 Water Flow Calibration Limitations

- The calibration procedure consists of three one-liter trials.
- The calibration parameters apply to the documented prototype installation.
- Water pressure, flow variation, air bubbles, and hose restrictions may affect measurements.
- All five post-calibration volume comparison trials under-recorded the reference volume.
- Independent flow rate accuracy in liters per minute was not established.
- Performance across the complete nominal sensor flow range was not established.
- Accumulated water volume resets when the ESP32 restarts.

### 15.3 Reference Measurement Limitations

- Reference distance and volume measurements may contain measurement uncertainty.
- Reference instrument uncertainty was not formally quantified.
- Formal measurement acceptance tolerances were not established.
- Certified reference instrument calibration was not established.
- Complete repeatability and reproducibility testing was not conducted.

### 15.4 Operational Limitations

- Long-duration calibration stability was not formally evaluated.
- Environmental durability was not formally established.
- Permanent agricultural field performance remains unverified.
- Recalibration may be required when installation conditions change.

### 15.5 Interpretation Boundaries

The recorded calibration parameters
support the functional operation
of the AgriMonitor prototype.

The recorded post-calibration
comparison results provide
descriptive measurement performance
information under the documented
testing conditions.

The results do not establish:

- Certified sensor accuracy.
- Overall system accuracy.
- Guaranteed measurement performance.
- Long-term calibration stability.
- Guaranteed agricultural field reliability.

Further controlled measurement
testing and agricultural field
validation are recommended.

---

## 16. Calibration Evidence

Supporting calibration evidence may include:

- Arduino Serial Monitor screenshots.
- Photographs of the calibration setup.
- Reference water volume measurements.
- Recorded pulse counts.
- Recorded measurement durations.
- Sensor distance measurements.
- Firmware calibration parameters.
- Post-calibration verification results.

Only actual and verified calibration
evidence should be included in the
project documentation.

---

## 17. Related Documentation

### Hardware Documentation

- [Hardware Specifications](hardware-specifications.md)
- [Bill of Materials](bill-of-materials.md)
- [Sensor Documentation](sensor-documentation.md)
- [Microcontroller Documentation](microcontroller-documentation.md)

### System Architecture

- [System Architecture](../02-system-architecture/system-architecture.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [System Process Flowchart](../02-system-architecture/system-process-flowchart.md)

### Technical Implementation

- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [System Integration](../04-technical-implementation/system-integration.md)

### Testing and Evaluation

- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

### ESP32 Firmware Source Code

https://github.com/josielderosa-mabini/agrimonitor/blob/main/firmware/AgriMonitor/AgriMonitor.ino

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Deployed Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

---

## 18. Conclusion

Sensor calibration establishes
the measurement parameters
used by the AgriMonitor
IoT-based irrigation monitoring
system.

The HC-SR04 ultrasonic sensor
uses configured empty and
full reference distances of
22.16 cm and 5.90 cm,
respectively.

These reference distances establish
a calibrated distance span
of 16.26 cm for relative
water level calculation.

The YF-S201 water flow sensor
was calibrated using three
recorded one-liter trials.

The recorded pulse counts
produced an average of
463 pulses per liter and
an updated calibration factor
of 7.7167.

The updated parameters are
incorporated into the ESP32
firmware to support flow
rate and accumulated water
volume calculations.

Separate post-calibration measurement
comparisons were documented
to evaluate sensor measurement
performance.

The ultrasonic distance comparison
produced a mean measurement
agreement of 95.26% across
six trials.

The five trials within the
calibrated container distance
range produced a mean
measurement agreement of
97.40%.

The five water volume
comparison trials produced
a mean measurement agreement
of 90.86% and a mean
absolute percentage error
of 9.14%.

The total reference water
volume was 3.000 liters,
while the total measured
volume was 2.724 liters.

The resulting aggregate volume
error was 9.20%.

These results describe separate
measurement comparisons and
must not be interpreted
as an overall system
accuracy rating.

The calibration verification
summary contains 14 grouped
evaluation entries.

Six evaluations were classified
as PASS, three as COMPLETED,
and five as NOT VERIFIED.

These classifications summarize
existing calibration and testing
records rather than additional
independent experiments.

Overall Calibration and Measurement
Verification Status:

PARTIALLY VERIFIED

The recorded calibration and
functional testing results
demonstrate the feasibility
of converting raw sensor
measurements into meaningful
irrigation monitoring information.

Independent water level percentage
accuracy, independent flow
rate accuracy, formal measurement
acceptance tolerances, and
long-duration calibration stability
require further evaluation.

Proper sensor installation,
periodic recalibration, and
additional technical testing
are recommended before permanent
agricultural deployment.
