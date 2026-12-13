# AgriMonitor Hardware Wiring Diagram

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Introduction

This document presents the hardware wiring configuration
of the AgriMonitor prototype.

The hardware architecture integrates an ESP32
microcontroller, an HC-SR04 ultrasonic sensor,
a YF-S201 water flow sensor, and a 4-channel
HV/LV logic level converter.

The wiring configuration supports sensor measurements,
signal voltage compatibility, and embedded data processing.

## 3. Hardware Components

| Component | Quantity | Function |
|---|---|---|
| ESP32 Development Board | 1 | Main processing and communication device |
| HC-SR04 Ultrasonic Sensor | 1 | Water level measurement |
| YF-S201 Water Flow Sensor | 1 | Water flow and accumulated volume measurement |
| 4-Channel HV/LV Logic Level Converter | 1 | Signal voltage conversion |
| Breadboard | 1 | Hardware connections and power distribution |
| Jumper Wires | As required | Electrical connections |
| USB Cable | 1 | Power delivery and firmware uploading |
| 5V 2.4A USB Power Adapter | 1 | Independent prototype power supply |
| 5-Liter Water Container | 1 | Water level testing environment |
| PVC Hose and Fittings | 1 set | Water flow testing environment |

The listed components represent the
current AgriMonitor prototype
hardware configuration.

The prototype does not include
automatic water pumps, relay modules,
or automatic irrigation valves.

Components purchased during earlier
development stages are documented
separately in the Bill of Materials.

---

## 4. Hardware Wiring Diagram

The following diagram represents the intended
electrical connections based on the current
firmware pin assignments.

The exact physical breadboard layout and converter
channel assignments must be checked against the
assembled prototype.

```mermaid
flowchart TD

    P["5V 2.4A USB Power Adapter"]
    ESP["ESP32 Development Board"]

    V5["5V Power Supply Rail"]
    V3["3.3V Power Supply Rail"]
    GND["Common Ground"]

    HC["HC-SR04 Ultrasonic Sensor"]
    YF["YF-S201 Water Flow Sensor"]
    LC["4-Channel HV/LV Logic Level Converter"]

    P -->|"USB Power"| ESP

    ESP ---|"5V Supply"| V5
    ESP ---|"3V3"| V3
    ESP ---|"GND"| GND

    V5 ---|"VCC"| HC
    V5 ---|"Red Wire"| YF
    V5 ---|"HV"| LC

    V3 ---|"LV"| LC

    GND ---|"GND"| HC
    GND ---|"Black Wire"| YF
    GND ---|"GND"| LC

    ESP -->|"GPIO25 - TRIG"| HC

    HC -->|"ECHO Signal"| LC
    LC -->|"Converted ECHO - GPIO26"| ESP

    YF -->|"Yellow Signal Wire"| LC
    LC -->|"Converted Pulse - GPIO27"| ESP

    classDef power fill:#FFF3E0,stroke:#EF6C00,color:#E65100
    classDef controller fill:#E3F2FD,stroke:#1976D2,color:#0D47A1
    classDef sensor fill:#E8F5E9,stroke:#388E3C,color:#1B5E20
    classDef converter fill:#F3E5F5,stroke:#8E24AA,color:#4A148C

    class P,V5,V3,GND power
    class ESP controller
    class HC,YF sensor
    class LC converter
```

## 5. ESP32 GPIO Configuration

| ESP32 Pin | Connected Component | Function |
|---|---|---|
| GPIO25 | HC-SR04 TRIG | Ultrasonic trigger output |
| GPIO26 | HC-SR04 ECHO through logic level converter | Ultrasonic echo input |
| GPIO27 | YF-S201 signal through logic level converter | Water flow pulse input |
| 3V3 | Logic level converter LV | Low-voltage reference |
| 5V/VIN | 5V supply rail, subject to board configuration | Sensor power supply |
| GND | Common ground | Electrical reference |

