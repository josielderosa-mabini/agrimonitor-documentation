# Software Testing Results

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

Software testing was conducted to evaluate
the functionality of the AgriMonitor web
application, embedded firmware, cloud
database, and monitoring features.

The testing activities focused on the
display of sensor readings, data transmission,
alert generation, connection status,
and remote monitoring accessibility.

This document presents recorded software
testing observations, functional results,
identified limitations, and recommended
additional verification activities.

---

## 2. Software Testing Objectives

The software testing activities aim to:

- Verify web application accessibility.
- Verify dashboard functionality.
- Evaluate water level information display.
- Evaluate water flow information display.
- Verify accumulated water volume monitoring.
- Verify Firebase data synchronization.
- Evaluate web-based alert functionality.
- Verify device connection status.
- Evaluate remote monitoring accessibility.
- Verify authentication-related functions.
- Evaluate monitoring history functionality.
- Evaluate mobile and desktop responsiveness.
- Identify software issues and limitations.

---

## 3. Software Testing Environment

| Component | Technology or Configuration |
|---|---|
| Embedded Firmware | Arduino C++ |
| Microcontroller | ESP32 |
| Development Environment | Arduino IDE |
| Frontend Structure | HTML |
| Frontend Styling | CSS |
| Application Logic | JavaScript |
| Authentication | Firebase Authentication |
| Database | Firebase Realtime Database |
| Web Hosting | GitHub Pages |
| Communication | Wi-Fi and HTTPS |
| Sensor Sampling Interval | Approximately 1 second |
| Cloud Upload Interval | Approximately 5 seconds |
| Testing Devices | Computer and mobile phone |
| Monitoring Tool | Arduino Serial Monitor |

Application URL:

https://josielderosa-mabini.github.io/agrimonitor/index.html

System Repository:

https://github.com/josielderosa-mabini/agrimonitor

---

## 4. Software Components Covered

The software testing activities cover
the following system components:

### 4.1 Embedded Software

- ESP32 firmware initialization.
- Ultrasonic distance processing.
- Water level percentage calculation.
- Water flow pulse processing.
- Accumulated volume calculation.
- Wireless network configuration.
- Firebase communication.
- Secure connection initialization.

### 4.2 Web Application

- Dashboard.
- Monitoring interface.
- Monitoring history.
- Alerts.
- System information.
- Authentication interfaces.
- User profile interface.
- Settings interface.
- Responsive navigation.

### 4.3 Cloud Services

- Firebase Authentication.
- Firebase Realtime Database.
- Database access control.
- Monitoring data synchronization.
- Server-generated update timestamps.

---

## 5. Software Testing Methodology

| Testing Method | Purpose |
|---|---|
| Functional Testing | Verify individual software functions |
| Black-Box Testing | Observe system outputs based on selected inputs |
| Integration Testing | Verify communication between software components |
| Connectivity Testing | Verify wireless and cloud communication |
| Interface Testing | Evaluate displayed information and navigation |
| Security Testing | Verify authentication and access restrictions |
| Regression Testing | Verify affected functions after software changes |
| Compatibility Testing | Evaluate operation across supported devices |

The recorded results primarily represent
functional and integration observations
during prototype development.

Comprehensive regression, compatibility,
and security testing require additional
documented verification.

---

## 6. Web Application Accessibility Testing

### 6.1 Testing Purpose

To verify that the hosted AgriMonitor
web application can be accessed
through a supported web browser.

### 6.2 Testing Procedure

1. Establish internet connectivity.
2. Open a supported web browser.
3. Enter the AgriMonitor website URL.
4. Access the application.
5. Complete authentication when required.
6. Observe the monitoring interface.
7. Verify the availability of monitoring data.

### 6.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| Hosted website accessibility | Application was accessible |
| Dashboard availability | Monitoring interface was displayed |
| Mobile browser access | Dashboard was accessed using a mobile phone |
| Cloud monitoring | Available sensor information was displayed |

### 6.4 Functional Result

Status: PASS

