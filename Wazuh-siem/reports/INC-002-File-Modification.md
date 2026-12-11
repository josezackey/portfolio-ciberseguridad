# INC-002 — File Integrity Monitoring

**Analyst:** José Zacarés Cobos  
**Environment:** Home SOC Lab  
**Detection source:** Wazuh FIM  
**Status:** Pending validation — controlled simulation

## Executive Summary

This exercise evaluates Wazuh's ability to detect changes to files in a monitored Linux directory. Controlled file creation, modification and deletion are used to validate the monitoring configuration.

## Incident Details

| Field | Observed value |
| --- | --- |
| Date and time (include timezone) | TBD |
| Affected endpoint | TBD |
| Monitored directory | /opt/soc-lab |
| Modified file | TBD |
| Observed event types | TBD |
| Wazuh rule IDs and levels | TBD |
| Content difference captured | TBD |

## Investigation

1. Verify that the FIM configuration is active and the initial scan has completed.
2. Generate controlled file changes within the test directory.
3. Review the resulting Wazuh alerts and affected file paths.
4. Compare previous and current file content or hashes when available.
5. Determine whether the changes correspond to the authorized simulation.

## Evidence

<!-- Uncomment after uploading your screenshots:
![FIM events](../screenshots/06-fim-events.png)
![File content changes](../screenshots/07-file-changes.png)
-->

## Recommended Response

- Confirm whether the modification was authorized.
- Review related user activity, permissions and change records when available.
- Restore the approved configuration and escalate unexpected changes when appropriate.

## Conclusion

Pending validation. Record the changes detected, any missing events, and the final incident classification based on the actual evidence.
