# Sensor Accuracy Testing

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

Sensor accuracy testing was conducted to
evaluate the measurement performance of
the HC-SR04 ultrasonic sensor and YF-S201
water flow sensor used in AgriMonitor.

The testing activities involved comparing
sensor-generated measurements with
available reference measurements.

The ultrasonic sensor was evaluated
using manually measured reference distances.

The water flow sensor was evaluated
using nominal reference water volumes
and accumulated water readings.

The results provide preliminary measurement
performance information under controlled
prototype testing conditions.

---

## 2. Testing Objectives

The sensor accuracy testing aims to:

- Evaluate ultrasonic distance measurements.
- Compare sensor readings with reference distances.
- Evaluate water level measurement consistency.
- Evaluate accumulated water volume measurements.
- Calculate absolute measurement errors.
- Calculate percentage measurement errors.
- Determine preliminary measurement agreement.
- Identify measurement inconsistencies.
- Identify factors affecting sensor performance.
- Establish recommendations for further calibration
  and measurement improvements.

---

## 3. Testing Information

| Information | Description |
|---|---|
| Project | AgriMonitor |
| Testing Date | November 29, 2026 |
| Testing Location | Daet, Camarines Norte |
| Testing Environment | Controlled prototype setup |
| Microcontroller | ESP32 |
| Water Level Sensor | HC-SR04 |
| Water Flow Sensor | YF-S201 |
| Monitoring Tool | Arduino Serial Monitor |
| Distance Reference | Manual ruler measurement |
| Volume Reference | Nominal 500 mL and 1 L bottles |
| Testing Approach | Reference measurement comparison |

The reference instruments were not
independently certified or calibrated.

Therefore, the results represent
preliminary measurement agreement
rather than certified sensor accuracy.

---

## 4. Measurement Evaluation Methods

### 4.1 Mean Sensor Reading

**Formula:**

```text
Mean = Sum of Sensor Readings / Number of Readings
```

Where:

- Mean = Average of recorded sensor readings
- Sensor Readings = Individual recorded measurements

### 4.2 Absolute Error

**Formula:**

```text
AE = |M - R|
```

Where:

- AE = Absolute error
- M = Sensor measurement
- R = Reference measurement

### 4.3 Absolute Percentage Error

**Formula:**

```text
APE = (|M - R| / |R|) × 100
```

Where:

- APE = Absolute percentage error (%)
- M = Sensor measurement
- R = Nonzero reference measurement

### 4.4 Measurement Agreement

**Formula:**

```text
MA = 100 - APE
```

Where:

- MA = Measurement agreement (%)
- APE = Absolute percentage error (%)

### 4.5 Mean Absolute Percentage Error

**Formula:**

```text
MAPE = Sum of Individual Percentage Errors / n
```

Where:

- MAPE = Mean absolute percentage error (%)
- n = Number of valid nonzero-reference trials

### 4.6 Mean Measurement Agreement

**Formula:**

```text
MMA = Sum of Individual Agreement Values / n
```

Where:

- MMA = Mean measurement agreement (%)
- n = Number of valid nonzero-reference trials

### 4.7 Evaluation Guidelines

- Each valid trial is assigned equal weight.
- Percentage error is calculated only for nonzero reference measurements.
- Absolute error is used for zero-reference measurements.
- Measurement agreement is used as a descriptive performance indicator.
- Measurement agreement does not represent a certified sensor accuracy rating.
- Formal accuracy-based pass or fail classification requires established acceptance tolerances.
- Ultrasonic distance and accumulated water volume results are evaluated separately.

---

## 5. Ultrasonic Sensor Configuration

The HC-SR04 ultrasonic sensor measures
the distance between the sensor
and the water surface.

| Configuration | Value |
|---|---|
| Sensor Model | HC-SR04 |
| Trigger Pin | GPIO25 |
| Echo Pin | GPIO26 |
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Range | 16.26 cm |

The firmware converts the measured
distance into a water level percentage.

---

## 6. Ultrasonic Sensor Testing Procedure

The following procedure was used
during the distance comparison test:

1. Position the ultrasonic sensor
   above the water container.
2. Add water to establish a selected
   water level.
3. Close the manual water outlet.
4. Allow the water surface to settle.
5. Measure the approximate distance
   between the sensor face and water
   surface using a ruler.