The recorded observations demonstrate
that the hosted web application
supports browser-based monitoring.

A comprehensive browser compatibility
assessment was not documented.

---

## 7. Water Level Display Testing

### 7.1 Testing Purpose

To verify that the dashboard displays
changes in the measured water level.

### 7.2 Testing Procedure

1. Establish normal prototype operation.
2. Open the AgriMonitor dashboard.
3. Observe the current water level.
4. Add or remove water from the container.
5. Allow the sensor to obtain new readings.
6. Observe the Firebase data update.
7. Verify the updated dashboard value.

### 7.3 Recorded Results

| Observation | Displayed Water Level |
|---|---:|
| Dashboard Observation 1 | 25.75% |
| Dashboard Observation 2 | 71.21% |

### 7.4 Recorded Change

Water Level Difference =

71.21 - 25.75

Water Level Difference = 45.46 percentage points

### 7.5 Functional Result

Status: PASS

The dashboard displayed different
water level readings in response
to changes in the monitored water level.

The observations demonstrate functional
data display and synchronization.

These dashboard readings alone do not
establish water level measurement accuracy
because corresponding independent reference
measurements were not recorded.

Separate sensor comparison results are
documented in sensor-accuracy-testing.md.

---

## 8. Water Flow Display Testing

### 8.1 Testing Purpose

To verify that the dashboard displays
water flow measurements received
from the ESP32 through Firebase.

### 8.2 Testing Procedure

1. Open the AgriMonitor dashboard.
2. Establish normal sensor communication.
3. Open the manual water outlet.
4. Allow water to pass through the sensor.
5. Observe the displayed flow rate.
6. Close the manual water outlet.
7. Observe the resulting flow rate.
8. Verify the reported flow condition.

### 8.3 Recorded Dashboard Observations

| Testing Condition | Displayed Flow Rate |
|---|---:|
| Water flowing - Observation 1 | 2.46 L/min |
| Water flowing - Observation 2 | 2.20 L/min |
| Water flow stopped | 0.00 L/min |

### 8.4 Functional Result

Status: PASS

The dashboard displayed positive
flow rates during water movement
and zero flow when water movement
was stopped.

The results demonstrate functional
flow information display.

Independent flow rate accuracy
in liters per minute was not
established by these observations.

---

## 9. Accumulated Water Volume Processing

### 9.1 Testing Purpose

To verify that the embedded software
calculates accumulated water volume
during sensor operation.

### 9.2 Recorded Sensor Results

| Reading | Accumulated Water Volume |
|---|---:|
| 1 | 0.143 L |
| 2 | 0.352 L |
| 3 | 0.564 L |
| 4 | 0.778 L |
| 5 | 0.989 L |
| 6 | 1.197 L |
| 7 | 1.400 L |
| 8 | 1.598 L |

The recorded accumulated volume
increased while water passed
through the flow sensor.

A separate no-flow observation
recorded a stable accumulated
water volume of 1.758 L.

### 9.3 Functional Result

Status: PASS for firmware volume processing

The recorded results demonstrate
functional accumulated volume
calculation.

Independent volume comparison
results are documented separately
in the sensor accuracy testing file.

---

## 10. Water Level Progress Indicator Testing

The water level progress indicator
is intended to provide a visual
representation of the calculated
water level percentage.

### Expected Behavior

- The indicator increases when
  the displayed water level increases.
- The indicator decreases when
  the displayed water level decreases.
- The indicator remains within
  the supported percentage range.
- Invalid measurements should not
  be presented as valid readings.

### Testing Status

Status: NOT VERIFIED

The water level display was functionally
demonstrated. However, separate verification
of the progress indicator across different
percentage ranges was not documented.

---

## 11. Low Water Level Alert Testing

### 11.1 Testing Purpose

To verify that the application
provides a warning when the water
level reaches the configured
low-water condition.

### 11.2 Configured Warning Condition

Low Water Level:

Water Level < 25%

### 11.3 Testing Procedure

