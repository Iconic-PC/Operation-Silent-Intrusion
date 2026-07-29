# 📁 Attack Analysis

### Overview

This section provides an analysis of the attack lifecycle observed during the investigation of the NetSysLink web application compromise.

The attack sequence was reconstructed through analysis of captured network traffic, HTTP requests, SQL injection activity, authentication attempts, and malicious file upload behaviour.

The attacker followed a multi-stage approach involving reconnaissance, exploitation, credential compromise, unauthorized access, and persistence.

***

## Attack Lifecycle Overview

The investigation identified the following attack chain:

```
Reconnaissance        ↓Directory Enumeration        ↓SQL Injection Exploitation        ↓Database Enumeration        ↓Sensitive Data Extraction        ↓Credential Compromise        ↓Administrative Access        ↓Malicious File Upload        ↓Persistence
```

***

## Attack Phases

### Phase 1: Reconnaissance

The attacker began by performing reconnaissance against the web application to identify accessible resources and potential entry points.

During this phase, automated directory discovery activity was observed, which revealed exposed application directories, including the administrative interface.

**Observed Activity:**

* Web directory enumeration
* Discovery of restricted application paths
* Identification of potential attack surfaces

**Tools/Techniques Observed:**

* Automated web enumeration tools
* HTTP request analysis

***

### Phase 2: Initial Exploitation

After identifying a vulnerable endpoint, the attacker exploited the application's search functionality through SQL injection.

The attacker injected malicious SQL statements into HTTP requests to test database interaction and determine the application's response behaviour.

**Attack Technique:**

* UNION-based SQL Injection

**Target Component:**

* Search functionality endpoint

**Impact:**

The vulnerability allowed the attacker to interact with the backend database without authorization.

***

### Phase 3: Database Enumeration and Data Extraction

Following successful SQL injection exploitation, the attacker queried database metadata to identify available tables and extract sensitive information.

The attacker used SQL queries targeting database structures and authentication-related records.

**Activities Identified:**

* Database schema enumeration
* Table discovery
* Extraction of user records
* Retrieval of authentication information

***

### Phase 4: Credential Abuse and Unauthorized Access

The attacker used extracted credentials to authenticate into the administrative interface.

Successful authentication granted access to restricted functionality that was not intended for unauthorized users.

**Observed Activity:**

* Login to administrative portal
* Access to protected dashboard
* Abuse of authenticated privileges

***

### Phase 5: Persistence Through Malicious Upload

After obtaining administrative access, the attacker uploaded a malicious PHP script through the application's file upload functionality.

The uploaded script provided the attacker with continued access to the compromised application environment.

**Observed Activity:**

* Malicious PHP file upload
* Access to uploaded script
* Persistence mechanism established

***

## Attack Analysis Summary

The investigation determined that the compromise occurred through a combination of:

| Attack Stage      | Technique                      |
| ----------------- | ------------------------------ |
| Reconnaissance    | Directory discovery            |
| Initial Access    | SQL Injection                  |
| Discovery         | Database enumeration           |
| Credential Access | Database credential extraction |
| Privilege Abuse   | Valid account usage            |
| Persistence       | Malicious web script upload    |

***

## Security Impact

The attack resulted in:

* Unauthorized database access
* Exposure of sensitive authentication information
* Compromise of administrative credentials
* Unauthorized access to restricted functionality
* Deployment of a malicious script for continued access
