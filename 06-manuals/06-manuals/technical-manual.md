# AgriMonitor Technical Manual

## 1. Introduction

This technical manual provides instructions for
installing, configuring, operating, maintaining,
and troubleshooting the AgriMonitor IoT-based
irrigation monitoring system.

The document is intended to support technical
personnel responsible for maintaining the hardware,
embedded firmware, database, network connectivity,
and web application.

---

## 2. Project Information

| Information | Description |
|---|---|
| System Name | AgriMonitor |
| Project Title | Development of an IoT-Based Irrigation Water Level and Flow Monitoring System with Web-Based Alerts for Small-Scale Farms |
| System Classification | Internet of Things (IoT) |
| Application Area | Agriculture |
| Institution | Mabini Colleges, Inc. |
| Program | Bachelor of Science in Computer Science |
| Academic Year | 2026-2027 |

---

## 3. Intended Technical Personnel

This manual is intended for:

- System developers.
- Technical administrators.
- IoT hardware technicians.
- System maintenance personnel.
- Computer Science students.
- Future researchers.

Basic knowledge of electronics, microcontroller
programming, networking, and web application
development is recommended.

---

## 4. System Architecture

AgriMonitor consists of the following major layers:

| Layer | Components |
|---|---|
| Sensing Layer | HC-SR04 and YF-S201 |
| Signal Integration Layer | Logic level converter and electrical connections |
| Processing Layer | ESP32 development board |
| Communication Layer | Wi-Fi and internet connectivity |
| Cloud Layer | Firebase Authentication and Realtime Database |
| Application Layer | Web-based monitoring dashboard |
| User Layer | Authorized monitoring users |

### 4.1 Technical Architecture Diagram

```mermaid
flowchart TD
    A[HC-SR04 Ultrasonic Sensor]
    B[YF-S201 Water Flow Sensor]
    C[Logic Level Converter]
    D[ESP32 Microcontroller]
    E[Wi-Fi Network]
    F[Internet Connection]
    G[Firebase Authentication]
    H[Firebase Realtime Database]
    I[AgriMonitor Web Application]
    J[Authorized Users]
    K[Local HTTP Server]

    A -->|Echo Signal| C
    B -->|Pulse Signal| C
    C --> D
    D -->|Trigger Signal| A
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    D --> K

    classDef sensor fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef device fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef network fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef cloud fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef application fill:#cffafe,stroke:#0891b2,color:#164e63

    class A,B sensor
    class C,D,K device
    class E,F network
    class G,H cloud
    class I,J application
```

The diagram represents the logical integration
of the system components rather than the exact
physical wiring arrangement.

---

## 5. Hardware Requirements

| Component | Quantity | Function |
|---|---:|---|
| ESP32 Development Board | 1 | Embedded processing and communication |
| HC-SR04 Ultrasonic Sensor | 1 | Water level measurement |
| YF-S201 Water Flow Sensor | 1 | Water flow measurement |
| Four-Channel Logic Level Converter | 1 | Signal voltage conversion |
| Breadboard | 1 | Prototype electrical integration |
| Jumper Wires | As required | Electrical connections |
| USB Cable | 1 | Programming and power delivery |
| USB Power Adapter | 1 | Independent power supply |
| Water Container | 1 | Water level monitoring environment |
| PVC Hose and Fittings | As required | Water flow pathway |

### 5.1 Supporting Technical Tools

- Development computer.
- Arduino IDE.
- Digital multimeter.
- Measuring container.
- Ruler or measuring instrument.
- Timer or stopwatch.
- Compatible internet-connected device.

---

## 6. Software Requirements

| Software or Platform | Purpose |
|---|---|
| Arduino IDE | ESP32 firmware development |
| ESP32 Board Package | Microcontroller compilation and uploading |
| WiFiManager | Wireless network configuration |
| FirebaseClient | Firebase authentication and communication |
| Firebase Authentication | Account authentication |
| Firebase Realtime Database | Cloud monitoring data storage |
| HTML | Web application structure |
| CSS | Web application styling |
| JavaScript | Application functionality |
| GitHub | Source code and documentation management |
| GitHub Pages | Web application hosting |
| Web Browser | Dashboard access and testing |

Exact software and library versions should be
recorded when preparing a reproducible development
environment.

---

## 7. System Repository

The AgriMonitor System Repository is available at:

https://github.com/josielderosa-mabini/agrimonitor

### 7.1 Major Repository Components

