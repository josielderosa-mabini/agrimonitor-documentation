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
| Breadboard | 1 | Hardware integration |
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
|---|---:|
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Minimum Accepted Sensor Distance | 2 cm |
| Maximum Accepted Sensor Distance | 400 cm |
| Echo Timeout | 30,000 microseconds |
| Minimum Calculated Water Level | 0% |
| Maximum Calculated Water Level | 100% |

The calibrated distance span is
calculated as follows:

```text
DS = 22.16 - 5.90

DS = 16.26 cm
```

The water level percentage is
calculated using the following
configured relationship:

```text
WL = ((22.16 - d) / 16.26) x 100
```

Where:

- WL = Calculated water level percentage.
- d = Measured ultrasonic distance in centimeters.

Valid calculated percentages are
limited to the range of 0% to 100%.

The calculated percentage represents
relative water height within the
calibrated container range.

### 5.5.1 Recorded Measurement Performance

| Evaluation | Recorded Result |
|---|---:|
| Reference Distance Comparison Trials | 6 |
| Mean Measurement Agreement | 95.26% |
| Mean Absolute Percentage Error | 4.74% |
| Trials Within Calibrated Range | 5 |
| Within-Range Measurement Agreement | 97.40% |
| Within-Range Mean Absolute Percentage Error | 2.60% |

These results represent ultrasonic
distance measurement comparisons.

They do not independently establish
water level percentage accuracy
or certified sensor accuracy.

Detailed measurements are documented
in the Sensor Accuracy Testing
document.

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
|---|---:|
| Nominal Calibration Factor | 7.5 Hz per (L/min) |
| Nominal Pulses per Liter | 450 |
| Updated Calibration Factor | 7.7167 Hz per (L/min) |
| Updated Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Accumulated Water Unit | Liters |

The updated calibration parameters
were obtained from three recorded
one-liter calibration trials.

### 6.5.1 Recorded Calibration Results

| Trial | Reference Volume | Recorded Pulses |
|---|---:|---:|
| 1 | 1.000 L | 454 |
| 2 | 1.000 L | 470 |
| 3 | 1.000 L | 465 |
| Average | 1.000 L | 463 |

Average pulses per liter:

```text
PPL = (454 + 470 + 465) / 3

PPL = 463 pulses/L
```

Updated calibration factor:

```text
K = 463 / 60

K = approximately 7.7167
```

### 6.5.2 Post-Calibration Measurement Performance

| Evaluation | Recorded Result |
|---|---:|
| Independent Volume Comparison Trials | 5 |
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Total Volume Difference | 0.276 L |
| Mean Measurement Agreement | 90.86% |
| Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |

All five volume comparison trials
under-recorded the reference
water volume.

The recorded results describe
water volume measurement performance
under the documented prototype
testing conditions.

Independent flow rate accuracy
in liters per minute remains
NOT VERIFIED.

Accumulated water volume resets
when the ESP32 restarts.

Detailed calibration and measurement
comparison records are maintained
in the Sensor Calibration and
Sensor Accuracy Testing documents.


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
| Separate HV/LV Channel | HC-SR04 echo signal conversion |
| Separate HV/LV Channel | YF-S201 pulse signal conversion |

### 7.4.1 Integrated Signal Connections

| Sensor Signal | Signal Path | ESP32 Input |
|---|---|---|
| HC-SR04 ECHO | Logic level converter | GPIO26 |
| YF-S201 Yellow Signal Wire | Logic level converter | GPIO27 |

Separate matching converter channels
are used for the sensor signals.

The exact converter channel numbers
were not recorded in the available
hardware documentation.

### 7.4.2 Hardware Verification

| Evaluation | Status |
|---|---|
| Logic Level Converter Integration | PASS |
| Functional Ultrasonic Signal Detection | PASS |
| Functional Water Flow Pulse Detection | PASS |
| Complete Electrical Signal Verification | NOT VERIFIED |
| Exact Converter Channel Documentation | NOT VERIFIED |

Successful sensor operation demonstrates
functional signal integration.

Complete signal voltage levels,
waveform characteristics, and
electrical switching performance
were not formally measured.

Overall Signal Voltage Compatibility
Verification:

PARTIALLY VERIFIED

## 8. Breadboard

