# Security Implementation Documentation

## AgriMonitor

**Project Title:** Development of an IoT-Based
Irrigation Water Level and Flow Monitoring System
with Web-Based Alerts for Small-Scale Farms

---

## 1. Introduction

Security is an important component of the
AgriMonitor IoT-based irrigation monitoring system.

The system communicates through wireless networks,
cloud services, and a web-based application.

Security mechanisms are implemented to protect
monitoring information, restrict unauthorized
database modifications, and support secure
communication between system components.

This document describes the implemented security
configuration, identified limitations, and
recommended security improvements.

---

## 2. Security Objectives

The security implementation aims to:

- Protect monitoring information.
- Prevent unauthorized database modifications.
- Establish authenticated device communication.
- Support authorized access to monitoring data.
- Protect private authentication credentials.
- Secure cloud-based data transmission.
- Reduce the risk of credential exposure.
- Maintain responsible source code management.
- Identify security limitations and potential risks.

---

## 3. Security Technology Overview

| Security Technology | Purpose |
|---|---|
| Firebase Authentication | Device and user identity verification |
| Firebase Security Rules | Database access control |
| HTTPS | Secure internet communication |
| TLS | Communication encryption and certificate verification |
| WiFiClientSecure | Secure ESP32 network communication |
| Trusted Root Certificates | Cloud server identity verification |
| WiFiManager | Wireless network configuration |
| GitHub Secret Scanning | Detection of potentially exposed credentials |
| Git Ignore Configuration | Exclusion of designated sensitive files |
| Credential Placeholders | Protection of private configuration values |

---

## 4. Security Architecture

```mermaid
flowchart TD
    A[ESP32 Monitoring Device]
    B[Dedicated Device Account]
    C[Secure HTTPS and TLS Connection]
    D[Firebase Authentication]
    E[Firebase Security Rules]
    F[Firebase Realtime Database]
    G[AgriMonitor Web Application]
    H[Authenticated User]
    I[Unauthorized Request]
    J[Access Denied]

    B --> A
    A --> C
    C --> D
    D --> E
    E --> F

    H --> G
    G --> D
    F --> G

    I --> E
    E -->|Unauthorized Operation| J

    classDef device fill:#166534,color:#ffffff,stroke:#14532d
    classDef security fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef database fill:#fef3c7,color:#78350e,stroke:#d97706
    classDef application fill:#dcfce7,color:#14532d,stroke:#16a34a
    classDef denied fill:#fee2e2,color:#991b1b,stroke:#dc2626

    class A device
    class B,C,D,E security
    class F database
    class G,H application
    class I,J denied
```

The diagram illustrates the logical security
relationships between the monitoring device,
cloud services, and application users.

---

## 5. Firebase Authentication

Firebase Authentication provides identity
verification for devices and application users.

### 5.1 Device Authentication

The ESP32 uses a dedicated Firebase account
to authenticate before transmitting monitoring
information to the database.

The firmware uses the FirebaseClient library
to establish authenticated communication.

The shared firmware contains sanitized
configuration values:

```cpp
#define API_KEY "YOUR_FIREBASE_API_KEY"
#define USER_EMAIL "YOUR_EMAIL"
#define USER_PASSWORD "YOUR_PASSWORD"
```

The authentication configuration uses:

```cpp
UserAuth user_auth(
  API_KEY,
  USER_EMAIL,
  USER_PASSWORD,
  3000
);
```

The actual device account credentials must
be configured privately before deployment.

### 5.2 User Authentication

The web application includes authentication-related
interfaces supported by Firebase Authentication.

Authenticated users are permitted to retrieve
monitoring information according to the
configured database security rules.

The availability of a public website URL
does not automatically grant unrestricted
database access.

### 5.3 Authentication Separation

The ESP32 device account and ordinary
application user accounts have different
responsibilities.