The GPIO assignments are based on the current
AgriMonitor ESP32 firmware.

## 6. HC-SR04 Ultrasonic Sensor Wiring

The HC-SR04 measures the distance between the
sensor and the water surface.

### Pin Configuration

| HC-SR04 Pin | Connection |
|---|---|
| VCC | 5V supply |
| TRIG | ESP32 GPIO25 |
| ECHO | Logic level converter HV-side signal input |
| GND | Common ground |

The corresponding LV-side signal output of the
logic level converter connects to ESP32 GPIO26.

The ECHO signal must be converted to a voltage
compatible with the ESP32 input.

### Operating Principle

1. The ESP32 sends a trigger signal through GPIO25.
2. The ultrasonic sensor emits an ultrasonic pulse.
3. The pulse reflects from the water surface.
4. The sensor generates an echo signal.
5. The echo signal passes through voltage conversion.
6. The ESP32 receives the signal through GPIO26.
7. The firmware calculates the measured distance.
8. The distance is converted into water level percentage.

## 7. YF-S201 Water Flow Sensor Wiring

The YF-S201 generates electrical pulses when
water passes through its internal rotating mechanism.

### Wire Configuration

| Wire Color | Function | Connection |
|---|---|---|
| Red | Power supply | 5V supply |
| Black | Ground | Common ground |
| Yellow | Pulse signal | Logic level converter HV-side signal input |

The corresponding LV-side signal output of the
logic level converter connects to ESP32 GPIO27.

### Operating Principle

1. Water passes through the flow sensor.
2. The internal rotating mechanism produces pulses.
3. The signal is converted to a voltage compatible
   with the ESP32.
4. The ESP32 counts the pulses through GPIO27.
5. The firmware calculates water flow rate.
6. The firmware calculates accumulated water volume.
7. The system determines the water flow status.

## 8. Logic Level Converter Configuration

The ESP32 operates using 3.3V logic.

The logic level converter provides voltage
compatibility between the sensor signals
and the ESP32 input pins.

### Power Connections

| Converter Pin | Connection |
|---|---|
| HV | 5V supply |
| LV | ESP32 3V3 |
| GND | Common ground |

### Signal Connections

| Signal | HV Side | LV Side |
|---|---|---|
| HC-SR04 ECHO | Sensor ECHO output | ESP32 GPIO26 |
| YF-S201 Pulse | Sensor yellow wire | ESP32 GPIO27 |

Each sensor signal must use a separate matching
HV and LV channel.

The exact channel numbers must be verified against
the physical prototype.

### 8.1 Signal Voltage Conversion Verification

The logic level converter supports
voltage compatibility between the
sensor signals and the ESP32 inputs.

Functional ultrasonic measurements
and water flow pulse detection were
demonstrated during prototype testing.

| Evaluation | Verification Status |
|---|---|
| Ultrasonic sensor operation | PASS |
| Water flow pulse detection | PASS |
| Functional signal voltage conversion | PARTIALLY VERIFIED |
| Exact physical converter channel assignments | NOT VERIFIED |
| Complete signal voltage measurements | NOT VERIFIED |
| Signal waveform verification | NOT VERIFIED |

The available functional observations
support the operation of the
integrated hardware configuration.

However, complete electrical signal
characterization was not independently
documented.

Each sensor signal must use a separate
matching HV and LV converter channel.

The exact physical connections should
be checked before modifying or
reassembling the prototype.

---

## 9. Power Supply Configuration

### 9.1 Development Configuration

During hardware development and testing, the ESP32
was connected to a computer using a USB cable.

This configuration supported:

- Firmware uploading.
- Serial monitoring.
- Sensor testing.
- Calibration.
- Hardware troubleshooting.

### 9.2 Prototype Operating Configuration

The final AgriMonitor prototype uses
a USB power adapter to operate
independently of the development computer.

