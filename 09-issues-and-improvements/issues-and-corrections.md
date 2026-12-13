# AgriMonitor Issues, Corrections, and Improvement Records

## 1. Introduction

This document presents the technical issues
encountered during the development, integration,
testing, and deployment of the AgriMonitor
IoT-based irrigation monitoring system.

It includes identified problems, implemented
corrective actions, recorded verification
results, remaining limitations, and recommended
system improvements.

---

## 2. Purpose

The issue and improvement records are maintained to:

- Document actual development challenges.
- Identify affected system components.
- Record implemented corrective actions.
- Monitor unresolved technical concerns.
- Support future system maintenance.
- Improve hardware and software integration.
- Maintain transparency in project documentation.
- Provide references for future researchers.

---

## 3. Issue Status Classification

| Status | Description |
|---|---|
| RESOLVED | Corrective action was implemented and normal functionality was observed |
| PARTIALLY RESOLVED | Corrective action was implemented but additional verification is required |
| OPEN | The identified concern requires further corrective action |
| NOT VERIFIED | Complete verification has not been conducted |
| FUTURE IMPROVEMENT | A proposed enhancement beyond the current implementation |

A resolved issue does not establish that
the affected component will operate without
failure under every possible condition.

---

## 4. Hardware Issues

### 4.1 Limited Breadboard Connection Space

| Information | Description |
|---|---|
| Issue ID | ISS-HW-01 |
| Affected Component | ESP32 and breadboard |
| Identified Problem | Limited accessible connection points around the ESP32 |
| Corrective Action | Rearranged component connections and adjusted jumper wire placement |
| Recorded Result | Required electrical connections were established |
| Status | RESOLVED |

During initial assembly, the ESP32 occupied
breadboard space that limited access to
some required connection points.

The wiring arrangement was adjusted to
provide the necessary electrical connections.

The final documented prototype uses
one breadboard.

---

### 4.2 Loose Jumper Wire Connections

| Information | Description |
|---|---|
| Issue ID | ISS-HW-02 |
| Affected Component | Jumper wires and sensor connections |
| Identified Problem | Difficulty establishing secure connections |
| Corrective Action | Used suitable jumper wire connectors and adjusted wiring |
| Recorded Result | Functional sensor connections were established |
| Status | RESOLVED |

Suitable jumper wires were used to improve
component connectivity during development.

Temporary breadboard-based connections
remain a limitation for permanent deployment.

---

### 4.3 Sensor Signal Voltage Compatibility

| Information | Description |
|---|---|
| Issue ID | ISS-HW-03 |
| Affected Component | HC-SR04, YF-S201, and ESP32 |
| Identified Problem | Sensor signal voltage compatibility with ESP32 GPIO inputs |
| Corrective Action | Integrated a four-channel logic level converter |
| Recorded Result | Functional ultrasonic and flow sensor readings were observed |
| Status | PARTIALLY RESOLVED |

The ESP32 uses 3.3V GPIO logic.

A logic level converter was integrated
to support compatible sensor signal levels.

The converter uses:

- 5V high-voltage reference.
- 3.3V low-voltage reference.
- Common electrical ground.
- Separate channels for sensor signals.

Complete signal voltage and waveform
verification was not formally conducted.

---

## 5. Sensor Issues

### 5.1 Initial Analog Water Level Sensor Limitations

| Information | Description |
|---|---|
| Issue ID | ISS-SEN-01 |
| Affected Component | Initial analog water level sensor |
| Identified Problem | Initial readings depended on sensor immersion and operating conditions |
| Corrective Action | Adopted an HC-SR04 ultrasonic sensor for the final monitoring configuration |
| Recorded Result | Non-contact water level monitoring was implemented |
| Status | RESOLVED |

An analog water level sensor was used
during initial development and testing.

The final prototype uses the HC-SR04
ultrasonic sensor to estimate water
level through distance measurement.

The initial analog sensor remains part
of the recorded development expenses
but is not part of the final operating
sensor configuration.

---

### 5.2 Initial Water Flow Sensor Zero Readings

| Information | Description |
|---|---|
| Issue ID | ISS-SEN-02 |
| Affected Component | YF-S201 water flow sensor |
| Identified Problem | Initial flow readings remained at zero during testing |
| Corrective Action | Reviewed power, common ground, signal connections, and voltage conversion |
| Recorded Result | Pulse detection and positive flow readings were established |
| Status | RESOLVED |

The final configuration uses GPIO27
for the converted water flow signal.

