# Web Application Implementation Documentation

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

The AgriMonitor web application serves as the
primary user interface of the irrigation
monitoring system.

It allows users to view water level readings,
water flow measurements, recent monitoring
history, system information, and web-based alerts.

The application communicates with Firebase
Realtime Database to retrieve monitoring data
transmitted by the ESP32 microcontroller.

---

## 2. Web Application Information

| Information | Description |
|---|---|
| Application Name | AgriMonitor |
| Application Type | Web-Based Monitoring System |
| Frontend Technologies | HTML, CSS, JavaScript |
| Authentication Service | Firebase Authentication |
| Database Service | Firebase Realtime Database |
| Hosting Platform | GitHub Pages |
| User Interface | Responsive Web Dashboard |
| Priority Area | Agriculture |

---

## 3. Web Application Objectives

The web application aims to:

- Provide an accessible monitoring interface.
- Display current water level measurements.
- Display current water flow measurements.
- Present recent monitoring history.
- Notify users of predefined warning conditions.
- Display system and connectivity information.
- Support desktop and mobile devices.
- Provide authenticated access to monitoring data.
- Support informed irrigation decisions.

---

## 4. Software Technologies

### 4.1 HTML

HTML provides the structure of the
web application.

It defines the dashboard layout,
navigation menu, monitoring cards,
forms, charts, and information sections.

### 4.2 CSS

CSS provides the visual design and
responsive layout of the application.

It is responsible for:

- Color schemes.
- Typography.
- Dashboard card layouts.
- Navigation styling.
- Alert indicators.
- Responsive screen adjustments.
- Mobile interface presentation.

### 4.3 JavaScript

JavaScript provides the interactive
and dynamic behavior of the application.

Its responsibilities include:

- Firebase integration.
- Sensor data retrieval.
- Dashboard updates.
- Data validation.
- Monitoring history presentation.
- Alert condition evaluation.
- Navigation interactions.
- Authentication-related operations.

### 4.4 Firebase Authentication

Firebase Authentication manages
user authentication and supports
authorized access to monitoring data.

### 4.5 Firebase Realtime Database

Firebase Realtime Database provides
the communication layer between
the ESP32 and web application.

The database makes the latest
sensor measurements available
to the monitoring interface.

### 4.6 GitHub Pages

GitHub Pages hosts the static
web application and makes it
accessible through a web browser.

The cloud database and authentication
services are provided separately
by Firebase.

---

## 5. Web Application Source Code Structure

The web application source files
are maintained in the AgriMonitor
System Repository.

```text
agrimonitor/
├── index.html
├── login.html
├── register.html
├── profile.html
├── profile.js
├── settings.html
├── settings.js
├── firebase.js
├── script.js
├── style.css
└── README.md
```

| File | Purpose |
|---|---|
| index.html | Main monitoring dashboard |
| login.html | User login interface |
| register.html | User registration interface |
| profile.html | User profile interface |
| profile.js | Profile-related functionality |
| settings.html | Application settings interface |
| settings.js | Settings-related functionality |
| firebase.js | Firebase service configuration |
| script.js | Main monitoring and dashboard functionality |
| style.css | Application styling and responsive layout |
| README.md | System overview and technical instructions |

The web application files are maintained
in the repository root to support
the existing GitHub Pages deployment.

---

## 6. Web Application Architecture

```mermaid
flowchart TD
    A[ESP32 Microcontroller] --> B[Wi-Fi Connection]
    B --> C[Firebase Realtime Database]
    D[Firebase Authentication] --> E[AgriMonitor Web Application]
    C --> E
    F[GitHub Pages Hosting] --> E

    E --> G[Dashboard]
    E --> H[Monitoring]
    E --> I[History]
    E --> J[Alerts]
    E --> K[System Information]

    G --> L[End User]
    H --> L
    I --> L
    J --> L
    K --> L

    classDef hardware fill:#fef3c7,color:#78350e,stroke:#d97706
    classDef cloud fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef application fill:#166534,color:#ffffff,stroke:#14532d
    classDef module fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef user fill:#f3e8ff,color:#581c87,stroke:#9333ea

    class A,B hardware
    class C,D,F cloud
    class E application
    class G,H,I,J,K module
    class L user
```

The architecture separates physical
sensor processing, cloud services,
web hosting, and user interaction.

---

## 7. User Interface Design

The AgriMonitor interface uses a
green-and-white visual theme associated
with agriculture and environmental
monitoring.

The interface is designed to provide
clear and organized access to
monitoring information.

Major design elements include:

- Application branding.
- Sidebar navigation.
- Water level monitoring card.
- Water flow monitoring card.
- Water level progress indicator.
- Monitoring history chart.
- Alert indicators.
- System information section.
- Responsive mobile navigation.

The design prioritizes readability,
accessibility, and ease of use.

---

## 8. Main Application Modules