| Power Supply Parameter | Specification |
|---|---|
| Power Supply Type | USB Power Adapter |
| Rated Output Voltage | 5V |
| Rated Output Current | 2.4A |
| Connection Method | USB Cable |
| Operating Configuration | Independent ESP32 operation |

The USB power adapter supplies power
to the ESP32 and supports the connected
sensor hardware.

Independent prototype operation was
successfully demonstrated while the
development computer was turned off.

The monitoring device continued
transmitting sensor information
to Firebase Realtime Database.

The 5V 2.4A rating is based on the
power adapter label and does not
represent measured system current
consumption.

Actual power consumption and
long-duration power stability
were not formally measured.

### 9.3 Power Distribution

| Component | Required Supply |
|---|---|
| ESP32 | USB power input |
| HC-SR04 | 5V |
| YF-S201 | 5V |
| Logic Level Converter HV | 5V |
| Logic Level Converter LV | 3.3V |

The ESP32 board's 5V/VIN pin configuration must
be checked before using it to supply the sensors.

All connected components must share a common
ground reference.

## 10. Physical Sensor Installation

### 10.1 Water Level Sensor Installation

The HC-SR04 ultrasonic sensor is positioned
above the water container.

The sensor must face the water surface and
remain properly aligned during measurement.

Installation considerations include:

- Secure sensor mounting.
- Suitable measurement distance.
- Minimal physical obstructions.
- Protection from direct water contact.
- Reduced interference from water turbulence.

### 10.2 Water Flow Sensor Installation

The YF-S201 is connected to a compatible
water pipe or hose.

Installation considerations include:

- Correct water flow direction.
- Suitable hose and fitting dimensions.
- Secure connections.
- Prevention of water leakage.
- Stable water flow during testing.

The flow direction should follow the arrow
indicated on the sensor housing.

### 10.3 Electronics Placement

### 10.3 Electronics Placement

The ESP32, breadboard, logic level
converter, and electrical connections
must be positioned away from direct
water exposure.

The current prototype uses one
breadboard for temporary electrical
connections and power distribution.

The prototype should be placed
on a stable surface during testing
and demonstration.

Electrical components should be
positioned separately from the
water container, hose connections,
and potential leakage areas.

The current prototype does not
include a certified waterproof
electronics enclosure.

Additional protective measures
are required before permanent
outdoor agricultural installation.

## 11. Hardware and Firmware Integration

The firmware uses the following GPIO assignments:

```cpp
#define TRIG_PIN 25
#define ECHO_PIN 26
#define FLOW_PIN 27
```

These definitions illustrate the required GPIO
assignments. The actual variable or constant names
may differ in the complete firmware.

The firmware processes ultrasonic measurements
and water flow pulses before transmitting the
calculated values to Firebase Realtime Database.

## 12. Calibration Configuration

| Calibration Parameter | Configured Value |
|---|---|
| Empty Container Distance | 22.16 cm |
| Full Container Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Flow Calibration Factor | 7.7167 Hz per (L/min) |
| Pulses per Liter | 463.0 |
| Sensor Reading Interval | 1 second |
| Firebase Upload Interval | 5 seconds |

### 12.1 Water Level Calibration

The water level calibration values
are specific to the current
prototype container and sensor
installation.

The calibrated distance span
is calculated using:

```text
Calibrated Distance Span
= Empty Distance - Full Distance
= 22.16 - 5.90
= 16.26 cm
```

The calculated water level percentage
represents the calibrated water
height range rather than a direct
measurement of total container volume.

### 12.2 Water Flow Calibration

The water flow calibration values
were obtained from three one-liter
calibration trials.

| Trial | Reference Volume | Recorded Pulses |
|---|---:|---:|
| 1 | 1 liter | 454 |
| 2 | 1 liter | 470 |
| 3 | 1 liter | 465 |
| Mean | 1 liter | 463 |

The pulses-per-liter value is
calculated using:

```text
Pulses per Liter
= (454 + 470 + 465) / 3
= 463 pulses/L
```

