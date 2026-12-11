# Splunk SIEM Lab – Windows Security Monitoring & Investigation

## Project Overview

This project demonstrates hands-on experience building and configuring a Splunk SIEM environment to collect, analyze, and investigate Windows security events.

The lab focuses on authentication monitoring, suspicious login activity, brute-force detection, password spraying, and event correlation using Windows Security Event Logs.

The objective was to develop practical Security Operations Center (SOC) skills through log analysis, security event investigation, and detection of suspicious authentication patterns.

## Lab Environment

| Component | Configuration |
|---|---|
| SIEM Platform | Splunk Enterprise |
| Operating System | Windows Server 2022 |
| Log Source | Windows Security Event Logs |
| Log Collection | Splunk Universal Forwarder |
| Virtualization | VirtualBox |
| Log Ingestion | Windows Event Logs |
| Listening Port | 9997 |
| Splunk Web Interface | Port 8080 |
| Index | 9014 |

## Technologies Used

- Splunk Enterprise
- Splunk Universal Forwarder
- Windows Server 2022
- Windows Security Event Logs
- VirtualBox
- Search Processing Language (SPL)

## Security Monitoring & Investigation Scenarios

### 1. Windows Event Log Ingestion

Configured Windows event collection to forward security logs into Splunk for centralized monitoring and analysis.

**Skills Demonstrated:**
- Log ingestion and collection
- SIEM configuration
- Windows event monitoring
- Centralized security logging

### 2. Successful Authentication Monitoring

Analyzed Windows Security Event ID 4624 to identify successful account logons and establish normal authentication activity.

**Skills Demonstrated:**
- Authentication monitoring
- Windows Event ID analysis
- Security log interpretation

### 3. Failed Authentication Monitoring

Analyzed Windows Security Event ID 4625 to identify unsuccessful authentication attempts and recognize potentially suspicious login activity.

**Skills Demonstrated:**
- Failed login analysis
- Authentication security
- Event investigation

### 4. Brute-Force Detection

Used authentication event data to identify patterns of repeated failed login attempts that could indicate brute-force activity.

**Skills Demonstrated:**
- Suspicious authentication detection
- Security event analysis
- Threat detection

### 5. Password Spray Detection

Investigated authentication activity for patterns consistent with password spraying, focusing on failed login attempts across multiple accounts.

**Skills Demonstrated:**
- Password spray detection
- Authentication pattern analysis
- Account security monitoring

### 6. Authentication Timeline & Event Correlation

Examined authentication activity over time and correlated related security events to better understand suspicious login patterns.

**Skills Demonstrated:**
- Event correlation
- Timeline analysis
- Security investigation
- Incident documentation

## Screenshots & Technical Evidence

The following screenshots document the lab configuration, log ingestion, and security monitoring investigations.

### Splunk Search & Reporting

![Splunk Search and Reporting](screenshots/01-splunk-search-reporting.png)

### Windows Log Ingestion

![Windows Log Ingestion](screenshots/02-windows-log-ingestion.png)

### Successful Logon – Event ID 4624

![Successful Logon Event 4624](screenshots/03-successful-logon-4624.png)

### Failed Logon – Event ID 4625

![Failed Logon Event 4625](screenshots/04-failed-logon-4625.png)

### Brute-Force Detection

![Brute Force Detection](screenshots/05-brute-force-detection.png)

### Password Spray Detection

![Password Spray Detection](screenshots/06-password-spray-detection.png)

### Password Spray Investigation Timeline


![Password Spray Timeline](screenshots/07-password-spray-timeline.png)

### Authentication Event Correlation

![Authentication Correlation](screenshots/08-authentication-correlation.png)

## Skills Demonstrated

- SIEM administration and configuration
- Windows Security Event Log analysis
- Security event monitoring
- Authentication investigation
- Brute-force detection
- Password spray detection
- Event correlation and timeline analysis
- Log collection and ingestion
- Security operations fundamentals

## Project Takeaways

This project provided practical experience working with centralized security monitoring and Windows authentication logs.

It strengthened my understanding of how SOC analysts use SIEM platforms to identify suspicious authentication behavior, investigate security events, and analyze patterns that may indicate malicious activity.
## Detection Engineering & Investigation Findings

This project involved analyzing Windows Security Event Logs in Splunk to identify authentication activity and investigate potentially suspicious behavior.

### Detection Scenarios

**1. Successful Authentication (Event ID 4624)**
- Reviewed successful Windows logon events to establish normal authentication activity.
- Examined account and logon information to understand how users accessed systems.

**2. Failed Authentication (Event ID 4625)**
- Analyzed failed logon events to identify unsuccessful authentication attempts.
- Used event information to investigate potential unauthorized access.

**3. Brute-Force Detection**
- Investigated repeated failed authentication attempts that could indicate password-guessing activity.
- Recognized patterns that
  
## Disclaimer

This project was conducted in a controlled home lab environment for educational and professional development purposes. No unauthorized systems or networks were targeted.