| Module | Description |
|---|---|
| Dashboard | Presents an overview of monitoring information |
| Monitoring | Displays water level and water flow readings |
| History | Presents recent monitoring trends |
| Alerts | Displays detected warning conditions |
| System | Presents system and device information |
| Login | Provides an authentication interface |
| Registration | Provides an account creation interface |
| Profile | Provides a user profile interface |
| Settings | Provides an application settings interface |

---

## 9. Dashboard Module

The Dashboard module serves as
the primary monitoring interface
of AgriMonitor.

### 9.1 Dashboard Information

The dashboard and associated
monitoring components are designed
to present:

- Current water level percentage.
- Current water flow rate in L/min.
- Water level progress indicator.
- Accumulated water volume information.
- Water flow condition.
- Latest monitoring update.
- Device connection status.
- Recent monitoring information.
- Web-based warning conditions.

The application receives monitoring
information from Firebase
Realtime Database.

### 9.2 Recorded Dashboard Results

| Monitoring Condition | Recorded Result |
|---|---|
| Initial Water Level Observation | 25.75% |
| Increased Water Level Observation | 71.21% |
| Observed Water Flow Rate | 2.46 L/min |
| Additional Flow Rate Observation | 2.20 L/min |
| No-Flow Condition | 0.00 L/min |
| Low Water Level Warning | Displayed at 23.75% |
| Device Disconnection | Dashboard status changed |
| Device Reconnection | Monitoring operation resumed |
| Remote Dashboard Access | Successfully demonstrated |

### 9.3 Functional Verification

The recorded observations
demonstrate functional dashboard
monitoring and cloud data
integration.

The displayed measurements
represent sensor-derived values
rather than independently
certified measurements.

Complete verification of
every dashboard component
remains necessary.

---

## 10. Water Level Monitoring Implementation

The water level monitoring
component displays the processed
water level percentage generated
by the ESP32.

### 10.1 Monitoring Configuration

| Information | Description |
|---|---|
| Sensor | HC-SR04 ultrasonic sensor |
| Data Source | Firebase Realtime Database |
| Database Field | waterLevel |
| Measurement Unit | Percentage |
| Empty Container Distance | 22.16 cm |
| Full Container Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Valid Calculated Range | 0-100% |
| Display Method | Numerical value and progress indicator |

### 10.2 Water Level Calculation

The ESP32 calculates water
level percentage using the
configured calibration values.

```text
WL = ((22.16 - d) / 16.26) x 100
```

Where:

- WL = Calculated water level percentage.
- d = Measured ultrasonic distance in centimeters.

Valid calculated values are
limited to the range of
0% to 100%.

The percentage represents
relative water height within
the calibrated container range.

It does not necessarily
represent the percentage
of total water volume.

### 10.3 Recorded Verification Results

| Evaluation | Recorded Result | Status |
|---|---|---|
| Water Level Display | Numerical readings displayed | PASS |
| Water Level Changes | 25.75% and 71.21% observed | PASS |
| Ultrasonic Distance Comparison | Six reference measurement trials | COMPLETED |
| Progress Indicator Behavior | Dedicated verification unavailable | NOT VERIFIED |
| Invalid Measurement Display | Complete handling not independently tested | NOT VERIFIED |
| Independent Water Level Percentage Accuracy | Reference percentage comparison unavailable | NOT VERIFIED |

The ultrasonic distance comparison
produced a mean measurement
agreement of 95.26% across
six trials.

The five trials within the
calibrated distance range
produced a mean measurement
agreement of 97.40%.

These values describe ultrasonic
distance comparison results
rather than independently
established water level
percentage accuracy.

Unavailable measurements must
not be interpreted as a
valid zero water level.

---

## 11. Water Flow Monitoring Implementation

The water flow monitoring
component presents measurements
generated using the YF-S201
water flow sensor.

### 11.1 Monitoring Configuration

| Information | Description |
|---|---|
| Sensor | YF-S201 water flow sensor |
| Data Source | Firebase Realtime Database |
| Flow Rate Field | flowRate |
| Flow Rate Unit | Liters per minute |
| Accumulated Volume Field | totalWater |
| Volume Unit | Liters |
| Flow Condition Field | status |
| Calibration Factor | 7.7167 Hz per (L/min) |
| Pulses per Liter | 463.0 |

### 11.2 Flow Rate Calculation

The ESP32 calculates water
flow rate using the measured
pulse frequency.

```text
Q = f / K
```

Where:

- Q = Water flow rate in L/min.
- f = Pulse frequency in Hz.
- K = Calibration factor of 7.7167.

### 11.3 Accumulated Water Volume

The firmware estimates accumulated
water volume using the total
number of detected pulses.

```text
V = P / 463
```

Where:

- V = Estimated accumulated water volume in liters.
- P = Accumulated pulse count.

The accumulated volume represents
water measured during the
current ESP32 operating session.

The accumulated volume resets
when the ESP32 restarts.

### 11.4 Recorded Measurement Results

