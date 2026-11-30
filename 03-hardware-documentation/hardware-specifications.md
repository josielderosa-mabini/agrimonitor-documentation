# AgriMonitor Hardware Specifications

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Introduction

This document presents the hardware components and
technical specifications of the AgriMonitor prototype.

The selected hardware components support water level
measurement, water flow measurement, embedded data
processing, wireless communication, and cloud-based
monitoring.

## 3. Hardware Component Overview

| Component | Quantity | Purpose |
|---|---:|---|
| ESP32 Development Board | 1 | Main processing and communication device |
| HC-SR04 Ultrasonic Sensor | 1 | Water level measurement |
| YF-S201 Water Flow Sensor | 1 | Water flow and volume measurement |
| 4-Channel HV/LV Logic Level Converter | 1 | Signal voltage conversion |
| Breadboard | 2 | Hardware integration |
| Jumper Wires | As required | Electrical connections |
| USB Cable | 1 | Programming and power delivery |
| USB Power Adapter | 1 | Independent prototype power supply |
| Water Container | 1 | Water level monitoring environment |
| PVC Transparent Hose | As required | Water flow pathway |
| Hose Fittings | As required | Water connection support |

## 4. ESP32 Development Board

### 4.1 Description

The ESP32 serves as the main microcontroller of
AgriMonitor.

It receives sensor signals, processes measurements,
establishes wireless connectivity, and transmits
monitoring information to Firebase Realtime Database.

### 4.2 Technical Specifications

| Specification | Description |
|---|---|
| Microcontroller Family | ESP32 |
| Detected Chip | ESP32-D0WD-V3 |
| Processor | Dual-core Xtensa LX6 |
| Maximum Processor Frequency | Up to 240 MHz |
| Logic Voltage | 3.3V |
| Wireless Connectivity | 2.4 GHz Wi-Fi |
| Wi-Fi Standard | IEEE 802.11 b/g/n |
| Bluetooth Capability | Bluetooth Classic and BLE |
| Programming Environment | Arduino IDE |
| Programming Language | C/C++ |
| Programming Interface | USB-to-Serial |
| Serial Monitor Baud Rate | 115200 |

The exact development board model, flash memory
capacity, and USB-to-Serial chip must be verified
from the physical board.

Bluetooth is supported by the ESP32 but is not
used as the primary communication method of
the current AgriMonitor prototype.

### 4.3 Functions in AgriMonitor

- Reads ultrasonic sensor measurements.
- Detects water flow sensor pulses.
- Calculates water level percentage.
- Calculates water flow rate.
- Calculates accumulated water volume.
- Determines water flow status.
- Establishes Wi-Fi connectivity.
- Communicates with Firebase.
- Provides a local HTTP monitoring interface.

### 4.4 GPIO Configuration

| GPIO Pin | Function |
|---|---|
| GPIO25 | HC-SR04 trigger signal |
| GPIO26 | HC-SR04 converted echo signal |
| GPIO27 | YF-S201 converted pulse signal |
| 3V3 | Logic level converter LV reference |
| 5V/VIN | Sensor power supply, subject to board configuration |
| GND | Common ground |

## 5. HC-SR04 Ultrasonic Sensor

### 5.1 Description

The HC-SR04 is a non-contact ultrasonic distance
sensor used to determine the water level inside
the prototype container.

It measures the distance between the sensor and
the water surface using reflected ultrasonic waves.

### 5.2 Typical Technical Specifications

| Specification | Description |
|---|---|
| Sensor Model | HC-SR04 |
| Sensor Type | Ultrasonic distance sensor |
| Operating Voltage | 5V DC |
| Typical Operating Current | Approximately 15 mA |
| Nominal Measurement Range | 2-400 cm |
| Ultrasonic Frequency | 40 kHz |
| Typical Measuring Angle | Approximately 15 degrees |
| Output Signal | Digital echo pulse |
| Trigger Signal | Digital pulse |
| Number of Pins | 4 |
| Measurement Method | Non-contact distance measurement |

These specifications represent commonly published
HC-SR04 module ratings and are not independently
measured performance results.

### 5.3 Pin Configuration

| Pin | Function | Connection |
|---|---|---|
| VCC | Power supply | 5V |
| TRIG | Trigger input | ESP32 GPIO25 |
| ECHO | Echo output | Logic level converter to GPIO26 |
| GND | Ground | Common ground |

### 5.4 Functions in AgriMonitor

- Measures the distance to the water surface.
- Supports water level percentage calculation.
- Detects changes in the available water level.
- Provides measurement data for dashboard monitoring.
- Supports low water level alert evaluation.

### 5.5 Calibration Configuration

| Parameter | Configured Value |
|---|---|
| Empty Container Distance | 22.16 cm |
| Full Container Distance | 5.90 cm |
| Minimum Displayed Water Level | 0% |
| Maximum Displayed Water Level | 100% |