Subsequent testing demonstrated positive
flow readings between 2.46 and 2.59 L/min
during a recorded functional test.

The sensor also returned to zero flow
when water movement stopped.

---

### 5.3 Water Flow Calibration Adjustment

| Information | Description |
|---|---|
| Issue ID | ISS-SEN-03 |
| Affected Component | Water flow measurement |
| Identified Problem | The nominal calibration factor required adjustment |
| Corrective Action | Conducted three one-liter calibration trials |
| Recorded Result | Updated calibration factor and pulses-per-liter value |
| Status | RESOLVED |

Recorded calibration results:

| Trial | Reference Volume | Recorded Pulses |
|---|---:|---:|
| 1 | 1.000 L | 454 |
| 2 | 1.000 L | 470 |
| 3 | 1.000 L | 465 |
| Average | 1.000 L | 463 |

Updated calibration computation:

```text
Pulses per Liter = (454 + 470 + 465) / 3

Pulses per Liter = 463

Calibration Factor = 463 / 60

Calibration Factor = approximately 7.7167
```

The updated parameters were integrated
into the ESP32 firmware.

The calibration adjustment does not
establish certified measurement accuracy.

---

### 5.4 Remaining Water Volume Measurement Differences

| Information | Description |
|---|---|
| Issue ID | ISS-SEN-04 |
| Affected Component | Accumulated water volume measurement |
| Identified Problem | Recorded water volume remained below the reference volume |
| Corrective Action | Updated calibration parameters and conducted reference volume comparisons |
| Recorded Result | Measurement differences were quantified |
| Status | PARTIALLY RESOLVED |

Recorded post-calibration comparison results:

| Evaluation | Result |
|---|---:|
| Number of Comparison Trials | 5 |
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Total Measurement Difference | 0.276 L |
| Mean Measurement Agreement | 90.86% |
| Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |

Aggregate volume error computation:

```text
Aggregate Error = (0.276 / 3.000) x 100

Aggregate Error = 9.20%
```

Further calibration and controlled
measurement testing are recommended.

Independent flow rate accuracy in L/min
has not been established.

---

### 5.5 Ultrasonic Distance Measurement Differences

| Information | Description |
|---|---|
| Issue ID | ISS-SEN-05 |
| Affected Component | HC-SR04 ultrasonic sensor |
| Identified Problem | Differences between measured and reference distances |
| Corrective Action | Established calibration reference distances and conducted distance comparisons |
| Recorded Result | Measurement agreement and remaining differences were documented |
| Status | PARTIALLY RESOLVED |

Configured calibration parameters:

| Parameter | Value |
|---|---:|
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |

Recorded distance comparison results:

| Evaluation | Result |
|---|---:|
| Total Distance Comparison Trials | 6 |
| Mean Measurement Agreement | 95.26% |
| Mean Absolute Percentage Error | 4.74% |
| Trials Within Calibrated Range | 5 |
| Within-Range Measurement Agreement | 97.40% |
| Within-Range Mean Absolute Percentage Error | 2.60% |

One comparison trial was outside the
configured calibration range.

The recorded results describe distance
measurement agreement rather than
independently verified water level
percentage accuracy.

---

## 6. Firmware Issues

### 6.1 Communication Port Availability

| Information | Description |
|---|---|
| Issue ID | ISS-FW-01 |
| Affected Component | Arduino IDE and ESP32 USB communication |
| Identified Problem | Communication port was temporarily unavailable or occupied |
| Corrective Action | Released the occupied communication port and repeated the upload procedure |
| Recorded Result | Successful firmware uploading was established |
| Status | RESOLVED |

Communication port availability was
encountered during firmware development.

Subsequent firmware uploading and
serial monitoring were successful.

---

### 6.2 Firmware Resource Utilization

| Information | Description |
|---|---|
| Issue ID | ISS-FW-02 |
| Affected Component | ESP32 firmware |
| Identified Concern | Limited remaining program storage for future features |
| Corrective Action | Recorded firmware resource utilization for technical review |
| Recorded Result | Secure firmware compiled successfully |
| Status | FUTURE IMPROVEMENT |

Recorded secure firmware compilation:

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| Program Storage | 1,174,790 bytes | 1,310,720 bytes | 89.63% |
| Dynamic Memory | 52,156 bytes | 327,680 bytes | 15.92% |

Remaining program storage:

```text
Remaining Storage = 1,310,720 - 1,174,790

Remaining Storage = 135,930 bytes
```