| Evaluation | Recorded Result |
|---|---|
| Flow Calibration Trials | Three one-liter trials |
| Average Pulses per Liter | 463 |
| Functional Flow Rate Observations | 2.46-2.59 L/min |
| Average of Eight Recorded Flow Readings | Approximately 2.51 L/min |
| Independent Volume Comparison | Five reference volume trials |
| Total Reference Volume | 3.000 L |
| Total Measured Volume | 2.724 L |
| Mean Volume Measurement Agreement | 90.86% |
| Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |

The accumulated volume comparison
results do not establish
independent flow rate accuracy
in liters per minute.

### 11.5 No-Flow Condition

A zero flow reading indicates
that no measurable water
movement was detected during
the measurement period.

The recorded no-flow test
demonstrated:

- Flow rate of 0.00 L/min.
- NO FLOW status.
- Stable accumulated volume
  after water flow stopped.

A zero flow reading does
not automatically indicate
equipment failure because
the irrigation outlet may
be intentionally closed.

### 11.6 Verification Summary

| Evaluation | Status |
|---|---|
| Functional Water Flow Detection | PASS |
| Dashboard Flow Rate Display | PASS |
| Accumulated Volume Calculation | PASS |
| No-Flow Detection | PASS |
| Flow Sensor Calibration | COMPLETED |
| Independent Volume Comparison | COMPLETED |
| Independent Flow Rate Accuracy | NOT VERIFIED |

---

## 12. Firebase Integration

### 12.1 Firebase Configuration

The firebase.js file contains
the client-side configuration
required to connect the web
application to Firebase services.

| Configuration | Description |
|---|---|
| Firebase Project | agrimonitor-iot |
| Database Type | Realtime Database |
| Database Region | asia-southeast1 |
| Authentication Service | Firebase Authentication |
| Primary Monitoring Node | /sensorData |

The application uses Firebase
client-side services to retrieve
available monitoring information.

### 12.2 Data Retrieval

The monitoring application retrieves
the latest sensor data from the
Firebase Realtime Database.

The database listener allows the
application to respond to changes
in the monitored database record.

The general data retrieval process is:

1. Initialize Firebase services.
2. Establish authorized database access.
3. Reference the monitoring data node.
4. Receive available sensor information.
5. Validate the received values.
6. Update the monitoring interface.
7. Evaluate applicable warning conditions.

### 12.3 Data Structure

The primary monitoring record
is maintained under the
/sensorData database path.

| Database Field | Data Type | Description | Unit |
|---|---|---|---|
| waterLevel | Number | Calculated relative water height | % |
| flowRate | Number | Calculated water flow rate | L/min |
| totalWater | Number | Estimated accumulated session water volume | L |
| distance | Number | Ultrasonic distance measurement | cm |
| status | String | FLOWING or NO FLOW | Text |
| lastUpdated | Number | Firebase server-generated timestamp | Milliseconds since Unix epoch |

Each successful firmware upload
replaces the previous monitoring
record under /sensorData.

The presentation of individual
fields depends on the corresponding
web application component.

Invalid ultrasonic measurements
may produce null distance
and water level values.

Firebase Realtime Database
may remove fields assigned
null values.

Missing or unavailable sensor
values must be distinguished
from valid zero measurements.

During communication interruptions,
the database may retain the
last successfully uploaded record.

Previously uploaded information
does not necessarily represent
the current physical condition.

The accumulated water volume
resets when the ESP32 restarts.

---

## 13. Dashboard Data Update Mechanism

### 13.1 Configured Update Intervals

| Operation | Configured Behavior |
|---|---|
| Sensor Measurement | 1-second configured interval |
| Sensor Processing | 1-second configured interval |
| Firebase Upload | 5-second configured interval |
| Dashboard Update | Responds to available Firebase updates |
| Stale-Data Detection | Approximately 20 seconds as documented |

Firebase transmission attempts
are scheduled approximately every
five seconds when the required
network, authentication, sensor
data, and database operation
conditions are satisfied.

The configured intervals do
not guarantee exact dashboard
update intervals.

### 13.2 Device Connection Monitoring

The application uses the
latest database update timestamp
to determine whether monitoring
information is recent or outdated.

The documented stale-data
threshold is approximately
20 seconds.

When recent monitoring information
becomes unavailable, the
dashboard indicates an outdated
or disconnected condition.

When updated information becomes
available, monitoring status
can return to normal.

### 13.3 Recorded Verification Results

| Evaluation | Status |
|---|---|
| Functional Firebase Data Upload | PASS |
| Dashboard Data Synchronization | PASS |
| Monitoring Update Without Manual Refresh | PASS |
| Device Disconnection Detection | PASS |
| Device Reconnection Detection | PASS |
| Exact Firebase Upload Interval | NOT VERIFIED |
| Exact Stale-Data Detection Duration | NOT VERIFIED |
| End-to-End Communication Latency | NOT VERIFIED |
| Exact Recovery Duration | NOT VERIFIED |