### 5.6 Installation Requirements

The sensor must be positioned above the water
surface and properly aligned with the container.

The sensor should be protected from direct water
contact, excessive moisture, and physical
obstructions.

The standard HC-SR04 module is not designed
for direct immersion in water.

## 6. YF-S201 Water Flow Sensor

### 6.1 Description

The YF-S201 is a Hall-effect water flow sensor
used to measure water movement through a
compatible pipe or hose.

The sensor generates electrical pulses as its
internal rotating mechanism moves during
water flow.

### 6.2 Typical Technical Specifications

| Specification | Description |
|---|---|
| Sensor Model | YF-S201 |
| Sensor Type | Hall-effect water flow sensor |
| Operating Supply Used | 5V DC |
| Typical Rated Flow Range | 1-30 L/min |
| Nominal Connection Size | 1/2 inch |
| Output Signal | Digital pulse |
| Number of Wires | 3 |
| Measurement Method | Pulse-based flow measurement |
| Typical Nominal Calibration Factor | 7.5 Hz per L/min |

The listed specifications are typical model
ratings. Actual performance depends on the
specific sensor, installation, and calibration.

### 6.3 Wire Configuration

| Wire Color | Function | Connection |
|---|---|---|
| Red | Power supply | 5V |
| Black | Ground | Common ground |
| Yellow | Pulse signal | Logic level converter to GPIO27 |

### 6.4 Functions in AgriMonitor

- Detects water movement.
- Measures water flow rate in liters per minute.
- Calculates accumulated water volume.
- Determines FLOWING or NO FLOW status.
- Provides data for dashboard monitoring.
- Supports no-flow alert evaluation.

### 6.5 Calibration Configuration

| Parameter | Configured Value |
|---|---|
| Flow Calibration Factor | 7.7167 |
| Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Accumulated Water Unit | Liters |

The configured calibration values are used
instead of relying exclusively on the nominal
manufacturer conversion factor.

### 6.6 Installation Requirements

The sensor must be installed according to
the indicated water flow direction.

Compatible hoses and fittings must be used
to maintain secure connections and prevent
water leakage.

Stable water flow conditions are recommended
during measurement and calibration.

## 7. 4-Channel HV/LV Logic Level Converter

### 7.1 Description

The logic level converter provides signal voltage
compatibility between the 5V sensor circuits
and the 3.3V ESP32 input pins.

### 7.2 Technical Specifications

| Specification | Description |
|---|---|
| Component Type | Logic level converter |
| Number of Channels | 4 |
| High-Voltage Reference | 5V |
| Low-Voltage Reference | 3.3V |
| Ground Reference | Common ground |
| Function | Signal voltage conversion |

The exact converter model and circuit design
must be verified from the physical component.

### 7.3 Functions in AgriMonitor

- Converts the HC-SR04 echo signal.
- Converts the YF-S201 pulse signal.
- Provides signal voltage compatibility.
- Reduces the risk of incompatible voltage
  exposure to ESP32 input pins.

### 7.4 Connection Configuration

| Converter Connection | Purpose |
|---|---|
| HV | 5V reference |
| LV | 3.3V reference |
| GND | Common ground |
| HV/LV Signal Channel | HC-SR04 echo signal conversion |
| HV/LV Signal Channel | YF-S201 pulse signal conversion |

Separate matching channels are required
for each sensor signal.

The exact channel assignments must be
confirmed from the assembled prototype.

## 8. Breadboards

### 8.1 Description

Breadboards provide temporary electrical
connections for hardware development,
testing, and prototype integration.

### 8.2 Specifications

| Specification | Description |
|---|---|
| Component Type | Solderless breadboard |
| Quantity | 2 |
| Function | Temporary circuit connections |
| Connection Method | Jumper wires and component pins |

Two breadboards are used to provide sufficient
space for component placement and wiring.

The exact breadboard dimensions and number
of connection points must be verified.

## 9. Jumper Wires

Jumper wires provide electrical connections
between the ESP32, sensors, breadboards,
and logic level converter.

### 9.1 Available Types

| Jumper Wire Type | Purpose |
|---|---|
| Male-to-Male | Breadboard connections |
| Male-to-Female | Component-to-breadboard connections |
| Female-to-Female | Connections between compatible male header pins |

The prototype uses jumper wires compatible
with standard 2.54 mm header connections.

The required quantity depends on the final
hardware wiring configuration.

## 10. USB Cable

The USB cable is used for firmware uploading,
serial communication, and power delivery.

| Specification | Description |
|---|---|
| Component Type | USB cable |
| Function | Data communication and power delivery |
| Connected Device | ESP32 development board |

A data-capable USB cable is required for
firmware uploading.

## 11. USB Power Adapter

The USB power adapter allows the prototype
to operate independently of the development
computer.

| Specification | Description |
|---|---|
| Component Type | USB power adapter |
| Output Voltage | Verify from adapter label |
| Output Current | Verify from adapter label |
| Function | Continuous prototype power supply |