| Account Type | Responsibility |
|---|---|
| Device Account | Transmit and update monitoring information |
| Authenticated Application User | Retrieve monitoring information |
| Unauthenticated User | No access to protected database records |
| Project Administrator | Manage Firebase and project configurations |

Project administrator permissions are managed
separately through Firebase and Google Cloud.

The dedicated device account password must
not be shared with ordinary application users.

---

## 6. Firebase Database Security Rules

Firebase Realtime Database security rules
control access to monitoring information.

The following sanitized rules represent
the current database access configuration:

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

The actual device authentication UID is
replaced with a placeholder in the shared
repository.

The sanitized rules must not be deployed
directly without configuring the correct
authorized device UID.

### 6.1 Default Access Restrictions

The root-level configuration denies
unrestricted database reading and writing.

```json
".read": false,
".write": false
```

Access is granted only through the
permissions defined for specific nodes.

### 6.2 Authenticated Read Access

The following rule requires an authenticated
Firebase session before reading the
specified monitoring node:

```json
".read": "auth != null"
```

This prevents unauthenticated database
read requests from accessing protected
monitoring information.

### 6.3 Restricted Write Access

The sensorData node restricts writing
to the designated device account.

```json
".write": "auth != null && auth.uid === 'YOUR_DEVICE_AUTH_UID'"
```

This configuration requires authentication
and a matching device account UID.

Ordinary authenticated application users
are not permitted to modify sensorData
through these database rules.

### 6.4 Database Access Summary

| Database Node | Read Access | Write Access |
|---|---|---|
| Root | Denied by default | Denied by default |
| /waterLevel | Authenticated users | Denied |
| /sensorData | Authenticated users | Authorized device account |

The current database rules do not
distinguish between different authenticated
viewer roles.

---

## 7. Authorization and Access Control

Authentication determines the identity
of a connected account.

Authorization determines which database
operations the account is permitted
to perform.

AgriMonitor uses Firebase Authentication
and database security rules together
to manage access to monitoring data.

| Operation | Device Account | Other Authenticated User | Unauthenticated User |
|---|---|---|---|
| Read sensorData | Allowed | Allowed | Denied |
| Write sensorData | Allowed | Denied | Denied |
| Read root-level waterLevel | Allowed | Allowed | Denied |
| Write root-level waterLevel | Denied | Denied | Denied |
| Read entire database root | Denied | Denied | Denied |

The table describes the expected permissions
based on the configured Firebase database
security rules.

Successful authenticated device uploads
were demonstrated during system testing.

However, complete unauthorized access
and negative permission testing were
not independently documented.

Overall access control verification status:
PARTIALLY VERIFIED.

Additional testing is required to verify
all configured access restrictions.

---

## 8. Secure Communication

### 8.1 HTTPS Communication

The ESP32 communicates with Firebase
through secure HTTPS connections.

HTTPS helps protect monitoring information
and authentication data during transmission.

The hosted AgriMonitor web application
is also accessible through HTTPS.

Application URL:

https://josielderosa-mabini.github.io/agrimonitor/index.html

### 8.2 TLS Implementation

The firmware uses the WiFiClientSecure
library to support secure communication.

```cpp
#include <WiFiClientSecure.h>

WiFiClientSecure ssl_client;
```

TLS provides encryption and supports
verification of the remote server's identity.

### 8.3 Certificate Verification

The firmware configures trusted root
certificates using:

```cpp
ssl_client.setCACert(ROOT_CA);
```

The certificate bundle includes:

- Google Trust Services Root R1
- Google Trust Services Root R2
- Google Trust Services Root R3
- Google Trust Services Root R4

These certificates support verification
of Firebase server certificates.

Public root certificates are not private
authentication credentials and may be
included in the firmware source code.

---

## 9. Network Time Synchronization

Correct system time is important for
TLS certificate verification.

The ESP32 uses network time synchronization
before establishing secure Firebase communication.

The configured NTP servers are:

- time.google.com
- pool.ntp.org