6. Record the reference distance.
7. Observe the Arduino Serial Monitor.
8. Record three to five sensor readings.
9. Calculate the mean sensor distance.
10. Compare the mean sensor distance
    with the reference distance.
11. Calculate the absolute error.
12. Calculate the percentage error.
13. Calculate the measurement agreement.
14. Repeat the procedure at different
    water levels.

Manual ruler alignment and reference
measurement uncertainty were not
quantified during the test.

---

## 7. Actual Ultrasonic Sensor Readings

Six distance comparison trials
were conducted on November 29, 2026.

| Trial | Reference Distance (cm) | Recorded Sensor Readings (cm) | Mean Distance (cm) |
|---|---:|---|---:|
| 1 | 15.00 | 15.37, 15.38, 15.38, 15.38, 15.38 | 15.378 |
| 2 | 12.00 | 12.30, 12.30, 12.28 | 12.293 |
| 3 | 9.70 | 9.21, 9.21, 9.21, 9.21, 9.21 | 9.210 |
| 4 | 19.00 | 19.26, 19.28, 19.26 | 19.267 |
| 5 | 3.90 | 3.94, 2.98, 2.97 | 3.297 |
| 6 | 6.00 | 5.92, 5.90, 5.90 | 5.907 |

A total of 22 individual sensor
readings were recorded across
the six comparison trials.

---

## 8. Ultrasonic Distance Comparison Results

| Trial | Reference (cm) | Mean Sensor Distance (cm) | Absolute Error (cm) | Percentage Error | Agreement |
|---|---:|---:|---:|---:|---:|
| 1 | 15.00 | 15.378 | 0.378 | 2.52% | 97.48% |
| 2 | 12.00 | 12.293 | 0.293 | 2.44% | 97.56% |
| 3 | 9.70 | 9.210 | 0.490 | 5.05% | 94.95% |
| 4 | 19.00 | 19.267 | 0.267 | 1.40% | 98.60% |
| 5 | 3.90 | 3.297 | 0.603 | 15.47% | 84.53% |
| 6 | 6.00 | 5.907 | 0.093 | 1.56% | 98.44% |

Percentage errors and agreement values
were calculated using unrounded mean
sensor readings where applicable.

Displayed values are rounded for
documentation purposes.

---

## 9. Sample Ultrasonic Error Calculation

### Trial 1

**Reference Distance:** 15.00 cm

**Recorded Sensor Readings:**

15.37, 15.38, 15.38, 15.38, 15.38 cm

### Step 1: Calculate Mean Distance

```text
Mean = (15.37 + 15.38 + 15.38 + 15.38 + 15.38) / 5

Mean = 15.378 cm
```

### Step 2: Calculate Absolute Error

```text
AE = |15.378 - 15.00|

AE = 0.378 cm
```

### Step 3: Calculate Percentage Error

```text
APE = (0.378 / 15.00) × 100

APE = 2.52%
```

### Step 4: Calculate Measurement Agreement

```text
MA = 100 - 2.52

MA = 97.48%
```

---
---

## 10. Ultrasonic Sensor Performance Summary

### 10.1 Results Across All Trials

| Performance Indicator | Result |
|---|---:|
| Total Comparison Trials | 6 |
| Total Individual Readings | 22 |
| Minimum Absolute Error | 0.093 cm |
| Maximum Absolute Error | 0.603 cm |
| Mean Absolute Error | Approximately 0.354 cm |
| Highest Measurement Agreement | 98.60% |
| Lowest Measurement Agreement | 84.53% |
| Mean Absolute Percentage Error | 4.74% |
| Mean Measurement Agreement | 95.26% |

### 10.2 Results Within the Calibrated Range

The calibrated distance range extends
from 5.90 cm to 22.16 cm.

Trials 1, 2, 3, 4, and 6 were
within this calibrated range based
on their reference distances.

| Performance Indicator | Result |
|---|---:|
| Number of Trials | 5 |
| Mean Absolute Percentage Error | 2.60% |
| Mean Measurement Agreement | 97.40% |
| Highest Measurement Agreement | 98.60% |
| Lowest Measurement Agreement | 94.95% |

