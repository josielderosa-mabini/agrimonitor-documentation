# AgriMonitor Project Management and Development Timeline

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

---

## 2. Introduction

This document presents the project management
activities, development phases, resource
allocation, project milestones, and repository
management practices of AgriMonitor.

The project followed a progressive development
approach involving project planning, hardware
preparation, software development, sensor
calibration, system integration, testing,
deployment, and technical documentation.

---

## 3. Project Information

| Information | Description |
|---|---|
| Project Name | AgriMonitor |
| Project Classification | Internet of Things (IoT) |
| Priority Area | Agriculture |
| Institution | Mabini Colleges, Inc. |
| Academic Program | Bachelor of Science in Computer Science |
| Academic Year | 2026-2027 |
| Development Start | October 23, 2026 |
| Recorded Development and Testing Period | October 23 to November 29, 2026 |
| Documentation Activities | Continued after prototype development |
| Project Output | Functional IoT monitoring prototype |
| Deployment Type | Controlled academic prototype |

The recorded development period does not
represent continuous system operation.

---

## 4. Project Management Objectives

The project management activities were
conducted to:

- Establish the project objectives and scope.
- Identify appropriate IoT technologies.
- Manage available project resources.
- Monitor hardware and software development.
- Coordinate system integration activities.
- Document technical issues and corrections.
- Conduct functional testing and measurement comparisons.
- Prepare the prototype for academic demonstration.
- Maintain organized project repositories.
- Identify remaining limitations and improvements.

---

## 5. Project Development Approach

The project followed an iterative
development approach.

Individual system components were
developed, tested, adjusted, and
integrated progressively.

The major development activities included:

1. Project planning and title approval.
2. System requirements identification.
3. Hardware component selection.
4. Web application development.
5. ESP32 programming.
6. Sensor installation and testing.
7. Sensor calibration.
8. Wireless network integration.
9. Firebase integration.
10. Hardware and software integration.
11. Functional testing.
12. Prototype deployment.
13. Academic demonstration preparation.
14. Technical documentation.

The development approach allowed
technical adjustments based on actual
observations and testing results.

No formal Scrum sprint completion or
Agile certification is claimed.

---

## 6. Project Development Workflow

```mermaid
flowchart TD
    A[Project Planning and Title Approval]
    B[Requirements and Component Selection]
    C[Web Application Development]
    D[Hardware Preparation]
    E[ESP32 Firmware Development]
    F[Sensor Testing and Calibration]
    G[Wi-Fi and Firebase Integration]
    H[System Integration]
    I[Functional Testing]
    J{Essential Functions Working?}
    K[Identify Issues and Apply Corrections]
    L[Prototype Deployment]
    M[Academic Demonstration Preparation]
    N[Technical Documentation]
    O[Future Improvements]

    A --> B
    B --> C
    B --> D
    D --> E
    E --> F
    F --> G
    C --> H
    G --> H
    H --> I
    I --> J
    J -->|No| K
    K --> I
    J -->|Yes| L
    L --> M
    M --> N
    N --> O

    classDef planning fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef development fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef testing fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef deployment fill:#ede9fe,stroke:#7c3aed,color:#4c1d95

    class A,B planning
    class C,D,E,F,G,H development
    class I,J,K testing
    class L,M,N,O deployment
```

The diagram represents the general
project development workflow.

Some activities were conducted
concurrently or repeated when
technical adjustments were necessary.

---

## 7. Project Development Phases

### 7.1 Phase 1: Project Planning

Major activities:

- Identification of the agricultural monitoring problem.
- Preparation of the proposed project title.
- Identification of intended users.
- Establishment of project objectives.
- Definition of project scope and limitations.
- Identification of required IoT technologies.
- Preparation of the preliminary project budget.

Recorded output:

- Approved project title.
- Defined project objectives.
- Identified system requirements.
- Initial project proposal.

Status: COMPLETED

---

### 7.2 Phase 2: Web Application Development

Major activities:

- Development of the monitoring dashboard.
- Design of the user interface.
- Preparation of monitoring sections.
- Development of water level and flow displays.
- Preparation of warning notifications.
- Development of device status indicators.
- Preparation of responsive interface features.

Recorded output:

- Web-based monitoring application.
- Dashboard interface.
- Monitoring and alert sections.