The adapter must provide a stable and suitable
power supply for the ESP32 and connected
hardware components.

## 12. Water Container

The water container provides a controlled
environment for water level monitoring
and prototype demonstration.

| Specification | Description |
|---|---|
| Component Type | Water storage container |
| Nominal Capacity | 5 liters |
| Approximate Container Height | 8.5 inches |
| Empty Calibration Distance | 22.16 cm |
| Full Calibration Distance | 5.90 cm |
| Function | Water level monitoring environment |

The calibration distances represent the
sensor-to-water measurement references
rather than the physical container height.

Water level percentage represents the
calibrated measurement range and does not
necessarily represent an exact percentage
of the container's total volume.

## 13. PVC Transparent Hose and Fittings

The PVC transparent hose provides a pathway
for water to pass through the YF-S201
water flow sensor.

| Specification | Description |
|---|---|
| Material | Transparent PVC |
| Hose Size Used During Testing | 3/8 inch |
| Available Hose Length | Approximately 5 meters |
| Function | Water transport |
| Connection Method | Compatible hose fittings |

The available hose length does not necessarily
represent the total length installed in the
final prototype.

The exact fitting dimensions must be checked
against the assembled water flow pathway.

## 14. Supporting Development Equipment

The following equipment supports hardware
development and testing but is not necessarily
part of the operating prototype.

| Equipment | Purpose |
|---|---|
| Laptop or Computer | Firmware development and uploading |
| Digital Multimeter | Voltage and continuity testing |
| Measuring Container | Reference water volume measurement |
| Measuring Tool | Water level calibration |
| Stopwatch or Timer | Flow calibration and testing |
| Arduino IDE Serial Monitor | Sensor reading verification |

## 15. Hardware Integration Summary

| Component | Supply or Interface | Main Function |
|---|---|---|
| ESP32 | USB power and 3.3V logic | Processing and communication |
| HC-SR04 | 5V and digital signals | Water level measurement |
| YF-S201 | 5V and pulse signals | Water flow measurement |
| Logic Level Converter | 5V HV and 3.3V LV | Signal voltage conversion |
| Breadboards | Electrical connections | Prototype integration |
| USB Power Adapter | Compatible USB output | Independent operation |
| Water Container | Physical water storage | Water level testing |
| Hose and Fittings | Water pathway | Water flow testing |

## 16. Hardware Selection Criteria

The hardware components were selected based on:

- Compatibility with the ESP32.
- Availability of wireless connectivity.
- Suitability for water monitoring.
- Affordable prototype development cost.
- Availability of programming libraries.
- Ease of hardware integration.
- Calibration capability.
- Availability of technical resources.
- Suitability for controlled prototype testing.

## 17. Hardware Safety Requirements

- Verify power supply voltage before operation.
- Disconnect power before changing wiring.
- Maintain a common ground connection.
- Avoid direct 5V signals to ESP32 GPIO pins.
- Use appropriate signal voltage conversion.
- Keep electrical components away from water.
- Secure all electrical and water connections.
- Prevent water leakage near electronic components.
- Use a suitable and undamaged power adapter.
- Protect sensors from unsuitable environmental conditions.

## 18. Hardware Limitations

The current AgriMonitor hardware is designed
for controlled prototype monitoring.

Its limitations include:

- Dependence on stable electrical power.
- Dependence on proper sensor calibration.
- Limited resistance to outdoor environmental conditions.
- Temporary breadboard-based electrical connections.
- Measurement of one water source.
- Measurement of one water flow point.
- No automatic water pump control.
- No automatic irrigation valve control.

Additional hardware improvements are required
before permanent agricultural field deployment.

## 19. Specification Verification

The technical specifications in this document
include typical component model ratings and
current prototype configuration values.

Manufacturer ratings must not be interpreted
as verified measurement accuracy or actual
prototype performance.

The following details require physical
component verification:

- Exact ESP32 development board model.
- ESP32 flash memory capacity.
- Logic level converter model.
- Logic level converter channel assignments.
- Breadboard dimensions.
- USB power adapter voltage and current ratings.
- Final hose and fitting dimensions.

Actual measurement performance must be
documented separately in the testing and
evaluation records.

## 20. Related Technical Resources

AgriMonitor System Repository:

https://github.com/josielderosa-mabini/agrimonitor

Related Documentation:

- [System Architecture](../02-system-architecture/system-architecture.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [System Process Flowchart](../02-system-architecture/system-process-flowchart.md)

## 21. Conclusion

The AgriMonitor hardware configuration integrates
an ESP32 microcontroller, ultrasonic sensor,
water flow sensor, logic level converter,
and supporting hardware components.

These components provide the physical foundation
for collecting, processing, and transmitting
irrigation monitoring information.

Proper installation, calibration, power supply,
and hardware protection are necessary for
reliable prototype operation.
