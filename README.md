
# Project 36 – SIEM Dashboard Setup

## Project Overview

This project demonstrates the setup of a Security Information and Event Management (SIEM) solution using **Splunk Enterprise**.

The objective is to ingest and analyze Linux SSH authentication logs, identify failed login attempts, monitor authentication activity, visualize security events through a dashboard, and configure an alert to detect repeated failed login attempts.

## Tools and Technologies

- Splunk Enterprise 10.9.0.3
- Ubuntu 24.04.5 LTS (WSL2)
- Linux SSH Authentication Logs
- Search Processing Language (SPL)
- Windows 11

## Project Objectives

- Ingest Linux authentication logs into Splunk.
- Search and analyze authentication events.
- Identify failed login attempts and their source IP addresses.
- Monitor successful and failed login activity.
- Create a security monitoring dashboard.
- Configure and test an alert for repeated failed login attempts.

## Implementation

### 1. Log Ingestion

Imported simulated Linux SSH authentication log files into Splunk Enterprise.

**Ingestion configuration:**

- Index: `main`
- Sourcetype: `linux_secure`
- Host: `ubuntu-lab`

The log files were ingested and verified using Splunk Search & Reporting.

### 2. Authentication Log Analysis

Used Splunk Search Processing Language (SPL) to analyze authentication events.

The analysis included:

- Retrieving authentication events.
- Identifying failed login attempts by source IP address.
- Identifying usernames associated with failed login attempts.
- Summarizing successful and failed login activity.
- Monitoring authentication activity trends over time.

The SPL queries are available in the `SPL_Queries` folder.

### 3. SIEM Dashboard Development

Created a **Security Monitoring Dashboard** in Splunk Enterprise with four visualization panels:

1. Failed Login Attempts by Source IP
2. Authentication Activity Trends
3. Login Activity Summary
4. Top Failed Login Users

The dashboard provides a consolidated view of authentication activity and failed login patterns.

### 4. Real-Time Alert Configuration

Configured a real-time Splunk alert named **Multiple Failed Login Attempts**.

**Alert configuration:**

- Alert name: Multiple Failed Login Attempts
- Detection condition: Three or more failed login attempts from a source IP.
- Alert type: Real-time
- Trigger condition: Number of results greater than zero within one minute.
- Severity: Medium
- Trigger action: Add to Triggered Alerts

Tested the alert using simulated authentication events and verified the trigger history and alert results in Splunk.

## Repository Structure

```text
Project-36-SIEM-Dashboard/
│
├── README.md
│
├── Project_Report.md
│
├── Sample_Logs/
│   └── auth_events.log
│
├── SPL_Queries/
│   └── siem_queries.spl
│
└── Screenshots/
    ├── 01_Log_Ingestion.png
    ├── 02_Failed_Login_Analysis.png
    ├── 03_SIEM_Dashboard.png
    ├── 04_Alert_Configuration.png
    ├── 05_Alert_Trigger_History.png
    └── 06_Real_Time_Alert_Trigger_Results.png
```

## Screenshots and Evidence

The `Screenshots` folder contains six screenshots documenting the project implementation:

1. Log ingestion into Splunk.
2. Failed login analysis by source IP.
3. Security monitoring dashboard with four panels.
4. Real-time alert configuration.
5. Alert trigger history.
6. Verified real-time alert trigger results.

## Key Learnings

Through this project, I gained practical experience in:

- Understanding SIEM concepts and security log monitoring.
- Ingesting and searching Linux authentication logs.
- Writing SPL queries for authentication event analysis.
- Extracting usernames and source IP addresses using regular expressions.
- Identifying repeated failed login attempts.
- Creating security monitoring dashboards.
- Configuring and testing real-time alerts in Splunk.

## Note on Test Data

All authentication events used in this project are simulated lab data created for learning and demonstration purposes. The failed login events represent controlled test scenarios and do not indicate actual attacks or unauthorized access attempts.

## Author

**Theerpula Sai Pravalika**

GitHub: [theerpulapravalika3-oss](https://github.com/theerpulapravalika3-oss)