Status: COMPLETED WITH VERIFICATION LIMITATIONS

Complete verification of all web application
functions remains incomplete.

---

### 7.3 Phase 3: Hardware Preparation

Major activities:

- Selection and acquisition of hardware components.
- Preparation of the ESP32 development environment.
- Initial sensor testing.
- Preparation of jumper wire connections.
- Integration of the logic level converter.
- Preparation of the water container and hose connections.
- Preparation of the independent power supply.

Recorded output:

- Integrated prototype hardware.
- Established sensor connections.
- Independent USB power configuration.

Status: COMPLETED

---

### 7.4 Phase 4: Firmware Development

Major activities:

- ESP32 programming.
- Ultrasonic sensor measurement processing.
- Water flow pulse detection.
- Water level percentage calculation.
- Flow rate calculation.
- Accumulated water volume calculation.
- Serial Monitor output.
- Wireless communication configuration.
- Firebase communication implementation.

Recorded output:

- Functional ESP32 firmware.
- Sensor processing functions.
- Wireless communication functions.
- Cloud data transmission functions.

Status: COMPLETED

---

### 7.5 Phase 5: Sensor Calibration

Major activities:

- Establishment of ultrasonic reference distances.
- Initial water flow sensor testing.
- Collection of reference water volumes.
- Recording of sensor pulse counts.
- Calculation of the updated calibration factor.
- Integration of calibration parameters into the firmware.

Recorded calibration parameters:

| Parameter | Value |
|---|---:|
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Flow Calibration Trials | 3 |
| Pulses per Liter | 463.0 |
| Flow Calibration Factor | 7.7167 |

Recorded output:

- Configured ultrasonic reference distances.
- Updated water flow calibration parameters.

Status: COMPLETED

The recorded calibration does not establish
certified measurement accuracy.

---

### 7.6 Phase 6: Network and Cloud Integration

Major activities:

- ESP32 Wi-Fi configuration.
- WiFiManager integration.
- Mobile hotspot connectivity testing.
- Firebase Authentication configuration.
- Firebase Realtime Database integration.
- Database access control configuration.
- Network time synchronization.
- TLS certificate verification.
- Remote monitoring integration.

Recorded output:

- Functional wireless communication.
- Authenticated Firebase data transmission.
- Cloud-based monitoring capability.

Status: COMPLETED WITH VERIFICATION LIMITATIONS

Comprehensive security and communication
performance testing remain incomplete.

---

### 7.7 Phase 7: System Integration

Major activities:

- Integration of the HC-SR04 ultrasonic sensor.
- Integration of the YF-S201 water flow sensor.
- Integration of the logic level converter.
- Integration of ESP32 firmware and Firebase.
- Integration of Firebase and the web application.
- Verification of monitoring information.
- Verification of warning notifications.
- Verification of independent power operation.

Recorded output:

- Integrated IoT monitoring prototype.
- Functional cloud-based dashboard.
- Remote monitoring capability.

Status: COMPLETED

The status refers to essential system
integration rather than complete
verification of every system function.

---

### 7.8 Phase 8: Testing and Evaluation

Major activities:

- Hardware functional testing.
- Sensor measurement comparisons.
- Software functional testing.
- System integration testing.
- Connectivity testing.
- Device disconnection and recovery observation.
- Remote monitoring verification.
- Normal secure communication verification.

Recorded output:

- Hardware testing records.
- Sensor measurement comparison results.
- Software testing records.
- Integration testing records.
- Connectivity testing records.

Status: PARTIALLY VERIFIED

Essential monitoring functions were
demonstrated.

Comprehensive reliability, security,
usability, and agricultural field
evaluation remain incomplete.

---

### 7.9 Phase 9: Prototype Deployment

Major activities:

- Preparation of the final hardware arrangement.
- Installation of the operating firmware.
- Configuration of the independent power supply.
- Configuration of Firebase cloud services.
- Deployment of the web application through GitHub Pages.
- Verification of remote dashboard access.
- Preparation of prototype demonstration materials.

Recorded output:

- Operational academic prototype.
- Deployed web application.
- Independent power configuration.
- Remote monitoring capability.

Status: COMPLETED WITH VERIFICATION LIMITATIONS

The prototype was not permanently
installed at an agricultural farm.

---

### 7.10 Phase 10: Technical Documentation