The within-range result is presented
separately to describe performance
under the intended calibrated
operating conditions.

The result of Trial 5 remains included
in the complete testing record.

---

## 11. Analysis of Ultrasonic Trial 5

Trial 5 produced the lowest
measurement agreement among
the six recorded trials.

| Measurement | Result |
|---|---:|
| Reference Distance | 3.90 cm |
| Sensor Reading 1 | 3.94 cm |
| Sensor Reading 2 | 2.98 cm |
| Sensor Reading 3 | 2.97 cm |
| Mean Sensor Distance | 3.297 cm |
| Absolute Error | 0.603 cm |
| Percentage Error | 15.47% |
| Measurement Agreement | 84.53% |

The reference distance of 3.90 cm
was below the configured full
reference distance of 5.90 cm.

Therefore, the trial was outside
the calibrated water level range.

The recorded measurements also
showed greater variation than
the other trials.

Possible contributing factors include:

- Short sensor-to-water distance.
- Ultrasonic reflection behavior.
- Sensor alignment.
- Water surface conditions.
- Manual reference measurement uncertainty.

The specific cause of the variation
was not independently established.

---

## 12. Water Level Percentage Interpretation

The firmware calculates water level
using the following formula:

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
calculated water level is restricted
to a range of 0% to 100%.

| Reference Condition | Distance | Calculated Water Level |
|---|---:|---:|
| Empty reference | 22.16 cm | 0% |
| Full reference | 5.90 cm | 100% |
| Below full reference distance | Less than 5.90 cm | Clamped to 100% |
| Above empty reference distance | Greater than 22.16 cm | Clamped to 0% |

These values describe the behavior
of the configured conversion formula
for valid sensor measurements.

A displayed water level of 100%
represents the calibrated maximum
rather than the independently
verified physical capacity of
the water container.

The ultrasonic comparison results
evaluate distance measurement
agreement.

They must not be directly presented
as an independently verified water
level percentage accuracy rating.

---

## 13. Water Flow Sensor Configuration

The YF-S201 water flow sensor
generates electrical pulses when
water passes through its internal rotor.

| Configuration | Value |
|---|---|
| Sensor Model | YF-S201 |
| Sensor Type | Hall-effect water flow sensor |
| ESP32 Signal Pin | GPIO27 |
| Calibration Factor | 7.7167 |
| Pulses per Liter | 463.0 |

The ESP32 uses the detected pulses
to estimate flow rate and accumulated
water volume.

---

## 14. Water Flow Calibration Records

Three initial calibration trials
were conducted using nominal
one-liter reference collections.

| Trial | Reference Volume (L) | Duration (s) | Pulse Count | Pulses per Liter |
|---|---:|---:|---:|---:|
| 1 | 1.00 | 59.22 | 454 | 454 |
| 2 | 1.00 | 38.97 | 470 | 470 |
| 3 | 1.00 | 47.22 | 465 | 465 |
| Mean | 1.00 | 48.47 | 463 | 463 |

### Mean Pulses per Liter

```text
PPL = (454 + 470 + 465) / 3

PPL = 463 pulses/L
```

### Calibration Factor

```text
K = PPL / 60

K = 463 / 60

K = 7.7167 Hz per (L/min)
```

Where:

- PPL = Mean pulses per liter
- K = Flow sensor calibration factor
- 60 = Number of seconds per minute

These calibration records were
used to configure the firmware.

The calibration trials are not
included as independent volume
accuracy testing trials.

---

## 15. Independent Water Volume Comparison

### 15.1 Testing Purpose

To evaluate the accumulated water
volume measurement after the
sensor calibration parameters
were established.

### 15.2 Testing Date

November 29, 2026

### 15.3 Reference Materials

- Nominal 500 mL bottles.
- Nominal 1 L bottle.
- AgriMonitor prototype.
- YF-S201 water flow sensor.
- Manual water outlet.
- Arduino Serial Monitor or monitoring display.

### 15.4 Testing Procedure

1. Establish normal prototype operation.
2. Record the initial accumulated
   water volume.
3. Open the manual water outlet.
4. Collect water using the selected
   reference bottle.
5. Close the manual water outlet.
6. Record the final accumulated
   water volume.
7. Calculate the difference between
   the initial and final readings.