The flow calibration factor is
calculated using:

```text
Flow Calibration Factor
= 463 / 60
= 7.7167 Hz per (L/min)
```

### 12.3 Calibration and Measurement Verification

| Evaluation | Recorded Result | Status |
|---|---|---|
| Ultrasonic distance comparison | 95.26% mean measurement agreement across six trials | COMPLETED |
| Ultrasonic distance comparison within calibrated range | 97.40% mean measurement agreement across five trials | COMPLETED |
| Water flow sensor calibration | 463 pulses per liter | COMPLETED |
| Independent accumulated volume comparison | 90.86% mean measurement agreement | COMPLETED |
| Independent water level percentage accuracy | Formal comparison unavailable | NOT VERIFIED |
| Independent flow rate accuracy | Timed reference comparison unavailable | NOT VERIFIED |

The measurement agreement values
describe the recorded prototype
testing results and do not represent
certified sensor accuracy.

Recalibration may be required when
changing the container, sensor,
hose, or installation.

The configured sensor reading and
Firebase upload intervals do not
represent independently measured
communication timing.

---

## 13. Hardware Verification Checklist

The following items should be verified before
operating the prototype:

- [ ] ESP32 receives a suitable power supply.
- [ ] HC-SR04 receives the required supply voltage.
- [ ] YF-S201 receives the required supply voltage.
- [ ] All components share a common ground.
- [ ] Logic level converter HV is connected to 5V.
- [ ] Logic level converter LV is connected to 3.3V.
- [ ] HC-SR04 TRIG is connected to GPIO25.
- [ ] Converted HC-SR04 ECHO is connected to GPIO26.
- [ ] Converted YF-S201 signal is connected to GPIO27.
- [ ] Jumper wires are securely connected.
- [ ] Sensor installation is stable.
- [ ] Water connections do not leak.
- [ ] Electrical components are protected from water.
- [ ] Sensor readings are available through the firmware.

This checklist represents verification requirements
and does not indicate completed test results.

### 13.1 Recorded Hardware Verification Results

| Hardware Evaluation | Recorded Result | Status |
|---|---|---|
| ESP32 power supply operation | Device successfully powered and operated | PASS |
| Firmware compilation | Successful compilation recorded | PASS |
| Firmware uploading | Successful firmware upload recorded | PASS |
| Serial communication | Sensor readings displayed through Serial Monitor | PASS |
| HC-SR04 operation | Functional ultrasonic measurements demonstrated | PASS |
| YF-S201 operation | Functional water flow pulse detection demonstrated | PASS |
| Logic level converter operation | Functional sensor integration demonstrated; complete electrical characterization unavailable | PARTIALLY VERIFIED |
| Electrical connection verification | Functional connections demonstrated; complete physical inspection records unavailable | PARTIALLY VERIFIED |
| Independent USB power operation | Prototype operated without laptop connection | PASS |
| Water leakage verification | Formal leakage testing records unavailable | NOT VERIFIED |

### 13.2 Hardware Verification Summary

| Status | Number of Test Cases |
|---|---:|
| Total Listed Hardware Test Cases | 10 |
| PASS | 7 |
| PARTIALLY VERIFIED | 2 |
| NOT VERIFIED | 1 |
| Recorded Final FAIL | 0 |

The recorded observations demonstrate
functional hardware integration under
controlled prototype conditions.

The absence of recorded final failures
does not establish that the hardware
is free from electrical, mechanical,
or installation-related defects.

The results are based on existing
hardware testing records and do not
represent additional independent
experiments.

The pre-operation checklist should
still be completed whenever the
prototype is modified, transported,
or reassembled.

---

## 14. Hardware Safety Considerations

The following safety precautions
must be observed during prototype
assembly, testing, and operation:

- Disconnect the power supply before
  modifying electrical connections.

- Do not connect 5V sensor signals
  directly to ESP32 GPIO inputs.

- Verify supply voltages using
  a suitable multimeter.