Major activities:

- Preparation of project documentation.
- Preparation of system architecture diagrams.
- Preparation of hardware specifications.
- Preparation of sensor documentation.
- Preparation of implementation records.
- Preparation of testing results.
- Preparation of user and technical manuals.
- Preparation of deployment records.
- Documentation of issues and corrections.
- Preparation of future recommendations.
- Organization of separate GitHub repositories.

Recorded output:

- System Repository.
- Documentation Repository.
- Organized project and technical records.

Status: ONGOING FINAL REVIEW

Final repository consistency, access
permissions, evidence availability,
and submission requirements must
be reviewed before submission.

---

## 8. Original Proposed Development Schedule

The original project proposal established
an estimated eight-week development period.

The following table presents a reconstructed
planning summary of the major development
activities.

| Development Activity | Proposed Period |
|---|---|
| Project Planning and Requirements | Week 1 |
| System Design and Component Selection | Weeks 1-2 |
| Web Application Development | Weeks 2-3 |
| Hardware Preparation | Weeks 2-4 |
| Firmware Development | Weeks 3-5 |
| Sensor Testing and Calibration | Weeks 4-5 |
| Network and Cloud Integration | Weeks 5-6 |
| System Integration | Weeks 5-6 |
| Testing and Evaluation | Weeks 6-7 |
| Prototype Deployment and Documentation | Weeks 7-8 |

This table is an organizational planning
reference based on the project development
scope.

It is not a verbatim reproduction of the
original proposal schedule or an actual
daily activity log.

---

## 9. Recorded Development Milestones

| Date or Period | Development Milestone |
|---|---|
| October 23, 2026 | Project title approval and development initiation |
| Late October 2026 | Initial web application and ESP32 development |
| November 2026 | Hardware preparation and sensor testing |
| November 2026 | Sensor calibration and hardware integration |
| November 2026 | Wireless communication and Firebase integration |
| November 26, 2026 | Recorded secure firmware startup and successful Firebase transmission |
| November 29, 2026 | Recorded sensor measurement comparison activities |
| Late November 2026 | Prototype deployment and demonstration preparation |
| November 30, 2026 onward | Repository organization and technical documentation |
| December 2026 | Continued documentation preparation and corrections |

The milestones summarize known project
development activities.

Exact completion dates were not available
for every individual task.

Broad date ranges are used where specific
dates were not established.

---

## 10. Project Milestone Status

| Milestone ID | Project Milestone | Status |
|---|---|---|
| MS-01 | Project title approval | COMPLETED |
| MS-02 | Project objectives and scope definition | COMPLETED |
| MS-03 | Web monitoring application development | COMPLETED |
| MS-04 | Hardware component preparation | COMPLETED |
| MS-05 | ESP32 firmware development | COMPLETED |
| MS-06 | Sensor calibration configuration | COMPLETED |
| MS-07 | Wireless network integration | COMPLETED |
| MS-08 | Firebase cloud integration | COMPLETED |
| MS-09 | Hardware and software integration | COMPLETED |
| MS-10 | Web application deployment | COMPLETED |
| MS-11 | Independent power operation | COMPLETED |
| MS-12 | Essential functional testing | COMPLETED |
| MS-13 | Comprehensive technical verification | PARTIALLY VERIFIED |
| MS-14 | Repository documentation | ONGOING FINAL REVIEW |
| MS-15 | Formal stakeholder evaluation | NOT DOCUMENTED |
| MS-16 | Agricultural field validation | NOT CONDUCTED |

The milestone identifiers were assigned
for documentation purposes.

A completed milestone does not indicate
that every associated technical function
has undergone comprehensive verification.

---

## 11. Project Resource Management

### 11.1 Hardware Resources

| Resource | Project Application |
|---|---|
| ESP32 Development Board | Sensor processing and wireless communication |
| HC-SR04 Ultrasonic Sensor | Water level monitoring |
| YF-S201 Water Flow Sensor | Water flow monitoring |
| Logic Level Converter | Sensor signal voltage conversion |
| Breadboard | Temporary electrical integration |
| Jumper Wires | Electrical connections |
| USB Cable | Programming and power connection |
| USB Power Adapter | Independent prototype operation |
| Water Container | Water level monitoring environment |
| PVC Hose and Fittings | Water flow pathway |
| Multimeter | Electrical verification |