8. Convert the measured volume
   from liters to milliliters.
9. Compare the measured volume
   with the nominal reference volume.
10. Calculate the percentage error.
11. Calculate the measurement agreement.
12. Repeat the procedure for
    additional reference collections.

The ESP32 accumulated volume was
not reset between the five trials.

Collection time was not recorded
because the test was conducted
by one operator.

---

## 16. Actual Water Volume Testing Results

| Trial | Reference Volume (mL) | Initial Total (L) | Final Total (L) | Measured Volume (mL) |
|---|---:|---:|---:|---:|
| 1 | 500 | 0.000 | 0.438 | 438 |
| 2 | 500 | 0.438 | 0.905 | 467 |
| 3 | 500 | 0.905 | 1.365 | 460 |
| 4 | 500 | 1.365 | 1.819 | 454 |
| 5 | 1000 | 1.819 | 2.724 | 905 |
| Total | 3000 | - | - | 2724 |

Trial 1 involved intermittent
water flow.

The remaining trials represent
additional nominal reference
volume collections.

---

## 17. Water Volume Error and Agreement

| Trial | Reference (mL) | Measured (mL) | Absolute Error (mL) | Percentage Error | Agreement |
|---|---:|---:|---:|---:|---:|
| 1 | 500 | 438 | 62 | 12.40% | 87.60% |
| 2 | 500 | 467 | 33 | 6.60% | 93.40% |
| 3 | 500 | 460 | 40 | 8.00% | 92.00% |
| 4 | 500 | 454 | 46 | 9.20% | 90.80% |
| 5 | 1000 | 905 | 95 | 9.50% | 90.50% |

All five trials produced measured
volumes below the nominal
reference volumes.

---

## 18. Sample Water Volume Error Calculation

### Trial 1

- Reference Volume: 500 mL
- Initial Accumulated Volume: 0.000 L
- Final Accumulated Volume: 0.438 L

### Step 1: Calculate Measured Volume

```text
V = (Final Volume - Initial Volume) × 1000

V = (0.438 - 0.000) × 1000

V = 438 mL
```

### Step 2: Calculate Absolute Error

```text
AE = |438 - 500|

AE = 62 mL
```

### Step 3: Calculate Percentage Error

```text
APE = (62 / 500) × 100

APE = 12.40%
```

### Step 4: Calculate Measurement Agreement

```text
MA = 100 - 12.40

MA = 87.60%
```

---

## 19. Water Volume Performance Summary

| Performance Indicator | Result |
|---|---:|
| Number of Comparison Trials | 5 |
| Total Nominal Reference Volume | 3000 mL |
| Total Measured Volume | 2724 mL |
| Total Volume Difference | 276 mL |
| Minimum Absolute Error | 33 mL |
| Maximum Absolute Error | 95 mL |
| Mean Absolute Error | 55.2 mL |
| Highest Measurement Agreement | 93.40% |
| Lowest Measurement Agreement | 87.60% |
| Mean Absolute Percentage Error | 9.14% |
| Mean Measurement Agreement | 90.86% |

### 19.1 Mean Absolute Percentage Error

MAPE =

(12.40 + 6.60 + 8.00 + 9.20 + 9.50) / 5

MAPE = 9.14%

### 19.2 Mean Measurement Agreement

Mean Agreement =

(87.60 + 93.40 + 92.00 + 90.80 + 90.50) / 5

Mean Agreement = 90.86%

### 19.3 Aggregate Volume Error

Aggregate Error =

(|2724 - 3000| / 3000) x 100

Aggregate Error = 9.20%

### 19.4 Aggregate Volume Agreement

Aggregate Agreement = 100% - 9.20%

Aggregate Agreement = 90.80%

Mean measurement agreement and
aggregate volume agreement are
different indicators.

Mean agreement assigns equal weight
to each individual trial.

Aggregate agreement compares the
total measured volume with the
total nominal reference volume.

---

## 20. Water Volume Measurement Analysis

The five comparison trials showed
consistent under-recording relative
to the nominal reference volumes.

Possible contributing factors include:

- Low water pressure.
- Intermittent water flow.
- Flow sensor rotor behavior.
- Flow rate below the sensor's
  effective operating range.
