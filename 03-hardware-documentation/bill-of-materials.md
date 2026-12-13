# AgriMonitor Bill of Materials (BOM)

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Introduction

This document presents the Bill of Materials (BOM)
for the development and implementation of the
AgriMonitor prototype.

It identifies the hardware components, supporting
materials, quantities, estimated costs, and
development resources required for the system.

The document also distinguishes the preliminary
project budget from the current prototype
configuration and actual project expenses.

## 3. Preliminary Project Budget

The original project proposal provided the
following preliminary hardware budget.

| Component | Estimated Cost (PHP) |
|---|---:|
| ESP32 Microcontroller | 250-450 |
| Water Level Sensor | 100-350 |
| Water Flow Sensor | 150-350 |
| Breadboard and Jumper Wires | 100-200 |
| USB Cable and Power Supply | 100-250 |
| Fittings, Tubing, and Container | 150-400 |
| Miscellaneous Materials | 100-200 |
| **Total Estimated Budget** | **950-2,200** |

The preliminary budget was prepared before
the final hardware configuration was established.

The actual development cost may differ due to
component replacements, additional purchases,
supplier prices, and prototype improvements.

## 4. Updated Hardware Bill of Materials

The following table presents the current AgriMonitor
hardware configuration and updated estimated costs.

| No. | Component | Quantity | Estimated Cost (PHP) |
|---:|---|---|---:|
| 1 | ESP32 Development Board | 1 | 350 |
| 2 | HC-SR04 Ultrasonic Sensor | 1 | 100 |
| 3 | YF-S201 Water Flow Sensor | 1 | 200 |
| 4 | 4-Channel HV/LV Logic Level Converter | 1 | 150 |
| 5 | Breadboard and Jumper Wires | 1 breadboard and 1 lot of wires | 200-400 |
| 6 | USB Cable | 1 | 80 |
| 7 | USB Power Adapter | 1 | 150 |
| 8 | Water Container, PVC Hose, and Fittings | 1 set | 300-400 |
| 9 | Miscellaneous Prototype Materials | 1 lot | 800-1,000 |
| | **Total Estimated Material Cost** | | **2,330-2,830** |

The updated estimated cost reflects the current
hardware configuration and additional materials
required for prototype development, assembly,
and presentation.

These amounts represent planning estimates
rather than verified purchase prices.

Actual project expenses are documented
separately in Section 11.

---

## 5. Hardware Component Functions

### 5.1 ESP32 Development Board

Serves as the main processing and communication
device of the AgriMonitor system.

It receives sensor signals, calculates monitoring
values, connects to Wi-Fi, and transmits
sensor readings to Firebase.

### 5.2 HC-SR04 Ultrasonic Sensor

Measures the distance between the sensor and
the water surface.

The measured distance is used to calculate
the water level percentage of the prototype
water container.

### 5.3 YF-S201 Water Flow Sensor

Generates electrical pulses when water passes
through the sensor.

The ESP32 processes these pulses to calculate
water flow rate and accumulated water volume.

### 5.4 Logic Level Converter

Provides signal voltage compatibility between
the sensor outputs and ESP32 input pins.

It reduces the risk of exposing the ESP32
to incompatible signal voltage levels.

### 5.5 Breadboard

Provides temporary electrical connections
for prototype development and hardware integration.

The current AgriMonitor prototype uses
one breadboard.

### 5.6 Jumper Wires

Provide electrical connections between the
ESP32 microcontroller, sensors, breadboard,
and logic level converter.

### 5.7 USB Cable

Supports firmware uploading, serial communication,
and electrical power delivery.

### 5.8 USB Power Adapter

Provides electrical power to the prototype
without requiring continuous connection to
the development computer.

### 5.9 Water Container

Provides a controlled environment for water
level monitoring, calibration, and demonstration.

### 5.10 PVC Transparent Hose

Provides a water pathway through the YF-S201
water flow sensor.

### 5.11 Hose Fittings and Connectors

Support secure connections between the
water flow sensor and compatible hoses.

### 5.12 Miscellaneous Prototype Materials

May include mounting materials, cable organizers,
labels, adhesives, and other supporting materials
used during prototype assembly.

## 6. Supporting Development and Testing Equipment

The following equipment supports system development,
calibration, and testing.

| Equipment | Purpose |
|---|---|
| Laptop or Computer | Firmware and web application development |
| Digital Multimeter | Voltage and continuity verification |
| Measuring Container | Reference water volume measurement |
| Measuring Tool | Water level calibration |
| Stopwatch or Timer | Flow rate calibration |
| Wi-Fi Router or Access Point | Wireless network connectivity |
| Arduino IDE Serial Monitor | Sensor reading verification |

These resources are not included in the estimated
prototype material cost because they may be
existing, borrowed, or shared equipment.

Any equipment purchased specifically for the
project should be included in the actual
expense records.

## 7. Preliminary and Final Hardware Comparison