The final prototype uses one breadboard.

The initial analog water level sensor
and additional development materials
are included in the project expense
records but are not all part of the
final operating configuration.

---

### 11.2 Software Resources

| Resource | Project Application |
|---|---|
| Arduino IDE | ESP32 firmware development |
| ESP32 Board Package | Microcontroller programming support |
| WiFiManager | Wireless network configuration |
| FirebaseClient | Firebase communication |
| HTML | Web application structure |
| CSS | Web application presentation |
| JavaScript | Monitoring interface functionality |
| Firebase Authentication | Account and device authentication |
| Firebase Realtime Database | Cloud monitoring data |
| GitHub | Source code and documentation management |
| GitHub Pages | Web application hosting |

---

### 11.3 Development and Testing Resources

Additional development resources included:

- Development laptop.
- Internet connectivity.
- Mobile hotspot connectivity.
- Reference water measuring containers.
- Timing tools.
- Reference distance measuring tools.
- Serial Monitor.
- Web browsers.
- Mobile monitoring devices.

These resources supported development,
calibration, testing, and demonstration.

---

## 12. Project Budget Management

### 12.1 Budget Summary

| Budget Category | Amount (PHP) |
|---|---:|
| Original Preliminary Minimum | 950 |
| Original Preliminary Maximum | 2,200 |
| Revised Estimated Minimum | 2,330 |
| Revised Estimated Maximum | 2,830 |
| Recorded Actual Expenses | 2,644 |

### 12.2 Budget Comparison

Difference from original maximum:

```text
Actual Expenses - Original Maximum

2,644 - 2,200 = PHP 444
```

The recorded expenses exceeded the
original preliminary maximum by PHP 444.

Remaining amount below revised maximum:

```text
Revised Maximum - Actual Expenses

2,830 - 2,644 = PHP 186
```

Budget utilization relative to the
revised maximum:

```text
Budget Utilization = (Actual Expenses / Revised Maximum) x 100

Budget Utilization = (2,644 / 2,830) x 100

Budget Utilization = 93.43%
```

The recorded actual expenses remained
within the revised estimated budget.

### 12.3 Expense Documentation

Detailed component expenses are maintained
in the Bill of Materials.

[View Bill of Materials](../03-hardware-documentation/bill-of-materials.md)

The recorded expenses include materials
used for development, calibration,
assembly, testing, and presentation.

Independent receipt verification is
not established by this document.

---

## 13. Project Risk Management

| Risk ID | Identified Risk | Potential Effect | Implemented or Recommended Response |
|---|---|---|---|
| RSK-01 | Loose electrical connections | Interrupted sensor operation | Secure wiring and inspect connections |
| RSK-02 | Incompatible signal voltage | Potential ESP32 damage or incorrect readings | Use logic level conversion |
| RSK-03 | Sensor measurement differences | Inaccurate monitoring information | Conduct calibration and reference comparisons |
| RSK-04 | Network interruption | Delayed or unavailable cloud monitoring | Implement reconnection and connection status monitoring |
| RSK-05 | Power interruption | Temporary loss of monitoring | Use suitable power supply and consider backup power |
| RSK-06 | Water exposure | Potential electronic component damage | Provide suitable component protection |
| RSK-07 | Credential exposure | Unauthorized use of protected resources | Sanitize configuration and review repository security |
| RSK-08 | Limited historical storage | Missing previous monitoring records | Consider permanent historical storage |
| RSK-09 | Limited firmware storage | Restrictions on future features | Review firmware resource utilization |
| RSK-10 | Incomplete technical verification | Uncertain performance under additional conditions | Conduct further controlled testing |
| RSK-11 | Documentation inconsistency | Incorrect technical information | Review documents against actual implementation |
| RSK-12 | Budget limitations | Restricted hardware and development options | Monitor expenses and prioritize essential functions |

The risk register includes observed
technical concerns and potential
future risks.

The listed risks do not indicate
that every potential event occurred.

---

## 14. Project Quality Management

The project quality management activities
focused on the following areas:

### 14.1 Hardware Quality

- Correct component connections.
- Appropriate sensor power configuration.
- Functional sensor responses.
- Secure electrical integration.
- Independent power operation.

### 14.2 Firmware Quality