| File or Directory | Purpose |
|---|---|
| firmware/ | ESP32 firmware source code |
| hardware/ | Hardware configuration and wiring instructions |
| database/ | Database structure and security rules |
| setup/ | Installation and connectivity instructions |
| index.html | Main web application |
| script.js | Main application functionality |
| style.css | Application styling |
| firebase.js | Firebase web configuration |
| login.html | Login interface |
| register.html | Registration interface |
| profile.html | Profile interface |
| profile.js | Profile-related functionality |
| settings.html | Settings interface |
| settings.js | Settings-related functionality |
| .gitignore | Exclusion of selected local and sensitive files |
| README.md | System repository documentation |

The root web application files should remain
accessible to preserve the existing GitHub Pages
deployment structure.

---

## 8. Hardware Installation

### 8.1 ESP32 Preparation

1. Inspect the ESP32 development board.
2. Position the board securely on the breadboard.
3. Identify the required GPIO pins.
4. Identify the 5V, 3.3V, and ground connections.
5. Disconnect power before connecting components.

### 8.2 HC-SR04 Configuration

| Sensor Pin | Connection |
|---|---|
| VCC | 5V supply |
| GND | Common ground |
| TRIG | ESP32 GPIO25 |
| ECHO | Logic level converter HV channel |

The corresponding LV channel of the logic
level converter connects to ESP32 GPIO26.

### 8.3 YF-S201 Configuration

| Sensor Wire | Connection |
|---|---|
| Red | 5V supply |
| Black | Common ground |
| Yellow | Logic level converter HV channel |

The corresponding LV channel connects
to ESP32 GPIO27.

### 8.4 Logic Level Converter Configuration

| Converter Connection | Required Connection |
|---|---|
| HV | 5V |
| LV | 3.3V |
| GND | Common ground |
| Sensor Signal Inputs | Appropriate HV channels |
| ESP32 Signal Outputs | Corresponding LV channels |

Use separate matching converter channels for
the ultrasonic echo and water flow signals.

The exact converter channel assignments used
during prototype assembly were not recorded.

### 8.5 GPIO Configuration Summary

| ESP32 Pin | Function |
|---|---|
| GPIO25 | Ultrasonic trigger output |
| GPIO26 | Converted ultrasonic echo input |
| GPIO27 | Converted water flow pulse input |
| 3.3V | Logic level converter LV reference |
| 5V | Sensor supply and converter HV reference |
| GND | Common electrical ground |

### 8.6 Electrical Safety

- Disconnect power before modifying connections.
- Verify the development board pin labels.
- Maintain a common ground connection.
- Do not connect incompatible 5V signals directly
  to ESP32 GPIO inputs.
- Inspect wiring for possible short circuits.
- Keep electronic components away from water.
- Verify supply voltage before connecting sensors.

Complete electrical signal waveform verification
was not formally conducted.

---

## 9. Power Supply Configuration

### 9.1 Development Configuration

During firmware development, the ESP32 was
powered through a laptop USB connection.

This configuration supports firmware uploading
and serial monitoring.

### 9.2 Final Prototype Configuration

| Parameter | Configuration |
|---|---|
| Power Source | USB Power Adapter |
| Rated Output Voltage | 5V DC |
| Rated Output Current | 2.4A |
| Connection | ESP32 USB port |

The voltage and current ratings are based
on the power adapter label.

Actual prototype current consumption was
not formally measured.

Independent operation was successfully
demonstrated while the development laptop
was turned off.

---

## 10. Development Environment Installation

### 10.1 Arduino IDE Preparation

1. Install Arduino IDE.
2. Open the Arduino IDE application.
3. Open Boards Manager.
4. Search for the ESP32 board package.
5. Install the ESP32 package by Espressif Systems.
6. Connect the ESP32 using a compatible USB cable.
7. Select the appropriate ESP32 board.
8. Select the detected communication port.

The selected board configuration must match
the physical development board.

### 10.2 Library Installation

Install the following external libraries
through Arduino IDE Library Manager:

| Library | Developer |
|---|---|
| WiFiManager | tzapu |
| FirebaseClient | Mobizt |

The ESP32 board package provides the required
networking and embedded system libraries.

### 10.3 Firmware Dependencies

The current firmware uses:

```cpp
#include <WiFi.h>
#include <WiFiManager.h>
#include <WebServer.h>
#include <WiFiClientSecure.h>
#include <FirebaseClient.h>
#include <time.h>
```

The FirebaseClient authentication and database
features are enabled through the firmware
configuration.

Compatible library versions must be used.

---

## 11. Firmware Installation

### 11.1 Firmware Source Location

The ESP32 firmware is located at:

```text
firmware/AgriMonitor/AgriMonitor.ino
```

Source code:

https://github.com/josielderosa-mabini/agrimonitor/blob/main/firmware/AgriMonitor/AgriMonitor.ino

### 11.2 Private Configuration

The public firmware contains sanitized
configuration placeholders.

