# System Testing Plan

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

The system testing plan establishes the procedures
for evaluating the functionality, measurement
performance, connectivity, reliability, security,
and usability of the AgriMonitor prototype.

Testing is conducted to determine whether the
individual components and integrated system
perform according to the approved project
objectives and defined requirements.

The testing process covers both hardware
and software components under controlled
prototype testing conditions.

---

## 2. Testing Objectives

The testing activities aim to:

- Verify the functionality of the HC-SR04
  ultrasonic sensor.
- Verify the functionality of the YF-S201
  water flow sensor.
- Evaluate water level measurement accuracy.
- Evaluate water flow measurement accuracy.
- Verify ESP32 sensor data processing.
- Evaluate wireless network connectivity.
- Verify Firebase data transmission.
- Verify web dashboard functionality.
- Evaluate web-based alert functionality.
- Evaluate system reliability and recovery.
- Verify basic security and access controls.
- Evaluate the usability of the monitoring interface.
- Identify system limitations and areas for improvement.

---

## 3. Testing Scope

The testing scope includes the following:

### 3.1 Hardware Testing

- ESP32 microcontroller.
- HC-SR04 ultrasonic sensor.
- YF-S201 water flow sensor.
- Four-channel logic level converter.
- Breadboard and jumper wire connections.
- USB power adapter.
- Water container, hose, and fittings.

### 3.2 Software Testing

- ESP32 firmware.
- Sensor data processing.
- Web application functionality.
- Dashboard navigation.
- Monitoring history.
- Web-based alerts.
- Authentication-related functions.
- Responsive web design.

### 3.3 Communication Testing

- Wi-Fi connectivity.
- WiFiManager configuration.
- Firebase Authentication.
- Firebase Realtime Database.
- Secure cloud communication.
- Database update intervals.
- Network interruption and recovery.

### 3.4 Integration Testing

- Sensor-to-ESP32 communication.
- ESP32-to-Firebase communication.
- Firebase-to-dashboard communication.
- Monitoring data and alert integration.
- Independent prototype operation.

---

## 4. Testing Methodology

The AgriMonitor testing methodology consists
of the following testing categories:

| Testing Category | Purpose |
|---|---|
| Component Testing | Verify individual hardware and software components |
| Calibration Testing | Establish appropriate sensor conversion parameters |
| Measurement Accuracy Testing | Compare sensor readings with reference measurements |
| Functional Testing | Verify individual system functions |
| Integration Testing | Verify communication between system components |
| Connectivity Testing | Evaluate wireless and cloud communication |
| Reliability Testing | Evaluate consistent operation and recovery |
| Security Testing | Verify authentication and access restrictions |
| Usability Testing | Evaluate interface accessibility and ease of use |
| User Acceptance Testing | Evaluate the system from the intended user's perspective |

Calibration activities and independent accuracy
testing must be documented separately.

Calibration results alone do not establish
the overall accuracy of the completed system.

---

## 5. Testing Environment

Testing is intended to be conducted using
the controlled AgriMonitor prototype setup.

| Testing Resource | Description |
|---|---|
| Microcontroller | ESP32 |
| Water Level Sensor | HC-SR04 |
| Water Flow Sensor | YF-S201 |
| Logic Level Converter | Four-channel HV/LV converter |
| Breadboard | One breadboard |
| Water Container | Prototype water storage container |
| Water Flow Setup | Hose and compatible fittings |
| Power Supply | USB power adapter |
| Development Computer | Laptop with Arduino IDE |
| Measurement Tools | Ruler, measuring container, timer, and multimeter |
| Wireless Network | Compatible 2.4 GHz Wi-Fi or mobile hotspot |
| Cloud Platform | Firebase |
| Web Hosting | GitHub Pages |
| Viewing Devices | Desktop, laptop, or mobile phone |

Actual testing dates, environmental conditions,
network configurations, and equipment details
must be recorded during testing.

---

## 6. Testing Prerequisites

Before conducting system testing:

1. Verify the physical hardware connections.
2. Confirm the correct GPIO assignments.
3. Verify the sensor power supply.
4. Check the common ground connections.
5. Confirm appropriate signal voltage conversion.
6. Verify the firmware configuration.
7. Confirm the sensor calibration parameters.
8. Establish Wi-Fi connectivity.
9. Verify Firebase authentication.
10. Confirm database access permissions.
11. Open the AgriMonitor web application.
12. Prepare the required reference measurement tools.
13. Prepare the testing documentation.
14. Establish acceptable measurement error tolerances.

The testing environment must be arranged
to prevent water from contacting exposed
electronic components.

---

## 7. System Configuration for Testing

