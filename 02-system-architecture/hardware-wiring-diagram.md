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

| Component | Function |
|---|---|
| ESP32 Development Board | Main processing and communication device |
| HC-SR04 Ultrasonic Sensor | Water level measurement |
| YF-S201 Water Flow Sensor | Water flow and volume measurement |
| 4-Channel HV/LV Logic Level Converter | Signal voltage conversion |
| Breadboards | Hardware connections and distribution |
| Jumper Wires | Electrical connections |
| USB Cable | Power delivery and firmware uploading |
| USB Power Adapter | Independent prototype power supply |
| Water Container | Water level testing environment |
| Hose and Fittings | Water flow testing environment |

## 4. Hardware Wiring Diagram

The following diagram represents the intended
electrical connections based on the current
firmware pin assignments.

The exact physical breadboard layout and converter
channel assignments must be checked against the
assembled prototype.

```mermaid
flowchart TD

    P["USB Power Adapter"]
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

The prototype uses a suitable USB power adapter
to operate independently of the development computer.

The power supply must provide sufficient voltage
and current for the ESP32 and connected sensors.

The exact adapter specifications should be recorded
from the actual power adapter label.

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

The ESP32, breadboards, logic level converter,
and electrical connections must be positioned
away from direct water exposure.

The prototype should be placed on a stable
surface during testing and demonstration.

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
| Flow Calibration Factor | 7.7167 |
| Pulses per Liter | 463.0 |
| Sensor Reading Interval | 1 second |
| Firebase Upload Interval | 5 seconds |

The water level calibration values are specific
to the current prototype container.

The flow calibration values are based on the
configured pulse-based measurement calculations.

Recalibration may be required when changing
the container, sensor, hose, or installation.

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

## 14. Hardware Safety Considerations

- Disconnect the power supply before changing wiring.
- Do not connect 5V signals directly to ESP32 GPIO pins.
- Verify supply voltages using a multimeter.
- Check the polarity of all power connections.
- Maintain a common ground between components.
- Avoid loose or damaged electrical connections.
- Keep electrical components away from water.
- Do not immerse the HC-SR04 sensor in water.
- Use a suitable and undamaged USB power adapter.
- Disconnect power immediately if water reaches
  the electrical components.

## 15. Hardware Limitations

The current prototype uses breadboards and
jumper wires for hardware integration.

These connections are suitable for controlled
prototype testing but may require improvements
for permanent agricultural installation.

The prototype does not include automatic pump
control, relay modules, or automatic valve control.

Further improvements may include a protective
enclosure, permanent circuit connections, and
weather-resistant sensors.

## 16. Related Technical Resources

The complete ESP32 firmware, hardware configuration,
and wiring instructions are maintained in the
AgriMonitor System Repository.

https://github.com/josielderosa-mabini/agrimonitor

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