| Configuration | Required Information |
|---|---|
| API_KEY | Valid Firebase project API key |
| DATABASE_URL | Firebase Realtime Database URL |
| USER_EMAIL | Authorized device account email |
| USER_PASSWORD | Authorized device account password |
| setupAPName | WiFiManager configuration network name |
| setupAPPassword | Private configuration network password |

Replace the required placeholders in a private
local copy of the firmware before deployment.

Do not commit actual device credentials or
private configuration passwords to GitHub.

### 11.3 Firmware Compilation

1. Open AgriMonitor.ino in Arduino IDE.
2. Verify the selected ESP32 board.
3. Confirm that all required libraries are installed.
4. Confirm that local configuration values are valid.
5. Click Verify.
6. Review the compilation output.
7. Resolve compilation errors before uploading.

### 11.4 Firmware Uploading

1. Connect the ESP32 to the development computer.
2. Select the correct communication port.
3. Click Upload.
4. Follow board-specific boot instructions if required.
5. Wait for the uploading process to complete.
6. Open Serial Monitor.
7. Set the baud rate to 115200.
8. Observe firmware startup messages.

### 11.5 Recorded Compilation Results

| Resource | Used | Available | Utilization |
|---|---:|---:|---:|
| Program Storage | 1,174,790 bytes | 1,310,720 bytes | 89.63% |
| Dynamic Memory | 52,156 bytes | 327,680 bytes | 15.92% |

These results represent the previously recorded
secure firmware build.

They do not establish the resource utilization
of every subsequent firmware revision.

---

## 12. Sensor Calibration Configuration

### 12.1 Ultrasonic Calibration Parameters

| Parameter | Configured Value |
|---|---:|
| Empty Reference Distance | 22.16 cm |
| Full Reference Distance | 5.90 cm |
| Calibrated Distance Span | 16.26 cm |
| Accepted Sensor Distance | 2-400 cm |
| Echo Timeout | 30,000 microseconds |

Distance calculation:

```text
d = (t x 0.0343) / 2
```

Where:

- d = Ultrasonic distance in centimeters.
- t = Echo duration in microseconds.

Water level calculation:

```text
WL = ((22.16 - d) / 16.26) x 100
```

Valid calculated percentages are limited
to the range of 0% to 100%.

The calculated percentage represents relative
water height rather than necessarily the
percentage of total water volume.

### 12.2 Water Flow Calibration Parameters

| Parameter | Configured Value |
|---|---:|
| Calibration Factor | 7.7167 |
| Pulses per Liter | 463.0 |
| Flow Rate Unit | L/min |
| Accumulated Volume Unit | L |

Pulse frequency:

```text
f = P / t
```

Flow rate:

```text
Q = f / 7.7167
```

Accumulated water volume:

```text
V = PT / 463.0
```

Where:

- f = Pulse frequency in Hz.
- P = Detected pulse count.
- t = Measurement duration in seconds.
- Q = Calculated flow rate in L/min.
- V = Estimated accumulated volume in liters.
- PT = Total accumulated pulse count.

### 12.3 Recorded Flow Calibration Trials

| Trial | Reference Volume | Recorded Pulses |
|---|---:|---:|
| 1 | 1.000 L | 454 |
| 2 | 1.000 L | 470 |
| 3 | 1.000 L | 465 |
| Average | 1.000 L | 463 |

The updated calibration factor was calculated
using the average pulses per liter.

```text
K = 463 / 60

K = approximately 7.7167
```

### 12.4 Recalibration Requirements

Recalibration may be necessary when:

- The ultrasonic sensor position changes.
- The water container is replaced.
- The water flow sensor is replaced.
- The hose configuration changes.
- Repeated measurement differences are observed.
- Operating conditions change significantly.

Detailed procedures are available in the
Sensor Calibration documentation.

---

## 13. Wireless Network Configuration

### 13.1 Wi-Fi Parameters

| Parameter | Configuration |
|---|---|
| Wireless Frequency | 2.4 GHz |
| Operating Mode | Station Mode |
| Configuration Access Point | AgriMonitor-Setup |
| Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |
| Automatic Reconnection | Enabled |

### 13.2 Initial Network Configuration

1. Power on the ESP32.
2. Allow the device to attempt a saved network connection.
3. If configuration is required, connect to AgriMonitor-Setup.
4. Enter the authorized access point password.
5. Open the WiFiManager configuration portal.
6. Select a compatible wireless network.
7. Enter the required network credentials.
8. Save the configuration.
9. Observe the connection status through Serial Monitor.

### 13.3 Network Recovery

The firmware enables automatic Wi-Fi reconnection.

The ESP32 restarts when the initial WiFiManager
connection procedure fails.

Complete configuration portal and saved credential
recovery behavior remains unverified under all
network conditions.

