# AgriMonitor Future Improvements and Recommendations

## 1. Introduction

This document presents recommended improvements
for the AgriMonitor IoT-based irrigation water
level and flow monitoring system.

The recommendations are based on documented
implementation results, technical observations,
measurement comparisons, identified issues,
and current system limitations.

The proposed improvements aim to enhance
measurement performance, reliability, security,
usability, and suitability for agricultural use.

All improvements presented in this document
are recommendations for future development
unless otherwise stated.

---

## 2. Current System Implementation

The current AgriMonitor prototype includes:

- ESP32-based sensor processing.
- HC-SR04 ultrasonic water level monitoring.
- YF-S201 water flow monitoring.
- Logic level conversion.
- Wi-Fi connectivity through WiFiManager.
- Firebase Authentication.
- Firebase Realtime Database.
- Secure cloud communication using TLS.
- Web-based monitoring through GitHub Pages.
- Water level and flow rate display.
- Accumulated water volume monitoring.
- Low water level warning.
- Device connection status monitoring.
- Remote monitoring capability.
- Independent USB power operation.

The prototype supports essential IoT monitoring
functions under controlled testing conditions.

Permanent agricultural field deployment has
not been established.

---

## 3. Basis for Recommended Improvements

| Evaluation Area | Recorded Result or Limitation |
|---|---|
| Ultrasonic Distance Measurement | Mean measurement agreement of 95.26% across six trials |
| Within-Range Distance Measurement | Mean measurement agreement of 97.40% across five trials |
| Water Volume Measurement | Mean measurement agreement of 90.86% across five trials |
| Aggregate Volume Error | 9.20% |
| Independent Water Level Percentage Accuracy | Not verified |
| Independent Flow Rate Accuracy | Not verified |
| Communication Latency | Not formally measured |
| Long-Duration Reliability | Not verified |
| Historical Data Storage | Latest-record storage only |
| Backup Power | Not implemented |
| Environmental Protection | Limited prototype protection |
| Comprehensive Security Testing | Incomplete |
| Stakeholder Evaluation | Formal results not documented |
| Agricultural Field Deployment | Not conducted |

The recorded measurement agreement values
describe separate sensor comparison procedures.

They do not establish certified measurement
accuracy or an overall system accuracy rating.

---

## 4. Hardware Improvements

### 4.1 Improved Electrical Connections

Current Limitation:

The prototype uses temporary breadboard
connections and jumper wires.

Recommended Improvement:

- Replace temporary connections with more
  secure electrical connections.
- Consider a suitable soldered prototype
  board or printed circuit board.
- Organize wiring using appropriate connectors.
- Provide cable strain relief.
- Improve component mounting.

Expected Benefit:

More stable electrical connections and
reduced risk of accidental disconnection.

Implementation Status:

PROPOSED

---

### 4.2 Protective Enclosure

Current Limitation:

The electronic components are not certified
for permanent outdoor agricultural operation.

Recommended Improvement:

- Provide an appropriate protective enclosure.
- Protect electronic components from moisture.
- Provide suitable cable entry protection.
- Consider ventilation and heat management.
- Protect components from dust and accidental contact.

Expected Benefit:

Improved protection under agricultural
operating conditions.

The completed enclosure should undergo
environmental and electrical safety testing.

Implementation Status:

PROPOSED

---

### 4.3 Improved Sensor Mounting

Current Limitation:

Sensor measurements may be affected by
mounting position, water surface movement,
and installation conditions.

Recommended Improvement:

- Provide a stable ultrasonic sensor mounting structure.
- Maintain appropriate sensor alignment.
- Reduce unwanted movement and vibration.
- Secure the water flow sensor and hose connections.
- Follow appropriate sensor installation requirements.

Expected Benefit:

Improved measurement consistency and
reduced installation-related errors.

Implementation Status:

PROPOSED

---

### 4.4 Improved Water Pathway Configuration

Current Limitation:

The current water pathway uses prototype
hose connections and fittings.

Recommended Improvement:

- Use compatible and secure hose fittings.
- Inspect water pathways for restrictions.
- Conduct controlled water leakage testing.
- Evaluate sensor installation under different flow conditions.
- Improve accessibility for cleaning and maintenance.