1. Establish normal monitoring operation.
2. Open the AgriMonitor dashboard.
3. Reduce the water level.
4. Allow the sensor readings to update.
5. Observe the displayed water level.
6. Observe the application alert.
7. Record the warning condition.

### 11.4 Recorded Results

| Measurement | Observed Result |
|---|---|
| Configured Warning Threshold | Below 25% |
| Recorded Water Level | 23.75% |
| Alert Behavior | Low-water warning popup appeared |

### 11.5 Functional Result

Status: PASS

The recorded observation demonstrates
that the application displayed
a low-water warning when the
water level was below the
configured threshold.

The exact alert response time
was not formally measured.

Additional boundary testing at
exactly 25% and immediately
above the threshold is recommended.

---

## 12. No-Flow Condition Testing

### 12.1 Testing Purpose

To verify the software response
when water movement through
the monitored outlet stops.

### 12.2 Recorded Results

| Information | Observed Result |
|---|---|
| Flow Rate | 0.00 L/min |
| Flow Status | NO FLOW |
| Accumulated Volume | Remained stable at 1.758 L |

### 12.3 Functional Result

Status: PASS for no-flow detection

The system successfully identified
the absence of measurable water flow.

A no-flow condition does not
automatically indicate a system
failure because the water outlet
may be intentionally closed.

The prototype does not automatically
determine whether irrigation is
expected to be operating.

Separate verification of every
no-flow alert presentation and
severity condition remains recommended.

---

## 13. Monitoring History Testing

### 13.1 Feature Description

The monitoring history feature
presents recent sensor readings
through the web application.

The recent chart supports visual
observation of changing water
level and flow measurements.

### 13.2 Expected Behavior

- Recent readings are presented.
- New monitoring information is
  reflected in the chart.
- Water level and flow information
  remain distinguishable.
- Chart labels remain understandable.
- The chart remains usable on
  supported screen sizes.

### 13.3 Storage Limitation

The current implementation uses
recent session-based chart history.

The Firebase sensorData node
primarily stores the latest
monitoring record.

A permanent historical database
archive is not established by
the current implementation.

### 13.4 Testing Status

Status: NOT VERIFIED

The monitoring history chart is documented
as an implemented feature.

Complete verification of chart accuracy,
refresh behavior, session persistence,
and history capacity was not documented.

---

## 14. Firebase Data Synchronization Testing

### 14.1 Testing Purpose

To verify communication between
the ESP32, Firebase Realtime Database,
and AgriMonitor web application.

### 14.2 Monitoring Data Fields

| Field | Description |
|---|---|
| distance | Ultrasonic distance measurement |
| waterLevel | Calculated water level percentage |
| flowRate | Calculated flow rate in L/min |
| totalWater | Accumulated water volume in liters |
| status | Detected water flow condition |
| lastUpdated | Latest server-generated update timestamp |

### 14.3 Recorded Firmware Output

The following startup output was
recorded on November 26, 2026:

```text
WiFi Connected Successfully!
Synchronizing time...
Time synchronized!
TLS certificate verification enabled.
Firebase Event: ready
Firebase Connected Successfully!
Distance: 20.55 cm
Water Level: 9.93 %
Pulse Count: 0 | Flow Rate: 0.00 L/min
Sensor data uploaded to Firebase!
```

### 14.4 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| Wi-Fi connection | Successful |
| Network time synchronization | Successful |
| Firebase initialization | Ready |
| Sensor processing | Readings generated |
| Database upload | Successful |
| Dashboard monitoring | Sensor information displayed |

### 14.5 Functional Result

Status: PASS

The recorded observations demonstrate
successful cloud-based data transmission
and dashboard monitoring.

The configured five-second upload
interval does not guarantee an
exact five-second end-to-end
dashboard response time.

Formal latency and packet-loss
measurements were not conducted
or documented.

---

## 15. Device Connection Status Testing

### 15.1 Testing Purpose

To verify whether the web application
reflects changes in device connectivity
and monitoring data availability.