---

## 14. Network Time and Secure Communication

### 14.1 Network Time Configuration

| Parameter | Configuration |
|---|---|
| Protocol | Network Time Protocol |
| Time Server 1 | time.google.com |
| Time Server 2 | pool.ntp.org |
| Synchronization Timeout | 60 seconds |
| Failure Response | ESP32 restart |

Valid system time is required for TLS certificate
validity verification.

### 14.2 TLS Configuration

The ESP32 uses WiFiClientSecure and trusted
root certificates for secure Firebase communication.

The current firmware contains Google Trust
Services root certificates.

Technical personnel must maintain valid
certificate configuration.

Do not disable certificate verification
as a troubleshooting shortcut.

### 14.3 Verification Boundary

Normal time synchronization and secure Firebase
communication were successfully demonstrated.

Negative certificate testing and complete
time synchronization failure testing remain
unverified.

---

## 15. Firebase Configuration

### 15.1 Project Information

| Parameter | Configuration |
|---|---|
| Project ID | agrimonitor-iot |
| Database Type | Firebase Realtime Database |
| Database Region | asia-southeast1 |
| Authentication Method | Email and Password |
| Primary Monitoring Node | /sensorData |
| Communication Protocol | HTTPS/TLS |

Database URL:

```text
https://agrimonitor-iot-default-rtdb.asia-southeast1.firebasedatabase.app
```

### 15.2 Firebase Setup Procedure

For a new authorized deployment:

1. Create or select the appropriate Firebase project.
2. Enable Firebase Authentication.
3. Enable the required Email and Password sign-in method.
4. Create an authorized device account.
5. Create or configure Firebase Realtime Database.
6. Identify the database URL.
7. Obtain the required Firebase configuration values.
8. Configure database security rules.
9. Update the private ESP32 firmware configuration.
10. Verify authenticated device communication.

For maintenance of the existing project, do not
create unnecessary replacement services or accounts.

### 15.3 Database Access Control

| Database Location | Read Access | Write Access |
|---|---|---|
| Root Database | Denied by default | Denied by default |
| /sensorData | Authenticated users | Designated device account |
| /waterLevel | Authenticated users | Denied |

The separate /waterLevel node is not updated
by the current ESP32 firmware.

Its existing application dependencies should
be reviewed before removal.