| Component | Preliminary Configuration | Current Configuration |
|---|---|---|
| Microcontroller | ESP32 | ESP32 |
| Water Level Sensor | Water level sensor, model initially unspecified | HC-SR04 ultrasonic sensor |
| Water Flow Sensor | Compatible flow sensor | YF-S201 |
| Signal Voltage Conversion | Subject to integration requirements | 4-channel logic level converter |
| Breadboard | Prototype breadboard | One breadboard |
| Power Supply | USB cable or suitable power source | 5V 2.4A USB power adapter |
| Water Pathway | Compatible tubing and fittings | PVC transparent hose and fittings |
| Water Container | Suitable water container | 5-liter prototype container |
| Automatic Water Pump | Not included in the monitoring scope | Not implemented |
| Automatic Valve Control | Not included in the monitoring scope | Not implemented |

The hardware configuration was refined during
development to address measurement, wiring,
power supply, and integration requirements.

The current prototype focuses on water level
and flow monitoring rather than automatic
irrigation control.

The USB power adapter rating describes
its labeled output capacity and does not
represent measured system current consumption.

---

## 8. Development Materials Not Included in Final Configuration

During initial development, alternative components
and supporting materials were considered or tested.

These include:

- Analog water level sensor.
- 1k-ohm resistors.
- 2k-ohm resistors.

The current water level measurement configuration
uses the HC-SR04 ultrasonic sensor.

The current signal voltage conversion configuration
uses a 4-channel logic level converter.

Materials purchased during development should
still be included in the actual project expense
records even when they are not part of the
final operating configuration.

## 9. Software and Platform Resources

| Software or Platform | Purpose | Cost Classification |
|---|---|---|
| Arduino IDE | Firmware development | Free |
| ESP32 Arduino Core | Microcontroller programming | Free |
| WiFiManager | Wireless network configuration | Open-source library |
| FirebaseClient | Firebase communication | Open-source library |
| Visual Studio Code | Web application development | Free |
| HTML, CSS, and JavaScript | Web application implementation | No separate license fee |
| GitHub | Source code and documentation management | Free plan available |
| GitHub Pages | Web application hosting | Free hosting available |
| Firebase Authentication | Authentication services | Free usage subject to applicable limits |
| Firebase Realtime Database | Cloud data storage | Free usage subject to applicable limits |
| Web Browser | System access and monitoring | Free options available |

Software and cloud service costs depend on
the selected subscription plans and actual
service usage.

Internet connectivity and electricity costs
are not included in the hardware BOM.

## 10. Estimated Budget Summary

| Budget Category | Estimated Cost (PHP) |
|---|---:|
| Microcontroller | 350 |
| Water Monitoring Sensors | 300 |
| Signal Voltage Conversion | 150 |
| Breadboard and Jumper Wires | 200-400 |
| USB Cable and Power Adapter | 230 |
| Water Container, Hose, and Fittings | 300-400 |
| Miscellaneous Prototype Materials | 800-1,000 |
| **Minimum Estimated Cost** | **2,330** |
| **Maximum Estimated Cost** | **2,830** |
| **Midpoint Estimated Cost** | **2,580** |

### 10.1 Estimated Budget Calculation

```text
Minimum Estimated Cost
= 350 + 300 + 150 + 200 + 230 + 300 + 800
= PHP 2,330.00

Maximum Estimated Cost
= 350 + 300 + 150 + 400 + 230 + 400 + 1,000
= PHP 2,830.00

Midpoint Estimated Cost
= (2,330 + 2,830) / 2
= PHP 2,580.00
```

The updated estimated project cost ranges
from PHP 2,330 to PHP 2,830.

The updated estimate exceeds the original
preliminary budget of PHP 950 to PHP 2,200
due to additional hardware requirements
and miscellaneous prototype materials.

The revised estimate accounts for the
current hardware configuration and
supporting development materials.

Actual project expenses are documented
separately in Section 11.

---

## 11. Actual Project Expense Record

The following table presents the actual expenses
incurred during the development, testing, assembly,
and presentation of the AgriMonitor prototype.

| Component or Material | Quantity Purchased | Actual Amount (PHP) | Purchase Status |
|---|---|---:|---|
| ESP32 Development Board | 1 | 339.00 | Purchased |
| HC-SR04 Ultrasonic Sensor | 1 | 170.00 | Purchased |
| YF-S201 Water Flow Sensor | 1 | 170.00 | Purchased |
| Logic Level Converter | 1 | 150.00 | Purchased |
| Breadboard | 1 | 110.00 | Purchased |
| Jumper Wires | 3 sets | 390.00 | Purchased |
| USB Cable | 1 | 42.00 | Purchased |
| USB Power Adapter | 1 | 150.00 | Purchased |
| Water Container | 1 | 180.00 | Purchased |
| PVC Transparent Hose | 6 meters | 245.00 | Purchased |
| Hose Fittings | 3 | 100.00 | Purchased |
| Analog Water Level Sensor | 1 | 78.00 | Purchased |
| Resistors | 4 | 20.00 | Purchased |
| Other Development Materials | 1 lot | 500.00 | Purchased |
| **Total Actual Expenses** | | **2,644.00** | |