### 15.2 Testing Procedure

1. Establish normal ESP32 operation.
2. Open the AgriMonitor dashboard.
3. Observe the connection status.
4. Disconnect the ESP32.
5. Observe the dashboard status.
6. Reconnect the ESP32.
7. Wait for monitoring updates.
8. Observe the restored status.

### 15.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| Normal monitoring operation | Connected status was available |
| ESP32 disconnected | Dashboard status changed |
| ESP32 reconnected | Monitoring operation resumed |
| Page refresh | Status changed without manual refresh |

### 15.4 Functional Result

Status: PASS

The recorded observations demonstrate
that the application responded
to device disconnection and
reconnection.

The project presentation documents
an approximate 20-second stale-data
detection threshold.

The exact detection and recovery
durations were not formally measured.

---

## 16. Remote Monitoring Testing

### 16.1 Testing Purpose

To verify that the application
can retrieve monitoring information
without requiring the viewing device
and ESP32 to use the same network.

### 16.2 Testing Configuration

- ESP32 connected through a
  compatible wireless network
  or mobile hotspot.
- Viewing device connected through
  a separate internet connection.
- Firebase Realtime Database
  available through the internet.
- AgriMonitor hosted through
  GitHub Pages.

### 16.3 Recorded Results

| Testing Condition | Observed Result |
|---|---|
| ESP32 connected through hotspot | Monitoring uploads were available |
| Mobile phone on separate network | Dashboard was accessible |
| Cloud communication | Successful |
| Local network dependency | Same-network connection was not required |

### 16.4 Functional Result

Status: PASS

The prototype demonstrated remote
cloud-based monitoring using
different network connections.

This capability remains dependent
on internet availability, valid
authentication, and Firebase
service availability.

---

## 17. Authentication Testing

### 17.1 Authentication Configuration

AgriMonitor uses Firebase Authentication
to support device and application
user authentication.

The ESP32 uses a configured device
account for cloud communication.

The web application includes
authentication-related interfaces.

### 17.2 Recorded Device Authentication

The secure firmware startup record
reported successful Firebase
initialization and database uploads.

### 17.3 Authentication Test Summary

| Authentication Function | Recorded Result | Status |
|---|---|---|
| ESP32 Firebase authentication | Successful authenticated communication | PASS |
| Authenticated dashboard operation | Reported in implementation documentation | PARTIALLY VERIFIED |
| Valid user login | Separate test record unavailable | NOT VERIFIED |
| Invalid user login | Negative authentication testing not documented | NOT VERIFIED |
| User registration | Separate test record unavailable | NOT VERIFIED |
| Logout behavior | Separate test record unavailable | NOT VERIFIED |
| Session persistence | Separate test record unavailable | NOT VERIFIED |

Successful device authentication does not
independently establish complete verification
of web application authentication functions.
---

## 18. Database Access Control Testing

The Firebase Realtime Database
uses authentication-based read
permissions and device-specific
write permissions.

### Expected Access Behavior

| Operation | Expected Result |
|---|---|
| Authenticated sensorData read | Allowed |
| Unauthenticated sensorData read | Denied |
| Authorized device write | Allowed |
| Unauthorized user write | Denied |
| Unrestricted database root access | Denied |

### Recorded Observations

Successful device uploads were
reported during prototype operation.

The configured security rules
were reviewed during development.

### Testing Status

Status: PARTIALLY VERIFIED

Normal authorized device communication
was functionally demonstrated.

Comprehensive negative permission
testing was not documented.

The current database configuration
must not be interpreted as a
completed security audit.

---

## 19. Secure Communication Testing

### 19.1 Testing Purpose

To verify normal secure cloud
communication between the ESP32
and Firebase.

### 19.2 Implemented Mechanisms

- WiFiClientSecure.
- HTTPS communication.
- TLS certificate verification.
- Trusted root certificates.
- Network time synchronization.
- Firebase Authentication.

### 19.3 Recorded Results