The recorded testing observations
demonstrate functional monitoring
updates and connection status
recovery.

Actual communication latency,
upload intervals, and recovery
duration were not formally
measured.

### 13.4 Update Limitations

Dashboard updates depend on:

- ESP32 power availability.
- Wireless network connectivity.
- Internet availability.
- Firebase Authentication.
- Successful database operations.
- Firebase service availability.
- Browser connectivity.

The Firebase lastUpdated field
represents the server-generated
database update timestamp.

It does not independently
identify the original sensor
measurement time.

---

## 14. Monitoring History Module

### 14.1 Module Purpose

The History module is designed
to provide a visual representation
of recent monitoring information.

It supports the observation
of short-term changes in
water level and water flow
during monitoring sessions.

### 14.2 Intended Functionality

- Presentation of recent readings.
- Water level trend visualization.
- Water flow trend visualization.
- Observation of short-term monitoring changes.

### 14.3 Data Storage Configuration

The primary Firebase /sensorData
node maintains the latest
available monitoring record.

Each successful upload replaces
the previous record.

The current implementation
does not include:

- Permanent historical sensor storage.
- Daily or monthly database archives.
- Permanent offline data buffering.
- Automatic historical data backfilling.
- Long-term downloadable monitoring reports.

The monitoring history must
not be interpreted as a
complete historical database.

### 14.4 Verification Status

| Evaluation | Status |
|---|---|
| History Module Availability | PARTIALLY VERIFIED |
| Complete History Chart Behavior | NOT VERIFIED |
| History Retention After Page Refresh | NOT VERIFIED |
| Historical Data Persistence | NOT APPLICABLE |
| Offline Historical Data Recovery | NOT APPLICABLE |

Dedicated testing records for
complete history visualization
and session behavior are
not available.

Permanent historical reporting
remains outside the current
prototype scope.

---

## 15. Web-Based Alert Implementation

## 15. Web-Based Alert Implementation

### 15.1 Alert Purpose

The alert mechanism informs
users when monitoring readings
indicate predefined warning
conditions.

Alerts support monitoring
awareness and manual irrigation
decision-making.

### 15.2 Monitoring Conditions

| Condition | Interpretation |
|---|---|
| Water level below 25% | Low water level warning |
| Water level equal to or above 25% | Low water threshold not exceeded |
| Zero detected water flow | No-flow monitoring condition |
| Positive detected water flow | Water movement detected |
| Invalid or unavailable reading | Measurement unavailable |
| Outdated monitoring record | Recent monitoring information unavailable |

The low water level threshold
is defined according to the
prototype monitoring requirements.

A no-flow condition must be
interpreted according to the
actual irrigation operating
situation.

### 15.3 Alert Processing

The general alert processing
sequence is:

1. Receive the latest monitoring data.
2. Validate available measurements.
3. Compare applicable values with
   predefined warning conditions.
4. Determine whether a warning
   condition is present.
5. Display corresponding warning
   information.
6. Continue monitoring for changes.

### 15.4 Alert Presentation

The interface uses visual
warning indicators and alert
messages to communicate monitoring
conditions.

Alerts are presented through
the web application.

The current system does not
provide SMS alerts, email
alerts, or guaranteed background
push notifications.

### 15.5 Recorded Alert Testing Results

| Evaluation | Recorded Result | Status |
|---|---|---|
| Low Water Level Warning | Warning displayed at 23.75% | PASS |
| No-Flow Detection | 0.00 L/min and NO FLOW status | PASS |
| Device Disconnection Indication | Dashboard status changed | PASS |
| Device Reconnection Indication | Monitoring status recovered | PASS |
| Complete No-Flow Alert Presentation | Dedicated alert verification unavailable | NOT VERIFIED |
| Exact 25% Threshold Boundary | Dedicated boundary testing unavailable | NOT VERIFIED |
| Simultaneous Alert Conditions | Dedicated testing unavailable | NOT VERIFIED |
| Invalid Measurement Alert Handling | Complete verification unavailable | NOT VERIFIED |
| Alert Response Time | Formal timing measurements unavailable | NOT VERIFIED |

### 15.6 Overall Alert Verification

The recorded low water level
warning demonstrates functional
threshold-based web alert
generation.

The no-flow test demonstrates
functional detection of zero
water flow.

However, complete alert
functionality remains partially
verified.

Successful no-flow detection
does not independently establish
complete critical alert
presentation behavior.

### 15.7 Alert Limitations

The alert mechanism depends on:

- Availability of valid sensor data.
- Successful Firebase communication.
- Browser connectivity.
- Correct threshold configuration.
- Availability of updated monitoring information.
- User interpretation and response.

The alert mechanism does not
automatically operate a water
pump or irrigation valve.

Users remain responsible for
performing appropriate manual
corrective actions.

---

## 16. System Information Module

The System module provides information
about the AgriMonitor prototype
and its monitoring configuration.