The firmware allows approximately 60 seconds
to obtain valid system time.

If valid system time cannot be obtained
within the configured period, the ESP32
restarts.

The NTP synchronization mechanism supports
certificate verification but does not
independently guarantee network security.

---

## 10. Wireless Network Security

The ESP32 uses WiFiManager to configure
wireless network connectivity.

| Configuration | Description |
|---|---|
| Wi-Fi Frequency | 2.4 GHz |
| Operating Mode | Station Mode |
| Configuration Access Point | AgriMonitor-Setup |
| Access Point Password | Privately configured |
| Automatic Reconnection | Enabled |
| Connection Timeout | 20 seconds |
| Configuration Portal Timeout | 180 seconds |

The configuration access point allows
the user to provide wireless network
credentials when required.

The actual access point password is
excluded from the shared firmware.

```cpp
const char* setupAPName = "AgriMonitor-Setup";
const char* setupAPPassword = "YOUR_AP_PASSWORD";
```

Recommended wireless security practices include:

- Use password-protected wireless networks.
- Use WPA2 or another compatible secure
  wireless configuration.
- Avoid untrusted public wireless networks.
- Protect the configuration access point password.
- Do not publish wireless network credentials.
- Review connected devices when necessary.

---

## 11. Local HTTP Server Security

The ESP32 includes a local HTTP server
operating on port 80.

| Endpoint | Purpose |
|---|---|
| / | Device availability verification |
| /data | Current sensor information in JSON format |

The local server supports monitoring
and technical troubleshooting.

However, the current local endpoints:

- Do not implement user authentication.
- Do not use HTTPS encryption.
- Permit cross-origin requests through
  the configured CORS response.
- May be accessible to devices that
  can reach the ESP32 over the network.

The local endpoints must only be used
within a trusted network.

Port forwarding or direct public internet
exposure of the local HTTP server is
not recommended.

The local HTTP server does not provide
the same security protections as the
Firebase cloud communication architecture.

---

## 12. Credential Protection

Sensitive configuration values must
not be included in publicly accessible
source code or documentation.

| Configuration Information | Handling Requirement |
|---|---|
| Firebase Device Account Password | Keep private |
| Device Account Email | Keep private where practical |
| Wireless Network Password | Keep private |
| Configuration Access Point Password | Keep private |
| Service Account Private Key | Never publish |
| Firebase Authentication Tokens | Never publish |
| GitHub Personal Access Token | Never publish |
| Firebase Web API Key | Client configuration; review restrictions |
| Firebase Database URL | Public configuration identifier |
| Firebase Project ID | Public configuration identifier |
| Trusted Root Certificates | Public certificate information |

The public firmware uses placeholders
for private configuration credentials.

Actual credentials must be configured
locally before firmware deployment.

---

## 13. GitHub Repository Security

The AgriMonitor project maintains two
separate GitHub repositories:

### 13.1 System Repository

https://github.com/josielderosa-mabini/agrimonitor

The System Repository contains the
application source code, embedded firmware,
database configuration, hardware documentation,
and installation instructions.

### 13.2 Documentation Repository

https://github.com/josielderosa-mabini/agrimonitor-documentation

The Documentation Repository contains
project documentation, technical information,
testing records, manuals, and project
management documentation.

### 13.3 Repository Security Practices

The following practices are applied
or recommended:

- Separate system and documentation materials.
- Remove private credentials from shared firmware.
- Use placeholders for sensitive configuration.
- Maintain meaningful commit histories.
- Review files before committing changes.
- Restrict repository modification permissions.
- Provide appropriate instructor access.
- Avoid uploading private user information.
- Review repository security alerts.
- Protect GitHub account credentials.

---

## 14. Git Ignore Configuration

The System Repository includes a
.gitignore file to exclude designated
local configuration files and development
artifacts from version control.

Examples of files that should be excluded:

```gitignore
secrets.h
arduino_secrets.h
config.h
.env
.env.local
serviceAccountKey.json
```

These entries illustrate the types of
sensitive files that should not be
committed to a public repository.

A .gitignore file does not automatically
remove previously committed files.

It also does not protect credentials
written directly inside tracked
source code files.

Previously exposed private credentials
must be reviewed and rotated or revoked
when necessary.

---

## 15. Firebase Web API Key Management

The AgriMonitor web application uses
Firebase client-side configuration
through firebase.js.

Firebase Web API keys identify the
Firebase project and support requests
to Firebase services.

A Firebase Web API key is not equivalent
to a private device account password
or service account private key.

The API key alone does not grant
authorization to protected database
records.

Database access remains dependent on
Firebase Authentication and the
configured database security rules.

However, API key restrictions and
enabled services must still be reviewed
to reduce the risk of unauthorized
service usage.

---

## 16. GitHub Secret Scanning Review

During repository security review,
GitHub Secret Scanning identified
a Google API key in firebase.js.

### 16.1 Identified Security Alert

| Information | Recorded Observation |
|---|---|
| Detection Type | Google API Key |
| Affected File | firebase.js |
| Detection Mechanism | GitHub Secret Scanning |
| Alert Status | Open at the time of review |
| Configuration Type | Firebase Browser API Key |
| Application Restrictions | None at the time of review |
| API Restrictions | 25 permitted APIs at the time of review |
| Additional Review | Required |

### 16.2 Security Assessment

The detected API key is associated
with Firebase client configuration.

The same API key is also used by
the ESP32 firmware for Firebase
authentication-related communication.

Although Firebase client API keys
are generally intended to be included
in client configuration, the current
key restrictions require further review.

The alert has not been classified
as a confirmed security breach.

No confirmed unauthorized database
access or API key misuse has been
established through the available
review evidence.

### 16.3 Current Action

The following actions were identified
during the security review:

- Reviewed the GitHub security alert.
- Identified the associated Firebase
  Browser API Key.
- Reviewed the existing Google Cloud
  API restrictions.
- Confirmed that the web application
  and ESP32 use the same API key.
- Retained the existing operational
  configuration.
- Left the security alert open for
  further review.

The API key was not revoked or
modified during this review.

### 16.4 Recommended Follow-Up

Future security review should include:

- Reviewing the APIs required by
  the web application.
- Reviewing the APIs required by
  the ESP32 firmware.
- Removing unnecessary API permissions
  after compatibility testing.
- Evaluating separate API keys for
  the web application and ESP32.
- Monitoring unexpected API usage.
- Verifying database access permissions.
- Documenting the final security
  alert resolution.

API key restrictions must not be
changed without considering their
effect on both the web application
and ESP32 firmware.

---

## 17. Monitoring Data Integrity

Data integrity refers to maintaining
the consistency and correctness of
monitoring information.

AgriMonitor supports data integrity
through:

- Sensor measurement processing.
- Configured calibration parameters.
- Ultrasonic measurement validation.
- Restricted database write access.
- Structured JSON data transmission.
- Firebase server-generated timestamps.
- Secure cloud communication.

The ESP32 processes the sensor
measurements before uploading them
to Firebase.

The current database rules restrict
unauthorized modifications but do not
independently validate every field
type or numerical range.

Additional database validation rules
are recommended for future improvements.

---

## 18. Invalid Data and Data Freshness

The firmware identifies invalid
ultrasonic measurements.

Invalid distance and water level
measurements are represented as
null in the transmitted payload.

Firebase may remove fields assigned
null values.

The web application should distinguish
between unavailable measurements
and valid zero-value readings.

The lastUpdated field provides
information about the latest
successful database update.

When communication becomes unavailable,
the database may retain previously
transmitted monitoring information.

Users must consider the latest
update timestamp when determining
whether the displayed information
is current.

---

## 19. Physical Security and Hardware Protection