- Sensor calibration limitations.
- Hose and fitting configuration.
- Uncertainty in the nominal
  bottle reference volumes.

These factors represent possible
contributors rather than confirmed
individual causes.

Additional controlled testing is
necessary to identify the primary
source of measurement error.

---

## 21. Flow Rate Accuracy Testing Status

The water flow sensor successfully
generated changing flow rate readings
during functional testing.

However, collection time was not
recorded during the five independent
water volume comparison trials.

Consequently, the actual reference
flow rate in liters per minute
could not be calculated for
these trials.

| Evaluation Category | Recorded Result | Status |
|---|---|---|
| Water Flow Detection | Positive and zero-flow conditions demonstrated | PASS |
| Accumulated Water Volume Comparison | Five independent volume trials conducted | COMPLETED |
| Independent Flow Rate Accuracy | Collection duration was not recorded | NOT VERIFIED |
| Long-Term Flow Measurement Stability | Formal continuous testing not documented | NOT VERIFIED |

The 90.86% mean volume agreement
must not be presented as an
independently verified flow rate
accuracy rating.

---

## 22. Combined Sensor Measurement Results

| Evaluation | Number of Trials | Mean Percentage Error | Mean Agreement |
|---|---:|---:|---:|
| Ultrasonic Distance - All Trials | 6 | 4.74% | 95.26% |
| Ultrasonic Distance - Within Calibrated Range | 5 | 2.60% | 97.40% |
| Accumulated Water Volume | 5 | 9.14% | 90.86% |

The within-range ultrasonic trials
are a subset of the six total
ultrasonic comparison trials.

The ultrasonic and water volume
results represent different
physical measurements.

They must not be combined into
a single overall system accuracy
percentage without an established
and justified evaluation methodology.

---

## 23. Sensor Measurement Agreement Visualization

### Ultrasonic Distance Agreement

| Trial | Agreement |
|---|---:|
| Trial 1 | 97.48% |
| Trial 2 | 97.56% |
| Trial 3 | 94.95% |
| Trial 4 | 98.60% |
| Trial 5 | 84.53% |
| Trial 6 | 98.44% |

### Water Volume Agreement

| Trial | Agreement |
|---|---:|
| Trial 1 | 87.60% |
| Trial 2 | 93.40% |
| Trial 3 | 92.00% |
| Trial 4 | 90.80% |
| Trial 5 | 90.50% |

These results illustrate the
variation in measurement agreement
across the recorded testing conditions.

---

## 24. Measurement Repeatability

The ultrasonic sensor produced
relatively consistent readings
during most fixed-level trials.

Trial 5 demonstrated greater
variation than the remaining
ultrasonic trials.

The water volume trials demonstrated
consistent under-recording relative
to their nominal reference volumes.

However, formal repeatability
testing using identical reference
conditions and calibrated instruments
was not completed.

The recorded observations provide
preliminary information about
measurement consistency.

---

## 25. Testing Acceptance Status

The original project testing plan
requires measurement performance
to be evaluated against suitable
reference measurements.

Formal numerical acceptance tolerances
were not established in the available
testing records.

| Evaluation | Recorded Result | Status |
|---|---|---|
| Ultrasonic Functional Operation | Distance measurements successfully generated | PASS |
| Ultrasonic Distance Comparison | Six comparison trials conducted | COMPLETED |
| Water Flow Functional Operation | Water movement and no-flow conditions detected | PASS |
| Water Flow Calibration | Three one-liter calibration trials conducted | COMPLETED |
| Water Volume Comparison | Five independent comparison trials conducted | COMPLETED |
| Independent Water Level Percentage Accuracy | Separate reference percentage testing unavailable | NOT VERIFIED |
| Independent Flow Rate Accuracy | Timed reference comparison unavailable | NOT VERIFIED |
| Formal Accuracy Acceptance | Numerical acceptance tolerances not established | NOT VERIFIED |
| Certified Measurement Accuracy | Certified reference testing not conducted | NOT VERIFIED |
| Long-Term Sensor Reliability | Formal continuous testing not documented | NOT VERIFIED |

Completed measurement comparisons
provide preliminary performance
information under controlled
prototype testing conditions.

Completion of a comparison test
does not automatically indicate
that the measurement satisfies
a formal acceptance tolerance.