Expected Benefit:

More consistent water flow conditions
and improved installation reliability.

Implementation Status:

PROPOSED

---

## 5. Sensor Measurement Improvements

### 5.1 Ultrasonic Sensor Recalibration

The current ultrasonic calibration uses
the following reference distances:

| Parameter | Configured Value |
|---|---:|
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |

Recommended Improvement:

- Repeat calibration using independent reference measurements.
- Conduct additional trials throughout the calibrated range.
- Evaluate measurements under different water surface conditions.
- Record repeated measurements at each reference level.
- Establish appropriate measurement acceptance criteria.

Expected Benefit:

Improved understanding of ultrasonic
measurement consistency and limitations.

Implementation Status:

PROPOSED

---

### 5.2 Independent Water Level Percentage Verification

Current Limitation:

The recorded ultrasonic distance comparisons
do not independently establish the accuracy
of the displayed water level percentage.

Recommended Improvement:

1. Establish independently measured water heights.
2. Identify the calibrated empty and full references.
3. Calculate reference water level percentages.
4. Compare reference percentages with displayed values.
5. Record absolute percentage-point differences.
6. Evaluate repeatability across multiple trials.

Suggested error calculation:

```text
Percentage-Point Error = |Displayed Level - Reference Level|
```

Expected Benefit:

Direct verification of the water level
percentage displayed by the application.

Implementation Status:

PROPOSED

---

### 5.3 Water Flow Sensor Recalibration

The current water flow calibration uses:

| Parameter | Configured Value |
|---|---:|
| Pulses per Liter | 463.0 |
| Calibration Factor | 7.7167 |

The recorded post-calibration volume
comparison produced the following results:

| Evaluation | Result |
|---|---:|
| Reference Volume | 3.000 L |
| Measured Volume | 2.724 L |
| Measurement Difference | 0.276 L |
| Mean Measurement Agreement | 90.86% |
| Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |

Recommended Improvement:

- Conduct additional reference volume trials.
- Use a suitable reference measuring container.
- Evaluate different water flow conditions.
- Maintain consistent sensor installation.
- Record pulse counts and measurement durations.
- Adjust calibration parameters only when supported by results.
- Conduct separate post-calibration validation trials.

Expected Benefit:

Potential reduction of water volume
measurement differences.

Improved accuracy must be demonstrated
through additional testing.

Implementation Status:

PROPOSED

---

### 5.4 Independent Flow Rate Verification

Current Limitation:

Independent flow rate accuracy in liters
per minute has not been established.

Recommended Improvement:

1. Collect a known reference water volume.
2. Record the actual collection duration.
3. Calculate the reference flow rate.
4. Record sensor flow readings during the same interval.
5. Compare the reference and measured flow rates.
6. Repeat the procedure under different flow conditions.

Reference flow rate calculation:

```text
Qref = (V / t) x 60
```

Where:

- Qref = Reference flow rate in L/min.
- V = Collected reference volume in liters.
- t = Collection duration in seconds.

Expected Benefit:

Independent verification of displayed
water flow rate measurements.

Implementation Status:

PROPOSED

---

### 5.5 Improved Invalid Measurement Handling

Recommended Improvement:

- Identify invalid ultrasonic measurements.
- Distinguish unavailable values from valid zero readings.
- Display appropriate unavailable-data indicators.
- Evaluate sensor disconnection behavior.
- Verify recovery after valid measurements return.
- Prevent misleading warning notifications.

Expected Benefit:

Clearer interpretation of monitoring
information during sensor-related problems.

Implementation Status:

PROPOSED

---

## 6. Firmware Improvements

### 6.1 Firmware Resource Optimization

Recorded secure firmware compilation:

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| Program Storage | 1,174,790 bytes | 1,310,720 bytes | 89.63% |
| Dynamic Memory | 52,156 bytes | 327,680 bytes | 15.92% |

Recommended Improvement:

- Review unnecessary firmware operations.
- Evaluate library resource requirements.
- Remove unused code where appropriate.
- Monitor memory utilization after modifications.
- Preserve required security functionality.
- Conduct regression testing after optimization.