Physical protection is necessary
to reduce the risk of damage,
unauthorized modification, and
unexpected device interruption.

Recommended physical protection
measures include:

- Protect the ESP32 from water exposure.
- Protect the breadboard and wiring
  from moisture.
- Secure jumper wire connections.
- Use an appropriate USB power adapter.
- Maintain proper voltage compatibility.
- Protect the ultrasonic sensor
  from direct water exposure.
- Secure hose and fitting connections.
- Restrict unauthorized physical
  access to the device.
- Use a suitable protective enclosure
  for future field deployment.

The current prototype is intended
for controlled demonstration and
testing conditions.

Weatherproof and tamper-resistant
operation has not been independently
validated.

---

## 20. Security Risk Assessment

The following qualitative assessment
identifies potential security risks
associated with the current prototype.

| Potential Risk | Possible Impact | Existing or Recommended Mitigation |
|---|---|---|
| Unauthorized database access | Exposure of monitoring information | Firebase Authentication and security rules |
| Unauthorized database modification | Incorrect monitoring readings | Restrict writes to the device account |
| Device credential exposure | Unauthorized device account access | Private configuration and placeholders |
| API key misuse | Unexpected API requests or service usage | Review API restrictions and monitor usage |
| Untrusted wireless network | Communication security risks | Trusted Wi-Fi and TLS communication |
| Invalid sensor information | Misleading monitoring output | Sensor validation and calibration |
| Outdated monitoring information | Incorrect interpretation of current conditions | Review lastUpdated timestamp |
| Local endpoint exposure | Unauthorized local monitoring access | Trusted local network and no public exposure |
| Physical device interference | Interrupted or incorrect monitoring | Secure hardware placement |
| Power interruption | Monitoring service interruption | Stable power supply |
| Unauthorized repository modification | Source code or documentation changes | Restricted repository permissions |
| Firebase service interruption | Temporary loss of cloud monitoring | Connection recovery and future offline buffering |

The table identifies potential risks
rather than confirmed security incidents.

No quantitative security risk score
has been assigned because a formal
security assessment has not yet
been completed.

---

## 21. Security Testing and Verification Results

| Test ID | Security Test | Recorded Result | Status |
|---|---|---|---|
| SEC-01 | Valid device authentication | ESP32 successfully authenticated with Firebase | PASS |
| SEC-02 | Invalid device credentials | Negative authentication testing not documented | NOT VERIFIED |
| SEC-03 | Authenticated database read | Authenticated dashboard monitoring reported | PARTIALLY VERIFIED |
| SEC-04 | Unauthenticated database read | Access restrictions configured; negative testing unavailable | NOT VERIFIED |
| SEC-05 | Authorized sensorData write | Successful device uploads recorded | PASS |
| SEC-06 | Unauthorized sensorData write | Write restrictions configured; negative testing unavailable | NOT VERIFIED |
| SEC-07 | Root-level database access | Root restrictions configured; independent testing unavailable | NOT VERIFIED |
| SEC-08 | Root-level waterLevel write | Write restriction configured; independent testing unavailable | NOT VERIFIED |
| SEC-09 | TLS certificate verification | Normal secure connection demonstrated; negative certificate testing unavailable | PARTIALLY VERIFIED |
| SEC-10 | Firmware credential review | Private credentials replaced with placeholders in shared firmware | PASS |
| SEC-11 | GitHub repository review | Secret scanning alert identified; comprehensive review incomplete | PARTIALLY VERIFIED |
| SEC-12 | Firebase API key review | Existing restrictions reviewed; further assessment required | PARTIALLY VERIFIED |
| SEC-13 | Local HTTP exposure review | Public exposure independently unverified | NOT VERIFIED |
| SEC-14 | Data freshness verification | Firebase timestamp and connection status available; complete timing verification unavailable | PARTIALLY VERIFIED |
| SEC-15 | Invalid sensor measurement handling | Firmware handling implemented; complete end-to-end verification unavailable | NOT VERIFIED |