Functional PASS classifications
apply only to demonstrated sensor
operation and do not represent
certified measurement accuracy.

---

## 26. Testing Evidence Requirements

The following supporting evidence
should be retained:

- Photographs of ruler-based
  reference distance measurements.
- Ultrasonic Serial Monitor screenshots.
- Recorded ultrasonic sensor readings.
- Water flow calibration records.
- Photographs of reference water bottles.
- Initial and final accumulated
  water volume screenshots.
- Water volume comparison records.
- Sensor configuration photographs.
- Measurement error computations.

Original evidence must correspond
to the recorded testing conditions.

Supporting files should be organized
inside the testing-evidence directory.

---

## 27. Measurement Testing Limitations

The sensor accuracy testing has
the following limitations:

- Testing was conducted using
  a controlled small-scale prototype.
- Manual ruler measurements have
  unquantified reference uncertainty.
- Nominal bottle volumes were not
  independently calibrated.
- The number of comparison trials
  was limited.
- Water surface movement may affect
  ultrasonic measurements.
- Short measurement distances may
  affect ultrasonic reading consistency.
- Low pressure and intermittent
  flow may affect water flow measurements.
- Collection time was not recorded
  during independent volume testing.
- Independent flow rate accuracy
  was not established.
- Formal numerical acceptance
  tolerances were not documented.
- Long-term sensor performance
  was not formally evaluated.
- Actual agricultural field conditions
  were not comprehensively tested.

The results must be interpreted
within these testing limitations.

---

## 28. Recommended Measurement Improvements

### 28.1 Ultrasonic Sensor Improvements

- Improve sensor mounting stability.
- Maintain appropriate sensor alignment.
- Avoid operation outside the
  calibrated water level range.
- Use a more reliable reference
  measuring instrument.
- Conduct additional repeated trials.
- Evaluate measurements under
  different water surface conditions.
- Investigate suitable filtering
  methods for unstable readings.

### 28.2 Water Flow Sensor Improvements

- Use a calibrated measuring container.
- Maintain consistent water flow.
- Evaluate different water pressures.
- Conduct additional calibration trials.
- Evaluate sensor performance at
  different flow rates.
- Record collection duration.
- Compare reference flow rates
  with average sensor flow rates.
- Investigate the observed volume
  under-recording.
- Conduct independent verification
  after any calibration adjustment.

### 28.3 General Testing Improvements

- Establish acceptance tolerances
  before additional testing.
- Increase the number of trials.
- Use calibrated reference instruments.
- Document environmental conditions.
- Record measurement uncertainty.
- Conduct long-duration monitoring.
- Evaluate performance under
  actual agricultural conditions.

---

## 29. Related Documentation

- [System Testing Plan](system-testing-plan.md)
- [Hardware Testing Results](hardware-testing-results.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [System Integration](../04-technical-implementation/system-integration.md)

---

## 30. Source Records

The sensor measurement results
were obtained from the project's
existing testing and implementation
documentation.

Primary documentary sources:

- AgriMonitor Final Implementation Report.
- Section C.1: Test Procedures and Calibration.
- Section C.2: Ultrasonic Distance Comparison.
- Section C.3: Water Volume Comparison.
- Recorded ultrasonic comparison trials
  dated November 29, 2026.
- Recorded water volume comparison trials
  dated November 29, 2026.
- Three recorded one-liter water flow
  calibration trials.

Additional summary statistics were
calculated from the recorded values.

---

## 31. Conclusion

The sensor measurement testing
provided preliminary performance
information for the HC-SR04
ultrasonic sensor and YF-S201
water flow sensor.

The ultrasonic sensor achieved
a mean distance measurement
agreement of 95.26% across
all six comparison trials.

Within the calibrated operating
range, the ultrasonic sensor
achieved a mean distance
measurement agreement of 97.40%.

The water volume comparison
produced a mean measurement
agreement of 90.86% across
five recorded trials.

The water volume results also
identified consistent under-recording
relative to the nominal
reference volumes.

These findings demonstrate
functional measurement capability
while identifying opportunities
for further calibration and
measurement improvements.

Additional controlled testing,
calibrated reference instruments,
and established acceptance
tolerances are necessary to
determine comprehensive sensor
accuracy and long-term performance.
