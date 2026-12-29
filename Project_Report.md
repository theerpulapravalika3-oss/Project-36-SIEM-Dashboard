
# Project Report – SIEM Dashboard Setup

## 1. Project Details

| Item | Description |
|---|---|
| Project | Project 36 – SIEM Dashboard Setup |
| SIEM Tool | Splunk Enterprise 10.9.0.3 |
| Operating Environment | Ubuntu 24.04.5 LTS using WSL2 |
| Host Operating System | Windows 11 |
| Log Source | Simulated Linux SSH Authentication Logs |
| Index | main |
| Sourcetype | linux_secure |

## 2. Introduction

Security Information and Event Management (SIEM) solutions collect, monitor, and analyze security-related events from different sources to support security monitoring and investigation.

This project demonstrates the implementation of a basic SIEM monitoring solution using Splunk Enterprise. Linux SSH authentication logs were ingested and analyzed to identify failed login attempts, monitor authentication activity, visualize security events, and detect repeated failed login attempts through real-time alerting.

## 3. Project Objectives

- Install and configure Splunk Enterprise for security log monitoring.
- Ingest Linux SSH authentication logs into Splunk.
- Search and analyze authentication events using SPL.
- Identify failed login attempts and their associated source IP addresses.
- Monitor successful and failed authentication activity.
- Develop a security monitoring dashboard.
- Configure and test a real-time alert for repeated failed login attempts.

## 4. Implementation

### 4.1 Splunk Installation and Setup

Installed Splunk Enterprise 10.9.0.3 in Ubuntu 24.04.5 LTS running through Windows Subsystem for Linux 2 (WSL2).

Started the Splunk service and accessed Splunk Web through the local browser interface.

### 4.2 Authentication Log Ingestion

Imported simulated Linux SSH authentication events into Splunk Enterprise.

The ingestion configuration was:

| Configuration | Value |
|---|---|
| Index | main |
| Sourcetype | linux_secure |
| Host | ubuntu-lab |

Configured a monitored file input for additional authentication test events to support alert testing.

Verified that the ingested events were searchable through Splunk Search & Reporting.

### 4.3 Authentication Log Analysis

Developed SPL queries to retrieve and analyze authentication events.

Used the `rex` command with regular expressions to extract usernames and source IP addresses from failed SSH authentication events.

The analysis included:

- Retrieving authentication events.
- Identifying failed login attempts by source IP address.
- Identifying usernames associated with failed login attempts.
- Summarizing successful and failed authentication activity.
- Monitoring authentication activity trends over time.

The SPL queries used for the analysis are maintained in the `SPL_Queries` folder of the project repository.

### 4.4 Security Monitoring Dashboard

Created a Splunk dashboard named **Security Monitoring Dashboard** containing four panels:

1. Failed Login Attempts by Source IP
2. Authentication Activity Trends
3. Login Activity Summary
4. Top Failed Login Users

These panels provide a consolidated view of authentication activity and help identify patterns of repeated failed login attempts.

### 4.5 Real-Time Alert Configuration and Testing

Created a real-time Splunk alert named **Multiple Failed Login Attempts**.

The alert was configured to detect source IP addresses associated with three or more failed SSH login attempts.

**Alert configuration:**

| Setting | Configuration |
|---|---|
| Alert Name | Multiple Failed Login Attempts |
| Alert Type | Real-time |
| Detection Threshold | 3 or more failed attempts |
| Trigger Condition | Number of results greater than zero within one minute |
| Severity | Medium |
| Trigger Action | Add to Triggered Alerts |

Generated additional simulated failed-login events to test the alert functionality.

Verified the alert trigger history and inspected the alert results in Splunk. The results displayed the source IP address and the corresponding failed-attempt count.

## 5. Results

The project successfully demonstrated the following:

- Ingestion of simulated Linux SSH authentication logs into Splunk.
- Extraction of usernames and source IP addresses from failed authentication events.
- Analysis of failed login attempts and authentication activity.
- Visualization of authentication events through a four-panel security monitoring dashboard.
- Configuration and testing of a real-time alert for repeated failed login attempts.
- Verification of alert trigger history and detection results.

## 6. Challenges and Learning Outcomes

During the implementation, I gained practical experience in:

- Installing and configuring Splunk Enterprise.
- Understanding Splunk indexes, sourcetypes, and monitored inputs.
- Ingesting and searching Linux authentication logs.
- Writing SPL queries for security event analysis.
- Extracting event fields using regular expressions and the `rex` command.
- Creating dashboard panels for authentication monitoring.
- Configuring and testing real-time alerts.
- Organizing project documentation, SPL queries, sample logs, and screenshots in GitHub.

## 7. Conclusion

This project provided hands-on experience in implementing a basic SIEM monitoring solution using Splunk Enterprise.

It demonstrated how Linux SSH authentication logs can be ingested, analyzed, and visualized to monitor login activity and identify repeated failed authentication attempts.

The project also provided practical exposure to SPL query development, dashboard creation, and real-time alert configuration, strengthening my understanding of basic security monitoring and investigation workflows.

## 8. Disclaimer

All authentication events used in this project are simulated lab data created for educational and demonstration purposes.

The failed login events represent controlled test scenarios and do not indicate actual cyberattacks, unauthorized access attempts, or real security incidents.

## 9. Project Repository

**GitHub Repository:**

https://github.com/theerpulapravalika3-oss/Project-36-SIEM-Dashboard

**Author:** Theerpula Sai Pravalika
