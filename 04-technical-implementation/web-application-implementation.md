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
the main monitoring interface.

It provides users with an overview
of the current irrigation conditions.

The dashboard presents:

- Current water level percentage.
- Current water flow rate.
- Water level progress indicator.
- Monitoring status information.
- Recent monitoring information.
- Web-based warning conditions.

The dashboard receives monitoring
information from the cloud database.

---

## 10. Water Level Monitoring Implementation

The water level monitoring component
displays the processed water level
percentage generated by the ESP32.

The measurement is based on the
HC-SR04 ultrasonic sensor and its
configured calibration parameters.

| Information | Description |
|---|---|
| Data Source | Firebase Realtime Database |
| Database Field | waterLevel |
| Measurement Unit | Percentage |
| Valid Measurement Range | 0-100% |
| Display Method | Numerical value and progress indicator |

The water level indicator provides
a visual representation of the
remaining water height within
the calibrated container range.

Unavailable measurements must not
be interpreted as a valid zero
water level.

---

## 11. Water Flow Monitoring Implementation

The water flow monitoring component
displays the processed measurements
generated using the YF-S201 sensor.

| Information | Description |
|---|---|
| Data Source | Firebase Realtime Database |
| Database Field | flowRate |
| Measurement Unit | Liters per minute |
| Sensor | YF-S201 |
| Display Method | Numerical monitoring value |

The flow rate provides information
about the detected movement of
water through the monitored outlet.

A zero flow reading indicates that
no measurable water movement was
detected during the measurement period.

A zero reading does not automatically
indicate equipment failure because
the irrigation outlet may be
intentionally closed.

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

| Database Field | Description | Unit |
|---|---|---|
| waterLevel | Calculated water level | % |
| flowRate | Current water flow rate | L/min |
| totalWater | Accumulated water volume | L |
| distance | Ultrasonic distance | cm |
| status | Detected flow condition | Text |
| lastUpdated | Latest database update timestamp | Milliseconds |

The database provides these fields
for monitoring and technical use.

The presentation of individual fields
depends on the corresponding
web application component.

---

## 13. Dashboard Data Update Mechanism

The ESP32 processes sensor measurements
approximately every second.

The latest available measurements
are scheduled for Firebase transmission
approximately every five seconds.

| Operation | Update Mechanism |
|---|---|
| Sensor Measurement | Approximately every 1 second |
| Firebase Upload | Approximately every 5 seconds |
| Web Dashboard | Responds to available database updates |

The dashboard update frequency depends
on successful database transmission,
network availability, and browser
connectivity.

The five-second firmware interval
does not guarantee that every
dashboard update occurs at exactly
five-second intervals.

---

## 14. Monitoring History Module

The History module provides a
visual representation of recent
monitoring information.

It allows users to observe changes
in water level and water flow
during monitoring sessions.

The history component supports:

- Presentation of recent readings.
- Visualization of water level changes.
- Visualization of water flow changes.
- Observation of short-term monitoring trends.

The current implementation is intended
for recent monitoring information.

The primary Firebase sensorData node
stores the latest available reading
rather than a permanent historical
record of every measurement.

Long-term historical reporting is
not included in the current scope.

---

## 15. Web-Based Alert Implementation

### 15.1 Alert Purpose

The alert mechanism informs users
when monitoring readings indicate
predefined warning conditions.

Alerts support awareness and
manual irrigation decision-making.

### 15.2 Monitoring Conditions

| Condition | Interpretation |
|---|---|
| Water level below 25% | Low water level warning |
| Zero detected water flow | No-flow monitoring condition |
| Invalid or unavailable reading | Measurement unavailable |
| Normal available readings | Monitoring information available |

The low water level threshold is
defined according to the prototype
monitoring requirements.

A no-flow condition must be interpreted
according to the actual irrigation
operating situation.

### 15.3 Alert Processing

The general alert processing sequence is:

1. Receive the latest monitoring data.
2. Validate the received measurements.
3. Compare applicable values with
   predefined warning conditions.
4. Determine whether an alert
   condition is present.
5. Display the corresponding
   warning information.
6. Continue monitoring for changes.

### 15.4 Alert Presentation

The interface uses visual warning
indicators and alert messages
to communicate monitoring conditions.

The alerts are presented through
the web application.

The current system does not provide
SMS alerts, email alerts, or guaranteed
background push notifications.

### 15.5 Alert Limitations

The alert mechanism depends on:

- Availability of valid sensor data.
- Successful Firebase communication.
- Browser connectivity.
- Correct threshold configuration.
- User interpretation and response.

The alert mechanism does not
automatically operate a water pump
or irrigation valve.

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