Expected Benefit:

Additional flexibility for future
firmware enhancements.

Implementation Status:

PROPOSED

---

### 6.2 Improved Firmware Configuration Management

Recommended Improvement:

- Separate private credentials from public source code.
- Maintain sanitized configuration examples.
- Record compatible library versions.
- Document board and compilation settings.
- Maintain reproducible firmware installation procedures.
- Review source code before repository publication.

Expected Benefit:

Improved maintainability, configuration
consistency, and credential protection.

Implementation Status:

PROPOSED

---

### 6.3 Improved Diagnostic Information

Recommended Improvement:

- Provide clearer diagnostic messages.
- Identify sensor-related errors.
- Identify network connection failures.
- Identify authentication and transmission failures.
- Record relevant restart conditions.
- Exclude confidential information from diagnostic logs.

Expected Benefit:

Improved technical troubleshooting
and maintenance efficiency.

Implementation Status:

PROPOSED

---

## 7. Network and Communication Improvements

### 7.1 Communication Performance Testing

The current system uses the following
configured operating intervals:

| Operation | Configured Behavior |
|---|---|
| Sensor Processing | 1 second |
| Firebase Upload | 5 seconds |
| Dashboard Synchronization | Based on database updates |
| Stale-Data Detection | Approximately 20 seconds as documented |

These values do not represent independently
measured end-to-end communication performance.

Recommended Improvement:

- Measure actual sensor processing intervals.
- Measure actual database upload intervals.
- Measure dashboard update latency.
- Record successful and unsuccessful upload attempts.
- Evaluate performance under different network conditions.
- Use synchronized timestamps where required.

Expected Benefit:

Quantitative evaluation of communication
performance and monitoring responsiveness.

Implementation Status:

PROPOSED

---

### 7.2 Improved Network Recovery

Recommended Improvement:

- Conduct controlled network interruption tests.
- Verify saved network configuration behavior.
- Verify WiFiManager configuration portal operation.
- Measure reconnection duration.
- Measure dashboard recovery duration.
- Record unsuccessful recovery attempts.
- Evaluate repeated connection interruptions.

Expected Benefit:

Improved understanding of system recovery
under unstable network conditions.

Implementation Status:

PROPOSED

---

### 7.3 Offline Measurement Buffering

Current Limitation:

Missed measurements are not permanently
stored and replayed after network recovery.

Recommended Improvement:

- Introduce a suitable local buffering mechanism.
- Associate buffered measurements with timestamps.
- Define maximum storage capacity.
- Prevent duplicate measurement records.
- Synchronize stored measurements after reconnection.
- Establish appropriate data retention policies.

Expected Benefit:

Potential reduction of missing historical
measurements during network interruptions.

Implementation Status:

PROPOSED

---

## 8. Database Improvements

### 8.1 Permanent Historical Data Storage

Current Limitation:

The current firmware updates the latest
monitoring record under /sensorData.

Recommended Improvement:

Introduce a separate historical data
structure for timestamp-based records.

Illustrative proposed structure:

```text
sensorData/
    distance
    waterLevel
    flowRate
    totalWater
    status
    lastUpdated

sensorHistory/
    recordId/
        distance
        waterLevel
        flowRate
        totalWater
        status
        recordedAt
```

The proposed sensorHistory structure
is not part of the current implementation.

Expected Benefit:

- Review of previous monitoring records.
- Historical trend analysis.
- Improved water usage documentation.
- Support for future agricultural studies.

Storage requirements, database costs,
and security rules should be evaluated
before implementation.

Implementation Status:

PROPOSED

---

### 8.2 Persistent Water Volume Storage

Current Limitation:

Accumulated water volume resets when
the ESP32 restarts.

Recommended Improvement:

- Introduce an appropriate persistence mechanism.
- Define how accumulated volume is restored.
- Prevent duplicate volume accumulation.
- Consider local storage endurance.
- Verify behavior after unexpected power interruption.
- Provide authorized reset functionality if required.

Expected Benefit:

Improved continuity of accumulated
water usage records.

Implementation Status:

PROPOSED