- Successful firmware compilation.
- Successful firmware uploading.
- Sensor measurement processing.
- Wireless communication.
- Firebase authentication and transmission.
- Normal secure communication.

### 14.3 Web Application Quality

- Website accessibility.
- Display of monitoring information.
- Low water level warning.
- Device connection status.
- Remote monitoring capability.

### 14.4 Documentation Quality

- Consistent project title.
- Accurate hardware specifications.
- Actual calibration records.
- Recorded testing results.
- Clear implementation limitations.
- Organized repository structure.
- Protection of confidential information.

Quality management activities do not
establish formal certification or
complete compliance with an external
quality standard.

---

## 15. Recorded Technical Performance

| Evaluation Area | Recorded Result |
|---|---|
| Ultrasonic Distance Comparison | 95.26% mean measurement agreement across six trials |
| Within-Range Distance Comparison | 97.40% mean measurement agreement across five trials |
| Water Volume Comparison | 90.86% mean measurement agreement across five trials |
| Aggregate Volume Error | 9.20% |
| Sensor Processing Interval | Configured at 1 second |
| Firebase Upload Interval | Configured at 5 seconds |
| Low Water Level Warning | Observed at 23.75% |
| Remote Monitoring | Functionally demonstrated |
| Independent Power Operation | Functionally demonstrated |
| Device Disconnection and Recovery | Observed |
| Comprehensive Security Verification | Incomplete |
| Long-Duration Reliability | Not verified |

These results represent separate
technical evaluations.

No combined system accuracy rating
or guaranteed reliability percentage
is claimed.

---

## 16. Project Team Coordination

Project development activities may involve
the following areas of responsibility:

| Responsibility Area | Description |
|---|---|
| Project Planning | Requirements identification and project organization |
| Hardware Development | Component preparation and electrical integration |
| Firmware Development | ESP32 programming and sensor processing |
| Web Development | Monitoring interface implementation |
| Cloud Integration | Firebase configuration and communication |
| Testing and Calibration | Functional testing and measurement comparisons |
| Documentation | Preparation and review of project records |
| Resource Management | Material preparation and expense monitoring |
| Prototype Demonstration | Preparation and presentation of the system |

The listed responsibilities describe
project work categories.

Individual member contributions must
be documented separately using actual
participation records.

No unsupported task assignments or
individual contribution percentages
are established in this document.

---

## 17. Repository Management

### 17.1 System Repository

Repository name:

agrimonitor

Repository address:

https://github.com/josielderosa-mabini/agrimonitor

The System Repository contains the
actual IoT development materials,
including:

- Web application source code.
- ESP32 firmware.
- Hardware configuration documentation.
- Database structure and sanitized rules.
- Installation requirements.
- Device setup instructions.
- Wireless configuration instructions.
- Repository README.

---

### 17.2 Documentation Repository

Repository name:

agrimonitor-documentation

Repository address:

https://github.com/josielderosa-mabini/agrimonitor-documentation

The Documentation Repository is organized
into the following categories:

```text
agrimonitor-documentation/
    01-project-documentation/
    02-system-architecture/
    03-hardware-documentation/
    04-technical-implementation/
    05-testing-and-evaluation/
    06-manuals/
    07-deployment-records/
    08-stakeholder-feedback/
    09-issues-and-improvements/
    10-project-management/
    README.md
```

The repository structure supports
organized access to project and
technical documentation.

---

### 17.3 Version Control Guidelines

The following practices should be observed:

- Use descriptive commit messages.
- Commit actual source code changes.
- Maintain accurate documentation revisions.
- Preserve relevant development history.
- Avoid unrelated repository content.
- Avoid publishing confidential information.
- Review files before committing.
- Document significant technical corrections.
- Maintain appropriate repository access.

Commit histories should represent actual
repository activities.

Historical development commits must not
be fabricated or backdated to create
unsupported contribution records.

---

### 17.4 Repository Access Management

Repository access should be provided
to authorized project members and
the designated instructor as required.

Access management should consider:

- Repository ownership.
- Appropriate collaborator permissions.
- Instructor access requirements.
- Protection of confidential information.
- Availability of required project files.
- Final submission requirements.

Actual collaborator permissions and
instructor access must be confirmed
before final submission.

---

## 18. Project Change Management

Technical changes should follow
an organized review process.