The actual project expenses include materials
used during initial development, sensor testing,
hardware integration, prototype assembly,
and system presentation.

The analog water level sensor and resistors
are included because they were purchased during
the initial development and testing stages,
even though they are not part of the current
operating configuration.

The total recorded project expenditure amounts
to PHP 2,644.00.

### 11.1 Budget Comparison

| Budget Classification | Amount (PHP) |
|---|---:|
| Original Preliminary Budget | 950.00-2,200.00 |
| Updated Estimated Budget | 2,330.00-2,830.00 |
| Actual Project Expenses | 2,644.00 |
| Amount Above Original Maximum Budget | 444.00 |
| Amount Below Updated Maximum Budget | 186.00 |

### 11.2 Budget Variance Calculation

```text
Original Budget Excess
= Actual Expenses - Original Maximum Budget
= 2,644 - 2,200
= PHP 444.00

Updated Budget Variance
= Updated Maximum Budget - Actual Expenses
= 2,830 - 2,644
= PHP 186.00
```

### 11.3 Budget Utilization

```text
Budget Utilization (%)
= (Actual Expenses / Updated Maximum Budget) × 100

= (2,644 / 2,830) × 100

= 93.43%
```

The actual project expenditure exceeded
the original preliminary maximum budget
by PHP 444.00.

However, the recorded expenditure falls
within the updated estimated budget.

The total recorded expenditure is
PHP 186.00 below the updated maximum
estimated budget.

This difference represents a favorable
variance against the updated estimate
and does not necessarily represent
remaining cash held by the group.

The recorded expenses are based on
the available project expense information
and should be supported by purchase
receipts, order records, or confirmed
group expense records.

---

## 12. Procurement and Budget Management

The following practices support proper
project budget management:

- Identify required hardware before purchasing.
- Verify component compatibility.
- Compare available supplier prices.
- Record actual purchase quantities.
- Maintain receipts or transaction records.
- Document component replacements.
- Record additional development expenses.
- Distinguish existing materials from new purchases.
- Update the BOM when hardware changes occur.

## 13. Excluded Hardware Components

The following components are not included
in the current operating prototype:

- Automatic water pump.
- Relay module for pump control.
- Automatic irrigation valve.
- Soil moisture sensor.
- Solar power system.
- Additional remote monitoring devices.

These components may be considered for
future development but are not included
in the current hardware cost estimate.

## 14. Budget Limitations

The estimated component costs may vary
depending on:

- Supplier availability.
- Component model and quality.
- Local market prices.
- Online marketplace prices.
- Delivery and transportation fees.
- Additional hardware requirements.
- Replacement of damaged components.
- Prototype design improvements.

The actual expense record includes
materials purchased during development,
including components that are no longer
part of the final operating prototype.

Existing, borrowed, or shared development
equipment is excluded from the recorded
material expenses unless specifically
purchased for the project.

Internet connectivity, electricity,
and future maintenance costs are not
included in the current hardware BOM.

The total recorded project expenditure
is PHP 2,644.00.

The recorded amounts should be supported
by available receipts, order records,
or confirmed group expense records.

The current BOM does not represent
a complete commercial deployment
or long-term operational cost assessment.

---
## 15. Related Documentation

- [Hardware Specifications](hardware-specifications.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Sensor Documentation](sensor-documentation.md)
- [Microcontroller Documentation](microcontroller-documentation.md)
- [Sensor Calibration](sensor-calibration.md)
- [Project Scope and Limitations](../01-project-documentation/scope-and-limitations.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)

  
System Repository:

https://github.com/josielderosa-mabini/agrimonitor

## 16. Conclusion

The AgriMonitor Bill of Materials identifies
the hardware components and supporting
resources required for the development
of the IoT-based irrigation monitoring
prototype.

The original preliminary budget ranged
from PHP 950.00 to PHP 2,200.00.

Following hardware integration and
prototype development, the estimated
budget was updated to a range of
PHP 2,330.00 to PHP 2,830.00.

The total recorded project expenditure
amounted to PHP 2,644.00, including
materials purchased during initial
development, testing, assembly,
and presentation.

The recorded expenditure falls within
the updated estimated budget and is
PHP 186.00 below its maximum value.

The BOM provides a reference for
component selection, procurement,
financial documentation, and future
prototype improvements.

The recorded costs apply to the
current controlled prototype and
do not represent the complete cost
of commercial agricultural deployment.

---
## 17. References and Documentation Basis

The preliminary Bill of Materials is based on
the original AgriMonitor project proposal for
Academic Year 2026-2027.

The updated hardware list reflects the current
prototype configuration and documented hardware
integration requirements.

The revised estimated prices represent planning
values rather than official supplier quotations.

The actual project expense record is based on
the available purchase quantities and amounts
reported during project development.

Supporting receipts, order records, and confirmed
group expense records should be retained for
financial verification.

The recorded purchased quantities do not
necessarily represent the exact quantities
installed in the final operating prototype.

Detailed hardware configurations and functional
testing results are documented separately in
the Hardware Specifications and Hardware
Testing Results documents.

