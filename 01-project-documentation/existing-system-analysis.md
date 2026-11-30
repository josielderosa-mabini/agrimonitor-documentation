# AgriMonitor Existing System Analysis

## 1. Approved Project Title

Development of an IoT-Based Irrigation Water Level and
Flow Monitoring System with Web-Based Alerts for
Small-Scale Farms

## 2. Introduction

This document presents an analysis of the existing
manual irrigation monitoring process considered in
the development of AgriMonitor.

The analysis identifies existing functions, monitoring
practices, technological limitations, and areas
requiring improvement.

It serves as a basis for introducing an IoT-based
irrigation monitoring solution.

## 3. Description of the Existing System

The existing process considered in this project
is traditional manual irrigation monitoring.

In this process, farmers or agricultural workers
physically inspect water sources, storage containers,
and irrigation pipes to determine water availability
and flow conditions.

Monitoring activities depend on direct observation
and the availability of the person responsible
for irrigation.

The existing process may not provide continuous
digital measurements or remote access to irrigation
monitoring information.

## 4. Existing System Ownership

Traditional irrigation monitoring is generally
managed by farm owners, small-scale farmers,
and agricultural workers responsible for
irrigation activities.

These individuals are responsible for checking
water availability, identifying irrigation problems,
and performing necessary corrective actions.

No specific farm owner or organization has been
identified in the available project proposal.

## 5. Existing System Functionalities

### 5.1 Manual Water Level Monitoring

Farmers physically inspect water sources or
storage containers to determine the available
water supply.

### 5.2 Manual Water Flow Monitoring

Farmers observe water movement through irrigation
pipes or outlets to determine whether water
is flowing.

### 5.3 Irrigation Condition Assessment

Farmers evaluate irrigation conditions based on
physical observations and practical experience.

### 5.4 Problem Identification

Water shortages, interrupted flow, and other
irrigation concerns are identified through
manual inspection.

### 5.5 Manual Response

When an irrigation problem is identified, the
responsible person performs the necessary
corrective action.

## 6. Current Technologies and Implementation

The traditional monitoring process may involve
the following equipment and methods:

| Equipment or Method | Purpose |
|---|---|
| Water storage container or reservoir | Stores irrigation water |
| Irrigation pipes or hoses | Distributes water |
| Visual inspection | Determines visible water conditions |
| Manual measuring tools | Estimates water level or volume when available |
| Physical observation | Determines whether water is flowing |
| Manual intervention | Addresses identified irrigation problems |

These represent general examples of traditional
irrigation monitoring practices rather than
verified equipment from a specific farm.

## 7. Existing System Workflow

The general manual monitoring process can be
represented as follows:

    Start
      |
      v
    Farmer Inspects Water Source
      |
      v
    Farmer Checks Water Level
      |
      v
    Farmer Inspects Water Flow
      |
      v
    Farmer Evaluates Water Conditions
      |
      v
    Is a Problem Identified?
      |
      +--- Yes ---> Perform Manual Corrective Action
      |
      +--- No ----> Continue Irrigation Monitoring

The process is repeated whenever monitoring
or inspection is required.

## 8. Identified Problems and Limitations

### 8.1 Dependence on Physical Inspection

The existing process requires the responsible
person to visit the irrigation source or
water outlet to determine its condition.

### 8.2 Limited Continuous Monitoring

Changes in water level and water flow may
not be observed immediately when no person
is monitoring the irrigation system.

### 8.3 Limited Numerical Measurements

Visual inspection may not provide precise
water level percentages or numerical flow
rate measurements.

### 8.4 Delayed Problem Identification

Low water levels or interrupted water flow
may remain unnoticed until the next
physical inspection.

### 8.5 Lack of Remote Monitoring

A purely manual monitoring process does not
provide an internet-accessible interface for
viewing irrigation conditions remotely.

### 8.6 Lack of Automated Alerts

Users may not receive automatic notifications
when irrigation water conditions reach
predefined warning levels.