| Security Function | Observed Result |
|---|---|
| Network time synchronization | Successful |
| TLS certificate verification configuration | Enabled |
| Firebase initialization | Successful |
| Authenticated data transmission | Successful |

### 19.4 Functional Result

Status: PASS for normal secure connection

The recorded startup demonstrates
successful normal communication
using the configured secure firmware.

Invalid certificate testing,
negative TLS testing, and formal
penetration testing were not
documented.

---

## 20. Dashboard Navigation Testing

The application provides interfaces
for monitoring information and
system-related functions.

| Application Section | Intended Function |
|---|---|
| Dashboard | Display current monitoring information |
| Monitoring | Present sensor measurements |
| History | Present recent monitoring readings |
| Alerts | Display applicable warning information |
| System | Present system-related information |
| Profile | Provide implemented account-related functions |
| Settings | Provide implemented configuration functions |

### Expected Navigation Behavior

- Users can access available sections.
- Navigation controls respond correctly.
- Selected sections display their
  corresponding information.
- Navigation remains usable on
  supported devices.

### Testing Status

Status: PARTIALLY VERIFIED

The dashboard and essential monitoring
functions were successfully demonstrated.

Complete navigation testing across all
application sections was not documented.
---

## 21. Mobile and Desktop Interface Testing

### 21.1 Interface Description

The AgriMonitor web application
uses responsive interface design
to support different screen sizes.

The mobile interface includes
a compact layout and navigation
controls suitable for smaller
screens.

### 21.2 Recorded Observations

| Testing Condition | Recorded Result |
|---|---|
| Computer-based dashboard access | Demonstrated |
| Mobile phone dashboard access | Demonstrated |
| Remote mobile monitoring | Demonstrated |

### 21.3 Additional Verification Requirements

- Mobile navigation menu operation.
- Dashboard card arrangement.
- Chart readability.
- Alert popup visibility.
- Text and label readability.
- Portrait and landscape behavior.
- Desktop navigation behavior.
- Horizontal overflow prevention.
- Compatibility across supported browsers.

### 21.4 Testing Status

| Testing Function | Status |
|---|---|
| Basic mobile accessibility | PASS |
| Basic desktop accessibility | PASS |
| Mobile responsive layout | PARTIALLY VERIFIED |
| Desktop responsive layout | PARTIALLY VERIFIED |
| Mobile navigation controls | NOT VERIFIED |
| Cross-browser compatibility | NOT VERIFIED |

The application was successfully accessed
using computer and mobile devices.

Comprehensive responsive layout and
cross-browser compatibility testing
were not documented.

---

## 22. Profile and Settings Testing

The System Repository includes
profile and settings-related
application files.

### Testing Requirements

| Function | Verification Requirement |
|---|---|
| Profile page accessibility | Verify page loads correctly |
| Profile information | Verify implemented information display |
| Profile updates | Verify supported update functions |
| Settings page accessibility | Verify page loads correctly |
| Settings controls | Verify actual implemented controls |
| Settings persistence | Verify supported storage behavior |

### Testing Status

Status: NOT VERIFIED

Profile and settings-related application
files are included in the System Repository.

Detailed functional verification of these
features was not documented.

The presence of source files does not
independently establish successful operation.
---

## 23. Software Testing Results Summary

