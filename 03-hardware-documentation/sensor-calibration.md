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

The following values are implemented
in the current AgriMonitor firmware:

| Calibration Parameter | Value |
|---|---:|
| Empty Distance | 22.16 cm |
| Full Distance | 5.90 cm |
| Calibrated Measurement Range | 16.26 cm |
| Minimum Water Level | 0% |
| Maximum Water Level | 100% |

The calibrated measurement range is calculated
by subtracting the full reference distance
from the empty reference distance.

Measurement Range = 22.16 - 5.90

Measurement Range = 16.26 cm

### 4.4 Water Level Calculation

The water level percentage is calculated
using the following formula:

Water Level (%) =

((Empty Distance - Measured Distance) /
(Empty Distance - Full Distance)) x 100

The calculated percentage is restricted
to a range of 0% to 100%.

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

An ultrasonic measurement may be invalid
when:

- No echo signal is detected.
- The measurement exceeds the echo timeout.
- The measured distance is outside the
  accepted sensor range.
- An obstruction affects the reflected signal.

Invalid measurements must be distinguished
from valid readings representing an empty
water container.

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

The nominal calibration factor used as
the initial reference was 7.5.

This corresponds to approximately
450 pulses per liter.

However, the actual number of pulses may
vary depending on the sensor characteristics,
water pressure, flow rate, and installation
conditions.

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

Three calibration trials were conducted
using a reference water volume of one liter
per trial.

| Trial | Water Volume (L) | Duration (s) | Total Pulses | Actual Flow Rate (L/min) | Pulses per Liter | Calibration Factor |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 1.00 | 59.22 | 454 | 1.01 | 454 | 7.5667 |
| 2 | 1.00 | 38.97 | 470 | 1.54 | 470 | 7.8333 |
| 3 | 1.00 | 47.22 | 465 | 1.27 | 465 | 7.7500 |
| **Average** | **1.00** | **48.47** | **463** | **1.27** | **463** | **7.7167** |

The recorded pulse counts were used to
determine the updated calibration parameters
for the water flow sensor.

Supporting serial monitor records and
calibration evidence should be maintained
with the testing documentation.

---

## 7. Calibration Computations

### 7.1 Actual Flow Rate

Actual Flow Rate (L/min) =

(Water Volume in Liters / Duration in Seconds) x 60

Trial 1:

Actual Flow Rate = (1.00 / 59.22) x 60

Actual Flow Rate = approximately 1.01 L/min

Trial 2:

Actual Flow Rate = (1.00 / 38.97) x 60

Actual Flow Rate = approximately 1.54 L/min

Trial 3:

Actual Flow Rate = (1.00 / 47.22) x 60

Actual Flow Rate = approximately 1.27 L/min

### 7.2 Pulses per Liter

Pulses per Liter = Total Pulses / Water Volume

Trial 1:

454 / 1.00 = 454 pulses/L

Trial 2:

470 / 1.00 = 470 pulses/L

Trial 3:

465 / 1.00 = 465 pulses/L

### 7.3 Average Pulses per Liter

Average Pulses per Liter =

(454 + 470 + 465) / 3

Average Pulses per Liter = 1389 / 3

Average Pulses per Liter = 463.0

### 7.4 Calibration Factor

Calibration Factor = Pulses per Liter / 60

Trial 1:

454 / 60 = 7.5667

Trial 2:

470 / 60 = 7.8333

Trial 3:

465 / 60 = 7.7500

### 7.5 Average Calibration Factor

Average Calibration Factor = 463.0 / 60

Average Calibration Factor = 7.7167

---

## 8. Final Water Flow Calibration Parameters

| Parameter | Initial Reference | Updated Value |
|---|---:|---:|
| Calibration Factor | 7.5 | 7.7167 |
| Pulses per Liter | 450 | 463.0 |

The updated calibration values are implemented
in the AgriMonitor firmware.

The difference between the nominal and
updated calibration values demonstrates
the importance of calibrating the sensor
under the prototype installation conditions.

The calibration adjustment alone does not
establish the overall accuracy of the system.

---

## 9. Flow Rate and Volume Calculations

### 9.1 Flow Rate Calculation

Pulse Frequency (Hz) =

Pulse Count / Elapsed Time in Seconds

Flow Rate (L/min) =

Pulse Frequency / 7.7167

### 9.2 Total Water Volume Calculation

Total Water Volume (L) =

Accumulated Pulse Count / 463.0

The accumulated water volume represents
the estimated water passing through the
sensor during the current operating session.

The accumulated value resets when the
ESP32 restarts.

---

## 10. Firmware Calibration Configuration

The current firmware uses the following
sensor calibration parameters:

| Sensor | Parameter | Configured Value |
|---|---|---:|
| HC-SR04 | Empty Distance | 22.16 cm |
| HC-SR04 | Full Distance | 5.90 cm |
| YF-S201 | Calibration Factor | 7.7167 |
| YF-S201 | Pulses per Liter | 463.0 |

These parameters are used during continuous
sensor data processing.

The ESP32 processes sensor measurements
every second and attempts to transmit the
latest readings to Firebase every five seconds.

---

## 11. Calibration Verification

After applying the calibration parameters,
the following verification procedures
are recommended:

### 11.1 Water Level Verification

- Compare measured distances with
  reference distance measurements.
- Observe readings at empty and full levels.
- Observe readings at intermediate levels.
- Check the stability of repeated measurements.
- Verify the handling of invalid readings.

### 11.2 Water Flow Verification

- Pass a known water volume through the sensor.
- Compare the calculated volume with the
  reference water volume.
- Observe readings at different flow rates.
- Verify the accumulated water volume.
- Confirm the response when water flow stops.

Verification results must be documented
separately from the calibration trials.

---

## 12. Measurement Error Calculation

Measurement error can be evaluated using
the following formula:

Percentage Error (%) =

(Absolute Difference Between Measured Value
and Reference Value / Reference Value) x 100

The reference value must be greater than zero
when calculating percentage error.

For zero-reference conditions, absolute error
or direct status verification may be used.

Measurement accuracy should be evaluated
using independent verification trials.

The calibration results alone are not
sufficient to establish a final accuracy
percentage for the entire system.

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

The calibration procedures were designed
for the controlled AgriMonitor prototype.

The water flow calibration consists of
three recorded trials using a reference
volume of one liter per trial.

The resulting calibration parameters may
not represent performance under all possible
irrigation conditions.

Additional independent testing is required
to establish measurement accuracy,
repeatability, and long-term reliability.

The ultrasonic reference values are based
on the current firmware configuration.
Separate measurement records are required
to establish ultrasonic sensor accuracy.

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

- [Hardware Specifications](hardware-specifications.md)
- [Sensor Documentation](sensor-documentation.md)
- [Microcontroller Documentation](microcontroller-documentation.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [ESP32 Firmware Source Code](https://github.com/josielderosa-mabini/agrimonitor/blob/main/firmware/AgriMonitor/AgriMonitor.ino)

---

## 18. Conclusion

Sensor calibration establishes the measurement
parameters used by the AgriMonitor system.

The HC-SR04 ultrasonic sensor uses configured
empty and full reference distances of
22.16 cm and 5.90 cm, respectively.

The YF-S201 water flow sensor uses an
updated calibration factor of 7.7167
and an average of 463.0 pulses per liter.

These calibration parameters support
the conversion of raw sensor measurements
into meaningful monitoring information.

Further verification and testing are necessary
to evaluate the overall measurement performance
of the prototype.
