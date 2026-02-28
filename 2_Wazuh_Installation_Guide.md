# Wazuh Installation and Configuration Guide on VMware

---

## Introduction

Wazuh is an open-source Security Information and Event Management (SIEM) and Extended Detection and Response (XDR) platform designed to monitor, detect, and respond to security threats across endpoints, servers, and cloud environments.

In modern IT infrastructures, continuous monitoring and proactive threat detection are essential to prevent breaches, minimize downtime, and ensure compliance. Deploying Wazuh in a virtualized VMware environment enables organizations and security professionals to simulate real-world Security Operations Center (SOC) environments for monitoring, detection, and incident response.

This guide provides a comprehensive, step-by-step walkthrough for installing, configuring, and operating Wazuh on VMware.

---

# Table of Contents

1. [Overview](#overview)  
2. [Prerequisites](#prerequisites)  
3. [Step-by-Step Installation Guide](#step-by-step-installation-guide)  
4. [Configuration Instructions](#configuration-instructions)  
5. [Working and Detection Logic](#working-and-detection-logic)  
6. [Incident Scenarios and Response Steps](#incident-scenarios-and-response-steps)  
7. [Future Improvement Scope](#future-improvement-scope)  
8. [Conclusion](#conclusion)  
9. [References](#references)  

---

# Overview

## What is Wazuh?

Wazuh is an open-source security platform that provides:

- Log data collection and analysis
- Intrusion detection (HIDS)
- File integrity monitoring (FIM)
- Vulnerability detection
- Security configuration assessment
- Threat intelligence integration
- Real-time alerting and dashboards

Wazuh consists of:

| Component | Description |
|------------|------------|
| Wazuh Manager | Central server that processes logs and applies rules |
| Wazuh Agent | Installed on monitored endpoints |
| Elasticsearch | Stores indexed security data |
| Kibana | Web interface for visualization |
| Wazuh App | Dashboard plugin for Kibana |

---

## Benefits of Using Wazuh on VMware

- Isolated lab environment for SOC simulation
- Safe testing of attacks and detections
- Scalable infrastructure
- Easy snapshot and rollback capability
- Cost-effective deployment

---

# Prerequisites

## Hardware Requirements (Recommended)

| Component | Minimum | Recommended |
|------------|----------|--------------|
| CPU | 2 cores | 4 cores |
| RAM | 4 GB | 8 GB |
| Disk | 50 GB | 100 GB |

---

## Software Requirements

- VMware Workstation / VMware Player / VMware ESXi
- Ubuntu Server 22.04 LTS (for Wazuh Manager)
- Windows 10 / Ubuntu (for Agents)
- Internet access for package installation

---

## VMware Configuration

- Network Mode: NAT or Bridged
- Static IP configuration recommended
- Enable virtualization support in BIOS

---

## Downloads

- Wazuh Documentation: https://documentation.wazuh.com
- Ubuntu Server: https://ubuntu.com/download/server
- VMware Workstation: https://www.vmware.com/products/workstation-pro.html

---

# Step-by-Step Installation Guide

## Step 1: Set Up VMware Environment

1. Create a new VM.
2. Select Ubuntu Server ISO.
3. Allocate:
   - 4 GB RAM
   - 2 CPUs
   - 50 GB Disk
4. Install Ubuntu Server.
5. Configure static IP:

-- bash:
sudo nano /etc/netplan/00-installer-config.yaml

-- Apply changes:
sudo netplan apply

## Step 2: Install Wazuh All-in-One Stack

-- Ubuntu terminal:
curl -sO https://packages.wazuh.com/4.7/wazuh-install.sh
sudo bash wazuh-install.sh -a

✅This installs:
•	Wazuh Manager
•	Elasticsearch
•	Kibana
•	Wazuh Dashboard

## Step 3: Access Web Interface

-- Open browser:
https://<WAZUH_SERVER_IP>

-- Default credentials:
Username: admin
Password: <generated during installation>

✅Copy and save the credentials safely, as it requires while login into the wazuh dashboard.

## Step 4: Install Wazuh Agent (Windows)

1.	Download Windows agent from Wazuh Dashboard.
2.	Install using PowerShell:
-- msiexec.exe /i wazuh-agent.msi /qn
3.	Configure server IP:
<server>
  <address>192.168.1.100</address>
</server>

4.	Start service:
-- net start WazuhSvc

## Configuration Instructions

✅Configuring Alerts and Rules

-- Wazuh rules are located in:
/var/ossec/ruleset/rules/

-- Custom rules:
/var/ossec/etc/rules/local_rules.xml

✅Example: Brute Force Detection Rule

<group name="authentication_failures">
  <rule id="100001" level="10">
    <if_sid>18107</if_sid>
    <frequency>5</frequency>
    <timeframe>120</timeframe>
    <description>Multiple failed login attempts detected</description>
  </rule>
</group>

✅Restart Wazuh:
sudo systemctl restart wazuh-manager

✅File Integrity Monitoring (FIM)

-- Enable in:
/var/ossec/etc/ossec.conf

✅Example:
<syscheck>
  <directories check_all="yes">/etc,/usr/bin</directories>
</syscheck>

✅Working and Detection Logic

## How Wazuh Works

Endpoint Logs
      ↓
Wazuh Agent
      ↓
Wazuh Manager
      ↓
Rule Engine & Correlation
      ↓
Elasticsearch
      ↓
Kibana Dashboard
      ↓
Alert Generation

✅Detection Logic Flow

Log Received
     ↓
Decoder Parses Log
     ↓
Rule Matching
     ↓
Threshold Check
     ↓
Alert Severity Assigned
     ↓
Stored & Displayed

✅Alert Severity Levels

Level	Description
0–3	   Informational
4–7	      Low
8–10	 Medium
11–14	  High
15	    Critical

✅Example: Brute Force Detection Logic

-- Condition:
•	Event ID 4625 (Failed login)
•	5 attempts within 2 minutes

-- Logical Expression:
IF failed_logins ≥ 5 
AND timeframe ≤ 120 seconds
THEN generate alert level 10

## Incident Scenarios and Response Steps

✅Scenario 1: SSH Brute Force Attack
Detection:
•	Multiple authentication failures
Response Steps:
1.	Identify source IP.
2.	Verify login success.
3.	Block IP via firewall.
4.	Enforce key-based authentication.
5.	Enable Fail2Ban.
Best Practice:
•	Enable MFA.

✅Scenario 2: Malware Execution (EICAR Test)
Detection:
•	Suspicious file hash detected
Response Steps:
1.	Isolate endpoint.
2.	Run full antivirus scan.
3.	Remove malicious file.
4.	Reset affected credentials.
5.	Document incident.

✅Scenario 3: Privilege Escalation
Detection:
•	Unexpected admin privilege assignment
Response Steps:
1.	Verify legitimacy.
2.	Remove unauthorized privileges.
3.	Audit user activities.
4.	Implement least privilege model.

## Future Improvement Scope
•	Integrate SOAR for automation
•	Add Threat Intelligence feeds
•	Enable MITRE ATT&CK mapping
•	Deploy centralized firewall logging
•	Implement behavioral analytics (UEBA)
•	Automate patch management alerts
•	Integrate with cloud monitoring platforms

✅Community contributions are encouraged via GitHub issues and pull requests.

## Conclusion

Deploying Wazuh on VMware provides a scalable and secure environment for monitoring, threat detection, and incident response. It enables security professionals to simulate enterprise-grade SOC operations within a controlled lab. Wazuh enhances visibility, strengthens security posture, and improves response capabilities. Users are encouraged to experiment with attack simulations, refine detection rules, and contribute to the open-source ecosystem.


## References

•	Wazuh Official Documentation: https://documentation.wazuh.com
•	Wazuh GitHub Repository: https://github.com/wazuh/wazuh
•	MITRE ATT&CK Framework: https://attack.mitre.org
•	VMware Documentation: https://docs.vmware.com