### 8.1 Description

A breadboard provides temporary electrical connections
for hardware development, testing, and prototype
integration.

### 8.2 Specifications

| Specification | Description |
|---|---|
| Component Type | Solderless breadboard |
| Quantity | 1 |
| Function | Temporary circuit connections |
| Connection Method | Jumper wires and component pins |

One breadboard is used for hardware integration
in the current AgriMonitor prototype.


## 9. Jumper Wires

Jumper wires provide electrical connections
between the ESP32, sensors, breadboards,
and logic level converter.

## 9. Jumper Wires

Jumper wires provide electrical
connections between the ESP32,
sensors, breadboard, and logic
level converter.

### 9.1 Available Types

| Jumper Wire Type | Purpose |
|---|---|
| Male-to-Male | Breadboard connections |
| Male-to-Female | Component-to-breadboard connections |
| Female-to-Female | Connections between compatible male header pins |

### 9.2 Connection Specifications

| Specification | Description |
|---|---|
| Header Compatibility | 2.54 mm |
| Connection Type | Removable electrical connections |
| Quantity | As required |
| Application | Prototype hardware integration |

The prototype uses jumper wires
compatible with standard 2.54 mm
header connections.

The required number of individual
jumper wires depends on the
assembled hardware configuration.

All connections must remain secure
during prototype operation.

Loose or incompatible connections
may affect sensor readings,
power delivery, and communication
reliability.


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

The USB power adapter allows
the AgriMonitor prototype to
operate independently of the
development computer.

### 11.1 Actual Power Adapter Specifications

| Specification | Description |
|---|---|
| Component Type | USB power adapter |
| Quantity | 1 |
| Rated Output Voltage | 5V DC |
| Rated Output Current | 2.4A |
| Power Connection | ESP32 USB port |
| Function | Independent prototype power supply |

The voltage and current ratings
are based on the power adapter
label.

The rated output current does
not represent the actual current
consumption of the prototype.

### 11.2 Development Power Configuration

During firmware development,
sensor calibration, and serial
monitoring, the ESP32 was powered
through a laptop USB connection.

### 11.3 Final Prototype Power Configuration

The final prototype uses the
USB power adapter as its
independent power source.

The development laptop is not
required to remain connected
during normal monitoring operation.

### 11.4 Power Supply Verification

Independent power operation was
successfully demonstrated while
the development laptop was
turned off.

The ESP32 continued transmitting
sensor readings to Firebase.

Remote dashboard monitoring
remained available during the
recorded demonstration.

| Evaluation | Status |
|---|---|
| Laptop USB Power Operation | PASS |
| Independent USB Adapter Operation | PASS |
| Firebase Transmission Using USB Adapter | PASS |
| Actual Electrical Current Consumption | NOT VERIFIED |
| Long-Duration Power Stability | NOT VERIFIED |

The prototype does not include
battery backup or an alternative
power supply system.


## 12. Water Container

The water container provides
a controlled environment for
water level monitoring, sensor
calibration, and prototype
demonstration.

### 12.1 Container Specifications

| Specification | Description |
|---|---|
| Component Type | Water storage container |
| Quantity | 1 |
| Nominal Capacity | 5 liters |
| Approximate Container Height | 8.5 inches |
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Function | Water level monitoring environment |

### 12.2 Calibration Reference

The calibration distances represent
the configured sensor-to-water
measurement references.

They do not necessarily represent
the complete physical height
of the water container.

```text
Calibrated Distance Span = 22.16 - 5.90

Calibrated Distance Span = 16.26 cm
```

### 12.3 Measurement Interpretation

The calculated water level
percentage represents relative
water height within the
configured calibration range.

It does not necessarily represent
the exact percentage of the
container's total water volume.

### 12.4 Installation Requirements

- Maintain stable container positioning.
- Secure the ultrasonic sensor above the water surface.
- Avoid physical obstructions within the measurement area.
- Prevent direct water contact with electronic components.
- Maintain consistent sensor positioning during calibration.
- Recalibrate when container geometry or sensor mounting changes.

The container is intended for
controlled prototype testing
rather than permanent agricultural
water storage deployment.

## 13. PVC Transparent Hose and Fittings

The PVC transparent hose provides
a pathway for water to pass
through the YF-S201 water flow
sensor.

