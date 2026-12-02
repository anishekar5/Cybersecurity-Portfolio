# Windows Endpoint Threat Detection & Incident Investigation

### Hands-on SOC Lab Project

**Tools:** Wazuh, Sysmon, Windows 11, Ubuntu Server, Oracle VirtualBox

## Project Overview

Configured a Windows endpoint monitoring environment using Sysmon and Wazuh to collect, monitor and investigate Windows system activity in a controlled virtual lab.

## Activities Performed

- Deployed Wazuh on an Ubuntu Server virtual machine.
- Integrated a Windows 11 endpoint using the Wazuh agent.
- Installed Sysmon and applied the SwiftOnSecurity configuration.
- Verified Sysmon event generation and collection through Wazuh.
- Examined Windows process creation events (Sysmon Event ID 1).
- Investigated alerts associated with Wazuh Rule ID 61634.
- Reviewed process details, command-line arguments, detection-rule conditions and MITRE ATT&CK mapping.
- Verified the executable's Microsoft digital signature and SHA256 hash.

## Investigation Findings

The investigated alert involved `backgroundTaskHost.exe`, a Windows component.

The executable had a valid Microsoft Windows digital signature, and its SHA256 hash matched the value recorded in the original Sysmon event.

Based on the available evidence, the examined alert was assessed as a likely false positive. The investigation did not establish that process injection had occurred.

## Lab Environment

All activities were performed in a controlled virtual lab environment using Windows 11 and Ubuntu Server.

## Project Report

[View Full Project Report](Windows-Sysmon-Wazuh-Project-Report.pdf)
