# 📄 Finding 5 - Database Information Extraction

### Objective

The objective of this phase was to determine how the attacker extracted sensitive database information after successfully identifying and exploiting the SQL injection vulnerability in the NetSysLink web application.

After confirming the presence of SQL injection in the `/search.php` endpoint, further analysis was performed to identify the SQL queries used by the attacker to retrieve database information.

***

### Investigation Process

#### Step 1: Analyzing SQL Injection Requests

The PCAP file was analyzed in Wireshark to identify HTTP requests containing database extraction payloads.

The following display filter was applied:

```
http.request
```

The captured requests were examined for SQL injection indicators, including:

* UNION ALL SELECT statements
* Database metadata queries
* `information_schema` references
* SQL command execution attempts
* Automated exploitation tools

***

#### Step 2: Identifying Database Enumeration Payload

During the investigation, an HTTP GET request containing a UNION-based SQL injection payload was identified.

The request was:

```http
GET /search.php?search=book&ZscL=7696%20AND%201%3D1%20UNION%20ALL%20SELECT%201%2CNULL%2C%27%3Cscript%3Ealert%28%22XSS%22%29%3C%2Fscript%3E%27%2Ctable_name%20FROM%20information_schema.tables%20WHERE%202%3E1--%2F%2A%2A%2F%3B%20EXEC%20xp_cmdshell%28%27cat%20..%2F..%2F..%2Fetc%2Fpasswd%27%29%23 HTTP/1.1
```

Additional HTTP headers identified:

```http
User-Agent: sqlmap/1.8.3#stable
Host: bookworldstore.com
```

The `sqlmap` user-agent indicates that the attacker used an automated SQL injection exploitation tool to perform database enumeration.

***

### SQL Injection Payload Analysis

The injected SQL query contained:

```sql
UNION ALL SELECT table_name
FROM information_schema.tables
```

The attacker used the `information_schema.tables` system catalog to retrieve information about database tables.

This allowed the attacker to:

* Enumerate the database structure
* Identify available tables
* Locate possible sources of sensitive information

***

### Database Enumeration Results

Further analysis of captured traffic revealed database tables discovered by the attacker.

Identified tables included:

| Table Name       | Possible Information           |
| ---------------- | ------------------------------ |
| records          | Application records            |
| recoverpassword  | Password recovery information  |
| portal           | Portal-related data            |
| alumni\_reunions | User/event-related information |

The presence of these table names confirms that the attacker successfully queried the database schema.

***

### Operating System Command Attempt

The SQL payload also contained:

```sql
EXEC xp_cmdshell('cat ../../../etc/passwd')
```

This indicates that the attacker attempted to execute an operating system command through the database server.

The objective was likely to access the Linux password file:

```
/etc/passwd
```

However, the captured network traffic did not provide evidence that the command execution was successful.

***

### Server Response

The server responded with:

```http
HTTP/1.1 200 OK
```

The successful HTTP response indicates that the malicious SQL request was processed by the application.

***

### Evidence Collected

The following evidence was identified:

**Evidence 1: SQL Injection Request**

Shows the malicious HTTP GET request containing:

```sql
UNION ALL SELECT table_name FROM information_schema.tables
```

**Evidence 2: SQLmap User-Agent**

Shows:

```http
User-Agent: sqlmap/1.8.3#stable
```

confirming automated SQL injection activity.

**Evidence 3: Database Table Enumeration**

Shows extracted database table names:

```
records
recoverpassword
portal
alumni_reunions
```

**SCREENSHOTS**

<div><figure><img src="../.gitbook/assets/5.1.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/5.2.png" alt=""><figcaption></figcaption></figure> <figure><img src="../.gitbook/assets/5.3.png" alt=""><figcaption></figcaption></figure></div>

The attacker extracted sensitive database information by exploiting the SQL injection vulnerability in the `/search.php` endpoint using a UNION-based SQL injection technique.

The attacker used sqlmap to inject SQL statements that queried the `information_schema.tables` database catalog. This allowed the attacker to enumerate the backend database structure and identify tables that could contain sensitive information.

The payload also contained an attempt to execute operating system commands through `xp_cmdshell`, indicating an attempt to extend the attack beyond database enumeration.