### 21.1 Security Testing Status Summary

| Status | Number of Test Cases |
|---|---:|
| Total Listed Security Test Cases | 15 |
| PASS | 3 |
| PARTIALLY VERIFIED | 5 |
| NOT VERIFIED | 7 |
| Recorded Final FAIL | 0 |

The available results demonstrate
normal authenticated device operation,
successful database uploads, and
credential sanitization in the
shared firmware.

However, comprehensive security
verification remains incomplete.

The absence of recorded failures
does not establish that the system
is free from security vulnerabilities.

The classifications must not be
interpreted as an overall security
effectiveness percentage.

Additional security testing should
be conducted only on authorized
project resources and controlled
test environments.

---

## 22. Security Incident Response

If a potential security incident
is identified, the following response
procedure is recommended:

1. Identify the affected component.
2. Record the observed issue.
3. Determine whether private credentials
   or monitoring information are affected.
4. Review relevant authentication and
   database configurations.
5. Preserve available supporting evidence.
6. Restrict affected access when necessary.
7. Rotate or revoke compromised private
   credentials when appropriate.
8. Review affected repository files
   and commit history.
9. Correct the identified configuration
   or implementation issue.
10. Verify normal system operation.
11. Document the issue and resolution.

Potential incidents must be evaluated
before being classified as confirmed
security breaches.

Changes to operational Firebase
configuration should be tested carefully
to avoid unnecessary monitoring interruption.

---

## 23. Security Maintenance

The following maintenance activities
are recommended:

- Review Firebase Authentication accounts.
- Review database security rules.
- Verify the authorized device account.
- Review Firebase API key restrictions.
- Monitor unexpected database and API usage.
- Review GitHub security alerts.
- Review repository access permissions.
- Protect administrator account credentials.
- Review software dependencies.
- Maintain trusted certificate configurations.
- Remove unnecessary access permissions.
- Document security configuration changes.
- Maintain backups of working source code.
- Verify system functionality after updates.

Multi-factor authentication is recommended
for project administrator accounts
where supported.

---

## 24. Security Implementation and Verification Status

| Security Measure | Implementation Status | Verification Status |
|---|---|---|
| Firebase device authentication | Implemented | PASS |
| Web application authentication | Implemented | PARTIALLY VERIFIED |
| Restricted database write permissions | Configured | PARTIALLY VERIFIED |
| Authenticated database read permissions | Configured | PARTIALLY VERIFIED |
| HTTPS/TLS communication | Implemented | PARTIALLY VERIFIED |
| Trusted root certificate configuration | Implemented | PARTIALLY VERIFIED |
| Network time synchronization | Implemented | PASS |
| Sanitized shared firmware credentials | Implemented | PASS |
| Git ignore configuration | Implemented | PARTIALLY VERIFIED |
| GitHub Secret Scanning | Enabled at the time of review | PARTIALLY VERIFIED |
| Firebase API key restrictions | Configured; further review required | PARTIALLY VERIFIED |
| GitHub API key security alert | Open at the time of review | PENDING |
| Database field validation rules | Not implemented | NOT APPLICABLE |
| Separate viewer roles | Not implemented | NOT APPLICABLE |
| Local HTTP authentication | Not implemented | NOT APPLICABLE |
| Local HTTP encryption | Not implemented | NOT APPLICABLE |
| Separate web and device API keys | Not implemented | NOT APPLICABLE |
| Formal penetration testing | Not conducted or documented | NOT VERIFIED |
| Comprehensive security audit | Incomplete | PARTIALLY VERIFIED |

Implementation status describes the
available security configuration
and development records.

Verification status describes the
extent to which each security
mechanism has been evaluated.

Features classified as NOT APPLICABLE
are not implemented in the current
prototype and therefore cannot be
functionally tested.

Their absence remains a documented
security limitation where relevant.