### 13.1 Hardware Specifications

| Specification | Description |
|---|---|
| Material | Transparent PVC |
| Hose Size Used During Testing | 3/8 inch |
| Recorded Purchased Hose Length | 6 meters |
| Recorded Purchased Hose Fittings | 3 |
| Function | Water transport |
| Connection Method | Compatible hose fittings |

The recorded purchased quantities
are based on the project
Bill of Materials.

The purchased hose length does
not necessarily represent the
total length installed in the
final prototype.

The exact installed hose length
and fitting dimensions were
not formally documented.

### 13.2 Installation Requirements

- Follow the indicated water flow direction of the sensor.
- Use compatible hose fittings.
- Maintain secure water connections.
- Avoid excessive hose bending and restrictions.
- Prevent water leakage near electronic components.
- Inspect connections before prototype operation.

### 13.3 Functional Verification

| Evaluation | Status |
|---|---|
| Water Flow Pathway Integration | PASS |
| Functional Water Flow Detection | PASS |
| Water Volume Measurement | PASS |
| Formal Leakage Testing | NOT VERIFIED |
| Exact Installed Hose Length | NOT VERIFIED |
| Maximum Operating Pressure Testing | NOT VERIFIED |

The water flow pathway supported
the recorded calibration and
functional testing procedures.

Long-duration leakage resistance
and operating pressure limits
were not formally established.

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

### 15.1 Integrated Hardware Components

| Component | Quantity | Supply or Interface | Main Function |
|---|---:|---|---|
| ESP32 Development Board | 1 | USB power and 3.3V logic | Processing and communication |
| HC-SR04 | 1 | 5V and digital signals | Water level measurement |
| YF-S201 | 1 | 5V and pulse signals | Water flow measurement |
| Logic Level Converter | 1 | 5V HV and 3.3V LV | Signal voltage conversion |
| Breadboard | 1 | Electrical connections | Prototype integration |
| Jumper Wires | As required | 2.54 mm connections | Electrical interconnection |
| USB Cable | 1 | USB data and power | Programming and power delivery |
| USB Power Adapter | 1 | Rated 5V, 2.4A | Independent operation |
| Water Container | 1 | Nominal 5-liter capacity | Water level monitoring |
| PVC Hose and Fittings | As required | Water pathway | Water flow monitoring |

### 15.2 Integrated GPIO Configuration

| Hardware Connection | ESP32 Interface |
|---|---|
| HC-SR04 Trigger Signal | GPIO25 |
| HC-SR04 Converted Echo Signal | GPIO26 |
| YF-S201 Converted Pulse Signal | GPIO27 |
| Logic Level Converter LV | 3.3V |
| Sensor Supply and Converter HV | 5V |
| Ground Connections | Common ground |

### 15.3 Configured Measurement Parameters

| Parameter | Configured Value |
|---|---:|
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Flow Calibration Factor | 7.7167 |
| Pulses per Liter | 463.0 |
| Sensor Processing Interval | 1 second |
| Firebase Upload Interval | 5 seconds |

The configured processing and
upload intervals represent firmware
operating parameters rather than
independently measured timing
performance.

### 15.4 Hardware Development Cost

| Budget Category | Amount |
|---|---:|
| Original Proposed Budget | PHP 950-2,200 |
| Revised Estimated Budget | PHP 2,330-2,830 |
| Recorded Actual Project Expenses | PHP 2,644 |

The recorded actual project
expenses include hardware,
supporting materials, and other
development expenses.

The total does not exclusively
represent the cost of components
installed in the final prototype.

Detailed expenses are documented
in the Bill of Materials.

### 15.5 Hardware Integration Boundary

The current AgriMonitor prototype
does not include:

- Water pump.
- Automatic irrigation valve.
- Relay-based actuator control.
- Battery backup.
- Solar power system.

The hardware configuration focuses
on sensor monitoring, data
processing, and wireless
communication.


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

### 18.1 Power Supply Limitations

- Requires continuous electrical power.
- Does not include battery backup.
- Actual electrical current consumption was not formally measured.
- Long-duration power stability remains unverified.

### 18.2 Sensor Measurement Limitations

