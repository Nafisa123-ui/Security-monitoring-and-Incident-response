# Log Analysis

## 1. Log Sources

| Log Source | Description |
|-------------|-------------|
| Windows Security Logs | Authentication, privilege changes |
| Linux auth.log | SSH activity |
| Sysmon Logs | Process monitoring |
| File Integrity Monitoring | Critical file changes |
| Firewall Logs | Network traffic monitoring |


## 2. Log Collection Process

Logs are collected via Wazuh agents installed on endpoints.

✅Flow:

Endpoint → Wazuh Agent → Wazuh Manager → Elasticsearch → Dashboard

## 3. Key Log Fields Extracted

- Timestamp
- Source IP
- Destination IP
- Username
- Event ID
- Process Name
- Rule ID
- Severity Level

## 4. Log Analysis Techniques

### A. Threshold-Based Detection
Example:
- 5 failed login attempts within 120 seconds

### B. Pattern Recognition
Example:
- Unusual login time for admin user

### C. Correlation Analysis
Example:
- Failed login + successful login + privilege escalation

## 5. Sample Queries

✅High Severity Alerts:

rule.level:>=10


‼️Failed Login Attempts:

rule.id:18107


🚨Alerts from Specific Host:

agent.name:"WIN-10"

## 6. Analysis Outcome

- Identified brute-force attempts
- Detected privilege escalation
- Monitored suspicious process execution
