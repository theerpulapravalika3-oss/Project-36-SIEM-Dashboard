# Project Report – SIEM Dashboard Setup

## 1. Project Details

**Project:** Project 36 – SIEM Dashboard Setup  
**Tool:** Splunk Enterprise 10.9.0.3  
**Operating Environment:** Ubuntu 24.04 LTS using WSL2  
**Log Source:** Simulated Linux SSH authentication logs

## 2. Introduction

Security Information and Event Management (SIEM) solutions collect, monitor, and analyze security-related events from different sources.

This project demonstrates how Splunk Enterprise can be used to monitor Linux SSH authentication activity and identify repeated failed login attempts.

## 3. Objectives

- Configure Splunk Enterprise for log monitoring.
- Ingest Linux authentication logs.
- Analyze successful and failed authentication events.
- Identify source IP addresses associated with failed login attempts.
- Build a security monitoring dashboard.
- Configure and test an alert for repeated failed login attempts.

## 4. Implementation

### 4.1 Splunk Installation

Installed and started Splunk Enterprise in Ubuntu 24.04 LTS through WSL2. Accessed Splunk Web through the local browser.

### 4.2 Log Ingestion

Imported simulated authentication events into Splunk.

| Configuration | Value |
|---|---|
| Index | main |
| Sourcetype | linux_secure |
| Host | ubuntu-lab |

Configured a monitored input for additional authentication test events.

### 4.3 Log Analysis

Used SPL and regular-expression extraction to identify usernames and source IP addresses from SSH authentication events.

Analyzed:
- Failed login attempts by source IP.
- Top usernames associated with failed attempts.
- Successful versus failed authentication activity.
- Authentication activity trends over time.

### 4.4 Dashboard Creation

Created a Security Monitoring Dashboard with four visualizations:

1. Failed Login Attempts by Source IP
2. Authentication Activity Trends
3. Login Activity Summary
4. Top Failed Login Users

### 4.5 Alert Configuration and Testing

Created a real-time alert named **Multiple Failed Login Attempts**.

The alert detects source IP addresses with three or more failed SSH login attempts.

Configured the alert with Medium severity and the Add to Triggered Alerts action.

Generated additional simulated failed-login events and verified that the alert triggered. The alert results displayed the source IP address and failed-attempt count.

## 5. Results

The project successfully demonstrated:

- Authentication log ingestion into Splunk.
- Extraction and analysis of login-related information.
- Dashboard-based monitoring of authentication activity.
- Detection of repeated failed login attempts.
- Successful triggering and verification of a real-time alert.

## 6. Challenges and Learning

During implementation, I gained practical experience in:

- Configuring monitored log inputs.
- Understanding Splunk indexes and sourcetypes.
- Writing SPL searches and extracting fields with rex.
- Creating dashboard panels.
- Configuring and testing real-time alerts.
- Organizing SIEM project evidence in GitHub.

## 7. Conclusion

This project provided hands-on experience with SIEM monitoring using Splunk Enterprise. It demonstrated how authentication logs can be collected, analyzed, visualized, and monitored through alerting to support basic security monitoring and investigation workflows.

## 8. Disclaimer

All authentication events used in this project are simulated lab data. The results demonstrate a controlled learning exercise and do not represent actual cyberattacks or unauthorized access.

## 9. Project Repository

GitHub: https://github.com/theerpulapravalika3-oss/Project-36-SIEM-Dashboard