### 7.1 Hardware Configuration

| Component | Configuration |
|---|---|
| HC-SR04 TRIG | GPIO25 |
| HC-SR04 ECHO | GPIO26 through voltage conversion |
| YF-S201 Signal | GPIO27 through voltage conversion |
| Logic Level Converter LV | 3.3V |
| Logic Level Converter HV | 5V |
| Ground | Common GND |

### 7.2 Calibration Configuration

| Parameter | Configured Value |
|---|---:|
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Water Flow Calibration Factor | 7.7167 |
| Pulses per Liter | 463.0 |

### 7.3 Communication Configuration

| Parameter | Configured Value |
|---|---|
| Sensor Measurement Interval | 1 second |
| Firebase Upload Interval | 5 seconds |
| Serial Monitor Baud Rate | 115200 |
| Database Node | /sensorData |
| Local HTTP Port | 80 |
| Configuration Access Point | AgriMonitor-Setup |

---

## 8. Testing Process

```mermaid
flowchart TD
    A([Start Testing]) --> B[Prepare Testing Environment]
    B --> C[Verify Hardware Connections]
    C --> D[Conduct Component Testing]
    D --> E[Verify Sensor Calibration]
    E --> F[Conduct Measurement Accuracy Testing]
    F --> G[Conduct Functional Testing]
    G --> H[Conduct Integration Testing]
    H --> I[Conduct Connectivity and Reliability Testing]
    I --> J[Conduct Security Testing]
    J --> K[Conduct Usability and Acceptance Testing]
    K --> L[Record and Evaluate Results]
    L --> M{Requirements Satisfied?}
    M -->|No| N[Identify and Correct Issues]
    N --> O[Retest Affected Components]
    O --> L
    M -->|Yes| P[Prepare Final Testing Documentation]
    P --> Q([Complete Testing])

    classDef start fill:#166534,color:#ffffff,stroke:#14532d
    classDef process fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef decision fill:#fef3c7,color:#78350e,stroke:#d97706
    classDef correction fill:#fee2e2,color:#991b1b,stroke:#dc2626

    class A,Q start
    class B,C,D,E,F,G,H,I,J,K,L,P process
    class M decision
    class N,O correction
```

The testing process includes issue identification,
corrective actions, and retesting when required.

---

## 9. Hardware Component Testing

| Test ID | Test Description | Expected Result |
|---|---|---|
| HW-01 | ESP32 power verification | ESP32 powers on successfully |
| HW-02 | Firmware compilation | Firmware compiles without errors |
| HW-03 | Firmware uploading | Firmware uploads successfully |
| HW-04 | Serial communication | Serial Monitor displays readable information |
| HW-05 | Ultrasonic sensor operation | Valid distance measurements are obtained |
| HW-06 | Water flow sensor operation | Pulses are detected during water movement |
| HW-07 | Logic level converter verification | Sensor signals are compatible with ESP32 inputs |
| HW-08 | Electrical connection verification | Required connections remain secure |
| HW-09 | Independent power operation | ESP32 operates using the USB power adapter |
| HW-10 | Hose and fitting inspection | No unintended leakage is observed during testing |

---

## 10. Water Level Measurement Testing

### 10.1 Purpose

To evaluate the ability of the HC-SR04
ultrasonic sensor and ESP32 to measure
and calculate water level.

### 10.2 Required Materials

- AgriMonitor prototype.
- Water container.
- Ruler or measuring instrument.
- Water supply.
- Serial Monitor.
- Firebase Realtime Database.
- Testing record sheet.

### 10.3 Testing Procedure

1. Position the ultrasonic sensor above
   the water container.
2. Verify that the sensor is properly aligned.
3. Confirm the empty and full reference distances.
4. Establish a selected reference water level.
5. Measure the actual water surface distance
   using a suitable measuring instrument.
6. Record the corresponding sensor distance.
7. Record the calculated water level percentage.
8. Compare the sensor reading with the
   reference measurement.
9. Repeat the procedure at different water levels.
10. Calculate the measurement error.
11. Record unstable or invalid readings.
12. Evaluate the consistency of repeated measurements.

### 10.4 Proposed Testing Conditions

| Test ID | Testing Condition |
|---|---|
| WL-01 | Empty reference level |
| WL-02 | Approximately 25% water level |
| WL-03 | Approximately 50% water level |
| WL-04 | Approximately 75% water level |
| WL-05 | Full reference level |
| WL-06 | Gradually increasing water level |
| WL-07 | Gradually decreasing water level |
| WL-08 | Invalid or unavailable ultrasonic measurement |
| WL-09 | Repeated measurement at a fixed water level |