### 15.4 Sanitized Database Security Rules

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "waterLevel": {
      ".read": "auth != null",
      ".write": false
    },
    "sensorData": {
      ".read": "auth != null",
      ".write": "auth != null && auth.uid === 'YOUR_DEVICE_AUTH_UID'"
    }
  }
}
```

The example contains a sanitized device UID.

The placeholder must be replaced with the
authorized device account UID before using
the rules in a new deployment.

Do not overwrite the working database rules
with an unresolved placeholder.

The rules restrict access but do not implement
complete field-level data validation.

---

## 16. Database Structure

### 16.1 Monitoring Data Example

The following structure illustrates the
primary monitoring record.

```json
{
  "sensorData": {
    "distance": 20.87,
    "waterLevel": 7.92,
    "flowRate": 0,
    "totalWater": 2.086,
    "status": "NO FLOW",
    "lastUpdated": 1795968876854
  }
}
```

The example is based on a previously recorded
database observation.

### 16.2 Data Dictionary

| Field | Data Type | Description |
|---|---|---|
| distance | Number | Ultrasonic distance in centimeters |
| waterLevel | Number | Relative water level percentage |
| flowRate | Number | Water flow rate in L/min |
| totalWater | Number | Accumulated session water volume in liters |
| status | String | FLOWING or NO FLOW |
| lastUpdated | Number | Firebase server timestamp in milliseconds |

### 16.3 Invalid Measurement Handling

Invalid ultrasonic measurements may produce
null distance and water level values.

Firebase Realtime Database may remove fields
assigned null values.

Unavailable measurements must not be interpreted
as valid zero readings.

### 16.4 Data Retention

Each successful firmware upload replaces the
previous monitoring record.

The database does not maintain a permanent
archive of every sensor measurement.

Accumulated water volume resets when the
ESP32 restarts.

---

## 17. Data Processing and Transmission

### 17.1 Configured Operating Intervals

| Operation | Configured Behavior |
|---|---|
| Sensor Processing | 1-second interval |
| Firebase Upload | 5-second interval |
| Dashboard Update | Based on database changes |
| Stale-Data Detection | Approximately 20 seconds as documented |

### 17.2 Upload Requirements

Firebase upload attempts depend on:

- Available network connectivity.
- Available internet connectivity.
- Firebase authentication readiness.
- Available processed sensor information.
- Configured upload timing.
- Availability of database operations.

### 17.3 Data Transmission Limitations

The configured intervals do not establish
guaranteed end-to-end communication latency.

The system does not implement permanent offline
measurement buffering or automatic replay of
missed historical readings.

---

## 18. Web Application Configuration

### 18.1 Web Application Components

| Component | Function |
|---|---|
| HTML | Application structure |
| CSS | Interface presentation |
| JavaScript | Monitoring and application logic |
| Firebase Configuration | Cloud service integration |
| Firebase Authentication | Protected data access |
| Firebase Database Listener | Monitoring data synchronization |

### 18.2 Local Development

1. Obtain the System Repository source files.
2. Open the project directory in a code editor.
3. Verify the Firebase web configuration.
4. Start a compatible local development server.
5. Open the application in a web browser.
6. Complete authorized authentication requirements.
7. Verify monitoring data availability.
8. Check the browser console for errors.

A local web server may be used during development
instead of opening the HTML files directly.

### 18.3 GitHub Pages Deployment

1. Open the System Repository.
2. Open repository Settings.
3. Select Pages.
4. Review the configured deployment source.
5. Ensure that the published source contains index.html.
6. Save changes only when required.
7. Wait for deployment completion.
8. Verify the deployed application address.

Do not unnecessarily modify the existing
deployment source or application path.

### 18.4 Current Application Address

https://josielderosa-mabini.github.io/agrimonitor/index.html

### 18.5 Application Verification

Verify the following after making changes:

- Website accessibility.
- Authorized dashboard access.
- Water level display.
- Water flow display.
- Accumulated water volume display.
- Firebase data synchronization.
- Low water level warning.
- Device connection status.
- Basic smartphone access.

Complete account management, history, and
cross-browser functionality require additional
verification.

---

## 19. Local HTTP Server

### 19.1 Server Configuration

| Parameter | Configuration |
|---|---|
| Protocol | HTTP |
| Port | 80 |
| Authentication | Not implemented |
| HTTPS Encryption | Not implemented |
| Network Access | Local network reachability |

### 19.2 Available Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| / | GET | Device availability verification |
| /data | GET | Available sensor data in JSON format |

The root endpoint returns:

```text
AgriMonitor ESP32 is Online!
```

### 19.3 Local Access Procedure

1. Connect the ESP32 to a trusted local network.
2. Open Serial Monitor.
3. Identify the assigned ESP32 IP address.
4. Connect the technical user's device to a reachable network.
5. Open the ESP32 IP address using a browser.
6. Check the root endpoint response.
7. Access the /data endpoint for JSON information.

The previously recorded development IP address
was 192.168.1.25.

The assigned address may change depending on
the network configuration.

### 19.4 Local Server Security

The local HTTP endpoints do not implement
authentication or HTTPS encryption.

The /data endpoint permits cross-origin
requests through its configured CORS header.

Do not expose the local HTTP server directly
to the public internet.

The root endpoint was successfully accessed
during development.

Complete final-version endpoint testing,
including /data, remains unverified.

---

## 20. Alert Configuration

### 20.1 Monitoring Conditions

| Condition | Configured or Documented Behavior |
|---|---|
| Water Level Below 25% | Low water level warning |
| Flow Rate Equal to 0 L/min | NO FLOW status |
| Missing Recent Updates | Device disconnection indication |
| Restored Updates | Monitoring recovery indication |

### 20.2 Alert Maintenance

When modifying alert behavior:

1. Review the existing JavaScript implementation.
2. Identify the relevant threshold or condition.
3. Document the reason for the change.
4. Modify the condition in a development copy.
5. Test values below, at, and above the threshold.
6. Test unavailable and invalid measurements.
7. Verify alert recovery behavior.
8. Commit the verified changes.

A low water level warning was observed at 23.75%.

Complete alert boundary, simultaneous alert,
and invalid measurement handling remain unverified.

The system does not automatically operate
a water pump or irrigation valve.

---

## 21. Serial Monitoring and Diagnostics

### 21.1 Serial Configuration

| Parameter | Value |
|---|---|
| Baud Rate | 115200 |
| Interface | USB Serial |
| Monitoring Tool | Arduino IDE Serial Monitor |

### 21.2 Recorded Startup Output

The following messages were recorded during
secure firmware startup testing on November 26, 2026.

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

### 21.3 Diagnostic Interpretation

| Observation | Interpretation |
|---|---|
| WiFi Connected Successfully | Wireless network connection established |
| Time synchronized | Valid system time obtained |
| TLS certificate verification enabled | Certificate verification configured |
| Firebase Event: ready | Firebase authentication readiness |
| Sensor readings displayed | Local sensor processing is operating |
| Sensor data uploaded to Firebase | Database transmission completed |

Successful startup messages support normal
functional verification but do not establish
complete security or long-duration reliability.

---

## 22. Technical Troubleshooting

| Problem | Possible Cause | Recommended Action |
|---|---|---|
| Compilation failure | Missing or incompatible library | Review dependencies and compilation messages |
| Upload failure | Incorrect board, port, or boot state | Verify board and communication settings |
| COM port occupied | Another serial application is active | Close other applications using the port |
| ESP32 does not start | Power or wiring problem | Inspect power supply and electrical connections |
| Invalid ultrasonic readings | Obstruction or sensor positioning | Inspect sensor mounting and wiring |
| Incorrect water level | Changed reference distances | Review calibration parameters |
| No pulses during water flow | Wiring or sensor issue | Check the sensor and converter connections |
| Incorrect accumulated volume | Calibration or installation issue | Conduct a reference volume comparison |
| Wi-Fi connection failure | Incorrect credentials or incompatible network | Verify 2.4 GHz network availability |
| NTP synchronization failure | Internet or time server connectivity issue | Check network connectivity and startup logs |
| TLS communication failure | Invalid time or certificate configuration | Verify NTP and trusted certificates |
| Firebase authentication failure | Invalid device credentials | Review private firmware configuration |
| Database permission denied | Incorrect UID or access rules | Review authorized device account and rules |
| Dashboard does not update | Device, network, or application issue | Check Firebase records and browser console |
| Local server unavailable | Incorrect IP or network isolation | Verify current device IP and network reachability |
| Unexpected device restart | Power instability or configured recovery | Review power supply and serial logs |
| Volume resets to zero | Device restart | Confirm session-based accumulation behavior |

Do not disable security mechanisms or expose
private credentials while troubleshooting.

Not every listed failure condition was
independently reproduced during prototype testing.

---

## 23. Security Administration

### 23.1 Credential Management

Protect the following information:

- Firebase device account passwords.
- Wi-Fi credentials.
- WiFiManager access point passwords.
- Authentication tokens.
- Service account private keys.
- Other confidential configuration values.

Use sanitized configuration examples in
public repositories.

### 23.2 Repository Security

Maintain appropriate exclusions through
the .gitignore file.

The .gitignore file does not automatically
remove secrets from previously tracked files
or existing Git commit history.

Review source files before committing changes.

### 23.3 Firebase API Key Review

The Firebase API key was reported as being
shared by the ESP32 firmware and web application.

A GitHub secret scanning alert associated
with the Firebase API key was identified.

The reviewed configuration included multiple
permitted Google Cloud APIs and no
application-level restriction.

The Firebase API key alone does not authorize
access to protected database records.

However, its configuration requires continued
security review.

The documented secret scanning alert remains
unresolved.

Do not revoke or modify the shared key without
evaluating the effect on both the web application
and ESP32 firmware.

### 23.4 Access Control Maintenance

Technical administrators should:

- Review authorized accounts.
- Protect device account credentials.
- Maintain restrictive database permissions.
- Review permitted Google Cloud APIs.
- Review repository security alerts.
- Remove unnecessary access when appropriate.
- Conduct controlled authorization testing.

### 23.5 Security Verification Limitations

Normal authenticated Firebase communication
and TLS operation were demonstrated.

Complete negative authentication, unauthorized
database access, and negative certificate testing
remain unverified.

---

## 24. Preventive Maintenance

### 24.1 Recommended Hardware Maintenance

| Frequency | Recommended Activity |
|---|---|
| Before operation | Inspect wiring, sensor mounting, and water connections |
| After operation | Check for leakage and moisture exposure |
| Weekly during regular use | Inspect jumper wires, breadboard, and sensor condition |
| Monthly during regular use | Review measurement consistency and calibration |
| After hardware changes | Repeat relevant calibration and functional tests |

### 24.2 Recommended Software Maintenance

| Frequency | Recommended Activity |
|---|---|
| Before deployment | Verify firmware and application configuration |
| After source code changes | Conduct relevant regression testing |
| Periodically | Review library compatibility |
| Periodically | Review Firebase authentication and access rules |
| Periodically | Review repository security alerts |
| After network changes | Verify connectivity and monitoring recovery |

These schedules are recommended maintenance
practices rather than previously completed
maintenance activities.

---

## 25. Backup and Recovery

### 25.1 Source Code Backup

Maintain backups of:

- ESP32 firmware.
- Web application source files.
- Database security rules.
- Database structure documentation.
- Hardware configuration records.
- Installation instructions.
- Calibration records.
- Testing documentation.

### 25.2 Configuration Backup

Maintain secure private copies of required
deployment configuration information.

Do not store unprotected credentials in
public repositories.

### 25.3 Database Backup

If required, authorized administrators may
export the current Firebase database records.

The current database structure does not
provide a permanent archive of every
sensor reading.

A database export cannot recover historical
measurements that were never retained.

### 25.4 Recovery Procedure

1. Identify the affected system component.
2. Review the available error messages.
3. Obtain the appropriate verified source version.
4. Restore the required private configuration.
5. Restore or verify database security rules.
6. Reinstall the firmware if necessary.
7. Redeploy the web application if necessary.
8. Verify hardware and network connectivity.
9. Conduct relevant functional tests.
10. Document the recovery procedure and results.

Complete backup restoration and disaster
recovery testing remain unverified.

---

## 26. System Modification and Version Control

Technical changes should follow a documented
development process.

1. Identify the required correction or improvement.
2. Review the affected system components.
3. Preserve the current working configuration.
4. Implement changes in a development copy.
5. Verify the modified functionality.
6. Conduct relevant regression testing.
7. Review the source code for exposed credentials.
8. Commit the changes using a descriptive message.
9. Update the relevant technical documentation.
10. Record remaining issues or limitations.

Commit histories should reflect actual development
activities.

Do not fabricate development dates, testing
results, or contributor records.

---

## 27. Technical Verification Checklist

### 27.1 Pre-Deployment Checklist

- [ ] ESP32 board configuration verified.
- [ ] Required libraries installed.
- [ ] Firmware compilation successful.
- [ ] Firmware uploading successful.
- [ ] GPIO assignments verified.
- [ ] Sensor connections inspected.
- [ ] Logic level converter connected correctly.
- [ ] Common ground connection verified.
- [ ] Appropriate power supply connected.
- [ ] Sensor calibration parameters configured.
- [ ] Private device credentials configured.
- [ ] Wi-Fi connectivity available.
- [ ] Network time synchronization successful.
- [ ] Firebase authentication successful.
- [ ] Database security rules reviewed.
- [ ] Sensor data transmission successful.
- [ ] Web application accessible.
- [ ] Dashboard information updating.
- [ ] Low water level warning verified.
- [ ] Device connection status verified.
- [ ] Sensitive information excluded from public files.

The checklist is intended for future deployment
and maintenance activities.

Unchecked items do not indicate that the
corresponding historical prototype tests failed.

### 27.2 Recorded Technical Verification

| Evaluation | Status |
|---|---|
| Firmware Compilation | PASS |
| Firmware Uploading | PASS |
| Serial Monitoring | PASS |
| Ultrasonic Sensor Integration | PASS |
| Water Flow Sensor Integration | PASS |
| Calibration Parameter Integration | PASS |
| Wi-Fi Connectivity | PASS |
| Network Time Synchronization | PASS |
| Normal TLS Communication | PASS |
| Firebase Authentication | PASS |
| Database Transmission | PASS |
| Dashboard Synchronization | PASS |
| Low Water Level Warning | PASS |
| Remote Dashboard Access | PASS |
| Independent USB Power Operation | PASS |
| Device Disconnection and Recovery | PASS |
| Complete Electrical Signal Verification | PARTIALLY VERIFIED |
| Database Access Control Implementation | PARTIALLY VERIFIED |
| Complete Local HTTP Server Functionality | PARTIALLY VERIFIED |
| Complete Alert Functionality | PARTIALLY VERIFIED |
| Exact Communication Timing | NOT VERIFIED |
| Complete Invalid Measurement Handling | NOT VERIFIED |
| Long-Duration Device Reliability | NOT VERIFIED |
| Comprehensive Security Testing | NOT VERIFIED |
| Complete Backup and Recovery Testing | NOT VERIFIED |

### 27.3 Verification Status Distribution

| Verification Status | Number of Listed Evaluations |
|---|---:|
| Total Listed Evaluations | 25 |
| PASS | 16 |
| PARTIALLY VERIFIED | 4 |
| NOT VERIFIED | 5 |
| Recorded Final FAIL | 0 |

These entries summarize existing implementation
and testing records.

They do not represent 25 additional independent
experiments.

Overall Technical Verification:

PARTIALLY VERIFIED

---

## 28. Recorded Measurement Performance

| Evaluation | Recorded Result |
|---|---:|
| Ultrasonic Distance Comparison Trials | 6 |
| Mean Distance Measurement Agreement | 95.26% |
| Distance Trials Within Calibrated Range | 5 |
| Within-Range Measurement Agreement | 97.40% |
| Water Flow Calibration Trials | 3 |
| Average Pulses per Liter | 463 |
| Updated Calibration Factor | 7.7167 |
| Post-Calibration Volume Comparison Trials | 5 |
| Total Reference Water Volume | 3.000 L |
| Total Measured Water Volume | 2.724 L |
| Mean Volume Measurement Agreement | 90.86% |
| Volume Mean Absolute Percentage Error | 9.14% |
| Aggregate Volume Error | 9.20% |

The measurement results describe separate
sensor comparison procedures.

They do not establish certified measurement
accuracy or an overall system accuracy rating.

Independent water level percentage accuracy
and independent flow rate accuracy remain
unverified.

---

## 29. Technical Limitations

### 29.1 Hardware Limitations

- Supports one water level monitoring point.
- Supports one water flow monitoring point.
- Requires continuous electrical power.
- Does not include battery backup.
- Uses temporary breadboard-based connections.
- Complete electrical characteristics remain unverified.
- Environmental durability was not formally established.

### 29.2 Communication Limitations

- Requires compatible Wi-Fi and internet connectivity.
- Depends on Firebase service availability.
- Exact communication latency was not measured.
- Packet-loss rate was not established.
- Exact recovery duration was not measured.
- Long-duration communication reliability remains unverified.

### 29.3 Data Management Limitations

- Maintains the latest available monitoring record.
- Does not provide permanent historical storage.
- Does not provide permanent offline buffering.
- Does not automatically replay missed readings.
- Accumulated water volume resets after restart.

### 29.4 Security Limitations

- Comprehensive authorization testing remains incomplete.
- Negative TLS certificate testing remains unverified.
- Local HTTP endpoints lack authentication and HTTPS.
- Firebase API key configuration requires continued review.

### 29.5 Operational Limitations

The current system does not provide:

- Automatic water pump control.
- Automatic irrigation valve control.
- Automatic irrigation scheduling.
- Multiple farm monitoring.
- Permanent agricultural field deployment.

The prototype is intended for controlled
testing and academic demonstration.

---

## 30. Technical Support and Issue Reporting

Technical personnel should document the
following information when reporting issues:

| Information | Description |
|---|---|
| Issue Identifier | Unique reference for the issue |
| Date Observed | Date of occurrence |
| Affected Component | Hardware, firmware, network, database, or application |
| Issue Description | Observed problem |
| Operating Conditions | Relevant system configuration |
| Expected Behavior | Intended system operation |
| Actual Behavior | Recorded system operation |
| Supporting Evidence | Available screenshots or sanitized logs |
| Corrective Action | Applied or proposed solution |
| Verification Result | Result after correction |
| Issue Status | Open, resolved, or requiring further verification |

Sensitive information must be removed from
shared screenshots, logs, and issue records.

---

## 31. Related Documentation

### Project Documentation

- [Project Overview](../01-project-documentation/project-overview.md)
- [Project Objectives](../01-project-documentation/project-objectives.md)
- [Scope and Limitations](../01-project-documentation/scope-and-limitations.md)

### System Architecture

- [System Architecture](../02-system-architecture/system-architecture.md)
- [Data Flow Diagram](../02-system-architecture/data-flow-diagram.md)
- [Hardware Wiring Diagram](../02-system-architecture/hardware-wiring-diagram.md)
- [System Process Flowchart](../02-system-architecture/system-process-flowchart.md)

### Hardware Documentation

- [Hardware Specifications](../03-hardware-documentation/hardware-specifications.md)
- [Bill of Materials](../03-hardware-documentation/bill-of-materials.md)
- [Sensor Documentation](../03-hardware-documentation/sensor-documentation.md)
- [Microcontroller Documentation](../03-hardware-documentation/microcontroller-documentation.md)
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

### User Documentation

- [User Manual](user-manual.md)

### System Repository

https://github.com/josielderosa-mabini/agrimonitor

### Documentation Repository

https://github.com/josielderosa-mabini/agrimonitor-documentation

### Deployed Web Application

https://josielderosa-mabini.github.io/agrimonitor/index.html

---

## 32. Conclusion

This technical manual provides the necessary
technical guidance for configuring, operating,
maintaining, and troubleshooting AgriMonitor.

The system integrates sensor hardware,
ESP32 firmware, wireless communication,
Firebase cloud services, and a web-based
monitoring application.

The documented implementation demonstrates
functional sensor processing, authenticated
cloud communication, remote monitoring,
and independent USB power operation.

The technical verification summary contains
25 grouped evaluation entries.

Sixteen evaluations were classified as PASS,
four as PARTIALLY VERIFIED, and five as
NOT VERIFIED.

Overall Technical Verification:

PARTIALLY VERIFIED

These classifications summarize existing
development and testing records rather than
additional independent experiments.

Technical personnel should maintain accurate
configuration records, protect sensitive
information, conduct appropriate testing,
and document system modifications.

Further electrical verification, comprehensive
security testing, long-duration reliability
evaluation, and agricultural field validation
are recommended before permanent deployment.
