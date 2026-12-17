# Custom Wazuh Detection — Mimikatz Process Execution (Rule 100003)

## Objective

While building my SOC automation lab, I wanted to understand how endpoint activity becomes a security alert and how that alert can be enriched automatically before an analyst investigates it.

For this exercise, I focused on detecting the execution of Mimikatz, a tool associated with credential dumping. All testing was performed in my isolated Windows lab for educational purposes.

## 1. Detection overview

| Field | Configuration recorded during the test |
|---|---|
| Endpoint | Windows 11 |
| Telemetry source | Sysmon Event ID 1 (Process Creation) |
| SIEM | Wazuh |
| Custom rule ID | 100003 |
| Alert level | 12 |
| Detection field | OriginalFileName |
| MITRE ATT&CK mapping | T1003 — OS Credential Dumping |
| Automation | Shuffle SOAR |
| Threat intelligence | VirusTotal file reputation |

I used Sysmon to collect process creation events and the Wazuh agent to forward them to the manager. My custom rule built on Wazuh's Sysmon process creation detection and matched the original filename metadata associated with the test binary.

## 2. Why I used OriginalFileName

A file's current name and path can be different from the original filename stored in its executable metadata. I wanted to understand how that metadata could provide additional context during detection.

I also used SHA-256 as another file identifier. Renaming a file without changing its contents does not change its hash, but modifying its contents or embedded metadata can change the hash.

I learned that neither a filename match nor a hash reputation result is enough on its own to establish that credential dumping occurred. This detection is a starting point for investigation, not comprehensive coverage of credential dumping activity.

## 3. Alert enrichment workflow

After configuring the detection, I connected Wazuh to Shuffle Cloud. For this documented workflow, I forwarded alerts for rule 100003 rather than sending every Wazuh alert.

```mermaid
flowchart TD
    A[Windows endpoint] --> B[Sysmon process creation event]
    B --> C[Wazuh agent and manager]
    C --> D[Custom rule 100003]
    D --> E[Shuffle SOAR]
    E --> F[VirusTotal SHA-256 lookup]
    F --> G[Enriched analyst email]
    G --> H[Analyst review]
```

In Shuffle, I extracted SHA-256 from the combined Sysmon hash field using a regular expression and requested a file reputation report from VirusTotal. The workflow sent an email containing the host, user, hash and malicious detection count.

![Shuffle workflow](Docs/Shuffel%20Workflow.png)

## 4. Controlled validation

On September 30, 2026, at 14:27 UTC, I performed an authorized process execution test in my Windows lab.

| Evidence | Recorded observation |
|---|---|
| Wazuh rule triggered | 100003 |
| Alert level | 12 |
| Technique tag | T1003 |
| Parent process | powershell.exe |
| Parent PID | 10948 |
| Child PID | 8240 |
| VirusTotal malicious detections | 16 |
| VirusTotal reputation score | -118 |
| Automated analyst email | Received |

The VirusTotal values reflect the report returned at the time of the test and may change.

![Recorded analyst email](https://github.com/user-attachments/assets/4be18cdd-5244-4f1c-95f1-29f52ab489f7)

The recorded results demonstrate that the process detection, hash enrichment and analyst notification workflow worked for this particular test.

## 5. Investigation and analyst decision

While reviewing the alerts, I noticed an additional Sysmon Event ID 10 (Process Access) associated with Wazuh rule 100012.

After reviewing the process relationship, I identified that PowerShell had opened a handle to the test process. This was not evidence of the test process accessing LSASS.

I classified the original alert as a true positive for authorized execution of the test binary and closed the case. I did not establish successful credential dumping, and no containment was performed during this test.

[Full investigation report](Cases-T1003.md)

## 6. Limitations and configuration status

The exact deployed XML for rule 100003 and the exported Shuffle workflow have not been recovered into this repository. The historical configuration examples in [Configs](Configs/) refer to rule 100002 and should not be treated as the verified configuration for this exercise.

This test demonstrates one detection and enrichment use case. It does not establish detection coverage across all credential dumping methods, false-positive rates, or successful automated process termination.

My next steps are to recover the deployed rule, validate its configuration, test benign events for false positives and document active response validation separately.

[Follow-up checklist](TODO.md)

## 7. What I learned

This exercise helped me understand the difference between collecting process telemetry, generating a detection and investigating the activity behind an alert.

I also learned how threat intelligence enrichment can reduce repetitive analyst tasks, and why it is important to review process relationships and event details instead of relying only on an alert's severity or MITRE ATT&CK tag.

My biggest takeaway was that a detection can be correct even when the suspected attack outcome has not been established.

[Back to project overview](README.md)