The reference percentage must be based on
the calibrated water height range rather
than assuming that the percentage directly
represents the container's water volume.

### 10.5 Water Level Calculation

Water Level (%) =

((Empty Distance - Measured Distance) /
(Empty Distance - Full Distance)) x 100

Configured reference distances:

- Empty Distance: 22.16 cm
- Full Distance: 5.90 cm
- Calibrated Distance Range: 16.26 cm

The calculated percentage is constrained
to a range of 0% to 100%.

### 10.6 Water Level Testing Record

**Testing Date:** November 29, 2026

The ultrasonic sensor was evaluated by comparing
manual reference distances with the mean distance
readings recorded through the Arduino Serial Monitor.

| Trial | Reference Distance (cm) | Mean Sensor Distance (cm) | Absolute Error (cm) | Agreement | Result |
|---|---:|---:|---:|---:|---|
| 1 | 15.00 | 15.378 | 0.378 | 97.48% | Completed |
| 2 | 12.00 | 12.293 | 0.293 | 97.56% | Completed |
| 3 | 9.70 | 9.210 | 0.490 | 94.95% | Completed |
| 4 | 19.00 | 19.267 | 0.267 | 98.60% | Completed |
| 5 | 3.90 | 3.297 | 0.603 | 84.53% | Outside calibrated range |
| 6 | 6.00 | 5.907 | 0.093 | 98.44% | Completed |

#### Testing Summary

- Total number of trials: 6
- Trials within the calibrated range: 5
- Trials outside the calibrated range: 1
- Mean agreement across all trials: 95.26%
- Mean agreement within the calibrated range: 97.40%
- Testing status: Completed

Trial 5 produced less consistent readings because
the reference distance was outside the calibrated
operating range of 5.90 cm to 22.16 cm.

The results represent preliminary ultrasonic
distance agreement rather than independently
certified water level percentage accuracy.

Formal pass or fail classification requires an
established measurement acceptance tolerance.

For detailed measurements and analysis, refer to
[Sensor Accuracy Testing](sensor-accuracy-testing.md).

---

## 11. Water Flow Measurement Testing

### 11.1 Purpose

To evaluate the ability of the YF-S201
water flow sensor and ESP32 to measure
water flow rate and accumulated volume.

### 11.2 Required Materials

- AgriMonitor prototype.
- YF-S201 water flow sensor.
- Compatible hose and fittings.
- Measuring container.
- Water supply.
- Stopwatch or timer.
- Serial Monitor.
- Testing record sheet.

### 11.3 Testing Procedure

1. Verify the water flow sensor installation.
2. Confirm the direction of water movement.
3. Prepare a measuring container with
   a known reference volume.
4. Record the initial accumulated water reading.
5. Allow water to pass through the sensor.
6. Measure the elapsed collection time.
7. Record the sensor pulse count when available.
8. Record the displayed flow rate.
9. Record the final accumulated water reading.
10. Calculate the actual collected water volume.
11. Calculate the reference average flow rate.
12. Compare the reference measurements with
    the sensor measurements.
13. Repeat the procedure under different
    flow conditions.
14. Calculate and document the measurement error.

For flow rate accuracy evaluation, compare
the reference average flow rate with the
sensor's average flow rate over the same
measurement period.

### 11.4 Proposed Testing Conditions

| Test ID | Testing Condition |
|---|---|
| WF-01 | No water flow |
| WF-02 | Low water flow |
| WF-03 | Moderate water flow |
| WF-04 | Higher water flow within the supported range |
| WF-05 | One-liter reference volume |
| WF-06 | Repeated reference volume measurement |
| WF-07 | Start and stop water flow |
| WF-08 | Accumulated water volume verification |

### 11.5 Reference Flow Rate Calculation

Actual Flow Rate (L/min) =

(Collected Water Volume in Liters /
Elapsed Time in Seconds) x 60

### 11.6 Sensor Flow Rate Calculation

Flow Rate (L/min) =

Pulse Frequency / Calibration Factor

Configured Calibration Factor: 7.7167

### 11.7 Accumulated Water Volume Calculation

Total Water Volume (L) =

Accumulated Pulses / 463.0

For individual volume tests, the measured
volume is calculated from the difference
between the initial and final accumulated
water readings.

### 11.8 Water Flow Testing Record

| Trial | Reference Volume (L) | Duration (s) | Reference Flow (L/min) | Average Sensor Flow (L/min) | Error | Result |
|---|---|---|---|---|---|---|
| 1 | Pending | Pending | Pending | Pending | Pending | Pending |
| 2 | Pending | Pending | Pending | Pending | Pending | Pending |
| 3 | Pending | Pending | Pending | Pending | Pending | Pending |

