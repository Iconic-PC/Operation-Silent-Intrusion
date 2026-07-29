# 📄 Finding 9 - Malicious Script Upload

### **Objective**

The objective of this phase was to identify the malicious script uploaded by the attacker after obtaining administrative access and determine how it was used to maintain persistence within the compromised web application.

The investigation focused on analyzing file upload activity, identifying the uploaded script, and confirming subsequent access to the uploaded file.

***

### Investigation Methodology

After successful authentication to the administrator dashboard, HTTP traffic was analyzed for file upload activity.

The following display filter was applied:

```
http.request.method == POST
```

The investigation focused on:

* File upload requests
* Multipart form data
* Uploaded filenames
* File types
* Requests accessing uploaded files

***

### Evidence Collected

The attacker uploaded a PHP script through the administrator dashboard.

The upload request was identified as:

```
POST /admin/index.php HTTP/1.1
```

The multipart request contained:

```
filename="NVri2vhp.php"
```

The file type was identified as:

```
application/x-php
```

indicating that the uploaded file contained executable PHP code.

Following the upload, the attacker accessed the uploaded script:

```
GET /admin/uploads/NVri2vhp.php HTTP/1.1
```

This confirmed that the uploaded file was successfully stored and accessed.

***

### Figure 9.1: File Upload Request

*

```
<figure><img src="../.gitbook/assets/9.1.png" alt=""><figcaption></figcaption></figure>
```

```
Frame 88757
```

* Request:

```
POST /admin/index.php
```

***

### Figure 9.2: Uploaded PHP File Details

<figure><img src="../.gitbook/assets/9.2.png" alt=""><figcaption></figcaption></figure>

```
filename="NVri2vhp.php"Content-Type: application/x-php
```

***

### Figure 9.3: Server Response After Upload

<figure><img src="../.gitbook/assets/9.3.png" alt=""><figcaption></figcaption></figure>

* Frame 88759
* HTTP response:

```
HTTP/1.1 200 OK
```

***

### Figure 9.4: Access to Uploaded Malicious Script

<figure><img src="../.gitbook/assets/9.4.png" alt=""><figcaption></figcaption></figure>

* Frame 88790

```
GET /admin/uploads/NVri2vhp.php HTTP/1.1
```

***

## IOC Identification

| Indicator Type    | Identified Value                  |
| ----------------- | --------------------------------- |
| Upload Endpoint   | `/admin/index.php`                |
| Upload Parameter  | `fileToUpload`                    |
| Uploaded File     | `NVri2vhp.php`                    |
| File Type         | `application/x-php`               |
| Uploaded Location | `/admin/uploads/NVri2vhp.php`     |
| Follow-up Request | GET `/admin/uploads/NVri2vhp.php` |

***

## Analysis

The attacker used the administrator file upload functionality to upload an executable PHP script.

The uploaded file type (`application/x-php`) indicates that the attacker transferred server-side executable code rather than a normal document.

The subsequent request to:

```
/admin/uploads/NVri2vhp.php
```

confirmed that the attacker accessed the uploaded script after deployment.

This activity is consistent with the deployment of a PHP web shell or backdoor intended to maintain unauthorized access.

***

## Impact Assessment

Uploading executable scripts to a web server presents a critical security risk.

A malicious PHP script could allow an attacker to:

* Execute unauthorized commands
* Maintain persistence
* Modify server files
* Access sensitive information
* Perform additional attacks

***

## Conclusion

The investigation confirmed that the attacker uploaded and accessed the malicious PHP script:

```
NVri2vhp.php
```

The file was uploaded through:

```
/admin/index.php
```

and later accessed through:

```
/admin/uploads/NVri2vhp.php
```

This activity demonstrates that the attacker established persistence through the deployment of a server-side PHP script following successful administrative compromise.
