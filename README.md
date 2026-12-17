# SOC Automation Home Lab — Wazuh & Shuffle SOAR

## Project overview

I built this project while learning how a SOC uses automation to detect and investigate security events. I wanted to go beyond collecting logs and understand how a SIEM, SOAR platform and threat intelligence service work together.

I also explored active response using PowerShell and Windows Firewall. This is a controlled learning lab, not a production SOC. The detection, file enrichment and email notification are documented in a completed test; the response prototypes need separate validation.

## Lab architecture

![SOC automation lab architecture](home-lab-pipeline.png)

Windows 11 and Sysmon provide endpoint telemetry to Wazuh. For my documented detection, Shuffle receives the relevant alert, extracts the SHA-256 hash, queries VirusTotal and sends an enriched email to the analyst.

## Technologies

| Tool | Purpose |
|---|---|
| Wazuh 4.7.5 | Endpoint monitoring and custom detection |
| Windows 11 and Sysmon | Process creation telemetry |
| Shuffle SOAR | Alert processing and automation |
| VirusTotal API | File reputation enrichment |
| PowerShell and batch scripting | Active response prototypes |
| Windows Firewall | Experimental temporary outbound blocking |
| MITRE ATT&CK | Detection technique mapping |

## What I worked on

### Custom detection

I worked on a custom Wazuh rule to identify the execution of Mimikatz, a tool associated with credential dumping. In my documented test, rule 100003 matched Sysmon's OriginalFileName metadata, generated a level 12 alert and mapped to MITRE ATT&CK T1003.

I learned that a filename is not enough to identify malicious activity. Embedded metadata and file hashes provide additional context, but the detection does not prove that credential dumping succeeded.

[Detection documentation](100003-process-create.md)

### Automation and threat intelligence

I integrated Wazuh with Shuffle to receive the selected rule's alerts, extract SHA-256 from the Sysmon hash string, query VirusTotal and send an email with host, user, hash and reputation findings.

![Shuffle workflow](Docs/Shuffel%20Workflow.png)

### Investigation and test results

On September 30, 2026, I performed an authorized test in my isolated Windows lab.

| Evidence | Result |
|---|---|
| Wazuh rule | 100003, level 12 |
| MITRE ATT&CK | T1003 |
| VirusTotal report | 16 malicious detections; reputation score -118 |
| Analyst notification | Received |
| Assessment | True positive for test binary execution |
| Containment | Not performed in this case |

I also reviewed a process access alert and identified that PowerShell had opened a handle to the test process, not that the test process had accessed LSASS. This helped me understand why reviewing the actual event fields matters before concluding that an attack succeeded.

[Full case report](Cases-T1003.md)

### Active response exploration

I explored custom response scripts for process termination, IP reputation checks, temporary outbound firewall blocking and analyst-initiated response. The published response configurations and scripts are historical learning examples, not verified final deployment files. The rule IDs differ from the documented detection, and the scripts need input handling, target identification and timeout validation. I have not established end-to-end containment or IP blocking from the documented case.

## Project evidence

| Item | Link |
|---|---|
| Lab architecture | [Diagram](home-lab-pipeline.png) |
| Wazuh alert | [Screenshot](Docs/alert%20in%20wazuh%20manager.png) |
| Shuffle workflow | [Screenshot](Docs/Shuffel%20Workflow.png) |
| Analyst email | [Screenshot](Docs/alert%20via%20email.png) |
| Active response exploration | [Email response screenshot](Docs/Active%20Response%20via%20Email.png) |
| Case management exploration | [TheHive screenshot](Docs/Alerts%20in%20TheHive.png) |
| Historical configuration examples | [Configs](Configs/) |
| Historical response scripts | [Scripts](Scripts/) |

## What I learned

This project helped me understand how endpoint logs become security alerts and how SOAR can reduce repetitive enrichment tasks. I also learned to separate a detection from a confirmed compromise, review process relationships and make a response decision based on evidence.

I still need to improve detection tuning, validate the response scripts and document additional use cases.

## Status and next steps

The documented process detection, file reputation enrichment and email notification are complete for the authorized test. Active response and IP reputation workflows remain learning-stage prototypes requiring separate verification.

I have recorded the configuration discrepancies, technical limitations and planned validation work in my [follow-up checklist](TODO.md). I intend to use these findings to improve the next iteration of my lab.