Calibration trials must be distinguished
from independent post-calibration testing.

---

## 12. Measurement Performance Evaluation

### 12.1 Absolute Error

Absolute Error =

|Measured Value - Reference Value|

### 12.2 Percentage Error

Percentage Error (%) =

(|Measured Value - Reference Value| /
Reference Value) x 100

Percentage error is applicable only when
the reference value is greater than zero.

For zero-reference measurements, use
absolute error instead.

### 12.3 Water Level Percentage-Point Error

Water Level Error (percentage points) =

|Measured Water Level (%) -
Reference Water Level (%)|

This method is useful for evaluating
water level readings, including the
zero-percent reference condition.

### 12.4 Mean Absolute Percentage Error

MAPE (%) =

Sum of Individual Percentage Errors /
Number of Valid Nonzero-Reference Trials

### 12.5 Repeatability

Repeatability is evaluated by conducting
multiple measurements under similar
reference conditions.

The variation between repeated readings
must be recorded and evaluated.

### 12.6 Measurement Acceptance Criteria

Formal measurement acceptance tolerances
were not established before prototype testing.

| Measurement | Evaluation Status |
|---|---|
| Ultrasonic Distance | Measurement comparison completed |
| Water Level Percentage | Independent accuracy not verified |
| Water Flow Rate | Independent accuracy not verified |
| Accumulated Water Volume | Measurement comparison completed |

The recorded measurement errors and agreement
percentages are documented in the sensor
accuracy testing results.

Formal accuracy-based pass or fail classification
requires predefined acceptance tolerances.


---

## 13. Web Application Functional Testing

| Test ID | Function | Expected Result |
|---|---|---|
| WEB-01 | Website accessibility | AgriMonitor website loads successfully |
| WEB-02 | Dashboard navigation | Dashboard sections remain accessible |
| WEB-03 | Water level display | Available water level is displayed correctly |
| WEB-04 | Water flow display | Available flow rate is displayed correctly |
| WEB-05 | Progress indicator | Indicator corresponds to the water level |
| WEB-06 | Monitoring history | Recent monitoring readings are presented |
| WEB-07 | Alerts module | Applicable warning conditions are displayed |
| WEB-08 | System information | Available system information is presented |
| WEB-09 | Authentication | Valid authentication establishes authorized access |
| WEB-10 | Invalid authentication | Invalid credentials are rejected |
| WEB-11 | Profile interface | Implemented profile functions operate correctly |
| WEB-12 | Settings interface | Implemented settings functions operate correctly |
| WEB-13 | Mobile responsiveness | Interface adjusts to mobile screen sizes |
| WEB-14 | Desktop responsiveness | Interface remains usable on desktop screens |
| WEB-15 | Mobile navigation | Hamburger menu functions as intended |

Account-related functions must be evaluated
according to the actual deployed application.

---

## 14. Web-Based Alert Testing

### 14.1 Purpose

To verify that the web application presents
appropriate warning information based on
the available monitoring data.

### 14.2 Testing Procedure

1. Establish normal monitoring operation.
2. Open the AgriMonitor dashboard.
3. Adjust the physical water level to
   the selected testing condition.
4. Observe the corresponding sensor reading.
5. Verify that Firebase receives the updated data.
6. Observe the dashboard alert behavior.
7. Repeat the procedure for water flow conditions.
8. Record the displayed alert message.
9. Record the time required for the alert to appear.
10. Restore normal monitoring conditions.
11. Observe the resulting alert behavior.
12. Record missing, delayed, or incorrect alerts.

### 14.3 Alert Test Cases

| Test ID | Testing Condition | Expected Result |
|---|---|---|
| ALT-01 | Water level below 25% | Low water level warning appears |
| ALT-02 | Water level exactly 25% | Below-threshold warning is not triggered by this condition alone |
| ALT-03 | Water level above 25% | Low water level condition is not triggered |
| ALT-04 | Zero detected water flow | No-flow condition is presented |
| ALT-05 | Positive detected water flow | Flow status reflects detected water movement |
| ALT-06 | Low water level and zero flow | Applicable warning conditions are presented |
| ALT-07 | Invalid water level measurement | Reading is not incorrectly interpreted as a valid zero level |
| ALT-08 | Restoration of normal conditions | Current alert state reflects the restored condition |
| ALT-09 | Repeated warning condition | Alert behavior remains consistent |

The alert threshold and presentation must
be verified against the deployed JavaScript
implementation.

A no-flow condition does not automatically
indicate equipment failure because the
water outlet may be intentionally closed.

Historical alert records may remain visible
after the current warning condition clears.

---

## 15. Connectivity Testing

