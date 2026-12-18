# SOC-home-lab-using-Wazuh

### 1- Overview
This project focuses on setting up a SIEM-driven SOC environment using virtual machines, Wazuh(SIEM), Sysmon, Windows auditing within a lab environment. The purpose of the project is to showcase practical experience with security monitoring concepts, log analysis, threat detection, incident investigation, and reporting. Through the simulation of multiple attack scenarios, the project demonstrates how a SOC can collect logs, detect threats, support investigations, and assist in incident response activities.

### 2- Objectives
- Deploy and configure a SIEM platform for centralized log collection and monitoring.
- Configure Windows auditing and Sysmon to generate detailed security event logs.
- Monitor security events generated from a Windows-based endpoint.
- Simulate various cyber-attack scenarios in a controlled environment.
- Detect suspicious activities and generate security alerts using Wazuh.
- Analyze and validate alerts through dashboards, logs, and investigation workflows.
- Map detected activities to relevant MITRE Attack techniques where applicable.
- Document investigation findings, mitigation actions, and incident reports based on analyst observations.

Established a practical security operations center lab using virtual machines and Wazuh SIEM showcasing SOC level 1 skills. 

### 3- Architecture

3.1 - Virtual machines:
Three virtual machines were setup in Oracle virtual box.
- Ubuntu Server: acts as the main server hosting SIEM - Wazuh comprising of manager, indexer and a dashboard.
- Windows 10 endpoint: acts as the monitored endpoint. Wazuh agent and sysmon are configured onto it to collect system and security related events.
- Kali linux machine acts as the attacker machine to simulate various attack scenerios.

3.2 - Role of each component:
- Wazuh manager : Collects and analyzes security events from agent installed on endpoint. Correlate those events and generate alerts using detection rules for suspicious activity.
- Wazuh indexer : stores, sorts the generated alerts and performs fast search and retrieval of alerts.
- Wazuh dashboard : Showcases system activity and alerts generated for investigation and analysis through a graphical user interface.
- Wazuh agent : Collects security events from windows endpoint and forwards to the wazuh manager.
- Sysmon : System monitor a tool by microsoft sysinternals that enhances logging capability by creating and providing more detailed logs.


3.3 - Network:
- The virtual machines communicate through a Host-only network configured in VirtualBox.
- Ubuntu Server uses two network adapters: NAT and Host-only.
- Windows 10 and Kali Linux use the Host-only network.

- The NAT adapter provides internet connectivity to the Ubuntu Server, while the Host-only network facilitates communication between the virtual machines within the lab environment.

3.4 - Data Flow:
- Kali linux performs multiple attack simulations against the windows endpoint.
- Windows endpoint generate event logs, sysmon provides detailed system activity logs.
- Wazuh agent collect those event logs  and forward them to wazuh manager.
- Wazuh manager recieves event logs, correlates and performs analysis and generates alerts using decoders and detection rules.
- Wazuh indexer stores and sorts alerts generated for fast access and retrieval.
- Wazuh dashboard provides graphical user interface for continous monitoring and analyst investigation.

3.5 - Architecture diagram:

<img width="500" height="600" alt="soc dfd2" src="https://github.com/user-attachments/assets/ba07d3d8-abbb-498f-a652-06b2cd43634f" />


### 4 - Implementation:

This section describes the implementation of the SIEM-driven SOC environment, including Wazuh server installation, endpoint configuration, Sysmon integration, and custom detection rules.

- 4.1 Wazuh Server Installation
[View Wazuh Server Installation](implementation/6.1-wazuh-server-installation.md)

- 4.2 Windows Agent Configuration
[View Windows Agent Configuration](implementation/6.2-windows-agent-configuration.md)

- 4.3 Sysmon Integration
[View Sysmon Integration](implementation/6.3-sysmon-integration.md)

- 4.4 Custom Detection Rules
[View Custom Detection Rules](implementation/6.4-custom-detection-rules.md)


### 5- Attack scenerio simmulations:
[View simulated attack scenerios](simulated-attack-scenerios/attack-scenerios.md)


### 6- Detection and Investigation of Attacker activities:
[View detection and investigation](detection-and-investigation/detection.md)

MITRE attacking mappings were also included, mapping attacker activities to MITRE attack tactics.


### 7- Mitigation steps:
[View mitigation steps taken](mitigation-and-response/mitigation.md)


### 8- Incident Report:
[View Incident Report](incident-report/report.md)