- Check the ESP32 board's power pin
  configuration before connecting
  the sensor power supply.

- Verify the HV and LV connections
  of the logic level converter.

- Use separate matching converter
  channels for the ultrasonic echo
  and water flow pulse signals.

- Maintain a common ground reference
  between connected components.

- Check the polarity of all
  power connections.

- Avoid loose, damaged, or exposed
  electrical connections.

- Prevent accidental contact between
  the 5V and 3.3V supply rails.

- Keep the ESP32, breadboard,
  and logic level converter away
  from direct water exposure.

- Do not immerse the HC-SR04
  ultrasonic sensor in water.

- Inspect hose and fitting connections
  before allowing water to flow.

- Use a suitable and undamaged
  USB power adapter.

- Keep the power adapter and
  electrical outlet dry.

- If water reaches electrical
  components, disconnect power
  from a safe and dry location
  before handling the prototype.

- Do not operate the prototype
  unattended in an unprotected
  outdoor environment.

The current prototype is intended
for controlled testing and
academic demonstration.

Additional electrical protection,
water-resistant components, and
installation verification are
required for permanent deployment.

---

## 15. Hardware Limitations

The current AgriMonitor hardware
configuration has the following
limitations:

- Uses one breadboard and jumper
  wires for temporary electrical
  connections.

- Requires a stable and suitable
  electrical power supply.

- Supports one water level
  monitoring location.

- Supports one water flow
  monitoring location.

- Sensor measurement performance
  depends on calibration and
  physical installation.

- The HC-SR04 ultrasonic sensor
  requires protection from direct
  water exposure.

- Complete converter signal voltage
  and waveform measurements were
  not independently documented.

- Exact physical converter channel
  assignments require confirmation.

- Formal water leakage testing
  was not independently documented.

- Actual electrical current
  consumption was not formally
  measured.

- Independent water level percentage
  accuracy was not established.

- Independent flow rate accuracy
  was not established.

- Long-duration hardware reliability
  was not formally evaluated.

- The prototype does not include
  a certified waterproof enclosure.

- Actual agricultural field
  deployment remains unverified.

- Automatic water pump control,
  relay modules, and automatic
  irrigation valve control are
  not implemented.

The current hardware configuration
is suitable for controlled
prototype testing and demonstration.

Further improvements may include
a protective enclosure, permanent
circuit connections, weather-resistant
sensors, and additional electrical
protection.

---

## 16. Related Technical Resources

The complete ESP32 firmware, hardware configuration,
and wiring instructions are maintained in the
AgriMonitor System Repository.

https://github.com/josielderosa-mabini/agrimonitor

### Related Documentation

- [System Architecture](system-architecture.md)
- [Data Flow Diagram](data-flow-diagram.md)
- [System Process Flowchart](system-process-flowchart.md)
- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Bill of Materials](../03-hardware-documentation/bill-of-materials.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Microcontroller Documentation](../03-hardware-documentation/microcontroller-documentation.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)

### System Repository Technical Resources

- [ESP32 Firmware](https://github.com/josielderosa-mabini/agrimonitor/blob/main/firmware/AgriMonitor/AgriMonitor.ino)
- [Pin Configuration](https://github.com/josielderosa-mabini/agrimonitor/blob/main/hardware/pin-configuration.md)
- [Wiring Guide](https://github.com/josielderosa-mabini/agrimonitor/blob/main/hardware/wiring-guide.md)
- [Installation Guide](https://github.com/josielderosa-mabini/agrimonitor/blob/main/setup/installation-guide.md)

## 17. Conclusion

The AgriMonitor hardware wiring configuration
integrates the ESP32, ultrasonic sensor, water
flow sensor, logic level converter, and power supply.

Proper wiring, voltage compatibility, sensor
installation, and calibration are necessary
for reliable prototype operation.

The hardware configuration supports the collection
and processing of irrigation water level and
flow measurements.