System information may include:

- Application name.
- Monitoring configuration.
- ESP32 microcontroller information.
- Water level sensor information.
- Water flow sensor information.
- Latest monitoring update.
- Device connectivity information.

The module helps users understand
the components and operational
condition of the monitoring system.

---
## 17. User Authentication Implementation

### 17.1 Authentication Service

The web application includes
login and registration interfaces
supported by Firebase Authentication.

Authentication supports access
to protected monitoring information
according to the deployed
database security rules.

### 17.2 General Authentication Workflow

1. Open the web application.
2. Access the authentication interface
   when required.
3. Provide valid account credentials.
4. Firebase verifies the credentials.
5. An authenticated session is established.
6. Monitoring information becomes
   accessible according to the
   database security rules.

### 17.3 Database Access Configuration

| Database Location | Read Access | Write Access |
|---|---|---|
| Root Database | Denied by default | Denied by default |
| /sensorData | Authenticated users | Designated device account only |
| /waterLevel | Authenticated users | Denied |

The /waterLevel path represents
an existing separate database
location and is not the
primary monitoring record
written by the current firmware.

The current security rules
allow authenticated users to
read monitoring information.

Sensor data writing is restricted
to the designated device
authentication UID.

The availability of a public
website URL does not automatically
grant unrestricted database
access.

### 17.4 Authentication Verification

| Evaluation | Status |
|---|---|
| ESP32 Firebase Authentication | PASS |
| Normal Authenticated Monitoring Access | PASS |
| Complete Web Authentication Workflow | PARTIALLY VERIFIED |
| Dedicated Valid Login Testing | NOT VERIFIED |
| Invalid Login Testing | NOT VERIFIED |
| Registration Workflow Testing | NOT VERIFIED |
| Logout Behavior | NOT VERIFIED |
| Session Persistence | NOT VERIFIED |
| Unauthorized Database Access Testing | NOT VERIFIED |

The available records demonstrate
normal authenticated monitoring
and device communication.

Complete authentication lifecycle
testing and negative access
testing remain necessary.

The existence of authentication
interfaces does not establish
complete verification of every
account-related operation.

---
## 18. User Profile and Settings Interfaces

### 18.1 Source Code Components

| Source File | Intended Purpose |
|---|---|
| profile.html | User profile interface |
| profile.js | Profile-related functionality |
| settings.html | Application settings interface |
| settings.js | Settings-related functionality |

These interfaces provide a
separate structure for user-related
information and application
preferences.

The exact available operations
depend on the current source
code implementation.

### 18.2 Verification Status

| Evaluation | Status |
|---|---|
| Profile Interface Source Files | Available |
| Settings Interface Source Files | Available |
| Profile Information Retrieval | NOT VERIFIED |
| Profile Information Modification | NOT VERIFIED |
| Settings Modification | NOT VERIFIED |
| Settings Persistence | NOT VERIFIED |
| Complete Profile and Settings Functionality | NOT VERIFIED |

Dedicated functional testing
records for these operations
are unavailable.

The presence of source files
does not independently establish
successful operation of every
profile and settings feature.

### 18.3 Security Considerations

Sensitive account information
must be handled through
appropriate authentication
services.

Private passwords, authentication
tokens, and service account
credentials must not be
stored directly in public
JavaScript source files.

---

## 19. Responsive Web Design

The application uses responsive
design principles to support
different screen sizes.

### 19.1 Desktop Interface

The desktop layout is designed
to provide:

- Sidebar navigation.
- Organized dashboard sections.
- Monitoring cards.
- History visualization.
- Alerts and system information.

### 19.2 Mobile Interface

The mobile layout is designed
to provide:

- Compact dashboard presentation.
- Hamburger navigation menu.
- Responsive monitoring cards.
- Touch-friendly interface elements.
- Screen-size adjustments.

The mobile interface supports
browser-based monitoring without
requiring a separate native
mobile application.

### 19.3 Browser Accessibility

The application can be accessed
through a compatible web
browser with an internet
connection.

Actual appearance and functionality
may vary depending on browser
compatibility and screen size.

### 19.4 Recorded Verification Results

| Evaluation | Status |
|---|---|
| Desktop Browser Accessibility | PASS |
| Mobile Browser Accessibility | PASS |
| Remote Mobile Monitoring | PASS |
| Complete Desktop Layout Verification | PARTIALLY VERIFIED |
| Complete Mobile Responsiveness | PARTIALLY VERIFIED |
| Complete Navigation Functionality | PARTIALLY VERIFIED |
| Hamburger Menu Interaction Testing | NOT VERIFIED |
| Cross-Browser Compatibility Testing | NOT VERIFIED |
| Formal Accessibility Evaluation | NOT VERIFIED |

The available testing records
demonstrate basic desktop
and mobile browser accessibility.

However, successful browser
access does not establish
complete responsive layout
verification.