| Test ID | Test Function | Recorded Result | Status |
|---|---|---|---|
| WEB-01 | Website accessibility | Hosted application successfully accessed | PASS |
| WEB-02 | Dashboard navigation | Dashboard accessible; complete navigation testing not documented | PARTIALLY VERIFIED |
| WEB-03 | Water level display | Water levels of 25.75% and 71.21% displayed | PASS |
| WEB-04 | Water flow display | Positive and zero-flow readings displayed | PASS |
| WEB-05 | Progress indicator | Separate functional verification unavailable | NOT VERIFIED |
| WEB-06 | Monitoring history | Implemented; complete chart verification unavailable | NOT VERIFIED |
| WEB-07 | Alerts module | Low-water warning displayed at 23.75% | PASS |
| WEB-08 | System information | Separate functional verification unavailable | NOT VERIFIED |
| WEB-09 | Authentication | Authenticated dashboard operation reported; complete verification unavailable | PARTIALLY VERIFIED |
| WEB-10 | Invalid authentication | Negative login testing not documented | NOT VERIFIED |
| WEB-11 | Profile interface | Detailed functional testing not documented | NOT VERIFIED |
| WEB-12 | Settings interface | Detailed functional testing not documented | NOT VERIFIED |
| WEB-13 | Mobile responsiveness | Mobile access demonstrated; complete layout testing unavailable | PARTIALLY VERIFIED |
| WEB-14 | Desktop responsiveness | Desktop access demonstrated; complete layout testing unavailable | PARTIALLY VERIFIED |
| WEB-15 | Mobile navigation | Separate navigation testing not documented | NOT VERIFIED |

### 23.1 Web Application Test Status

| Status | Number of Test Cases |
|---|---:|
| Total Listed Test Cases | 15 |
| PASS | 4 |
| PARTIALLY VERIFIED | 4 |
| NOT VERIFIED | 7 |
| Recorded FAIL | 0 |

The recorded results demonstrate the
essential monitoring functions of the
AgriMonitor web application.

Additional verification remains necessary
for supporting application features,
authentication, and interface compatibility.

Unverified test cases do not necessarily
indicate system failure.

The absence of recorded failures does
not establish that the application
is free from defects.

---

## 24. Additional Software and Integration Results

| Function | Recorded Result | Status |
|---|---|---|
| Accumulated volume processing | Increasing total during water movement | PASS |
| No-flow detection | Zero flow and stable accumulated volume | PASS |
| Firebase data transmission | Successful sensor data uploads | PASS |
| Device connection status | Status changed after disconnection and reconnection | PASS |
| Remote monitoring | Separate-network monitoring demonstrated | PASS |
| Device authentication | Successful authenticated Firebase communication | PASS |
| Normal secure connection | NTP and TLS-enabled communication demonstrated | PASS |
| Database access control | Configured rules reviewed and authorized device uploads demonstrated | PARTIALLY VERIFIED |
| Database negative permission testing | Complete negative test evidence unavailable | NOT VERIFIED |
| Formal latency testing | Not formally measured | NOT VERIFIED |
| Long-duration software reliability | Not formally measured | NOT VERIFIED |
| Automatic pump control | Outside implemented prototype scope | NOT APPLICABLE |

These observations demonstrate the functional
operation of the essential IoT monitoring
and communication components.

Formal performance and security verification
remain necessary for comprehensive assessment.

These results are presented separately
from the 15 web application test cases.

Overlapping functional observations must
not be counted repeatedly when calculating
overall system testing results.

---

## 25. Software Issues and Implemented Improvements

| Identified Issue | Implemented Improvement | Observed Outcome |
|---|---|---|
| Local network monitoring dependency | Firebase cloud integration | Remote monitoring demonstrated |
| Fixed wireless network credentials | WiFiManager integration | Portable network configuration supported |
| Initial insecure TLS verification | Trusted root certificates and time synchronization | Normal secure Firebase connection demonstrated |
| Limited mobile interface arrangement | Responsive interface improvements | Mobile dashboard access demonstrated |
| Need for recent monitoring information | Monitoring history chart | Recent chart feature implemented |
| Need for warning information | Web-based alert implementation | Low-water popup observed |
| Need to identify unavailable monitoring data | Connection status mechanism | Disconnection and reconnection status changes observed |

The implemented improvements
addressed functional and technical
requirements identified during
prototype development.

Complete regression testing
records remain necessary to
verify all affected functions.

---

## 26. Software Testing Evidence

The following evidence supports
the recorded software testing
observations:

