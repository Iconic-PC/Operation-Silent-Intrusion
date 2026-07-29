---
description: 'Operation Silent Intrusion: SOC Incident Investigation Report'
---

# 📄Overview

### Incident Overview

This report documents the investigation and analysis of a simulated cyber attack against the **NetSysLink web application**.

The investigation was conducted through the analysis of captured network traffic (PCAP) to identify attacker activity, uncover Indicators of Compromise (IOCs), reconstruct the attack timeline, and determine the techniques used throughout the intrusion.

The analysis revealed that the attacker performed reconnaissance, exploited a web application vulnerability, extracted sensitive database information, obtained valid administrative credentials, accessed restricted functionality, and uploaded a malicious script to maintain unauthorized access.

***

## Executive Summary

During the investigation, suspicious HTTP traffic was analyzed to understand the attacker's methodology and objectives.

The attacker initially targeted a vulnerable application endpoint and performed SQL injection attacks to interact with the backend database. Through successful exploitation, the attacker was able to enumerate database structures and retrieve sensitive authentication information.

Using the compromised credentials, the attacker gained access to the administrative interface of the application. After gaining administrative privileges, the attacker abused the file upload functionality to upload a malicious PHP script, allowing continued access to the compromised system.

The investigation identified multiple Indicators of Compromise, including malicious HTTP requests, SQL injection payloads, unauthorized authentication activity, and malicious file upload behaviour.

***

## Investigation Scope

| Category              | Details                                                 |
| --------------------- | ------------------------------------------------------- |
| Investigation Type    | SOC Incident Response Analysis                          |
| Evidence Source       | Network Packet Capture (PCAP)                           |
| Primary Analysis Tool | Wireshark                                               |
| Target Application    | NetSysLink Web Application                              |
| Analysis Objective    | Identify attack techniques, IOCs, and attacker activity |

***

## Mission Objectives

The purpose of this investigation was to answer the following critical incident response questions:

1. Identify the attacker's source.
2. Determine the geographic origin of the attack.
3. Identify the first exploited endpoint.
4. Recover the complete URI of the first SQL injection attempt.
5. Determine how sensitive database information was extracted.
6. Identify the database table containing compromised user records.
7. Identify the hidden directory discovered and accessed.
8. Determine the credentials used for unauthorized access.
9. Identify the malicious script uploaded to maintain control.

***

## Investigation Methodology

The investigation followed a structured SOC incident response process:

```
PCAP Collection        ↓Network Traffic Analysis        ↓HTTP Request Investigation        ↓Attack Vector Identification        ↓IOC Extraction        ↓Attack Timeline Reconstruction        ↓Impact Assessment        ↓Security Recommendations
```

***

## Tools Used

| Tool                     | Purpose                                                |
| ------------------------ | ------------------------------------------------------ |
| Wireshark                | Packet capture analysis and HTTP traffic investigation |
| GitBook                  | Security documentation and reporting                   |
| IP Intelligence Tools    | Attack source analysis                                 |
| PCAP Analysis Techniques | Incident reconstruction                                |

***

## Report Structure

This report is divided into the following sections:

1. **Investigation Findings**\
   Detailed analysis of each identified IOC and attacker activity.
2. **Attack Analysis**\
   Timeline reconstruction and MITRE ATT\&CK technique mapping.
3. **Recommendations**\
   Defensive measures and SOC process improvements.
4. **Conclusion**\
   Final assessment of the incident and security impact.
