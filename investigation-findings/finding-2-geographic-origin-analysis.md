---
description: >-
  To determine the geographical origin and network ownership associated with the
  attacker’s IP address identified during the investigation.
---

# 📄 Finding 2 - Geographic Origin Analysis

### Investigation Process

After identifying the attacker’s source IP address from the suspicious HTTP request, the IP address was analyzed using **AbuseIPDB** to obtain geolocation information, ISP details, and WHOIS registration data.

The identified attacker IP address was:

_**111.224.250.131**_

***

### AbuseIPDB Analysis

The IP lookup provided the following information:

<table data-search="false"><thead><tr><th>Attribute</th><th>Details</th></tr></thead><tbody><tr><td>IP Address</td><td>111.224.250.131</td></tr><tr><td>ISP</td><td>CHINANET Hebei Province Network</td></tr><tr><td>Usage Type</td><td>Fixed Line ISP</td></tr><tr><td>Domain Name</td><td>chinatelecom.cn</td></tr><tr><td>Country</td><td>China</td></tr><tr><td>City</td><td>Shijiazhuang, Hebei</td></tr><tr><td>Abuse Reports</td><td>0</td></tr><tr><td>Abuse Confidence Score</td><td>0%</td></tr></tbody></table>

***

### WHOIS Information

The WHOIS information associated with the IP address revealed:

<figure><img src="../.gitbook/assets/image (4)" alt=""><figcaption></figcaption></figure>

```
Network Name: CHINANET-HEOrganization: CHINANET Hebei Province NetworkProvider: China TelecomCountry: CN (China)
```

The registered IP range was:

```
111.224.0.0 - 111.227.255.255
```

The registered abuse contact was:

```
anti-spam@chinatelecom.cn
```

***

### Analysis

The attacker IP address:

```
111.224.250.131
```

was traced to the **CHINANET Hebei Province Network**, operated by **China Telecom**.

The geographical information indicates that the source of the suspicious activity originated from:

```
Shijiazhuang, Hebei, China
```

Although the IP address was not previously reported as malicious on AbuseIPDB, it was identified as an IOC because it was associated with suspicious web activity involving a SQL injection attempt.

***

### Indicator of Compromise (IOC)

<table data-search="false"><thead><tr><th>IOC Type</th><th>Value</th></tr></thead><tbody><tr><td>IP Address</td><td>111.224.250.131</td></tr><tr><td>Country</td><td>China</td></tr><tr><td>Region</td><td>Hebei</td></tr><tr><td>City</td><td>Shijiazhuang</td></tr><tr><td>ISP</td><td>CHINANET Hebei Province Network</td></tr><tr><td>Domain</td><td>chinatelecom.cn</td></tr><tr><td>ASN</td><td>AS4134</td></tr></tbody></table>

***

### Evidence

**AbuseIPDB IP lookup result showing attacker geolocation and network information**

<figure><img src="../.gitbook/assets/image (5)" alt=""><figcaption></figcaption></figure>