| Test ID | Testing Condition | Expected Result |
|---|---|---|
| NET-01 | Wi-Fi connection | ESP32 connects to a compatible network |
| NET-02 | WiFiManager configuration | Configuration portal becomes available when required |
| NET-03 | Saved network connection | ESP32 attempts to connect using saved credentials |
| NET-04 | Mobile hotspot connection | ESP32 connects to a compatible hotspot |
| NET-05 | Network time synchronization | Valid system time is obtained |
| NET-06 | Secure Firebase communication | TLS communication is established |
| NET-07 | Firebase authentication | Device authentication succeeds |
| NET-08 | Database upload | Latest sensorData record is updated |
| NET-09 | Upload interval | Upload attempts follow the configured five-second interval |
| NET-10 | Dashboard synchronization | Available database changes appear on the dashboard |
| NET-11 | Local HTTP root endpoint | Device availability message is returned |
| NET-12 | Local data endpoint | Current sensor information is returned |
| NET-13 | Internet interruption | Cloud updates stop or become unavailable |
| NET-14 | Network restoration | Cloud updates resume when required conditions are restored |
| NET-15 | Remote monitoring | Authorized data access works from a separate internet connection |

---

## 16. Data Transmission Performance Testing

### 16.1 Purpose

To evaluate the consistency of monitoring
data transmission from the ESP32 to Firebase
and the web application.

### 16.2 Testing Procedure

1. Establish normal system connectivity.
2. Open the Firebase Realtime Database.
3. Open the AgriMonitor dashboard.
4. Observe the lastUpdated database field.
5. Record consecutive successful database
   update timestamps.
6. Calculate the interval between updates.
7. Introduce a controlled sensor condition change.
8. Record the time of the condition change.
9. Record the time the updated value becomes
   visible on the dashboard.
10. Calculate the end-to-end update delay.
11. Repeat the procedure.
12. Document delayed or unsuccessful updates.

Timing measurements must use a consistent
or synchronized time reference.

### 16.3 Database Update Interval

Update Interval (seconds) =

(Current Timestamp - Previous Timestamp) / 1000

The database timestamps are expressed
in milliseconds.

### 16.4 End-to-End Update Delay

Update Delay =

Dashboard Observation Time -
Physical Condition Change Time

The configured five-second upload interval
must not be interpreted as a guaranteed
five-second end-to-end response time.

### 16.5 Transmission Success Rate

Transmission Success Rate (%) =

(Successful Upload Attempts /
Total Recorded Upload Attempts) x 100

Successful and unsuccessful upload attempts
must be recorded through suitable firmware
logs or diagnostic evidence.

If total upload attempts cannot be verified,
a transmission success rate must not be claimed.

### 16.6 Transmission Testing Record

| Testing Parameter | Actual Observation | Status |
|---|---|---|
| Wi-Fi connectivity | ESP32 successfully connected | Completed |
| Firebase authentication | Device authentication established | Completed |
| Database transmission | Successful sensor data uploads recorded | Completed |
| Dashboard synchronization | Updated sensor readings displayed | Completed |
| Configured upload interval | 5 seconds | Configured |
| Remote monitoring | Dashboard accessed through a separate network | Completed |
| Network interruption and recovery | Dashboard connection status changed during disconnection and reconnection | Completed |
| Actual database update intervals | Not formally measured | Not Verified |
| End-to-end transmission delay | Not formally measured | Not Verified |
| Transmission success rate | Insufficient recorded upload statistics | Not Verified |
| Packet loss | Not formally measured | Not Verified |

Functional data transmission was demonstrated
during prototype testing.

However, formal transmission performance
measurements were not conducted.

For additional information, refer to
[Connectivity and Reliability Testing](connectivity-and-reliability-testing.md).

---

## 17. System Integration Testing

| Test ID | Integration Test | Expected Result |
|---|---|---|
| INT-01 | HC-SR04 to ESP32 | Distance measurements are processed |
| INT-02 | YF-S201 to ESP32 | Flow pulses are detected |
| INT-03 | Sensor calibration integration | Configured calibration parameters are applied |
| INT-04 | ESP32 to Wi-Fi | Wireless connection is established |
| INT-05 | ESP32 to Firebase Authentication | Authorized device session is established |
| INT-06 | ESP32 to Firebase Database | Monitoring information is transmitted |
| INT-07 | Firebase to web application | Available monitoring data is retrieved |
| INT-08 | Water level to dashboard | Water level percentage is displayed |
| INT-09 | Flow rate to dashboard | Water flow rate is displayed |
| INT-10 | Monitoring data to alerts | Applicable warning condition is displayed |
| INT-11 | Monitoring data to history | Recent monitoring information is presented |
| INT-12 | USB adapter to ESP32 | Independent device operation is supported |
| INT-13 | Mobile browser integration | Monitoring interface remains accessible |
| INT-14 | Network interruption and recovery | Updates resume after required conditions are restored |
| INT-15 | Unauthorized database access | Unauthorized operations are rejected |

