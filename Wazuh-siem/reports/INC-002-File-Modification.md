# INC-002 — File Integrity Monitoring

**Analyst:** José Zacarés Cobos  
**Environment:** Home SOC Lab  
**Detection source:** Wazuh FIM  

## Executive Summary

This exercise evaluates Wazuh's ability to detect changes to files in a monitored Linux directory. Controlled file creation, modification and deletion are used to validate the monitoring configuration.

## Incident Details

| Field | Observed value |
| --- | --- |
| Date and time | December 11, 2026 – 16:16:37 to 16:16:42 |
| Affected endpoint | Ubuntu-Endpoint (Agent ID: 001) |
| Monitored directory | /opt/soc-lab |
| Affected file | /opt/soc-lab/suspicious.txt |
| Observed event types | 	File creation and file deletion |
| Wazuh rule IDs and levels | 	554 (Level 5), 553 (Level 7) |

## Investigation

1. Verify that the FIM configuration is active and the initial scan has completed.
2. Generate controlled file changes within the test directory.
3. Review the resulting Wazuh alerts and affected file paths.
4. Compare previous and current file content or hashes when available.
5. Determine whether the changes correspond to the authorized simulation.

## Evidence

![File integrity events](../screenshots/06-fim-events.png)

## Recommended Response

- Confirm whether the modification was authorized.
- Review related user activity, permissions and change records when available.
- Restore the approved configuration and escalate unexpected changes when appropriate.

## Conclusion

Wazuh File Integrity Monitoring successfully detected file creation and deletion activities within the monitored directory /opt/soc-lab, generating alerts associated with rule IDs 554 and 553.

The investigation identified the affected endpoint, the affected file, and the chronological sequence of events.

In a production environment, unauthorized file creation or deletion could indicate malicious activity, malware deployment, data destruction, or attempts to remove evidence.

No file content modification or content difference was captured during this simulation, and no actual system compromise was established.

This laboratory demonstrated the effectiveness of Wazuh FIM in detecting filesystem changes and providing visibility into potentially unauthorized activities.
