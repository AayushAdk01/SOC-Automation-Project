# Case study — T1003 process execution

- **Date:** September 30, 2026, 14:27 UTC
- **Severity:** High (Wazuh level 12)
- **Status:** Closed — true positive for authorized lab execution
- **Scope:** Isolated Windows lab; no production systems
- **Technique mapping:** MITRE ATT&CK T1003

## Summary

During an authorized lab test, the test binary was launched from PowerShell. Wazuh rule 100003 matched Sysmon OriginalFileName metadata and generated a level 12 alert.

## Observables

| Field | Recorded value |
|---|---|
| Host | DESKTOP-IL14NGD |
| User | Employee1 |
| Image | mimikatz.exe |
| Child PID | 8240 |
| Parent image | powershell.exe |
| Parent PID | 10948 |
| SHA-256 | 61C0810A23580CF492A6BA4F7654566108331E7A4134C968C2D6A05261B2D8A1 |

## Enrichment and notification

VirusTotal returned a file report with 16 malicious detections and a reputation score of -118 at the time of testing. Shuffle sent an email containing the rule, host, user, SHA-256 and malicious detection count.

![Recorded analyst email](https://github.com/user-attachments/assets/4be18cdd-5244-4f1c-95f1-29f52ab489f7)

## Investigation and decision

The additional Event ID 10 / rule 100012 alert represented PowerShell opening a handle to the test process. It did not establish that the test process accessed LSASS.

I classified the original process execution detection as a true positive for the authorized test. Successful credential dumping was not established. No containment was performed in this case.

## Follow-up

See [detection notes](100003-process-create.md) for the detection scope and remaining validation requirements. The historical response configuration examples are not proof of the configuration used in this test.