- Supports one water level monitoring point.
- Supports one water flow monitoring point.
- Measurement performance depends on proper sensor installation and calibration.
- Water surface movement may affect ultrasonic measurements.
- Water pressure and flow variation may affect flow sensor measurements.
- Independent water level percentage accuracy was not established.
- Independent flow rate accuracy was not established.
- Complete invalid measurement handling remains unverified.

### 18.3 Electrical Integration Limitations

- Uses temporary breadboard-based connections.
- Removable jumper wires may become loose.
- Complete electrical signal characteristics were not formally measured.
- Exact logic level converter channel assignments were not recorded.
- Long-duration electrical connection stability remains unverified.

### 18.4 Environmental Limitations

- The prototype is not certified as waterproof.
- The standard HC-SR04 is not designed for direct water immersion.
- Environmental durability was not formally established.
- Long-duration water leakage resistance was not formally tested.
- Permanent agricultural field operation remains unverified.

### 18.5 Operational Limitations

The current hardware does not
provide:

- Automatic water pump control.
- Automatic irrigation valve control.
- Automatic irrigation scheduling.
- Multiple water source monitoring.
- Independent operation during electrical power interruptions.

### 18.6 Evaluation Boundaries

The current hardware was developed
for controlled prototype testing
and academic demonstration.

Recorded functional results demonstrate
the feasibility of integrating
the selected hardware components.

The results do not establish
certified measurement accuracy,
complete electrical safety,
environmental durability, or
guaranteed agricultural reliability.

Additional hardware protection,
measurement verification, and
field testing are recommended
before permanent agricultural
deployment.

## 19. Specification Verification

### 19.1 Specification Classification

The hardware specifications in
this document are classified
into three categories.

| Classification | Description |
|---|---|
| Typical Component Specification | Commonly published component model characteristics |
| Actual Prototype Configuration | Documented hardware quantities, connections, and operating parameters |
| Recorded Testing Result | Observations and measurements obtained during prototype testing |

Typical component specifications
must not be interpreted as
independently verified prototype
performance.

### 19.2 Documented Hardware Configuration

| Configuration | Recorded Information |
|---|---|
| ESP32 Chip Identification | ESP32-D0WD-V3 |
| Ultrasonic Sensor | HC-SR04 |
| Water Flow Sensor | YF-S201 |
| Logic Level Converter | Four-channel HV/LV converter |
| Breadboard Quantity | 1 |
| USB Adapter Rating | 5V, 2.4A based on adapter label |
| Water Container Capacity | Nominal 5 liters |
| Hose Size Used During Testing | 3/8 inch |
| Purchased Hose Length | 6 meters |
| Purchased Hose Fittings | 3 |
| Ultrasonic GPIO Configuration | GPIO25 and GPIO26 |
| Water Flow GPIO Configuration | GPIO27 |
| Serial Monitor Baud Rate | 115200 |

### 19.3 Recorded Firmware Compilation

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| Program Storage | 1,174,790 bytes | 1,310,720 bytes | 89.63% |
| Dynamic Memory | 52,156 bytes | 327,680 bytes | 15.92% |

The recorded compilation results
represent the documented secure
firmware build.

The available program storage
reported during compilation
does not independently establish
the complete physical flash
memory capacity of the board.

### 19.4 Hardware Testing Verification

| Evaluation ID | Evaluation | Status |
|---|---|---|
| HW-01 | ESP32 power operation | PASS |
| HW-02 | Firmware compilation | PASS |
| HW-03 | Firmware uploading | PASS |
| HW-04 | Serial monitoring | PASS |
| HW-05 | Ultrasonic sensor operation | PASS |
| HW-06 | Water flow pulse detection | PASS |
| HW-07 | Signal voltage compatibility | PARTIALLY VERIFIED |
| HW-08 | Hardware connection stability | PARTIALLY VERIFIED |
| HW-09 | Independent USB power operation | PASS |
| HW-10 | Formal water leakage testing | NOT VERIFIED |

### 19.5 Verification Status Distribution

| Verification Status | Number of Listed Evaluations |
|---|---:|
| Total Listed Evaluations | 10 |
| PASS | 7 |
| PARTIALLY VERIFIED | 2 |
| NOT VERIFIED | 1 |
| Recorded Final FAIL | 0 |

The verification results summarize
the existing Hardware Testing
Results documentation.

