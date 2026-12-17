# 🛡️ SIEM–NAC Integration Project

## Overview

This project demonstrates the integration of a Security Information and Event Management (SIEM) platform with a Network Access Control (NAC) solution to support automated security response.

It follows a **Detect → Analyze → Respond** workflow: security alerts are received from the SIEM, processed by a Python integration service, and translated into network access actions through the NAC platform.

## Architecture

The solution consists of three main components:

### 1. SIEM — Security Onion
- Monitors network activity.
- Detects suspicious or potentially malicious behavior.
- Generates security alerts for further processing.

### 2. Integration Service — Python
- Receives and processes SIEM alerts.
- Evaluates alert information and severity.
- Determines the corresponding response action.

### 3. NAC — PacketFence
- Enforces network access policies.
- Supports isolation of devices requiring investigation.
- Uses VLAN-based network segmentation for quarantine workflows.

## Workflow

1. Security Onion identifies suspicious activity and generates an alert.
2. The Python integration service receives and analyzes the alert.
3. The service determines the appropriate response.
4. PacketFence applies the network access action, such as moving a device into an isolation network.

This workflow demonstrates how security monitoring can be connected to network-level enforcement to support incident response.

## Example Scenarios

### Malware-related alert
A suspicious activity alert can trigger an isolation workflow for the affected device.

### Brute-force-related alert
Repeated suspicious authentication activity can be used as an input to the response workflow.

> These scenarios describe the intended response workflow; actual detection depends on the SIEM rules and event data configured in the lab.

## Technologies Used

- Security Onion (SIEM)
- PacketFence (NAC)
- Python
- REST API
- VLAN segmentation
- Network security monitoring and response automation

## Project Screenshots

### System Overview
<img width="1600" alt="System overview" src="https://github.com/user-attachments/assets/03ddc67e-5733-40ae-9368-1cb48207588d" />

### Security Onion Monitoring
<img width="1200" alt="SIEM monitoring" src="https://github.com/user-attachments/assets/91242e55-9a01-4317-be58-c0def078da7a" />

### PacketFence Dashboard
<img width="1200" alt="PacketFence dashboard" src="https://github.com/user-attachments/assets/2e27c811-124d-4b4d-8760-a43859f3920c" />

### Attack Response
<img width="1600" alt="Attack response" src="https://github.com/user-attachments/assets/557cb0ab-afb4-439a-b38c-5dab69f62e3b" />

## Key Outcomes

- Integrated SIEM alert handling with a NAC response workflow.
- Developed a Python-based integration component.
- Demonstrated network isolation as a possible incident response action.
- Applied network segmentation concepts to security enforcement.

## Skills Demonstrated

- SIEM and security monitoring
- Network Access Control (NAC)
- Security automation and orchestration
- Python-based API integration
- Network segmentation
- Incident response concepts

## Future Improvements

- Extend and tune detection rules.
- Integrate threat intelligence sources.
- Improve alert correlation and response logic.
- Explore AI-assisted prioritization of security events.

## Author

**Abdallah Elgamasy**  
Software Engineering Graduate  
Computer Engineering M.Sc. Student — OSTİM Technical University
