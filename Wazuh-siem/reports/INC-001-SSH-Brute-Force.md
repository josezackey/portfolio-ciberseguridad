# INC-001 — SSH Authentication Failures

**Analyst:** José Zacarés Cobos  
**Environment:** Home SOC Lab  
**Detection source:** Wazuh SIEM  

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

![SSH alerts](../screenshots/04-ssh-alerts.png)

## Recommended Response

- Verify whether the source IP and account are authorized.
- Consider restricting SSH access and enforcing key-based authentication.
- Escalate if unauthorized successful access or other compromise indicators are identified.

## Conclusion

The simulated SSH password-guessing activity was successfully detected by Wazuh, generating three authentication failure alerts associated with rule ID 5760.

The investigation identified a common source IP address and target account, indicating a pattern consistent with repeated authentication attempts.

Although no successful authentication was observed in the filtered events, this type of activity could potentially lead to unauthorized access if weak credentials were used. The available evidence was insufficient to confirm a brute-force attack or system compromise.

This laboratory demonstrated the effectiveness of Wazuh in detecting suspicious authentication activity and supporting security incident investigations.