---

## 18. System Reliability Testing

### 18.1 Purpose

To evaluate the ability of the prototype
to maintain consistent operation during
controlled monitoring sessions.

### 18.2 Continuous Operation Testing

The prototype should be operated for
a predefined observation period.

During the observation period, record:

- Device startup time.
- Sensor reading consistency.
- Successful database updates.
- Unexpected device restarts.
- Network interruptions.
- Missing or invalid readings.
- Dashboard update interruptions.
- Alert behavior.
- Hardware connection issues.

### 18.3 Proposed Observation Periods

| Test ID | Proposed Duration |
|---|---|
| REL-01 | 15 minutes |
| REL-02 | 30 minutes |
| REL-03 | 60 minutes |

These durations are proposed testing
conditions and do not represent completed
continuous operation tests.

### 18.4 Network Recovery Testing

1. Establish normal system operation.
2. Confirm that database updates are available.
3. Temporarily interrupt internet connectivity.
4. Observe the ESP32 and dashboard behavior.
5. Record the latest available database timestamp.
6. Restore internet connectivity.
7. Observe whether database updates resume.
8. Record the recovery duration.
9. Document any required manual intervention.

### 18.5 Power Recovery Testing

1. Establish normal monitoring operation.
2. Record the current monitoring information.
3. Disconnect the ESP32 power supply safely.
4. Restore the power supply.
5. Observe the device initialization.
6. Verify wireless reconnection.
7. Verify Firebase communication.
8. Verify dashboard updates.
9. Confirm the accumulated volume reset behavior.
10. Record the recovery results.

### 18.6 Operational Availability

Operational Availability (%) =

(Available Monitoring Time /
Total Observation Time) x 100

Monitoring availability must be defined
before testing using measurable criteria,
such as valid readings and sufficiently
recent database updates.

---

## 19. Security Testing

| Test ID | Security Test | Expected Result |
|---|---|---|
| SEC-01 | Valid device authentication | Authentication succeeds |
| SEC-02 | Invalid device credentials | Authentication is rejected |
| SEC-03 | Authenticated database read | Monitoring data is accessible |
| SEC-04 | Unauthenticated database read | Access is denied |
| SEC-05 | Authorized sensorData write | Device account can update monitoring data |
| SEC-06 | Unauthorized sensorData write | Write request is rejected |
| SEC-07 | Root-level database access | Unrestricted root access is denied |
| SEC-08 | Root-level waterLevel write | Client write request is denied |
| SEC-09 | TLS certificate verification | Valid server certificate is accepted |
| SEC-10 | Firmware credential review | Private credentials are excluded from shared firmware |
| SEC-11 | GitHub repository review | Potentially exposed credentials are identified |
| SEC-12 | Firebase API key review | API restrictions are evaluated |
| SEC-13 | Local HTTP exposure review | Local endpoints are not directly exposed publicly |
| SEC-14 | Data freshness verification | Latest update timestamp can be inspected |
| SEC-15 | Invalid sensor data handling | Invalid readings are represented appropriately |

Security testing must be conducted only
on authorized project resources.

Database permission tests should use
a controlled testing environment or
Firebase Emulator where practical.

The existing operational database must
not be modified unnecessarily during
security testing.

---

## 20. Usability Testing

### 20.1 Purpose

To evaluate whether the AgriMonitor web
application is understandable, accessible,
and convenient for its intended users.

### 20.2 Evaluation Criteria

| Criterion | Description |
|---|---|
| Ease of Use | Users can operate the application with minimal difficulty |
| Navigation | Users can locate the required monitoring sections |
| Readability | Monitoring values and labels are understandable |
| Information Presentation | Data is presented clearly and consistently |
| Alert Clarity | Warning conditions are easy to understand |
| Responsiveness | Interface adapts to different screen sizes |
| Usefulness | Monitoring information supports irrigation awareness |
| Overall Satisfaction | Users are satisfied with the monitoring experience |

### 20.3 Proposed User Tasks

Participants may be requested to:

1. Open the AgriMonitor web application.
2. Access the monitoring dashboard.
3. Identify the current water level.
4. Identify the current water flow rate.
5. Open the monitoring history.
6. Locate the alerts section.
7. Interpret a displayed warning condition.
8. Open the system information section.
9. Navigate the application using a mobile device.
10. Provide feedback regarding the interface.

