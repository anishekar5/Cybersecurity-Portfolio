# Wazuh SIEM Deployment & Security Event Monitoring

### Hands-on SOC Lab Project

**Tools:** Wazuh 4.14, Ubuntu Server 24.04 LTS, Kali Linux, Oracle VirtualBox

## Project Overview

Deployed Wazuh as a centralized security monitoring platform in a virtual lab environment, connecting a Kali Linux endpoint using the Wazuh agent.

The project focused on monitoring authentication-related events and reviewing endpoint security configuration.

## Activities Performed

- Installed and configured Wazuh on Ubuntu Server.
- Connected Kali Linux as a monitored endpoint.
- Generated controlled SSH authentication failures using an invalid username and incorrect passwords.
- Examined authentication-related events in the Wazuh dashboard.
- Reviewed Security Configuration Assessment (SCA) results against the CIS Distribution Independent Linux Benchmark v2.0.0.
- Examined a Root PATH Integrity finding.

## Key Findings

- Successfully connected the Kali Linux endpoint to Wazuh.
- Observed authentication-related events generated during controlled SSH testing.
- Recorded an SCA score of 46%, with 84 passed, 98 failed and 8 invalid checks.
- Identified a configuration finding requiring further validation.

## Lab Environment

All activities were performed in a controlled virtual lab for educational purposes. The SSH authentication test targeted the local loopback address (127.0.0.1).

## Project Report

[View Full Project Report](Wazuh-SIEM-Project-Report.pdf)