The web application includes
login and registration interfaces
supported by Firebase Authentication.

Authentication provides a mechanism
for identifying authorized users
before accessing protected
monitoring data.

The general authentication workflow is:

1. Open the web application.
2. Access the authentication interface
   when required.
3. Provide valid account credentials.
4. Firebase verifies the credentials.
5. An authorized session is established.
6. Protected monitoring information
   becomes accessible according to
   database security rules.

Authentication requirements must
remain consistent with the
deployed Firebase security rules.

The availability of a public
website URL does not automatically
grant unrestricted database access.

---

## 18. User Profile and Settings Interfaces

The application source code includes
dedicated profile and settings pages.

These interfaces provide a separate
structure for user-related information
and application preferences.

The exact available operations depend
on the current implementation of
profile.js and settings.js.

Sensitive account information must
be handled through the appropriate
authentication services.

Private user passwords must not
be stored directly in public
JavaScript source files.

---

## 19. Responsive Web Design

The application uses responsive
design principles to support
different screen sizes.

### 19.1 Desktop Interface

The desktop layout provides:

- Sidebar navigation.
- Organized dashboard sections.
- Monitoring cards.
- History visualization.
- Alerts and system information.

### 19.2 Mobile Interface

The mobile layout provides:

- Compact dashboard presentation.
- Hamburger navigation menu.
- Responsive monitoring cards.
- Touch-friendly interface elements.
- Screen-size adjustments.

The mobile interface is intended
to provide convenient access
without requiring a separate
native mobile application.

### 19.3 Browser Accessibility

The application can be accessed
through a compatible web browser
with an internet connection.

Actual appearance and functionality
may vary depending on browser
compatibility and screen size.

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

The following security practices
are applied or recommended:

- Use Firebase Authentication.
- Apply Firebase database security rules.
- Restrict sensor data writing to
  the authorized device account.
- Use HTTPS for hosted web access.
- Protect private account credentials.
- Avoid publishing service account keys.
- Validate monitoring data before display.
- Review Firebase API key restrictions.
- Maintain secure access to GitHub
  and Firebase project accounts.

Firebase client configuration values
are used to identify the project
and connect to Firebase services.

The Firebase Web API key alone
does not provide authorization
to protected database records.

Database access must be controlled
through authentication and
appropriate security rules.

---

## 23. Web Application Testing Requirements

| Test | Expected Result |
|---|---|
| Website Accessibility | Application loads successfully |
| User Authentication | Valid credentials establish an authorized session |
| Invalid Authentication | Unauthorized access is rejected |
| Water Level Display | Available water level is displayed correctly |
| Water Flow Display | Available flow rate is displayed correctly |
| Database Integration | Dashboard responds to updated sensor data |
| History Visualization | Recent readings are presented |
| Low Water Alert | Warning appears below the configured threshold |
| No-Flow Condition | Flow status is presented appropriately |
| Mobile Responsiveness | Interface adapts to mobile screen sizes |
| Desktop Navigation | Navigation sections remain accessible |
| Connection Interruption | Unavailable or outdated data is handled appropriately |
| Profile Interface | Available profile operations function correctly |
| Settings Interface | Available settings operations function correctly |

The table describes verification
requirements and expected results.

Actual test outcomes must be
documented separately using
verified testing evidence.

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

The current application has
the following limitations:

- Requires internet connectivity
  for cloud-based monitoring.
- Depends on Firebase service availability.
- Does not maintain a permanent
  archive of every sensor reading.
- Does not include SMS or email alerts.
- Does not include a dedicated
  native mobile application.
- Does not provide automatic
  water pump or valve control.
- Supports the current single-source
  irrigation monitoring prototype.
- Requires additional usability
  evaluation with intended users.

The application supports monitoring
and decision-making rather than
fully automated irrigation management.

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

- [Firmware Implementation](firmware-implementation.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [System Process Flowchart](../02-system-architecture/system-process-flowchart.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [AgriMonitor System Repository](https://github.com/josielderosa-mabini/agrimonitor)
- [Live Web Application](https://josielderosa-mabini.github.io/agrimonitor/index.html)

---

## 28. Conclusion

The AgriMonitor web application provides
the user-facing interface of the
IoT-based irrigation monitoring system.

Through HTML, CSS, JavaScript,
Firebase integration, and GitHub
Pages hosting, the application
presents water level and water
flow monitoring information.

The dashboard, recent monitoring
history, system information, and
web-based alerts support accessible
and organized irrigation monitoring.

The application connects the physical
monitoring prototype with its
intended users and supports the
objectives of the AgriMonitor project.