The recorded firmware compiled successfully.

However, future feature additions should
consider available program storage and
library resource requirements.

This concern does not represent a recorded
firmware compilation failure.

---

## 7. Network and Connectivity Issues

### 7.1 Dependence on Network Availability

| Information | Description |
|---|---|
| Issue ID | ISS-NET-01 |
| Affected Component | ESP32 wireless communication |
| Identified Problem | Cloud monitoring depends on available Wi-Fi and internet connectivity |
| Corrective Action | Integrated WiFiManager and automatic Wi-Fi reconnection |
| Recorded Result | Wi-Fi and mobile hotspot connectivity demonstrated |
| Status | PARTIALLY RESOLVED |

The firmware supports configurable
wireless network access.

Configured network parameters include:

- 2.4 GHz Wi-Fi connectivity.
- Station mode.
- Automatic reconnection.
- 20-second connection timeout.
- 180-second configuration portal timeout.

Complete configuration portal behavior
under all network conditions remains
unverified.

---

### 7.2 Monitoring Interruption During Disconnection

| Information | Description |
|---|---|
| Issue ID | ISS-NET-02 |
| Affected Component | ESP32, Firebase, and web application |
| Identified Problem | Monitoring information may stop updating during communication interruption |
| Corrective Action | Implemented reconnection behavior and dashboard connection status monitoring |
| Recorded Result | Device disconnection and monitoring recovery were observed |
| Status | PARTIALLY RESOLVED |

Monitoring resumed without manually
refreshing the dashboard during a
recorded functional test.

The dashboard uses a documented
stale-data detection period of
approximately 20 seconds.

Exact detection timing, recovery duration,
communication latency, and packet-loss
rate were not formally measured.

---

## 8. Power Supply Issues

### 8.1 Initial Dependence on Laptop USB Power

| Information | Description |
|---|---|
| Issue ID | ISS-PWR-01 |
| Affected Component | ESP32 power supply |
| Identified Limitation | Initial development required a laptop USB connection |
| Corrective Action | Used an independent USB power adapter |
| Recorded Result | Prototype operation demonstrated while the laptop was turned off |
| Status | RESOLVED |

Final power supply configuration:

| Parameter | Value |
|---|---|
| Power Source | USB Power Adapter |
| Rated Voltage | 5V DC |
| Rated Current | 2.4A |

The rated output is based on the
power adapter label.

Actual current consumption was not
formally measured.

---

### 8.2 Absence of Backup Power

| Information | Description |
|---|---|
| Issue ID | ISS-PWR-02 |
| Affected Component | Prototype power supply |
| Identified Limitation | No battery backup during electrical interruption |
| Corrective Action | No backup power system implemented |
| Recorded Result | Continuous external power remains necessary |
| Status | FUTURE IMPROVEMENT |

A suitable backup power configuration
may be considered in future development.

---

## 9. Web Application Issues

### 9.1 Device Connection Status Monitoring

| Information | Description |
|---|---|
| Issue ID | ISS-WEB-01 |
| Affected Component | Web monitoring dashboard |
| Identified Concern | Previously uploaded information may remain visible when the device disconnects |
| Corrective Action | Implemented device connection status and stale-data detection |
| Recorded Result | Disconnection and recovery indications were observed |
| Status | PARTIALLY RESOLVED |

The current implementation helps users
identify interruptions in monitoring updates.

Previously uploaded values must not be
interpreted as confirmed current readings
during communication interruptions.

Complete stale-data timing verification
remains necessary.

---

### 9.2 Complete Web Application Verification

| Information | Description |
|---|---|
| Issue ID | ISS-WEB-02 |
| Affected Component | Web application modules |
| Identified Concern | Not all application functions have undergone complete verification |
| Corrective Action | Documented completed and unverified application functions |
| Recorded Result | Essential monitoring functions demonstrated |
| Status | NOT VERIFIED |

Additional verification is required for:

- Complete application navigation.
- History chart behavior.
- Account management functions.
- Cross-browser compatibility.
- Complete responsive layout behavior.
- Invalid sensor measurement display.
- Complete alert boundary conditions.

These items represent verification gaps
rather than confirmed software failures.

---

## 10. Database and Data Management Issues

### 10.1 Limited Historical Data Retention

| Information | Description |
|---|---|
| Issue ID | ISS-DB-01 |
| Affected Component | Firebase Realtime Database |
| Identified Limitation | The current monitoring record is overwritten during successful uploads |
| Corrective Action | Documented the latest-record storage structure |
| Recorded Result | Current monitoring information remains available |
| Status | FUTURE IMPROVEMENT |