1. Identify the required change.
2. Determine the affected components.
3. Review the current working configuration.
4. Identify potential technical risks.
5. Implement the required correction.
6. Conduct relevant functional testing.
7. Record actual verification results.
8. Update the affected documentation.
9. Commit the verified changes.
10. Update the issue or improvement record.

Significant changes should be documented
using the actual implementation details.

---

## 19. Project Deliverables

| Deliverable | Description | Status |
|---|---|---|
| Project Proposal | Approved project scope and objectives | COMPLETED |
| IoT Prototype | Integrated hardware monitoring system | COMPLETED |
| ESP32 Firmware | Sensor processing and communication | COMPLETED |
| Web Application | Monitoring dashboard and alerts | COMPLETED |
| Cloud Database | Firebase monitoring records | COMPLETED |
| System Architecture | Logical system and hardware diagrams | PREPARED |
| Hardware Documentation | Specifications and material records | PREPARED |
| Testing Documentation | Actual testing and measurement records | PREPARED |
| User Manual | User operation instructions | PREPARED |
| Technical Manual | Technical setup and maintenance instructions | PREPARED |
| Deployment Records | Prototype deployment information | PREPARED |
| Stakeholder Feedback Documentation | Current evaluation status and limitations | PREPARED |
| Issue Records | Technical issues and corrective actions | PREPARED |
| Future Recommendations | Proposed technical improvements | PREPARED |
| System Repository | IoT development materials | PREPARED |
| Documentation Repository | Organized project documentation | ONGOING FINAL REVIEW |

Prepared documentation remains subject
to final consistency and completeness
verification.

---

## 20. Final Submission Readiness

Before final academic submission,
the following activities should
be completed or reviewed:

- Verify the System Repository structure.
- Verify the Documentation Repository structure.
- Confirm the availability of required source code.
- Review hardware and firmware configurations.
- Verify documentation links.
- Review actual testing evidence.
- Review repository commit histories.
- Confirm actual group member contributions.
- Confirm instructor repository access.
- Review sensitive configuration information.
- Review outstanding security alerts.
- Verify the deployed web application.
- Confirm applicable institutional evaluation requirements.
- Review final submission instructions.

Final submission readiness is subject
to completion of the remaining checks.

---

## 21. Project Management Limitations

The available project management
records have the following limitations:

- Exact dates were not recorded for every development activity.
- Individual task durations were not formally measured.
- No complete daily development log is established.
- Individual contribution records require separate verification.
- Comprehensive technical verification remains incomplete.
- Formal stakeholder evaluation results are not documented.
- Permanent agricultural field deployment was not conducted.
- Final repository access and security review remain necessary.

These limitations should be considered
when interpreting the project management
and development records.

---

## 22. Related Documentation

### Project Documentation

- [Project Overview](../01-project-documentation/project-overview.md)
- [Project Objectives](../01-project-documentation/project-objectives.md)
- [Scope and Limitations](../01-project-documentation/scope-and-limitations.md)

### Hardware Documentation

- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Bill of Materials](../03-hardware-documentation/bill-of-materials.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)

### Technical Implementation

- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)

### Testing and Evaluation

- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

### Deployment and Evaluation

- [Deployment Record](../07-deployment-records/deployment-record.md)
- [Stakeholder Feedback Documentation](../08-stakeholder-feedback/stakeholder-feedback.md)

### Issues and Improvements

- [Issues and Corrections](../09-issues-and-improvements/issues-and-corrections.md)
- [Future Improvements](../09-issues-and-improvements/future-improvements.md)

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Documentation Repository

https://github.com/josielderosa-mabini/agrimonitor-documentation

### Deployed Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

---

## 23. Conclusion

The development of AgriMonitor involved
project planning, resource preparation,
hardware development, firmware programming,
sensor calibration, wireless communication,
cloud integration, functional testing,
and prototype deployment.

The project produced a functional IoT
monitoring prototype capable of displaying
water level and water flow information
through a web-based application.

The recorded actual project expenses
amounted to PHP 2,644, which remained
within the revised estimated budget.

Separate System and Documentation
repositories were established to
organize the project development
materials and technical records.

The project demonstrated essential
IoT monitoring functionality under
controlled prototype conditions.

Further technical verification,
security review, stakeholder evaluation,
agricultural field validation, and
final repository review are recommended.