---

### 8.3 Database Field Validation

Recommended Improvement:

- Validate expected monitoring field types.
- Establish appropriate numerical ranges.
- Validate allowed status values.
- Define handling of unavailable measurements.
- Reject unauthorized or malformed data.
- Test validation rules before deployment.

Expected Benefit:

Improved database consistency and
protection against invalid data submissions.

Implementation Status:

PROPOSED

---

## 9. Web Application Improvements

### 9.1 Improved Historical Monitoring

Recommended Improvement:

- Integrate permanent historical records.
- Provide date-based monitoring filters.
- Display longer measurement trends.
- Provide clear measurement timestamps.
- Consider authorized data export functionality.

Expected Benefit:

Improved access to historical water
monitoring information.

Implementation Status:

PROPOSED

---

### 9.2 Improved Alert Management

Recommended Improvement:

- Verify all existing warning conditions.
- Test readings below, at, and above warning thresholds.
- Distinguish intentional no-flow conditions from abnormal conditions.
- Improve unavailable-data notifications.
- Prevent unnecessary repeated notifications.
- Consider configurable warning thresholds.

Expected Benefit:

More informative and relevant monitoring
notifications.

Implementation Status:

PROPOSED

---

### 9.3 Improved Data Freshness Indicators

Recommended Improvement:

- Display the latest successful update timestamp.
- Clearly identify stale monitoring information.
- Distinguish disconnected devices from unavailable sensor readings.
- Verify disconnection detection timing.
- Verify recovery after new measurements arrive.

Expected Benefit:

Reduced risk of interpreting outdated
measurements as current water conditions.

Implementation Status:

PROPOSED

---

### 9.4 Complete Application Verification

Recommended Improvement:

- Verify all navigation functions.
- Verify history chart behavior.
- Verify account management operations.
- Conduct cross-browser testing.
- Conduct responsive layout testing.
- Verify mobile navigation.
- Conduct accessibility evaluation.

Expected Benefit:

Improved application consistency
across supported user devices.

Implementation Status:

PROPOSED

---

## 10. Security Improvements

### 10.1 Firebase API Key Configuration Review

Current Concern:

A GitHub secret scanning alert associated
with the Firebase API key remains unresolved
in the documented security review.

The key was reported as shared between
the ESP32 firmware and web application.

Recommended Improvement:

- Review the required Google Cloud APIs.
- Remove unnecessary API permissions where appropriate.
- Evaluate separate keys for different system components.
- Apply suitable restrictions based on component requirements.
- Verify firmware and web application functionality after changes.
- Document the security review outcome.

The existing shared key should not be
revoked or modified without evaluating
the effect on both system components.

Implementation Status:

PENDING SECURITY REVIEW

---

### 10.2 Comprehensive Access Control Testing

Recommended Improvement:

- Test authorized database read access.
- Test unauthenticated database read attempts.
- Test authorized device write access.
- Test unauthorized database write attempts.
- Verify restricted database locations.
- Verify invalid authentication behavior.
- Conduct controlled negative TLS certificate testing.

Expected Benefit:

Improved verification of implemented
authentication and access controls.

Implementation Status:

PROPOSED

---

### 10.3 Local HTTP Server Protection

Current Limitation:

The local HTTP server does not implement
authentication or HTTPS encryption.

Recommended Improvement:

- Review whether local endpoints remain necessary.
- Restrict access to trusted networks.
- Consider appropriate authentication mechanisms.
- Remove unnecessary cross-origin access.
- Disable unnecessary endpoints where appropriate.
- Avoid direct public internet exposure.

Expected Benefit:

Reduced unnecessary local network exposure.

Implementation Status:

PROPOSED

---

### 10.4 Repository Security Review

Recommended Improvement:

- Review tracked files for sensitive information.
- Review existing Git commit history.
- Maintain appropriate repository exclusions.
- Review unresolved security alerts.
- Rotate confirmed exposed private credentials when necessary.
- Protect device and administrator accounts.

Expected Benefit:

Improved protection of system credentials
and technical configuration information.

Implementation Status:

PROPOSED

---

## 11. Power Supply Improvements

