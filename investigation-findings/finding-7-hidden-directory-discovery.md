---
description: >-
  The objective of this phase was to identify the hidden directory discovered by
  the attacker during reconnaissance.
---

# 📄 Finding 7 - Hidden Directory Discovery

The investigation focused on analyzing HTTP traffic generated during directory enumeration, identifying the tool used by the attacker, and confirming the administrative directory accessed

### Investigation Methodology

The packet capture (PCAP) file was analyzed using **Wireshark** to identify HTTP requests associated with reconnaissance activity.

The following display filter was applied:

```
http.request
```

The captured HTTP requests were reviewed for:

* Directory enumeration attempts
* Hidden application paths
* Administrative endpoints
* Automated scanning activity
* Server responses confirming accessible resources

During analysis, multiple directory discovery attempts were identified, including:

```
/admin/administrator/backup
```

The requests contained the following User-Agent:

```
gobuster/3.6
```

This indicates that the attacker used **Gobuster**, an automated directory enumeration tool, to discover hidden web directories.

The `/admin` directory returned a valid response, confirming that the administrative interface was accessible.

***

### Evidence Collected

A directory enumeration request was identified:

```
GET /admin HTTP/1.1Host: bookworldstore.comUser-Agent: gobuster/3.6
```

The server responded with:

```
HTTP/1.1 301 Moved PermanentlyLocation: http://bookworldstore.com/admin/
```

The HTTP redirect confirmed that the `/admin` directory existed on the server.

Following discovery of the directory, the attacker accessed the administrative login page:

```
GET /admin/login.php HTTP/1.1
```

***

### Figure 7.1: Directory Enumeration Request Identifying the Hidden Directory

<figure><img src="../.gitbook/assets/7.1.png" alt=""><figcaption></figcaption></figure>

Screenshot show:

* Wireshark packet containing:

```
GET /admin HTTP/1.1
```

* User-Agent:

```
gobuster/3.6
```

***

### Figure 7.2: Server Response Confirming Directory Existenc

<figure><img src="../.gitbook/assets/7.2.png" alt=""><figcaption></figcaption></figure>

Screenshot show:

* HTTP response:

```
HTTP/1.1 301 Moved Permanently
```

* Redirect location:

```
/admin/
```

***

### Figure 7.3: Administrative Login Page Access

<figure><img src="../.gitbook/assets/7.3.1.png" alt=""><figcaption></figcaption></figure>

```
GET /admin/login.php HTTP/1.1
```

***

### IOC Identification

| Indicator Type            | Identified Value   |
| ------------------------- | ------------------ |
| Target Website            | bookworldstore.com |
| Discovery Tool            | Gobuster 3.6       |
| Discovered Directory      | `/admin`           |
| Redirect Location         | `/admin/`          |
| Administrative Login Page | `/admin/login.php` |

***

### Analysis

The attacker performed automated directory enumeration against the web application to identify hidden resources.

The discovery of the `/admin` directory exposed a restricted administrative interface that was not linked publicly but remained accessible through direct URL requests.

This discovery provided the attacker with access to the administrator authentication portal, which was later used to gain unauthorized access.

***

### Impact Assessment

The exposure of administrative directories increases the attack surface of a web application.

An attacker who discovers hidden administrative endpoints may attempt:

* Credential attacks
* Unauthorized authentication
* Privilege escalation
* Access to administrative functionality

***

### Conclusion

The investigation confirmed that the attacker discovered the hidden administrative directory:

```
/admin
```

The directory was identified through automated enumeration using Gobuster and was later used as the entry point for administrative authentication.
