# Security Monitoring & Incident Response using Wazuh SIEM

## Overview

This project demonstrates the implementation of a Security Monitoring and Incident Response framework using Wazuh SIEM deployed in a VMware-based lab environment.

✅The objective of this project is to simulate a real-world Security Operations Center (SOC) workflow, including:

- Log collection and analysis
- Threat detection and correlation
- Alert triage and classification
- Incident response procedures
- Continuous improvement and rule tuning

The project reflects practical blue team methodologies aligned with enterprise security monitoring practices.

---

## Project Architecture

The lab environment consists of:

- **Wazuh Server (Ubuntu 22.04)** – SIEM, rule engine, and log processing
- **Windows/Linux Endpoints** – Log-generating systems
- **Kali Linux (Attacker Machine)** – Attack simulation
- **Elasticsearch** – Log storage and indexing
- **Wazuh Dashboard (Kibana)** – Visualization and alert management

✅Workflow:

Attacker → Endpoint → Wazuh Agent → Wazuh Manager → Elasticsearch → Dashboard → Analyst → Response

---

## Key Features Implemented

- Centralized log monitoring
- Brute-force attack detection
- Privilege escalation monitoring
- File integrity monitoring (FIM)
- Suspicious process execution detection
- Incident classification framework
- Structured response workflow
- SOC-style alert triage process

---

## Detection Use Cases

✅This project includes detection logic for:

- SSH brute-force attempts
- Windows failed login attacks
- Privilege escalation activity
- Malware hash detection
- Data exfiltration behavior patterns

✅Each detection rule is designed with:

- Defined thresholds
- Time-based correlation
- Severity classification
- False-positive tuning considerations

---

## Incident Response Model

The project implements a structured SOC workflow:

1. Alert Generation  
2. Initial Triage (L1)  
3. Deep Investigation (L2)  
4. Containment & Eradication  
5. Recovery  
6. Root Cause Analysis  
7. Documentation & Rule Tuning  

Severity-based SLA mapping is also defined for prioritization.

---

## Skills Demonstrated

✅Through this project, the following practical cybersecurity skills were developed:

- SIEM deployment and configuration
- Log parsing and correlation rule engineering
- Threat detection logic design
- Security alert triage and validation
- Incident response planning and execution
- Security monitoring architecture design
- False-positive reduction techniques
- SOC documentation and reporting practices

---

## Internship Acknowledgement

✅This project was built during the **Cryptonic Area Cybersecurity & Ethical Hacking Virtual Internship Program**.

During this internship, I gained hands-on experience in:

- Security monitoring using SIEM platforms
- Log analysis and event correlation
- Threat detection engineering
- Implementing structured incident response workflows
- Understanding real-world attack patterns
- Mapping detections to common adversary techniques
- Strengthening blue team defensive strategies

This project reflects the practical knowledge and applied learning acquired throughout the internship program.

---

## Future Enhancements

✅Planned improvements include:

- Integration with threat intelligence feeds
- MITRE ATT&CK technique mapping
- Automated response (SOAR simulation)
- Network IDS integration (e.g., Suricata)
- Advanced dashboard optimization
- Cloud log ingestion

---

## Conclusion

This project demonstrates a structured approach to building a functional SOC monitoring framework using open-source tools. It showcases the ability to design detection logic, perform incident analysis, and implement professional response workflows within a simulated enterprise environment.

The implementation highlights the importance of continuous monitoring, detection tuning, and structured incident response in modern cybersecurity operations.

---

## Author

Shaikh Nafisa  
Cybersecurity Enthusiast | Blue Teamer