### 11.1 Power Consumption Evaluation

The current prototype uses a USB power
adapter rated at 5V and 2.4A.

Actual prototype current consumption
was not formally measured.

Recommended Improvement:

- Measure startup current consumption.
- Measure normal monitoring current consumption.
- Measure current during wireless transmission.
- Evaluate power supply stability.
- Estimate energy consumption using measured values.

Expected Benefit:

Improved understanding of actual
prototype power requirements.

Implementation Status:

PROPOSED

---

### 11.2 Backup Power Configuration

Recommended Improvement:

- Evaluate suitable backup power options.
- Determine required operating duration.
- Select components based on measured power consumption.
- Verify safe charging and power management.
- Conduct controlled power interruption tests.

Expected Benefit:

Potential continuation of monitoring
during temporary electrical interruptions.

Implementation Status:

PROPOSED

---

### 11.3 Alternative Energy Sources

Future development may evaluate suitable
solar-powered configurations for agricultural
locations with limited electrical access.

The design should consider:

- Actual prototype energy requirements.
- Available sunlight conditions.
- Appropriate battery capacity.
- Charge controller requirements.
- Electrical protection.
- Environmental operating conditions.

Solar power is not part of the current
AgriMonitor prototype.

Implementation Status:

FUTURE DEVELOPMENT

---

## 12. Reliability Improvements

### 12.1 Long-Duration Operation Testing

Recommended Improvement:

Conduct controlled continuous operation
tests using defined observation periods.

Suggested testing durations:

| Testing Period | Purpose |
|---|---|
| 30 Minutes | Initial continuous operation |
| 1 Hour | Extended functional observation |
| 4 Hours | Intermediate reliability evaluation |
| 24 Hours | Longer continuous operation evaluation |

During testing, record:

- Device restarts.
- Sensor measurement interruptions.
- Network disconnections.
- Database upload attempts.
- Successful database uploads.
- Dashboard availability.
- Recovery duration.
- Unexpected operating behavior.

These durations represent proposed
testing activities rather than
previously completed reliability tests.

Implementation Status:

PROPOSED

---

### 12.2 Quantitative Reliability Evaluation

Suggested availability calculation:

```text
Availability = (OT / TT) x 100
```

Where:

- OT = Observed operational time.
- TT = Total observation time.

Suggested upload success calculation:

```text
Upload Success Rate = (SU / TU) x 100
```

Where:

- SU = Successful upload attempts.
- TU = Total upload attempts.

The measurement conditions and definitions
of successful operation should be established
before conducting the evaluation.

No actual availability percentage or
upload success rate has been established
through these proposed procedures.

Implementation Status:

PROPOSED

---

## 13. Agricultural Application Improvements

### 13.1 Agricultural Field Validation

Current Limitation:

The prototype was tested under controlled
development conditions rather than permanent
agricultural field conditions.

Recommended Improvement:

- Identify a suitable agricultural testing location.
- Obtain authorization from the relevant stakeholders.
- Evaluate actual irrigation water conditions.
- Assess environmental exposure.
- Evaluate network availability.
- Evaluate measurement performance.
- Record operational limitations.
- Collect authentic user observations.

Expected Benefit:

Improved understanding of the practical
suitability of AgriMonitor for small-scale farms.

Implementation Status:

PROPOSED

---

### 13.2 Multiple Monitoring Points

Current Limitation:

The prototype supports one water level
monitoring point and one water flow point.

Recommended Improvement:

- Evaluate additional monitoring devices.
- Assign unique device identifiers.
- Establish separate database records.
- Provide device-specific monitoring interfaces.
- Define appropriate access permissions.
- Evaluate communication and power requirements.

Expected Benefit:

Potential support for larger irrigation
monitoring environments.

Implementation Status:

FUTURE DEVELOPMENT

---

### 13.3 Optional Irrigation Automation

The current AgriMonitor system does not
include automatic water pump control
or automatic irrigation valve control.

Future development may evaluate:

- Controlled pump operation.
- Electrically operated irrigation valves.
- Configurable control conditions.
- Manual override functionality.
- Appropriate electrical protection.
- Fail-safe operating procedures.
- Independent actuator verification.