The security measures listed in this
section must not be counted as
additional independent test cases.

---

## 25. Security Limitations

The current AgriMonitor prototype
has the following security limitations:

- All authenticated accounts can read
  the permitted monitoring nodes.

- Separate viewer roles are not implemented.

- Database rules do not independently
  validate every monitoring field.

- Complete unauthorized database access
  and negative permission testing were
  not independently documented.

- The local HTTP endpoints do not
  implement authentication or encryption.

- Public exposure of local HTTP endpoints
  was not independently verified.

- The web application and ESP32 use
  the same Firebase API key.

- Further API restriction review is required.

- The identified GitHub security alert
  remained open at the time of review.

- Negative TLS certificate testing
  was not formally documented.

- Complete repository history and
  credential exposure verification
  remain incomplete.

- The prototype does not include
  tamper-resistant hardware protection.

- Formal penetration testing has not
  been documented.

- Comprehensive security evaluation
  remains incomplete.

The current security configuration
provides basic access control and
secure cloud communication for
prototype development.

Overall security verification status:
PARTIALLY VERIFIED.

Successful normal system operation
does not guarantee protection against
all unauthorized access attempts
or potential security vulnerabilities.

---

## 26. Future Security Improvements

Possible future improvements include:

- Separate Firebase API keys for
  the web application and ESP32.
- More restrictive API permissions.
- Role-based database access control.
- Database field validation rules.
- Improved device credential storage.
- Authenticated local monitoring endpoints.
- Encrypted local communication.
- Improved security event logging.
- Automated dependency monitoring.
- Improved device identity management.
- Physical tamper protection.
- Formal vulnerability assessment.
- Authorized security testing.
- Periodic security configuration reviews.

These improvements are proposed
enhancements and are not claimed
as completed security features.

---

## 27. Related Documentation

- [Firmware Implementation](firmware-implementation.md)
- [Web Application Implementation](web-application-implementation.md)
- [Database Implementation](database-implementation.md)
- [Communication and Connectivity](communication-and-connectivity.md)
- [System Integration](system-integration.md)
- [System Architecture](../02-system-architecture/system-architecture.md)
- [Database Security Rules](https://github.com/josielderosa-mabini/agrimonitor/blob/main/database/database.rules.json)
- [AgriMonitor System Repository](https://github.com/josielderosa-mabini/agrimonitor)
- [AgriMonitor Documentation Repository](https://github.com/josielderosa-mabini/agrimonitor-documentation)
- [System Testing Plan](../05-testing-and-evaluation/system-testing-plan.md)
- [Hardware Testing Results](../05-testing-and-evaluation/hardware-testing-results.md)
- [Software Testing Results](../05-testing-and-evaluation/software-testing-results.md)
- [Integration Testing Results](../05-testing-and-evaluation/integration-testing-results.md)
- [Connectivity and Reliability Testing](../05-testing-and-evaluation/connectivity-and-reliability-testing.md)


---

## 28. Technical References

- [Firebase Authentication Documentation](https://firebase.google.com/docs/auth)
- [Firebase Realtime Database Security](https://firebase.google.com/docs/database/security)
- [Firebase API Key Documentation](https://firebase.google.com/docs/projects/api-keys)
- [GitHub Secret Scanning Documentation](https://docs.github.com/en/code-security/secret-scanning)
- [Arduino ESP32 Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)

---

## 29. Conclusion

The AgriMonitor security implementation
integrates Firebase Authentication,
database access control, secure cloud
communication, certificate verification,
and responsible credential management.

These mechanisms help protect monitoring
information and restrict unauthorized
database modifications.

The project also maintains separate
system and documentation repositories
to support organized and responsible
development practices.

Although basic security mechanisms
are implemented, further API key review,
database validation, access control
improvements, and formal security
testing are recommended.

Continuous security review is necessary
to maintain the reliability and protection
of the AgriMonitor IoT-based irrigation
monitoring system.