Additional testing across
different screen sizes,
browsers, and navigation
conditions is recommended.

---

## 20. Web Application Hosting

The application is hosted using
GitHub Pages.

| Deployment Information | Description |
|---|---|
| Hosting Platform | GitHub Pages |
| Repository | agrimonitor |
| Application Entry Point | index.html |
| Hosting Type | Static Website |
| Cloud Backend | Firebase |

Application URL:

https://josielderosa-mabini.github.io/agrimonitor/index.html

GitHub Pages delivers the HTML,
CSS, and JavaScript files to
the user's browser.

Firebase provides the separate
authentication and database services.

The application does not require
a dedicated PHP or Node.js server
for its current static hosting
configuration.

---

## 21. Web Application Data Flow

```mermaid
flowchart TD
    A([Open AgriMonitor]) --> B[Load Web Application]
    B --> C[Initialize Firebase Services]
    C --> D{Authorized Database Access?}
    D -->|No| E[Authentication Required]
    E --> C
    D -->|Yes| F[Retrieve Latest Sensor Data]
    F --> G{Valid Data Available?}
    G -->|No| H[Handle Unavailable Data]
    G -->|Yes| I[Update Monitoring Interface]
    I --> J[Update Recent Monitoring History]
    J --> K[Evaluate Alert Conditions]
    K --> L{Warning Condition Detected?}
    L -->|Yes| M[Display Warning Information]
    L -->|No| N[Continue Normal Monitoring]
    M --> O[Wait for Database Updates]
    N --> O
    H --> O
    O --> F

    classDef start fill:#166534,color:#ffffff,stroke:#14532d
    classDef process fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef decision fill:#fef3c7,color:#78350e,stroke:#d97706
    classDef warning fill:#fee2e2,color:#991b1b,stroke:#dc2626
    classDef cloud fill:#dbeafe,color:#1e3a8a,stroke:#2563eb

    class A start
    class B,I,J,K,N,O process
    class D,G,L decision
    class E,H,M warning
    class C,F cloud
```

The flowchart represents the simplified
logical operation of the monitoring
application.

---

## 22. Web Application Security

### 22.1 Implemented Security Mechanisms

The AgriMonitor system uses
the following security mechanisms:

- Firebase Authentication.
- Firebase Realtime Database security rules.
- Authenticated monitoring data access.
- Device-specific sensor data write permissions.
- HTTPS web hosting.
- HTTPS/TLS cloud communication.
- TLS certificate verification in the ESP32 firmware.
- Network time synchronization.

### 22.2 Firebase Client Configuration

Firebase client configuration
values identify the Firebase
project and allow the web
application to connect to
its services.

The Firebase Web API key
alone does not grant authorization
to protected database records.

Database access depends on
authentication and the deployed
security rules.

Private passwords, service
account keys, and authentication
tokens must not be exposed
in public source files.

### 22.3 Firebase API Key Review

The project security review
identified a GitHub secret
scanning alert associated
with the Firebase API key
in firebase.js.

The same Firebase API key
was reported as being used
by the web application and
ESP32 firmware.

The reviewed configuration
included multiple permitted
Google Cloud APIs and no
application-level restriction.

The API key configuration
requires continued security
review.

The alert remains unresolved
in the documented review.

API key restrictions must
be evaluated carefully to
avoid interrupting legitimate
web application and ESP32
communication.

No key revocation or restriction
changes are claimed as completed.

### 22.4 Monitoring Data Security

The application should distinguish
valid monitoring values from
missing, invalid, or outdated
sensor information.

Previously uploaded information
must not automatically be
interpreted as the current
physical irrigation condition.

Complete invalid-data handling
and timestamp validation
remain subject to additional
verification.

### 22.5 Security Verification

| Evaluation | Status |
|---|---|
| Normal Authenticated Monitoring | PASS |
| Normal Secure Cloud Communication | PASS |
| Database Access Control Implementation | PARTIALLY VERIFIED |
| Complete Repository Security Review | PARTIALLY VERIFIED |
| Firebase API Key Restriction Review | PARTIALLY VERIFIED |
| Invalid Authentication Testing | NOT VERIFIED |
| Unauthorized Database Read Testing | NOT VERIFIED |
| Unauthorized Database Write Testing | NOT VERIFIED |
| Complete Invalid Sensor Data Handling | NOT VERIFIED |
| Comprehensive Web Security Assessment | NOT VERIFIED |

Overall Security Verification:

PARTIALLY VERIFIED

Successful normal communication
does not establish complete
security against unauthorized
access or other vulnerabilities.

### 22.6 Recommended Security Practices

- Maintain appropriate database security rules.
- Protect private account credentials.
- Review permitted Firebase APIs.
- Review application restriction compatibility.
- Avoid publishing service account keys.
- Maintain secure GitHub and Firebase accounts.
- Verify unauthorized access restrictions.
- Review repository history for exposed secrets.
- Validate sensor data before display.
- Document identified security issues and corrections.

