# INC-003 — Phishing Email Investigation

**Analyst:** José Zacarés Cobos  
**Environment:** Home SOC Lab  
**Detection source:** Simulated user-reported email  
**Incident type:** Phishing  
**Environment classification:** Authorized simulation  

## Executive Summary

This laboratory simulates the investigation of a suspicious email reported to a Security Operations Center (SOC).

The email contains simulated indicators of phishing, including social engineering techniques, sender domain discrepancies, email authentication failures and a suspicious external URL.

The objective is to analyze the email, identify relevant indicators, assess the potential impact and recommend appropriate incident response actions.

## Incident Details

| Field | Observed value |
| --- | --- |
| Email timestamp | December 14, 2026 – 10:30 CET (simulated) |
| Analysis date | December 14, 2026 - 16:30 CET |
| Subject | Urgent account verification [LAB] |
| Sender | support@northstar.example.com |
| Recipient | analyst@example.org |
| Reply-To | notification@review.example.net |
| Source IP | 192.0.2.45 |
| SPF | Fail (simulated) |
| DKIM | None (simulated) |
| DMARC | Fail (simulated) |
| Attachments | None |
| Potential attack objective | Credential harvesting |
| MITRE ATT&CK | T1566.002 – Spearphishing Link |
| Potential severity | Medium |
| Sample SHA-256 | 7744662EE2AFE9AC1C24DFBF3C47ABE6D2309100E96AB2504F081CF80AE9B497 |
| Verdict | Simulated phishing email |
| Compromise confirmed | No |

## Investigation

### 1. Initial Email Triage

The email was reviewed for common social engineering indicators, including urgency, account suspension threats and an unexpected account verification request.

### 2. Email Header Analysis

The investigation identified a discrepancy between the displayed sender domain and the Reply-To and Return-Path domains.

The source IP address was extracted from the simulated Received header.

### 3. Authentication Analysis

The Authentication-Results header contained simulated SPF and DMARC failures, while no DKIM signature was recorded.

These findings represent indicators consistent with potential email spoofing. No live authentication validation was performed.

### 4. URL Analysis

A suspicious destination was identified:

`hxxps://review[.]example[.]net/account`

The destination domain differs from the displayed sender domain.

The URL was analyzed statically and was not accessed.

### 5. Indicators of Compromise

Relevant indicators were extracted and documented, including email addresses, domains, an IP address, a URL and the SHA-256 fingerprint of the email sample.

[View extracted indicators](../iocs/indicators.csv)

All indicators are synthetic and intended exclusively for training purposes.

### 6. MITRE ATT&CK Mapping

- T1566 — Phishing.
- T1566.002 — Spearphishing Link.

No user interaction, malicious execution or credential compromise was observed.

## Evidence

### Email Sample

![Email sample](../screenshots/01-email-sample.png)

### Email Headers

![Email headers](../screenshots/02-email-headers.png)

### Authentication Results

![Authentication results](../screenshots/03-authentication-results.png)

### URL Analysis

![URL analysis](../screenshots/04-url-analysis.png)

### SHA-256 Calculation

![File hash](../screenshots/05-file-hash.png)

### Indicator Extraction

![IOC extraction](../screenshots/06-ioc-extraction.png)

## Recommended Response

In a real production environment, the following actions would be recommended:

- Quarantine the suspicious email.
- Search for similar messages across the organization.
- Validate sender domains and URLs using threat intelligence sources.
- Block confirmed malicious indicators where appropriate.
- Investigate whether recipients interacted with the message.
- Reset affected credentials and revoke active sessions if credential compromise is suspected.
- Review authentication logs for suspicious activity.
- Escalate confirmed compromise to the incident response team.

## Conclusion

The investigation identified multiple indicators consistent with phishing, including social engineering techniques, sender domain discrepancies, simulated email authentication failures and a suspicious external URL.

The suspected objective was credential harvesting. However, no credential submission, malicious execution or system compromise was observed.

This laboratory demonstrated practical skills in email triage, header analysis, authentication result interpretation, static URL analysis, indicator extraction, MITRE ATT&CK mapping and incident documentation.

The investigation was performed using a synthetic email sample in a controlled environment. Live threat intelligence validation and real-world email authentication testing were outside the scope of this exercise.
