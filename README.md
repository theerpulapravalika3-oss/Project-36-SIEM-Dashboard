# Project 36 – SIEM Dashboard Setup

## Project Overview

This project demonstrates the setup of a Security Information and Event Management (SIEM) solution using **Splunk Enterprise**.

The objective is to collect and analyze Linux SSH authentication logs, identify failed login attempts, monitor authentication activity, and configure an alert for repeated failed login attempts.

## Tools and Technologies

- Splunk Enterprise 10.9.0.3
- Ubuntu 24.04 LTS (WSL2)
- Linux authentication logs
- Search Processing Language (SPL)
- Windows 11

## Project Objectives

- Ingest Linux authentication logs into Splunk.
- Search and analyze authentication events.
- Identify failed login attempts and their source IP addresses.
- Monitor successful and failed login activity.
- Build a security monitoring dashboard.
- Configure an alert for repeated failed login attempts.

## Implementation

### 1. Log Ingestion

Imported simulated Linux SSH authentication logs into Splunk.

- Index: `main`
- Sourcetype: `linux_secure`
- Host: `ubuntu-lab`

### 2. Failed Login Analysis

Extracted usernames and source IP addresses from failed SSH authentication events using SPL and identified repeated login failures.

### 3. SIEM Dashboard

Created a Security Monitoring Dashboard containing four panels:

1. Failed Login Attempts by Source IP
2. Authentication Activity Trends
3. Login Activity Summary
4. Top Failed Login Users

### 4. Alert Configuration

Configured a real-time alert named **Multiple Failed Login Attempts**.

- Condition: Three or more failed login attempts from a source IP.
- Severity: Medium.
- Trigger action: Add to Triggered Alerts.

The alert was tested using simulated authentication events, and its trigger results were verified in Splunk.

## Repository Structure

```text
Project-36-SIEM-Dashboard/
│
├── README.md
│
├── Sample_Logs/
│   └── auth_events.log
│
└── Screenshots/
    ├── 01_Log_Ingestion.png
    ├── 02_Failed_Login_Analysis.png
    ├── 03_SIEM_Dashboard.png
    ├── 04_Alert_Configuration.png
    ├── 05_Alert_Trigger_History.png
    └── 06_Real_Time_Alert_Trigger_Results.png
```

## Screenshots

The `Screenshots` folder contains evidence of:

- Log ingestion into Splunk.
- Failed login analysis.
- Security monitoring dashboard.
- Alert configuration.
- Alert trigger history.
- Real-time alert trigger results.

## Key Learnings

- Understanding SIEM concepts and log monitoring.
- Ingesting and searching Linux authentication logs.
- Writing SPL queries for security event analysis.
- Identifying repeated failed login attempts.
- Creating dashboards for authentication monitoring.
- Configuring and testing real-time alerts.

## Note

All authentication events used in this project are simulated lab data created for learning and demonstration purposes. They do not represent actual attacks or unauthorized access attempts.

## Author

**Theerpula Sai Pravalika**

GitHub: https://github.com/theerpulapravalika3-oss