---

## 23. Web Application Testing and Verification

### 23.1 Functional Verification Results

| Evaluation | Recorded Result | Status |
|---|---|---|
| Website Accessibility | Web application successfully accessed | PASS |
| Water Level Display | Numerical water level readings displayed | PASS |
| Water Flow Display | Numerical flow rate readings displayed | PASS |
| Firebase Integration | Monitoring updates successfully received | PASS |
| Low Water Level Warning | Warning displayed at 23.75% | PASS |
| No-Flow Detection | 0.00 L/min and NO FLOW demonstrated | PASS |
| Device Disconnection Detection | Dashboard status changed | PASS |
| Device Reconnection | Monitoring operation resumed | PASS |
| Remote Monitoring | Separate-network access demonstrated | PASS |
| Desktop Browser Access | Basic accessibility demonstrated | PASS |
| Mobile Browser Access | Basic accessibility demonstrated | PASS |
| Normal Authenticated Monitoring | Protected monitoring access demonstrated | PASS |
| Complete Navigation Functionality | Main interface available; dedicated testing incomplete | PARTIALLY VERIFIED |
| Complete Authentication Workflow | Normal access demonstrated; additional testing required | PARTIALLY VERIFIED |
| Complete Responsive Layout | Basic desktop and mobile access demonstrated | PARTIALLY VERIFIED |
| Complete Alert Functionality | Low water warning demonstrated; other conditions require testing | PARTIALLY VERIFIED |
| Progress Indicator Behavior | Dedicated verification unavailable | NOT VERIFIED |
| Complete History Visualization | Dedicated verification unavailable | NOT VERIFIED |
| Invalid Authentication | Negative testing records unavailable | NOT VERIFIED |
| Registration and Logout Behavior | Dedicated verification unavailable | NOT VERIFIED |
| Profile Functionality | Dedicated verification unavailable | NOT VERIFIED |
| Settings Functionality | Dedicated verification unavailable | NOT VERIFIED |
| Complete Invalid Data Handling | Dedicated verification unavailable | NOT VERIFIED |
| Cross-Browser Compatibility | Dedicated verification unavailable | NOT VERIFIED |
| End-to-End Communication Latency | Formal measurements unavailable | NOT VERIFIED |
| Formal Usability Evaluation | Completed evaluation records unavailable | NOT VERIFIED |

### 23.2 Verification Status Distribution

| Verification Status | Number of Listed Evaluations |
|---|---:|
| Total Listed Evaluations | 26 |
| PASS | 12 |
| PARTIALLY VERIFIED | 4 |
| NOT VERIFIED | 10 |
| Recorded Final FAIL | 0 |

The listed evaluations represent
grouped web application
implementation and verification
entries.

They summarize existing testing
records and do not represent
26 additional independent
experiments.

Some observations overlap
with software, hardware,
connectivity, and integration
testing records.

The evaluation grouping in
this document differs from
the dedicated software testing
result identifiers.

### 23.3 Verification Interpretation

| Status | Interpretation |
|---|---|
| PASS | The specified functional behavior was demonstrated |
| PARTIALLY VERIFIED | Some required behavior was demonstrated but complete verification remains unavailable |
| NOT VERIFIED | Sufficient testing evidence or measurements are unavailable |
| FAIL | An evaluated condition did not meet its expected result |
| NOT APPLICABLE | The evaluation does not apply to the implemented scope |

### 23.4 Overall Web Application Evaluation

The available records demonstrate
functional web-based monitoring,
Firebase integration, remote
access, low water level
warning generation, and
connection status monitoring.

However, complete application
functionality remains partially
verified.

The absence of recorded final
failures does not establish
that the application is free
from defects.

The verification distribution
must not be interpreted as
an overall software quality,
security, or reliability
percentage.

Detailed test observations
are maintained in the Testing
and Evaluation section of
the Documentation Repository.

---

## 24. Web Application Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Website does not load | Internet or hosting issue | Check connectivity and GitHub Pages |
| Login fails | Incorrect credentials | Verify account information |
| Database access denied | Authentication or security rule issue | Check authorized access |
| Water level unavailable | Invalid sensor data | Check ultrasonic sensor and Firebase |
| Flow rate unavailable | Sensor or communication issue | Check ESP32 and database updates |
| Dashboard not updating | Network or device connectivity issue | Check the latest database timestamp |
| Incorrect layout | Browser or CSS issue | Refresh and check browser compatibility |
| Alerts not displayed | Data or threshold issue | Verify readings and alert conditions |

---

## 25. Web Application Limitations

### 25.1 Connectivity Limitations

- Requires internet connectivity
  for cloud-based monitoring.
- Depends on Firebase service availability.
- Requires valid authentication
  for protected monitoring access.
- Actual end-to-end communication
  latency was not formally measured.
- Exact dashboard update intervals
  were not independently established.

### 25.2 Data Management Limitations

- Maintains the latest available
  monitoring record in Firebase.