The current firmware writes monitoring
information under the /sensorData node.

Permanent historical storage is not
implemented.

Future development may introduce
timestamp-based measurement records
and appropriate data retention policies.

---

### 10.2 Accumulated Water Volume Reset

| Information | Description |
|---|---|
| Issue ID | ISS-DB-02 |
| Affected Component | ESP32 accumulated volume processing |
| Identified Limitation | Accumulated water volume resets after device restart |
| Corrective Action | Documented session-based volume accumulation |
| Recorded Result | Accumulated volume is available during the current operating session |
| Status | FUTURE IMPROVEMENT |

Persistent volume storage may be considered
in future development.

Any persistence mechanism should account
for restart recovery, storage endurance,
and data consistency.

---

### 10.3 Missing Offline Measurement Recovery

| Information | Description |
|---|---|
| Issue ID | ISS-DB-03 |
| Affected Component | Firmware and cloud data transmission |
| Identified Limitation | Missed offline measurements are not permanently buffered and replayed |
| Corrective Action | Documented the current transmission limitation |
| Recorded Result | Latest-record transmission resumes when communication is restored |
| Status | FUTURE IMPROVEMENT |

Future implementation may introduce
controlled offline buffering and
measurement synchronization.

---

## 11. Security Issues

### 11.1 Firebase API Key Security Review

| Information | Description |
|---|---|
| Issue ID | ISS-SEC-01 |
| Affected Component | Firebase configuration and GitHub repository |
| Identified Concern | GitHub secret scanning alert associated with the Firebase API key |
| Corrective Action | Reviewed the key configuration and documented shared usage |
| Recorded Result | Existing configuration retained pending further security review |
| Status | OPEN |

The Firebase API key was reported as
being shared by the ESP32 firmware
and web application.

The reviewed configuration included
multiple permitted Google Cloud APIs
and no application-level restriction.

A Firebase API key alone does not
authorize access to protected database
records.

However, further review of the permitted
APIs and appropriate key restrictions
is recommended.

The shared key should not be revoked
or modified without evaluating the
effect on both system components.

---

### 11.2 Sensitive Configuration Exposure Prevention

| Information | Description |
|---|---|
| Issue ID | ISS-SEC-02 |
| Affected Component | Public firmware and repository configuration |
| Identified Concern | Possible exposure of private configuration values |
| Corrective Action | Replaced sensitive firmware values with placeholders and added repository exclusions |
| Recorded Result | Sanitized firmware configuration prepared |
| Status | PARTIALLY RESOLVED |

Sensitive configuration information includes:

- Device account passwords.
- Private network credentials.
- Configuration access point passwords.
- Authentication tokens.
- Service account private keys.

The .gitignore file does not automatically
remove previously committed information.

Complete repository history and credential
exposure review remains necessary.

---

### 11.3 Local HTTP Server Security

| Information | Description |
|---|---|
| Issue ID | ISS-SEC-03 |
| Affected Component | ESP32 local HTTP server |
| Identified Limitation | Local endpoints do not implement authentication or HTTPS |
| Corrective Action | Documented local access restrictions and security limitations |
| Recorded Result | Local server intended for trusted network use |
| Status | OPEN |

The firmware includes the following
local HTTP endpoints:

- /
- /data

The local server should not be exposed
directly to the public internet.

Future improvements may include
authenticated access or removal of
unnecessary local endpoints.

---

### 11.4 Comprehensive Security Verification

| Information | Description |
|---|---|
| Issue ID | ISS-SEC-04 |
| Affected Component | Authentication, database access, and TLS communication |
| Identified Concern | Negative security testing remains incomplete |
| Corrective Action | Documented implemented controls and verification limitations |
| Recorded Result | Normal authenticated Firebase and TLS communication demonstrated |
| Status | NOT VERIFIED |

Further verification should include:

- Invalid device authentication.
- Unauthorized database read attempts.
- Unauthorized database write attempts.
- Negative TLS certificate testing.
- Database field validation.
- Repository credential exposure review.

These items represent incomplete
security verification rather than
confirmed successful security attacks.

---

## 12. Documentation and Repository Issues

### 12.1 Separation of System and Documentation Repositories

