# INC-001 — SSH Authentication Failures

**Analyst:** José Zacarés Cobos  
**Environment:** Home SOC Lab  
**Detection source:** Wazuh SIEM  
**Status:** Pending validation — controlled simulation

## Executive Summary

This exercise evaluates the detection of repeated failed SSH authentication attempts against a monitored Linux endpoint. The objective is to determine whether the activity is consistent with a possible brute-force attempt and assess whether any successful authentication followed.

## Incident Details

| Field | Observed value |
| --- | --- |
| Date and time | December 9, 2026 – 21:20:35 to 21:20:45 |
| Affected endpoint | Ubuntu-Endpoint |
| Source IP | 192.168.56.1 |
| Target account | analyst |
| Wazuh rule ID and level | 5760 - 5 |
| Number of observed failures | 3 |
| Agent ID |	001 |
| Rule description | sshd: authentication failed |
| Attack type | Simulated SSH password guessing |
| MITRE ATT&CK technique | T1110.001 – Password Guessing |
| Additional MITRE technique |T1021.004 – SSH |

## Investigation

1. Review the SSH authentication logs and related Wazuh alerts.
2. Identify the source IP, targeted account and time window.
3. Determine whether failures were repeated or correlated by Wazuh.
4. Check for successful logins and other related activity in the available logs.
5. Assess whether T1110 (Brute Force) is supported by the evidence.

## Evidence

<!-- Uncomment once the actual screenshot is uploaded:
![SSH alert details](../screenshots/05-ssh-alert-details.png)
-->

## Recommended Response

- Verify whether the source IP and account are authorized.
- Consider restricting SSH access and enforcing key-based authentication.
- Escalate if unauthorized successful access or other compromise indicators are identified.

## Conclusion

Pending validation. Document the observed outcome, severity assessment, limitations and whether the simulation can be closed. Do not equate missing evidence with proof that no compromise occurred.