---

## 21. User and Stakeholder Evaluation

User and stakeholder evaluation assesses
the usefulness, usability, accessibility,
and practical suitability of AgriMonitor.

The evaluation follows the official
Integrated System Evaluation and Stakeholder
Feedback Form prescribed by the subject
instructor.

Evaluation results must be based on actual
respondent submissions.

Formal evaluation results are not included
in the current developer testing records.

---

## 22. IoT Technical Evaluation

The technical evaluation focuses on the
implemented Internet of Things system.

Evaluation areas include:

- Hardware and software integration.
- Sensor reliability.
- Sensor data processing.
- Wireless communication.
- Cloud data transmission.
- Web-based monitoring.
- Connectivity interruption handling.
- Practical system usefulness.

Automatic actuator control is not applicable
to the current monitoring-only prototype.

The evaluation shall follow the official
IoT technical evaluation instrument.

---

## 23. Evaluation Rating Scale

The official evaluation rating scale
prescribed by the subject instructor
shall be used.

| Rating | Interpretation |
|---|---|
| 5 | Strongly Agree |
| 4 | Agree |
| 3 | Neither Agree nor Disagree |
| 2 | Disagree |
| 1 | Strongly Disagree |
| N/A | Not Applicable / Not Tested |

Evaluation responses shall be collected
through the official Google Form.

Original responses shall be preserved
in the linked Google Sheets.

No numerical evaluation results shall
be reported without actual respondent data.

N/A responses shall not be treated
as numerical ratings.

---

## 24. Testing Status Classification

| Status | Description |
|---|---|
| PASS | Actual result satisfies the established acceptance criteria |
| FAIL | Actual result does not satisfy the established acceptance criteria |
| COMPLETED | Testing was conducted and results were documented |
| NOT VERIFIED | A specific measurement or requirement was not independently verified |
| PENDING | Testing has not yet been completed |
| BLOCKED | Testing cannot proceed due to an identified dependency or issue |
| NOT APPLICABLE | Test does not apply to the implemented prototype |
| PARTIALLY VERIFIED | Essential functions were demonstrated, but additional verification remains necessary |

Completed testing does not automatically
indicate that all acceptance criteria
have been satisfied.

A test shall only be marked as PASS
when supported by actual observations
and corresponding acceptance criteria.


---

## 25. General Test Case Record

| Information | Description |
|---|---|
| Test ID | Unique test identifier |
| Test Name | Description of the test |
| Testing Date | Actual date of testing |
| Tested By | Responsible group member |
| Preconditions | Required testing conditions |
| Testing Procedure | Steps performed during testing |
| Expected Result | Defined expected system behavior |
| Actual Result | Observed system behavior |
| Test Status | PASS, FAIL, PENDING, BLOCKED, or NOT APPLICABLE |
| Evidence | Screenshot, photograph, log, or measurement record |
| Remarks | Additional observations |
| Corrective Action | Required correction when applicable |

---

## 26. Testing Results Summary

| Testing Category | Actual Result | Status |
|---|---|---|
| Hardware Testing | ESP32 and both sensors demonstrated functional operation | Completed |
| Ultrasonic Distance Testing | 95.26% mean agreement across six trials | Completed |
| Calibrated Distance Range Testing | 97.40% mean agreement across five applicable trials | Completed |
| Water Volume Testing | 90.86% mean agreement across five trials | Completed |
| Water Flow Rate Detection | Positive and zero-flow readings observed | Completed |
| Independent Flow Rate Accuracy | No independent timed comparison recorded | Not Verified |
| Web Application Testing | Essential monitoring functions demonstrated | Partially Verified |
| Low-Water Alert Testing | Warning popup displayed at 23.75% | Completed |
| Connectivity Testing | Wi-Fi and Firebase communication demonstrated | Partially Verified |
| Remote Monitoring | Separate-network access demonstrated | Completed |
| System Integration Testing | Essential end-to-end monitoring functions demonstrated | Partially Verified |
| Independent Power Testing | USB adapter operation demonstrated | Completed |
| Network Recovery | Disconnection and reconnection behavior observed | Completed |
| Long-Duration Reliability | Formal continuous operation testing not recorded | Not Verified |
| Security Testing | Normal authentication and TLS communication demonstrated | Partially Verified |
| Formal Usability Evaluation | No formal evaluation results available | Pending |
| Stakeholder Evaluation | No formal respondent results available | Pending |
| Automatic Irrigation Control | Not included in the implemented prototype | Not Applicable |

### Measurement Performance Summary