They do not represent additional
independent hardware experiments.

### 19.6 Recorded Sensor Measurement Results

| Evaluation | Recorded Result |
|---|---:|
| Ultrasonic Distance Comparison Trials | 6 |
| Ultrasonic Mean Measurement Agreement | 95.26% |
| Within-Range Distance Agreement | 97.40% |
| Water Flow Calibration Trials | 3 |
| Average Pulses per Liter | 463 |
| Updated Calibration Factor | 7.7167 |
| Post-Calibration Volume Comparison Trials | 5 |
| Water Volume Mean Measurement Agreement | 90.86% |
| Water Volume Mean Absolute Percentage Error | 9.14% |
| Aggregate Water Volume Error | 9.20% |

The measurement results describe
separate sensor comparison
procedures.

They must not be combined
into an overall system accuracy
rating.

### 19.7 Remaining Physical Specification Verification

The following details require
additional physical component
inspection or measurement:

- Exact ESP32 development board model.
- Complete physical flash memory capacity.
- Exact USB-to-Serial interface chip.
- Exact logic level converter model.
- Logic level converter channel assignments.
- Breadboard dimensions.
- Actual electrical current consumption.
- Exact installed hose length.
- Final fitting dimensions.
- Electrical signal waveform characteristics.
- Maximum operating water pressure.
- Long-duration environmental durability.

### 19.8 Overall Verification Interpretation

The recorded hardware testing
demonstrates successful functional
integration of the ESP32,
ultrasonic sensor, water flow
sensor, and supporting components.

Complete electrical, environmental,
and long-duration hardware
verification remains unavailable.

Overall Hardware Verification:

PARTIALLY VERIFIED

Detailed testing procedures,
measurement records, and limitations
are documented separately in
the Testing and Evaluation
documentation.

## 20. Related Technical Resources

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

- [Bill of Materials](bill-of-materials.md)
- [Sensor Documentation](sensor-documentation.md)
- [Microcontroller Documentation](microcontroller-documentation.md)
- [Sensor Calibration](sensor-calibration.md)

### Technical Implementation

- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
- [System Integration](../04-technical-implementation/system-integration.md)

### Testing and Evaluation

- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

### ESP32 Firmware Source Code

https://github.com/josielderosa-mabini/agrimonitor/blob/main/firmware/AgriMonitor/AgriMonitor.ino

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Deployed Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

## 21. Conclusion

The AgriMonitor hardware configuration
integrates an ESP32 development
board, HC-SR04 ultrasonic sensor,
YF-S201 water flow sensor,
four-channel logic level converter,
and supporting hardware components.

The integrated hardware supports
water level measurement, water
flow detection, embedded data
processing, and wireless
communication.

The ultrasonic sensor uses
configured empty and full
reference distances of 22.16 cm
and 5.90 cm, respectively.

The water flow sensor uses
an updated calibration factor
of 7.7167 and 463 pulses
per liter.

The final prototype uses one
breadboard and a USB power
adapter rated at 5V and 2.4A.

Independent prototype operation
was successfully demonstrated
without requiring a continuous
laptop connection.

Recorded ultrasonic distance
comparison testing produced a
mean measurement agreement of
95.26% across six trials.

The five trials within the
calibrated container distance
range produced a mean
measurement agreement of 97.40%.

Separate water volume comparison
testing produced a mean
measurement agreement of 90.86%
and a mean absolute percentage
error of 9.14%.

These values describe separate
measurement comparisons rather
than an overall system accuracy
rating.

The hardware verification summary
contains ten grouped evaluation
entries.

Seven evaluations were classified
as PASS, two as PARTIALLY
VERIFIED, and one as NOT
VERIFIED.

Overall Hardware Verification:

PARTIALLY VERIFIED

The recorded actual project
expenses amounted to PHP 2,644,
which remained within the
revised estimated budget of
PHP 2,330 to PHP 2,830.

The recorded implementation
demonstrates the functional
feasibility of using affordable
hardware components for IoT-based
irrigation monitoring.

The prototype supports monitoring
and manual irrigation decision-making
rather than automatic pump
or valve control.

Complete electrical verification,
long-duration reliability testing,
environmental protection, and
agricultural field validation
remain necessary before permanent
deployment.