| Information | Description |
|---|---|
| Issue ID | ISS-DOC-01 |
| Affected Component | GitHub repository organization |
| Identified Concern | System development materials and documentation required separate organization |
| Corrective Action | Established separate System and Documentation repositories |
| Recorded Result | Repository materials organized according to their intended purpose |
| Status | RESOLVED |

System Repository:

https://github.com/josielderosa-mabini/agrimonitor

Documentation Repository:

https://github.com/josielderosa-mabini/agrimonitor-documentation

---

### 12.2 Duplicate Technical Manual Directory

| Information | Description |
|---|---|
| Issue ID | ISS-DOC-02 |
| Affected Component | Documentation Repository |
| Identified Problem | The technical manual was initially placed inside a duplicate 06-manuals directory |
| Corrective Action | Removed the duplicate directory and restored the technical manual in the correct location |
| Recorded Result | User manual and technical manual maintained under the intended directory |
| Status | RESOLVED |

Correct directory structure:

```text
06-manuals/
    user-manual.md
    technical-manual.md
```

This correction concerns repository
organization rather than IoT system
functionality.

---

### 12.3 Documentation Consistency

| Information | Description |
|---|---|
| Issue ID | ISS-DOC-03 |
| Affected Component | Project and technical documentation |
| Identified Concern | Earlier documentation required alignment with actual implementation records |
| Corrective Action | Updated hardware quantities, expenses, operating intervals, and verification classifications |
| Recorded Result | Revised documentation prepared using recorded project information |
| Status | PARTIALLY RESOLVED |

Important documentation corrections include:

- Final breadboard quantity of one.
- Final HC-SR04 ultrasonic sensor configuration.
- Independent 5V, 2.4A USB power adapter.
- Five-second Firebase upload interval.
- Actual project expenses of PHP 2,644.
- Separation of measurement agreement
  from certified sensor accuracy.
- Separation of completed tests from
  unverified evaluation activities.

Final repository-wide consistency and
link verification should be conducted
before academic submission.

---

## 13. Consolidated Issue Register

| Issue ID | Issue or Concern | Status |
|---|---|---|
| ISS-HW-01 | Limited breadboard connection space | RESOLVED |
| ISS-HW-02 | Loose jumper wire connections | RESOLVED |
| ISS-HW-03 | Sensor signal voltage compatibility | PARTIALLY RESOLVED |
| ISS-SEN-01 | Initial analog sensor limitations | RESOLVED |
| ISS-SEN-02 | Initial zero flow readings | RESOLVED |
| ISS-SEN-03 | Flow calibration adjustment | RESOLVED |
| ISS-SEN-04 | Water volume measurement differences | PARTIALLY RESOLVED |
| ISS-SEN-05 | Ultrasonic distance measurement differences | PARTIALLY RESOLVED |
| ISS-FW-01 | Communication port availability | RESOLVED |
| ISS-FW-02 | Firmware resource utilization | FUTURE IMPROVEMENT |
| ISS-NET-01 | Network availability dependence | PARTIALLY RESOLVED |
| ISS-NET-02 | Monitoring interruption | PARTIALLY RESOLVED |
| ISS-PWR-01 | Initial laptop power dependence | RESOLVED |
| ISS-PWR-02 | Absence of backup power | FUTURE IMPROVEMENT |
| ISS-WEB-01 | Device connection status monitoring | PARTIALLY RESOLVED |
| ISS-WEB-02 | Complete web application verification | NOT VERIFIED |
| ISS-DB-01 | Limited historical data retention | FUTURE IMPROVEMENT |
| ISS-DB-02 | Accumulated volume reset | FUTURE IMPROVEMENT |
| ISS-DB-03 | Missing offline measurement recovery | FUTURE IMPROVEMENT |
| ISS-SEC-01 | Firebase API key review | OPEN |
| ISS-SEC-02 | Sensitive configuration exposure prevention | PARTIALLY RESOLVED |
| ISS-SEC-03 | Local HTTP server security | OPEN |
| ISS-SEC-04 | Comprehensive security verification | NOT VERIFIED |
| ISS-DOC-01 | Repository separation | RESOLVED |
| ISS-DOC-02 | Duplicate technical manual directory | RESOLVED |
| ISS-DOC-03 | Documentation consistency | PARTIALLY RESOLVED |

---

## 14. Issue Status Summary

| Status | Number of Entries |
|---|---:|
| RESOLVED | 9 |
| PARTIALLY RESOLVED | 8 |
| OPEN | 2 |
| NOT VERIFIED | 2 |
| FUTURE IMPROVEMENT | 5 |
| Total | 26 |

