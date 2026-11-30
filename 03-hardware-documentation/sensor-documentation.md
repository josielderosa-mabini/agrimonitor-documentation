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

The general ultrasonic distance formula is:

Distance (cm) = (Echo Duration x 0.0343) / 2

Where:

- Echo Duration is measured in microseconds.
- 0.0343 cm per microsecond represents the
  approximate speed of sound at room temperature.
- Division by two accounts for the travel
  of sound toward the surface and back.

### 3.6 Water Level Calibration

The following calibration values are used
in the AgriMonitor firmware:

| Calibration Parameter | Value |
|---|---:|
| Empty Distance | 22.16 cm |
| Full Distance | 5.90 cm |
| Calibrated Measurement Range | 16.26 cm |

These values represent the reference distances
used to calculate the water level percentage
of the prototype container.

### 3.7 Water Level Percentage Formula

Water Level (%) =

((Empty Distance - Measured Distance) /
(Empty Distance - Full Distance)) x 100

The calculated percentage is limited to
a range of 0% to 100%.

| Water Level | Interpretation |
|---|---|
| 0% | Calibrated empty level |
| 1-99% | Intermediate water level |
| 100% | Calibrated full level |

The percentage represents the relative water
height within the calibrated measurement range.

It does not necessarily represent the exact
percentage of water volume in the container.

### 3.8 Invalid Measurements

Measurements may be considered invalid when:

- No echo signal is received.
- The echo measurement times out.
- The measured distance is outside the
  accepted sensor range.
- An obstruction interferes with the signal.

Invalid readings should not be interpreted
as an actual empty water container.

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

The AgriMonitor firmware uses the following
calibration parameters:

| Calibration Parameter | Value |
|---|---:|
| Nominal Calibration Factor | 7.5 |
| Updated Calibration Factor | 7.7167 |
| Calibrated Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Total Water Unit | L |

The updated calibration parameters are used
to estimate water flow and accumulated volume
based on the prototype calibration procedure.

### 4.6 Flow Rate Formula

Pulse Frequency (Hz) = Pulse Count / Elapsed Time (s)

Flow Rate (L/min) = Pulse Frequency / 7.7167

Example:

If the sensor produces 35 pulses within
one second:

Flow Rate = 35 / 7.7167

Flow Rate = approximately 4.54 L/min

This example illustrates the calculation
and does not represent a separate test result.

### 4.7 Total Water Volume Formula

Total Water Volume (L) = Total Pulses / 463.0

Example:

If the accumulated pulse count is 463:

Total Water Volume = 463 / 463.0

Total Water Volume = 1.00 L

The accumulated water volume represents
the estimated amount of water that passed
through the sensor during the monitoring session.

The accumulated value resets when the
ESP32 restarts.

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

A four-channel logic level converter is used
to provide voltage compatibility between
the sensors and the ESP32 microcontroller.

| Converter Connection | Voltage or Function |
|---|---|
| HV | 5V |
| LV | 3.3V |
| GND | Common ground |
| High-Voltage Signal Side | Sensor output signals |
| Low-Voltage Signal Side | ESP32 input signals |

The ultrasonic echo signal and water flow
pulse signal use separate conversion channels.

The converter helps protect the ESP32
from incompatible signal voltage levels.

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

| Operation | Interval |
|---|---|
| Sensor Measurement | 1 second |
| Firebase Data Transmission | 5 seconds |

Sensor measurements are processed locally
by the ESP32 before being transmitted
to the cloud database.

Actual transmission timing may be affected
by network availability, authentication,
and connection conditions.

---

## 9. Sensor Data Output

| Data Field | Description | Unit |
|---|---|---|
| distance | Distance from sensor to water surface | cm |
| waterLevel | Calculated water level | % |
| flowRate | Current water flow rate | L/min |
| totalWater | Accumulated water volume | L |
| status | Current flow condition | Text |
| lastUpdated | Latest database update timestamp | Milliseconds |

The processed sensor data is transmitted
to the sensorData node of the Firebase
Realtime Database.

---

## 10. Sensor Verification Procedures

### 10.1 Ultrasonic Sensor Verification

- Observe the readings at the calibrated empty level.
- Observe the readings at the calibrated full level.
- Compare intermediate readings with reference distances.
- Check the response when water is added or removed.
- Observe measurement stability.
- Check the handling of invalid readings.

### 10.2 Water Flow Sensor Verification

- Observe the sensor readings without water flow.
- Allow water to pass through the sensor.
- Check whether electrical pulses are detected.
- Compare the measured volume with a reference container.
- Observe the readings at different flow rates.
- Verify the accumulated water volume.
- Check the status when water flow stops.

Actual test results and supporting evidence
are documented separately in the testing
and evaluation records.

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

The sensor configuration is designed for
a controlled small-scale irrigation
monitoring prototype.

The system does not include:

- Automatic water pump control.
- Automatic valve operation.
- Multiple irrigation monitoring locations.
- Soil moisture monitoring.
- Automatic irrigation scheduling.

The system provides monitoring information
and web-based alerts to support manual
decision-making.

---

## 15. Related Documentation

- [Hardware Specifications](hardware-specifications.md)
- [Bill of Materials](bill-of-materials.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [AgriMonitor System Repository](https://github.com/josielderosa-mabini/agrimonitor)

---

## 16. Conclusion

The HC-SR04 ultrasonic sensor and YF-S201
water flow sensor serve as the primary
measurement devices of AgriMonitor.

Through sensor calibration, ESP32 data
processing, Wi-Fi communication, and
Firebase integration, the system provides
water level and water flow information
through a web-based monitoring dashboard.

Proper installation, calibration, and
testing are necessary to maintain reliable
sensor performance.