- Does not maintain a permanent
  archive of every sensor reading.
- Does not provide permanent
  offline measurement buffering.
- Does not automatically recover
  missed historical measurements.
- Accumulated water volume resets
  when the ESP32 restarts.
- Complete history visualization
  remains unverified.

### 25.3 Measurement Limitations

- Displayed values depend on
  sensor installation and calibration.
- Independent water level percentage
  accuracy was not established.
- Independent flow rate accuracy
  was not established.
- Complete invalid measurement
  handling remains unverified.

### 25.4 Alert Limitations

- Alerts depend on available
  monitoring information.
- Complete alert behavior
  remains partially verified.
- Exact alert response time
  was not formally measured.
- SMS and email alerts are
  not implemented.
- Guaranteed background push
  notifications are not implemented.

### 25.5 Security Limitations

- Complete authentication workflow
  testing remains unavailable.
- Negative authentication testing
  remains unverified.
- Complete unauthorized database
  access testing remains unverified.
- Firebase API key configuration
  requires continued review.
- Comprehensive web security
  assessment was not conducted.

### 25.6 User Interface Limitations

- Complete responsive layout
  verification remains incomplete.
- Cross-browser compatibility
  was not formally evaluated.
- Complete profile functionality
  remains unverified.
- Complete settings functionality
  remains unverified.
- Formal usability and stakeholder
  evaluation results are unavailable.
- A dedicated native mobile
  application is not implemented.

### 25.7 Operational Limitations

- Supports one monitored water
  source and one flow measurement point.
- Does not provide automatic
  water pump control.
- Does not provide automatic
  irrigation valve control.
- Does not provide automated
  irrigation scheduling.
- Formal long-duration reliability
  testing was not conducted.
- Agricultural field deployment
  remains unverified.

The web application supports
monitoring and manual decision-making
rather than fully automated
irrigation management.

---

## 26. Future Web Application Enhancements

Possible future improvements include:

- Permanent historical data storage.
- Downloadable monitoring reports.
- Daily and monthly water usage summaries.
- Multiple irrigation monitoring locations.
- Improved device connectivity indicators.
- Configurable alert thresholds.
- Email and mobile notifications.
- Advanced data visualization.
- Role-based access management.
- Progressive Web Application support.
- Integration with future actuator controls.

These features are proposed improvements
and are not claimed as completed
functions of the current prototype.

---

## 27. Related Documentation

### Project Documentation

- [Project Overview](../01-project-documentation/project-overview.md)
- [Project Objectives](../01-project-documentation/project-objectives.md)
- [Scope and Limitations](../01-project-documentation/scope-and-limitations.md)
- [Proposed Technological Enhancement](../01-project-documentation/proposed-technological-enhancement.md)

### System Architecture

- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [System Process Flowchart](../02-system-architecture/system-process-flowchart.md)

### Hardware Documentation

- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Sensor Calibration](../03-hardware-documentation/sensor-calibration.md)
- [Microcontroller Documentation](../03-hardware-documentation/microcontroller-documentation.md)

### Technical Implementation

- [Firmware Implementation](firmware-implementation.md)
- [Database Implementation](database-implementation.md)
- [Communication and Connectivity](communication-and-connectivity.md)
- [System Integration](system-integration.md)
- [Security Implementation](security-implementation.md)

### Testing and Evaluation

- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Sensor Accuracy Testing](../05-testing-and-evaluation/sensor-accuracy-testing.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Deployed Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

---

## 28. Conclusion

The AgriMonitor web application
provides the primary user-facing
interface of the developed
IoT-based irrigation monitoring
system.

Through HTML, CSS, JavaScript,
Firebase integration, and
GitHub Pages hosting, the
application connects the
physical monitoring prototype
with its intended users.

The recorded testing observations
demonstrate functional water
level monitoring, water flow
monitoring, cloud data
integration, remote dashboard
access, and device connection
status monitoring.

Low water level warning
generation was successfully
demonstrated at a displayed
water level of 23.75%.

Functional no-flow detection
was also demonstrated through
a zero flow rate and
NO FLOW status.

The web application implementation
verification summary contains
26 grouped evaluation entries.

Twelve evaluations were classified
as PASS, four were classified
as PARTIALLY VERIFIED, and
ten remain NOT VERIFIED.

These classifications summarize
existing implementation and
testing records rather than
additional independent experiments.

Complete authentication behavior,
history visualization, alert
functionality, responsive layout,
profile and settings operations,
and comprehensive security
verification require further
evaluation.

Overall Web Application
Verification Status:

PARTIALLY VERIFIED

The developed application
demonstrates the functional
feasibility of web-based
irrigation monitoring within
the defined academic prototype
scope.

The current implementation
supports monitoring awareness
and manual irrigation decisions
rather than automatic irrigation
control.

Further technical verification,
usability evaluation, and
agricultural field testing
are recommended before permanent
agricultural deployment.
