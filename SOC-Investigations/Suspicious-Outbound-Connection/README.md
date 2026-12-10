
# Suspicious Outbound Connection Investigation

## Case Summary

A high-severity firewall alert was generated after an internal endpoint attempted to access a blacklisted external URL.

**Time of Activity:** 10 December 2026, 10:58:35  
**Source IP:** `10.20.2.17`  
**Destination IP:** `67.199.248.11`  
**Destination Port:** `80`  
**Protocol:** `TCP`  
**Application:** `web-browsing`  
**Firewall Action:** `blocked`  
**Firewall Rule:** `Blocked Websites`  
**Classification:** **True Positive**  
**Escalation:** **Yes**

---

## Affected Entities

- Internal endpoint: `10.20.2.17`
- External destination: `67.199.248.11`
- External URL: `http://bit.ly/3sHkX3da12340`

---

# Investigation Process

## 1. Network Connection Review

I reviewed the alert and identified an outbound web connection from internal endpoint `10.20.2.17` to external destination `67.199.248.11`.

The request involved a shortened external URL. Because the destination represented the primary indicator associated with the alert, I proceeded with reputation analysis before reaching a verdict.

The firewall had already blocked the connection under the `Blocked Websites` rule.

---

## 2. Indicator Enrichment

I submitted the URL to **TryDetectThis** for reputation analysis.

**Result:** `MALICIOUS`

This finding supported the original firewall detection and increased confidence that the alert represented genuine suspicious activity rather than benign web traffic.

---

## 3. SIEM Correlation

I searched the SIEM for network activity related to the alert.

The SIEM returned a matching firewall event confirming:

- Source IP `10.20.2.17` attempted to access the same URL.
- The destination IP was `67.199.248.11`.
- The traffic used `TCP/80`.
- The `Blocked Websites` firewall rule was applied.
- The connection attempt was blocked.

The SIEM evidence therefore corroborated the network activity described by the original alert.

---

# Analyst Assessment

The investigation identified two pieces of supporting evidence:

1. Reputation analysis classified the URL as **malicious**.
2. SIEM telemetry independently confirmed that the internal endpoint attempted to communicate with the same destination and that the firewall blocked the request.

Based on these findings, I classified the alert as a **True Positive**.

An important distinction in this investigation was that a blocked connection does not automatically constitute a False Positive.

In this case, the detection correctly identified suspicious activity. The firewall successfully preventing the connection represents successful prevention, rather than an incorrect detection.

---

# Verdict

**True Positive – Connection Blocked**

The endpoint attempted to access a URL classified as malicious, and the SIEM confirmed the associated outbound connection attempt.

The firewall successfully blocked the request.

The available evidence does **not**, however, establish that the endpoint was compromised or that communication with the external destination succeeded.

---

# Reason for Escalation

I would escalate the alert for further endpoint investigation.

Although the network connection was blocked, the investigation has not yet established **why `10.20.2.17` attempted to access the malicious URL**.

Further investigation is required to determine the process, application, user activity or other event responsible for generating the request and whether additional suspicious activity exists on the endpoint.

---

# Recommended Remediation & Investigation Actions

- Identify the user associated with `10.20.2.17` at the time of the activity.
- Determine which process, browser or application initiated the request.
- Review endpoint and network activity immediately before and after the connection attempt.
- Check for additional connections involving related URLs, domains or IP addresses.
- Determine how the malicious URL reached the endpoint, such as through email, browser activity, document content or another application.
- Review the endpoint for additional indicators of compromise.
- Consider endpoint containment if subsequent investigation identifies evidence of compromise.

---

# Attack Indicators

| Type | Indicator |
|---|---|
| URL | `http://bit.ly/3sHkX3da12340` |
| External IP | `67.199.248.11` |
| Destination Port | `TCP/80` |

### Entity Under Investigation

`10.20.2.17` is recorded separately as the affected internal endpoint rather than automatically treating it as a malicious indicator.

---

# Investigation Limitations

The evidence reviewed confirms:

- An outbound connection attempt occurred.
- The destination URL was classified as malicious during reputation analysis.
- The firewall successfully blocked the connection.

The evidence reviewed does **not**, by itself, confirm:

- Successful communication with the destination
- Malware execution
- Endpoint compromise
- Credential theft
- Persistence
- Data exfiltration

Additional endpoint investigation would be required before making any of these conclusions.

---

# Analyst Takeaway

This investigation reinforced the importance of separating **detection, prevention and compromise**.

A security control successfully blocking malicious activity does not make an alert a False Positive. At the same time, identifying a malicious destination does not automatically prove that the affected endpoint has been compromised.

The appropriate conclusion should remain limited to what the available evidence supports:

**A malicious outbound connection was attempted, the firewall detected and blocked it, and further endpoint investigation is required to determine the cause.**

---

## Skills Demonstrated

`Alert Triage` `SIEM Analysis` `IOC Enrichment` `Network Analysis` `Threat Intelligence` `Firewall Analysis` `True Positive Classification` `Incident Escalation` `SOC Reporting`

**Lab Environment:** TryHackMe SOC Simulator
