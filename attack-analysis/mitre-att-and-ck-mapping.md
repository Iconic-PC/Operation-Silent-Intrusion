---
description: >-
  This page maps the attacker’s observed activities to relevant MITRE ATT&CK
  techniques based on evidence collected during the investigation.
---

# 📄 MITRE ATT\&CK Mapping

#### MITRE ATT\&CK Mapping

| Technique ID  | Technique Name                                | Description                                                           | Evidence                                                   |
| ------------- | --------------------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------------- |
| **T1190**     | Exploit Public-Facing Application             | Attacker exploited a vulnerable web application to gain access.       | SQL injection attempts against the web application.        |
| **T1059.004** | Command and Scripting Interpreter: Unix Shell | Attacker used scripts/tools to automate exploitation activities.      | sqlmap activity observed in HTTP requests.                 |
| **T1505.003** | Server Software Component: Web Shell          | Attacker attempted to upload malicious scripts for persistent access. | Suspicious script upload activity identified.              |
| **T1530**     | Data from Information Repositories            | Attacker extracted sensitive information from the database.           | Database enumeration and data extraction queries.          |
| **T1083**     | File and Directory Discovery                  | Attacker searched for accessible files and directories.               | Requests targeting additional files and application paths. |
