# Wazuh SIEM/XDR Home Lab

**Author:** José Zacarés Cobos  
**Focus:** SOC Analyst | Blue Team | Threat Detection  
**Certification:** CompTIA Security+

## Project Overview

This project documents a controlled home SOC lab designed to develop practical skills in security monitoring, log analysis, threat detection and incident triage using Wazuh SIEM/XDR.

The lab builds on my professional background in network operations, including alarm monitoring, incident troubleshooting and network infrastructure support, and applies these skills to cybersecurity operations.

**Project status:** In progress. Results and screenshots will be added after each test is validated.

## Objectives

- Deploy a centralized Wazuh SIEM/XDR environment.
- Register and monitor a Linux endpoint.
- Collect and analyze SSH authentication logs.
- Investigate repeated authentication failures.
- Configure File Integrity Monitoring (FIM).
- Document security events and propose remediation actions.

## Lab Architecture

```text
Windows Host (VirtualBox)
    |
    +-- Private host-only network (192.168.56.0/24)
        |
        +-- Wazuh-SIEM (Ubuntu Server)
        |   Wazuh Manager, Indexer and Dashboard
        |
        +-- Ubuntu-Endpoint (Ubuntu Server)
            Wazuh Agent, SSH logs and FIM
```

Both virtual machines use NAT for internet access and a host-only adapter for private lab communication. The subnet above is an example; update it if your configuration differs.

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Wazuh | SIEM/XDR, log analysis and security alerts |
| Ubuntu Server | SIEM server and monitored endpoint |
| VirtualBox | Virtualization and private networking |
| OpenSSH | Authentication event generation |
| MITRE ATT&CK | Threat classification |

## 1. SIEM Deployment and Agent Enrollment

The deployment procedure consists of installing the Wazuh central components, accessing the dashboard, installing the Linux agent and verifying connectivity and agent status.

**Validation:** Confirm that all central services are running and the endpoint is listed as Active.


![Network connectivity](screenshots/01-network-connectivity.png)
![Wazuh dashboard](screenshots/02-wazuh-dashboard.png)
![Active endpoint](screenshots/03-active-agent.png)


## 2. Use Case: SSH Authentication Failures

**Objective:** Detect and investigate repeated failed SSH login attempts against a lab-owned endpoint.

The test involves manually generating failed authentication attempts, reviewing the endpoint logs and searching Wazuh Threat Hunting for relevant SSH alerts. The investigation focuses on source IP, targeted account, timestamps, rule ID, severity and evidence of successful authentication.

**MITRE ATT&CK:** T1110 — Brute Force (applicable if the observed pattern supports this classification).

**Result:** Pending validation. Record whether individual failures or a correlated brute-force alert were observed.

Add evidence after validation:
![SSH alerts](screenshots/04-ssh-alerts.png)
![SSH alert details](screenshots/05-ssh-alert-details.png)


[Incident report — INC-001](reports/INC-001-SSH-Brute-Force.md)

## 3. Use Case: File Integrity Monitoring

**Objective:** Detect file creation, modification and deletion in a dedicated test directory (`/opt/soc-lab`).

The agent is configured to monitor the directory in real time. After the initial scan completes, controlled file changes are performed and the corresponding alerts are investigated in Wazuh.

**Result:** Pending validation. Record the observed actions, rule IDs and whether content differences were captured.

 Add evidence after validation:
![File integrity events](screenshots/06-fim-events.png)
![File content changes](screenshots/07-file-changes.png)


[Incident report — INC-002](reports/INC-002-File-Modification.md) | [FIM configuration example](configs/fim-config.xml)

## Skills Demonstrated

This project is designed to develop SIEM deployment, Linux administration, log analysis, alert triage, event correlation, MITRE ATT&CK mapping and incident documentation skills.

## Security and Ethical Considerations

All tests are performed exclusively on systems under my control in a dedicated lab environment. No external systems are targeted. Credentials, keys and sensitive information are excluded from the published evidence.

## References

- [Wazuh Documentation](https://documentation.wazuh.com/current/)
- [MITRE ATT&CK — Brute Force](https://attack.mitre.org/techniques/T1110/)
