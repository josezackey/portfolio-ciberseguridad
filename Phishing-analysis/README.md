# Phishing Email Investigation Lab

**Author:** José Zacarés Cobos  
**Focus:** SOC Analyst | Blue Team | Email Security  
**Certification:** CompTIA Security+

## Project Overview

This project documents a controlled phishing email investigation designed to develop practical skills in SOC operations, email security, threat detection and incident response.

The laboratory simulates the investigation of a suspicious email using static analysis, email header inspection, authentication result interpretation and indicator extraction.

## Objectives

- Perform initial phishing email triage.
- Analyze email headers.
- Identify social engineering techniques.
- Interpret SPF, DKIM and DMARC results.
- Extract suspicious email addresses, URLs, domains and IP addresses.
- Calculate SHA-256 file fingerprints.
- Map observed activity to MITRE ATT&CK.
- Document investigation findings and recommend mitigation measures.

## Investigation Workflow

1. Email collection.
2. Initial triage.
3. Header analysis.
4. Authentication analysis.
5. Static URL analysis.
6. Indicator extraction.
7. MITRE ATT&CK mapping.
8. Incident classification.
9. Response recommendations.

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| PowerShell | Header extraction, IOC inspection and hashing |
| Visual Studio Code | Static email inspection |
| SHA-256 | Evidence fingerprinting |
| MITRE ATT&CK | Threat classification |
| GitHub | Technical documentation |

## Investigation Results

The synthetic email sample contains indicators consistent with phishing, including authentication failures, sender domain discrepancies, urgency and an external verification URL.

The suspected attack objective is credential harvesting.

No malicious execution or actual compromise occurred during the exercise.

## Evidence

### Email Header Analysis

![Email header analysis](screenshots/02-email-headers.png)

### Authentication Analysis

![Authentication analysis](screenshots/03-authentication-results.png)

### IOC Extraction

![IOC extraction](screenshots/06-ioc-extraction.png)

## Incident Report

[INC-003 — Phishing Email Investigation](reports/INC-003-Phishing-Email.md)

## Indicators

[Extracted indicators](iocs/indicators.csv)

## Key Findings

| Indicator | Finding | Risk |
| --- | --- | --- |
| Sender mismatch | From and Reply-To domains differ | Medium |
| SPF | Fail (simulated) | Medium |
| DKIM | None (simulated) | Medium |
| DMARC | Fail (simulated) | High |
| Social engineering | Urgency and account suspension | High |
| External URL | Unrelated destination domain | High |
| Attachments | None | N/A |

## Skills Demonstrated

- SOC alert triage
- Phishing investigation
- Email security
- Email header analysis
- SPF, DKIM and DMARC interpretation
- Static URL analysis
- Indicator extraction
- MITRE ATT&CK mapping
- Incident response documentation

## Security and Ethical Considerations

All activities were performed using a synthetic email sample and reserved documentation domains and IP addresses.

No phishing emails were distributed, no malicious links were accessed and no credentials were collected.

## References

- [Microsoft — Email Authentication](https://learn.microsoft.com/en-us/defender-office-365/email-authentication-about)
- [MITRE ATT&CK — Phishing](https://attack.mitre.org/techniques/T1566/)
- [IANA — Reserved Domains](https://www.iana.org/domains/reserved)