The register includes actual development
issues, implementation limitations,
verification gaps, and future improvements.

The 26 entries do not represent
26 independent software or hardware
failures.

The issue identifiers were assigned
for documentation purposes.

Exact occurrence and resolution dates
were not available for every entry.

---

## 15. Corrective Action Verification

Implemented corrective actions were
supported by available project records,
including:

- Successful firmware compilation.
- Successful ESP32 firmware uploading.
- Functional ultrasonic measurements.
- Functional water flow pulse detection.
- Recorded sensor calibration trials.
- Recorded measurement comparisons.
- Successful Firebase data transmission.
- Remote dashboard monitoring.
- Low water level warning observation.
- Device disconnection and recovery.
- Independent USB power operation.

These observations support the documented
corrective actions within the recorded
prototype testing conditions.

Additional verification remains necessary
for partially resolved and unverified
technical concerns.

---

## 16. Issue Reporting Template

Future issues may be documented using
the following format.

| Information | Required Description |
|---|---|
| Issue ID | Unique issue identifier |
| Date Observed | Actual date of occurrence |
| Reported By | Actual person reporting the issue |
| Affected Component | Relevant system component |
| Issue Description | Observed problem or limitation |
| Expected Behavior | Intended system behavior |
| Actual Behavior | Recorded system behavior |
| Supporting Evidence | Available screenshots, photographs, or logs |
| Corrective Action | Applied or proposed solution |
| Verification Result | Actual result after corrective action |
| Status | Current issue classification |

Issue records must reflect actual
observations and development activities.

Unsupported dates, contributors, and
verification results must not be added.

---

## 17. Recommended Improvement Priorities

### 17.1 High Priority

- Complete Firebase API key security review.
- Review repository history for sensitive information.
- Improve electrical connection protection.
- Conduct comprehensive database authorization testing.
- Address local HTTP server security limitations.
- Conduct additional sensor measurement verification.

### 17.2 Medium Priority

- Improve water flow calibration.
- Evaluate independent water level percentage accuracy.
- Evaluate independent flow rate accuracy.
- Conduct long-duration reliability testing.
- Measure communication latency and recovery duration.
- Improve invalid measurement handling.
- Complete web application verification.

### 17.3 Future Development

- Implement permanent historical data storage.
- Introduce persistent accumulated volume storage.
- Implement controlled offline measurement buffering.
- Provide suitable backup power.
- Improve environmental protection.
- Conduct actual agricultural field validation.

These priorities are recommended
development activities rather than
completed improvements.

---

## 18. Change Management Guidelines

Future corrections and improvements
should follow these procedures:

1. Identify the issue or improvement requirement.
2. Record the affected system component.
3. Preserve the current working configuration.
4. Identify an appropriate corrective action.
5. Implement the correction in a controlled environment.
6. Conduct relevant functional testing.
7. Record the actual verification result.
8. Review potential security implications.
9. Commit the verified source code changes.
10. Update the related documentation.
11. Update the issue status.

Commit histories should reflect actual
development and maintenance activities.

---

## 19. Related Documentation

### Project Documentation

- [Project Overview](../01-project-documentation/project-overview.md)
- [Project Objectives](../01-project-documentation/project-objectives.md)
- [Scope and Limitations](../01-project-documentation/scope-and-limitations.md)

### Hardware Documentation

- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Bill of Materials](../03-hardware-documentation/bill-of-materials.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)

### Technical Implementation

- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [Communication and Connectivity](../04-technical-implementation/communication-and-connectivity.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)

### Testing and Evaluation

- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

### Other Documentation

- [User Manual](../06-manuals/user-manual.md)
- [Technical Manual](../06-manuals/technical-manual.md)
- [Deployment Record](../07-deployment-records/deployment-record.md)
- [Stakeholder Feedback Documentation](../08-stakeholder-feedback/stakeholder-feedback.md)

---

## 20. Conclusion

The development of AgriMonitor involved
hardware integration challenges, sensor
calibration adjustments, firmware development,
network configuration, cloud integration,
and documentation corrections.

Implemented corrective actions supported
the functional operation of the IoT
monitoring prototype.

The consolidated issue register contains
26 documentation entries, including
resolved issues, partially resolved
concerns, open security issues, incomplete
verification activities, and proposed
future improvements.

The remaining concerns should be addressed
through controlled technical development,
additional testing, appropriate security
review, and accurate documentation.

Continuous improvement is recommended
before permanent agricultural deployment.