| Measurement | Recorded Result |
|---|---:|
| Ultrasonic Distance Mean Agreement | 95.26% |
| Agreement Within Calibrated Distance Range | 97.40% |
| Ultrasonic Distance Mean Percentage Error | 4.74% |
| Water Volume Mean Agreement | 90.86% |
| Water Volume Mean Percentage Error | 9.14% |
| Total Reference Water Volume | 3.000 L |
| Total Measured Water Volume | 2.724 L |
| Aggregate Volume Error | 9.20% |

### Overall Testing Assessment

The AgriMonitor prototype demonstrated
its essential water level monitoring,
water flow monitoring, cloud transmission,
web-based alert, and remote monitoring
functions.

The recorded measurement comparisons
provide preliminary evidence of sensor
performance under controlled conditions.

Formal long-duration reliability,
independent flow rate accuracy, complete
security verification, and stakeholder
evaluation remain areas requiring
additional assessment.

An overall system pass rate is not
reported because not all proposed test
cases were formally executed and verified.

The recorded agreement percentages
represent separate measurement comparisons
and must not be combined into a single
overall system accuracy percentage.

---

## 27. Testing Evidence Requirements

Testing activities should be supported
by appropriate evidence.

Acceptable evidence includes:

- Arduino Serial Monitor screenshots.
- Firmware compilation and upload records.
- Sensor calibration records.
- Reference measurement photographs.
- Water flow measurement records.
- Firebase database screenshots.
- Database timestamp records.
- Dashboard screenshots.
- Alert condition screenshots.
- Mobile interface screenshots.
- Network interruption records.
- Prototype operation photographs.
- Technical evaluation forms.
- User acceptance evaluation forms.
- Actual stakeholder feedback.
- Issue and correction records.

Testing evidence must correspond to
the actual test case and observed result.

Private credentials and unnecessary
personal information must be removed
before uploading evidence to GitHub.

---

## 28. Issue Reporting and Retesting

When a test fails:

1. Record the failed test identifier.
2. Document the observed behavior.
3. Identify the possible cause.
4. Preserve the available testing evidence.
5. Determine the required corrective action.
6. Apply the appropriate correction.
7. Record the implementation change.
8. Repeat the affected test.
9. Compare the new result with the
   original expected result.
10. Document the final test status.

Original failed test records must be
retained to demonstrate the actual
development and improvement process.

---

## 29. Testing Responsibilities

The project group is responsible for
planning, conducting, and documenting
the required testing activities.

Testing responsibilities include:

- Hardware preparation.
- Sensor measurement verification.
- Firmware testing.
- Web application testing.
- Firebase and network testing.
- Evidence collection.
- Data analysis.
- Issue documentation.
- Corrective actions.
- Retesting.
- Evaluation coordination.

Individual responsibilities must be
assigned according to the actual
contributions of group members.

---

## 30. System Acceptance Criteria

The prototype should satisfy the
following functional requirements:

- Both sensors provide usable measurements.
- Sensor calibration parameters are applied.
- Measurement performance satisfies the
  established acceptance tolerances.
- The ESP32 processes monitoring information.
- Wireless connectivity is established.
- Firebase receives monitoring data.
- The dashboard displays available readings.
- Predefined warning conditions are presented.
- Independent USB power operation is supported.
- Basic database access restrictions operate
  according to the configured rules.
- Communication recovery is evaluated.
- System limitations are documented.
- Required testing evidence is available.

Final system acceptance must be based
on actual testing results and applicable
academic evaluation requirements.

---

## 31. Testing Limitations

The testing plan is subject to the
following limitations:

- Testing is conducted using a controlled
  small-scale prototype.
- Actual farm conditions may differ
  from the testing environment.
- Sensor readings may be affected by
  installation conditions and water movement.
- Flow measurements may be affected by
  pressure, flow range, and hose configuration.
- Network performance may vary.
- Firebase service availability may affect
  cloud-based monitoring.
- Long-term field reliability requires
  additional evaluation.
- The system does not include automatic
  water pump or valve control.
- Formal security testing remains limited
  to the defined prototype requirements.
- Stakeholder evaluation depends on
  participant availability.

---

## 32. Related Documentation

- [Project Objectives](../01-project-documentation/project-objectives.md)
- [Scope and Limitations](../01-project-documentation/scope-and-limitations.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)

---

## 33. Conclusion

The AgriMonitor system testing plan
provides a structured approach for
evaluating the hardware, software,
communication, integration, security,
and usability of the prototype.

The testing procedures support the
verification of the approved project
objectives and functional requirements.

Actual measurements, observed system
behavior, testing evidence, and evaluation
results must be documented accurately.

The testing process also supports
issue identification, corrective actions,
system improvements, and preparation
for the final project demonstration.