| Evidence | Description |
|---|---|
| Dashboard Screenshot 1 | Recorded water level of 25.75% |
| Dashboard Screenshot 2 | Recorded water level of 71.21% |
| Flow Monitoring Evidence | Positive flow rate readings |
| No-Flow Evidence | Zero flow and stable accumulated volume |
| Low-Water Alert Evidence | Warning popup at 23.75% |
| Firebase Communication Record | Successful sensor data uploads |
| Secure Firmware Record | NTP synchronization and TLS-enabled communication |
| Remote Monitoring Record | Dashboard access through a separate network |
| Connection Status Record | Disconnection and reconnection observations |
| Mobile Monitoring Evidence | Mobile browser dashboard access |

Available original evidence
should be retained inside the
testing-evidence directory.

Private credentials, authentication
tokens, and unnecessary personal
information must be removed
before uploading evidence.

---

## 27. Software Testing Limitations

The software testing activities
have the following limitations:

- Complete browser compatibility
  testing was not documented.
- Full responsive layout testing
  remains incomplete.
- Detailed profile and settings
  test records were unavailable.
- Complete authentication test
  records were unavailable.
- Negative database permission
  testing was not documented.
- Formal latency measurements
  were not conducted.
- Packet-loss measurements were
  not formally established.
- Long-duration software stability
  was not formally evaluated.
- Permanent historical data
  archiving is not implemented.
- Alert boundary conditions
  require additional verification.
- Formal user acceptance testing
  requires separate evaluation.
- Automatic irrigation control
  is outside the implemented scope.

The recorded functional results
must be interpreted within
these limitations.

---

## 28. Recommended Additional Software Testing

Additional verification should include:

- Complete dashboard navigation testing.
- Valid and invalid login testing.
- Registration and logout testing.
- Authentication session testing.
- Profile and settings testing.
- Monitoring history verification.
- Progress indicator verification.
- Alert threshold boundary testing.
- Invalid sensor data handling.
- Mobile navigation testing.
- Browser compatibility testing.
- Responsive layout testing.
- Database permission testing.
- Formal response-time measurement.
- Continuous operation testing.
- Network recovery measurement.
- Regression testing after changes.
- User acceptance testing.

Additional results must be recorded
using actual observations and
appropriate supporting evidence.

---

## 29. Related Documentation

- [System Testing Plan](system-testing-plan.md)
- [Hardware Testing Results](hardware-testing-results.md)
- [Sensor Accuracy Testing](sensor-accuracy-testing.md)
- [Web Application Implementation](../04-technical-implementation/web-application-implementation.md)
- [Firmware Implementation](../04-technical-implementation/firmware-implementation.md)
- [Database Implementation](../04-technical-implementation/database-implementation.md)
- [System Integration](../04-technical-implementation/system-integration.md)
- [Security Implementation](../04-technical-implementation/security-implementation.md)
- [AgriMonitor System Repository](https://github.com/josielderosa-mabini/agrimonitor)

---

## 30. Source Records

The recorded software testing
observations were obtained from
the project's existing development
and implementation documentation.

Primary documentary sources include:

- AgriMonitor Implementation Documentation.
- Section C.1: Test Procedures and Observed Results.
- Section C.3: Recorded Sensor Data.
- Section C.4: Secure Firmware Test Evidence.
- Section C.5: Performance and Limitations.
- Section C.6: Dashboard Evidence.
- AgriMonitor Final Implementation Report.
- AgriMonitor Final Defense Presentation.
- Recorded Arduino Serial Monitor output.
- Recorded dashboard observations.

Test status classifications were
assigned according to the available
functional evidence.

---

## 31. Conclusion

The software testing activities
demonstrated the functional operation
of the AgriMonitor monitoring
application and its cloud-based
communication components.

The application displayed changing
water level and flow measurements,
provided a low-water warning,
supported remote monitoring,
and responded to device
connectivity changes.

Successful Firebase communication
and normal TLS-enabled operation
were also recorded.

The results support the functional
feasibility of the AgriMonitor
software implementation.

Additional interface testing,
authentication verification,
security testing, performance
measurement, and user acceptance
evaluation are recommended to
establish comprehensive software
quality and reliability.
