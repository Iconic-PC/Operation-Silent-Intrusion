---
description: >-
  The objective of this phase was to identify the credentials used by the
  attacker to successfully authenticate to the administrative interface after
  discovering the hidden /admin directory.
---

# 📄 Finding 8 - Unauthorized Access Credentials

## Investigation Methodology

HTTP authentication traffic was analyzed using Wireshark.

The following display filter was applied:

```
http.request
```

The investigation focused on:

* Requests sent to `/admin/login.php`
* Login attempts
* Authentication responses
* Redirect behavior after authentication

Several credential combinations were observed during the investigation:

| Username | Password  | Result     |
| -------- | --------- | ---------- |
| admin    | admin     | Failed     |
| admin    | Changme   | Failed     |
| default  | default   | Failed     |
| admin    | admin123! | Successful |

The successful login attempt generated an HTTP redirect response.

***

## Evidence Collected

The successful authentication attempt used:

```
Username: adminPassword: admin123!
```

The server responded with:

```
HTTP/1.1 302 Found
```

The response redirected the attacker to:

```
/admin/index.php
```

The HTTP 302 redirect confirmed that authentication was successful and that the attacker gained access to the administrator dashboard.

***

### Figure 8.1: Login Request to the Administrative Portal

<figure><img src="../.gitbook/assets/pwd 4.png" alt=""><figcaption></figcaption></figure>

```
POST /admin/login.php
```

or the login request containing the authentication attempt.

***

### Figure 8.2: Successful Authentication Response

Screenshot should show:

<figure><img src="../.gitbook/assets/8.2.png" alt=""><figcaption></figcaption></figure>

```
HTTP/1.1 302 Found
```

and:

```
Location: /admin/index.php
```

***

### IOC Identification

| Indicator Type        | Identified Value   |
| --------------------- | ------------------ |
| Login Endpoint        | `/admin/login.php` |
| Successful Username   | admin              |
| Successful Password   | admin123!          |
| Authentication Result | Successful         |
| Redirect Destination  | `/admin/index.php` |

***

### Analysis

The attacker successfully authenticated to the administrative interface using credentials obtained during the earlier SQL injection attack.

The successful login was distinguished from failed attempts by the HTTP 302 redirect response, which redirected the attacker to the protected administrator dashboard.

This confirmed that the extracted database credentials were valid and provided administrative privileges.

***

### Impact Assessment

Compromise of administrator credentials allowed the attacker to access privileged functionality within the application.

Administrative access enabled further malicious actions, including:

* Uploading files
* Modifying application resources
* Establishing persistence

***

### Conclusion

The investigation confirmed that the attacker gained unauthorized administrative access using:

```
Username: adminPassword: admin123!
```

Successful authentication was confirmed by the HTTP 302 redirect to:

```
/admin/index.php
```

***