Automation should be treated as a separate
scope expansion requiring additional hardware,
technical design, safety evaluation, and testing.

Implementation Status:

FUTURE DEVELOPMENT

---

## 14. Stakeholder Evaluation Improvements

Recommended Improvement:

- Conduct formal evaluation using the prescribed institutional instrument.
- Include appropriate intended users and technical evaluators.
- Evaluate applicable general and IoT-specific criteria.
- Collect actual stakeholder observations.
- Document actual respondent counts.
- Protect confidential respondent information.
- Report findings without modifying original responses.
- Identify improvements supported by collected feedback.

Formal stakeholder evaluation results
are not currently documented.

No stakeholder satisfaction rating or
formal user acceptance result is claimed.

Implementation Status:

PROPOSED

---

## 15. Documentation and Maintenance Improvements

Recommended Improvement:

- Maintain updated hardware specifications.
- Record actual firmware and library versions.
- Maintain current wiring diagrams.
- Update calibration records after adjustments.
- Document technical changes and their verification.
- Maintain accurate deployment records.
- Review repository links and directory structure.
- Preserve authentic project evidence.
- Update issue and improvement records.
- Maintain secure backups of required configuration.

Expected Benefit:

Improved technical maintainability,
documentation consistency, and project continuity.

Implementation Status:

PROPOSED

---

## 16. Recommended Improvement Priorities

| Improvement ID | Recommended Improvement | Priority |
|---|---|---|
| IMP-01 | Firebase API key security review | High |
| IMP-02 | Repository credential exposure review | High |
| IMP-03 | Secure electrical connections | High |
| IMP-04 | Protective hardware enclosure | High |
| IMP-05 | Improved sensor mounting | High |
| IMP-06 | Water flow recalibration | High |
| IMP-07 | Independent water level percentage verification | High |
| IMP-08 | Independent flow rate verification | High |
| IMP-09 | Comprehensive access control testing | High |
| IMP-10 | Local HTTP server protection | High |
| IMP-11 | Communication performance measurement | Medium |
| IMP-12 | Controlled network recovery testing | Medium |
| IMP-13 | Long-duration reliability testing | Medium |
| IMP-14 | Improved invalid measurement handling | Medium |
| IMP-15 | Firmware resource optimization | Medium |
| IMP-16 | Complete web application verification | Medium |
| IMP-17 | Improved alert management | Medium |
| IMP-18 | Power consumption evaluation | Medium |
| IMP-19 | Permanent historical data storage | Medium |
| IMP-20 | Persistent water volume storage | Medium |
| IMP-21 | Offline measurement buffering | Medium |
| IMP-22 | Backup power configuration | Medium |
| IMP-23 | Formal stakeholder evaluation | Medium |
| IMP-24 | Agricultural field validation | High |
| IMP-25 | Multiple monitoring points | Future |
| IMP-26 | Alternative energy sources | Future |
| IMP-27 | Optional irrigation automation | Future |

The priority classifications are
recommended planning references.

They do not represent approved
implementation schedules or completed
development activities.

---

## 17. Improvement Priority Summary

| Priority | Number of Listed Improvements |
|---|---:|
| High | 11 |
| Medium | 13 |
| Future | 3 |
| Total | 27 |

The listed improvements represent
proposed technical and operational
enhancements.

The entries do not represent additional
implemented features.

---

## 18. Proposed Development Roadmap

### Phase 1: Security and Hardware Protection

- Review unresolved security concerns.
- Review repository credential exposure.
- Improve electrical connections.
- Improve sensor mounting.
- Provide suitable environmental protection.

### Phase 2: Measurement Verification

- Conduct additional sensor calibration.
- Verify independent water level percentage accuracy.
- Verify independent flow rate accuracy.
- Establish measurement acceptance criteria.
- Evaluate measurement repeatability.

### Phase 3: Communication and Reliability

- Measure communication performance.
- Conduct controlled network recovery tests.
- Conduct long-duration operation tests.
- Evaluate power consumption.
- Improve invalid measurement handling.

### Phase 4: Software and Data Management

