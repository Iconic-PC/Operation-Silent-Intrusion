# 📄 Finding 1 - Attacker Identification

#### Target Endpoint

The first suspicious activity identified targeted:

```
/search.php
```

The search functionality was abused through a crafted HTTP request.

***

#### Malicious Request

<figure><img src="../.gitbook/assets/image" alt=""><figcaption></figcaption></figure>

Decoded form:

```
GET /search.php?search=book') UNION ALL SELECT NULL-- gwbg
```

***

#### Payload Analysis

The request contained SQL injection indicators.

#### UNION-Based Injection

The payload included:

```
UNION ALL SELECT NULL
```

This technique is commonly used to combine attacker-controlled SQL statements with legitimate database queries.

#### Query Manipulation Characters

The payload contained:

```
'
```

and:

```
)
```

These characters are commonly used to escape the original SQL query structure

#### SQL Comment Operator

The payload contained:

```
--
```

This can be used to comment out the remaining SQL statement.

#### Attacker Tool Identification

The HTTP header revealed:

<figure><img src="../.gitbook/assets/image (1)" alt=""><figcaption></figcaption></figure>

This indicates that the request was generated using **sqlmap**, an automated SQL injection testing tool.

The use of sqlmap suggests that the attacker was performing automated vulnerability testing or exploitation attempts.

#### Server Response

The server responded with:

<figure><img src="../.gitbook/assets/image (2)" alt=""><figcaption></figcaption></figure>

#### Analysis of the IP

The attacker’s IP address was identified by examining the IPv4 header of the suspicious HTTP request containing the SQL injection payload.

The malicious request was identified through HTTP traffic analysis in Wireshark.

The packet details were expanded and i was able to get the Source and Destination IP address

I used _http.request.uri contains "union"_ to find suspicious request\
Src (Source) = attacker/client IP\
Dst (Destination) = victim web server IP

#### Attacker IP Address

<figure><img src="../.gitbook/assets/image (3)" alt=""><figcaption></figcaption></figure>

### Interpretation

The response indicates:

* The application encountered an error while processing the injected request.
* The payload affected backend processing.
* Successful extraction of database information was not confirmed from this request.