### 8.7 Limited Digital Records

Manual monitoring may not provide organized
digital records of recent water level and
water flow measurements.

### 8.8 Time and Effort Requirements

Repeated physical inspection may require
additional time and effort from farmers
and agricultural workers.

## 9. Areas Requiring Technological Improvement

| Existing Limitation | Required Improvement |
|---|---|
| Manual water level inspection | Sensor-based water level measurement |
| Manual flow observation | Digital water flow measurement |
| Limited numerical information | Calculated water level and flow values |
| Dependence on physical presence | Remote web-based monitoring |
| Delayed problem identification | Updated sensor readings |
| Lack of automated notifications | Threshold-based web alerts |
| Limited digital monitoring records | Recent reading visualization |
| Separate monitoring activities | Centralized monitoring dashboard |

## 10. Existing and Enhanced System Comparison

| Feature | Existing Manual Process | AgriMonitor |
|---|---|---|
| Water Level Monitoring | Physical inspection | HC-SR04 ultrasonic sensor |
| Water Flow Monitoring | Manual observation | YF-S201 water flow sensor |
| Water Level Information | Visual or manual estimate | Calculated percentage |
| Flow Rate Information | Manual observation or measurement | Liters per minute |
| Water Volume Monitoring | Manual measurement when required | Accumulated volume in liters |
| Data Processing | Human observation | ESP32 microcontroller |
| Monitoring Interface | Physical inspection | Web-based dashboard |
| Remote Monitoring | Not available in a purely manual process | Internet-enabled monitoring |
| Data Updates | During manual inspection | Scheduled sensor readings and cloud updates |
| Alerts | Manual problem identification | Web-based warning and critical alerts |
| Data Storage | Manual records when available | Latest readings in Firebase |
| Monitoring History | Manual records when available | Recent reading visualization |
| Corrective Action | Manual intervention | Manual intervention |

## 11. Proposed Direction for Improvement

AgriMonitor introduces sensor-based monitoring
to improve access to irrigation water information.

The proposed enhancement integrates:

- HC-SR04 ultrasonic sensor.
- YF-S201 water flow sensor.
- ESP32 microcontroller.
- Wireless network connectivity.
- Firebase Realtime Database.
- Web-based monitoring dashboard.
- Web-based alert mechanism.

The ESP32 collects and processes sensor readings
every second and uploads the latest available
measurements to Firebase every five seconds
under normal operating conditions.

The web application provides a centralized
interface for viewing irrigation monitoring
information and alerts.

The enhancement focuses on improving monitoring
capabilities rather than replacing the farmer's
responsibility for irrigation management.

## 12. Expected Improvements

The proposed enhancement is expected to provide:

- More accessible irrigation monitoring information.
- Reduced dependence on repeated physical inspection.
- Numerical water level and flow measurements.
- Improved awareness of irrigation conditions.
- Web-based access to monitoring information.
- Automated alerts for configured conditions.
- A centralized monitoring interface.
- Support for informed irrigation decisions.

These are intended improvements and must not be
interpreted as verified agricultural or economic
benefits without supporting evaluation.

## 13. Analysis Limitations

The existing system analysis is based on the
general characteristics of traditional manual
irrigation monitoring described in the original
project proposal.

The actual monitoring practices, frequency of
irrigation problems, and specific requirements
of local farmers require further validation
through interviews or field observations.

No specific water savings, productivity improvements,
or economic benefits are claimed without
supporting evidence.

## 14. Conclusion

Traditional manual irrigation monitoring depends
on physical inspection and human observation.

AgriMonitor introduces an IoT-based approach
that integrates sensors, embedded processing,
wireless communication, cloud services, and
web-based monitoring.

The proposed technological enhancement aims
to improve access to irrigation water information
while maintaining manual control over actual
irrigation operations.

## 15. Reference

This existing system analysis is based on the
original AgriMonitor project proposal for
Academic Year 2026-2027.

The enhanced system comparison reflects the
current AgriMonitor prototype implementation.