- Improve historical data storage.
- Introduce persistent water volume storage.
- Improve alert management.
- Evaluate offline measurement buffering.
- Complete web application verification.

### Phase 5: Agricultural Validation

- Identify an authorized agricultural testing environment.
- Conduct field-based monitoring evaluation.
- Collect authentic stakeholder feedback.
- Document practical limitations.
- Identify requirements for further development.

### Phase 6: Optional System Expansion

- Evaluate additional monitoring points.
- Evaluate alternative energy sources.
- Evaluate optional irrigation automation.

The proposed roadmap does not establish
specific completion dates.

Implementation depends on available
resources, technical requirements,
testing results, and project approval.

---

## 19. Improvement Verification Guidelines

Every future improvement should undergo
appropriate verification before being
classified as implemented.

Recommended procedure:

1. Identify the existing limitation.
2. Define the proposed improvement.
3. Establish expected operating behavior.
4. Preserve the current working configuration.
5. Implement the improvement in a controlled environment.
6. Conduct relevant functional testing.
7. Record actual measurements and observations.
8. Compare results with appropriate acceptance criteria.
9. Conduct regression testing where applicable.
10. Review safety and security implications.
11. Update source code and documentation.
12. Record the final improvement status.

Recommended improvement status classifications:

| Status | Description |
|---|---|
| PROPOSED | Improvement identified but not implemented |
| PLANNED | Implementation requirements established |
| IN PROGRESS | Development activities started |
| IMPLEMENTED | Improvement added to the system |
| PARTIALLY VERIFIED | Additional verification is required |
| VERIFIED | Defined verification requirements satisfied |
| DEFERRED | Implementation postponed |
| NOT APPLICABLE | Improvement does not apply to the selected scope |

An improvement should not be classified
as verified without supporting evidence.

---

## 20. Expected Benefits

Successful implementation and verification
of the proposed improvements may provide:

- Improved sensor measurement consistency.
- More reliable hardware connections.
- Improved environmental protection.
- Better understanding of communication performance.
- Improved monitoring continuity.
- More useful historical monitoring information.
- Improved security configuration.
- Improved application usability.
- Easier technical maintenance.
- Better suitability for agricultural conditions.

These benefits are expected outcomes.

They have not been independently
established for the proposed improvements.

---

## 21. Future Development Considerations

Future development should consider:

- Available project budget.
- Hardware compatibility.
- Firmware resource requirements.
- Network availability.
- Cloud service limitations and costs.
- Electrical safety.
- Environmental conditions.
- Data privacy.
- System maintainability.
- Stakeholder requirements.
- Academic project scope.

Additional features should be introduced
only when their technical requirements
and potential effects have been evaluated.

The existing functional monitoring
capabilities should be preserved during
future modifications.

---

## 22. Related Documentation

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
- [Security Implementation](../04-technical-implementation/security-implementation.md)

### Testing and Evaluation

- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

### Manuals and Deployment

- [User Manual](../06-manuals/user-manual.md)
- [Technical Manual](../06-manuals/technical-manual.md)
- [Deployment Record](../07-deployment-records/deployment-record.md)

### Stakeholder Feedback

- [Stakeholder Feedback Documentation](../08-stakeholder-feedback/stakeholder-feedback.md)

### Issue Documentation

- [Issues and Corrections](issues-and-corrections.md)

---

## 23. Conclusion

The AgriMonitor prototype demonstrates
the functional implementation of an
IoT-based irrigation water level and
flow monitoring system.

The documented implementation provides
sensor processing, wireless communication,
authenticated cloud monitoring, web-based
warnings, and remote monitoring capabilities.

However, additional improvements are
recommended to address measurement
differences, environmental protection,
communication performance, security,
historical data management, and
long-duration reliability.

The proposed improvement register contains
27 recommended enhancements, including
11 high-priority improvements, 13 medium-priority
improvements, and three future development
opportunities.

These recommendations do not represent
completed implementation activities.

Future development should be supported
by appropriate technical design, actual
testing, accurate documentation, and
agricultural field validation.

The continued development of AgriMonitor
may improve its suitability as a practical
irrigation monitoring solution for
small-scale farms.
