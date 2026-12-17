
# SOC Automation Home Lab — Wazuh & Shuffle SOAR

## Project Overview

I built this project while learning how Security Operations Centers (SOCs) use automation to detect, investigate and respond to security events.

My goal was to understand how different security tools communicate with each other and how automation can reduce some of the repetitive tasks performed by SOC analysts.

Instead of only collecting security logs, I wanted to take the process further by creating custom detection rules, enriching alerts with threat intelligence, sending automated notifications and exploring active response capabilities.

All testing was performed in my own controlled lab environment for educational purposes.

## Lab Architecture

![SOC Automation Lab Architecture](home-lab-pipeline.png)

The lab connects a Windows endpoint to Wazuh for security monitoring, Shuffle for workflow automation and VirusTotal for threat intelligence enrichment.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Wazuh 4.7.5 | SIEM, endpoint monitoring and custom detection |
| Shuffle SOAR | Security workflow automation |
| Windows 11 | Monitored endpoint and testing environment |
| Sysmon | Windows process and security telemetry |
| VirusTotal API | File reputation and threat intelligence |
| PowerShell | Custom active response scripts |
| Batch scripting | Launching response scripts |
| Windows Firewall | Temporary network blocking |
| MITRE ATT&CK | Mapping detections to known attack techniques |

## What I Worked On

### 1. Endpoint Monitoring and Custom Detection

I configured a Windows endpoint to generate process creation events using Sysmon and forward them to the Wazuh manager.

I then worked on custom detection rules to identify the execution of Mimikatz, a tool associated with credential dumping.

My documented detection, rule 100003, uses the OriginalFileName field from Sysmon process creation events rather than relying only on the executable's current filename.

The rule generates a level 12 alert and maps the detection to MITRE ATT&CK technique T1003 — OS Credential Dumping.

While working on this detection, I learned why relying only on filenames is not enough and why additional process information and file hashes are useful during an investigation.

[Custom detection documentation](100003-process-create.md)

### 2. Security Automation with Shuffle SOAR

I integrated Wazuh with Shuffle to automate parts of the alert investigation process.

For my documented process detection, the workflow:

- Receives the relevant Wazuh alert.
- Extracts the SHA-256 file hash from Sysmon telemetry.
- Queries the VirusTotal API for a file reputation report.
- Collects the threat intelligence results.
- Sends an enriched email notification to the analyst.

This helped me understand how SOAR can collect relevant information automatically before an analyst begins investigating an alert.

![Shuffle Automation Workflow](Docs/Shuffel%20Workflow.png)

### 3. Threat Intelligence Integration

I integrated VirusTotal to enrich security alerts with additional information.

During my documented Mimikatz detection test, VirusTotal returned a file report containing 16 malicious detections and a reputation score of -118.

I used this information alongside the original Wazuh alert to understand the activity rather than treating the reputation score as the only evidence.

I also explored IP reputation checks for suspicious network connections. Further end-to-end validation of this workflow is needed.

### 4. Active Response

I worked on custom PowerShell and batch scripts to explore how Wazuh can respond to detected security events.

The response configurations include:

- Terminating processes associated with Mimikatz.
- Creating temporary outbound Windows Firewall blocking rules.
- Removing temporary firewall rules after 10 minutes.
- Exploring analyst-initiated response through email.

The response scripts and configuration examples are included in this repository.

These are learning-stage implementations. I still need to improve how the scripts receive alert information and document separate tests for successful containment and firewall rule removal.

[Response scripts](Scripts/Powershell%20Scripts.txt)

## Detection and Investigation Case Study

On September 30, 2026, I performed an authorized Mimikatz execution test on my isolated Windows lab endpoint.

### Investigation Results

| Field | Observation |
|---|---|
| Detection rule | 100003 |
| Alert level | 12 |
| Detection source | Sysmon process creation |
| MITRE ATT&CK | T1003 — OS Credential Dumping |
| Threat intelligence | VirusTotal file report |
| Malicious detections | 16 |
| Reputation score | -118 |
| Notification | Analyst email received |
| Final assessment | True positive — authorized lab test |
| Containment | Not performed in this case |

During the investigation, I also examined a process access alert.

Initially, the event could appear related to credential dumping. After reviewing the available process information, I identified that PowerShell was opening a handle to the test process rather than the test process accessing LSASS.

This helped me understand the importance of examining individual event fields before reaching a conclusion.

The detection confirmed the execution of the test binary. It did not establish successful credential dumping.

[Full investigation report](Cases-T1003.md)

## Project Evidence

| Evidence | Documentation |
|---|---|
| Lab architecture | [Network diagram](home-lab-pipeline.png) |
| Wazuh alert | [Detection screenshot](Docs/alert%20in%20wazuh%20manager.png) |
| Shuffle automation | [Workflow screenshot](Docs/Shuffel%20Workflow.png) |
| Analyst notification | [Email screenshot](Docs/alert%20via%20email.png) |
| Active response | [Email response screenshot](Docs/Active%20Response%20via%20Email.png) |
| Case management | [TheHive screenshot](Docs/Alerts%20in%20TheHive.png) |
| Configuration examples | [Wazuh configurations](Configs/) |
| Response scripts | [PowerShell and batch scripts](Scripts/) |

## What I Learned

Before building this project, I understood the basic purpose of SIEM and SOAR tools, but I wanted to see how they actually work together.

Working on this lab helped me understand:

- How endpoint telemetry reaches a SIEM.
- How custom detection rules generate security alerts.
- How SOAR workflows process and enrich alerts.
- How file hashes can support threat investigations.
- How automated notifications can assist SOC analysts.
- How active response scripts can support containment.
- Why an alert is not always proof of a successful attack.
- Why reviewing evidence is important before escalating or responding to an incident.

One of my biggest learnings was understanding the difference between detecting a suspicious process and proving that the process successfully performed a malicious action.

## Limitations and Future Improvements

This is a student learning project, not a production SOC implementation.

Some areas I would like to improve are:

- Validate and standardize the exported Wazuh configuration files.
- Improve process identification in the active response scripts.
- Complete end-to-end IP reputation and blocking tests.
- Verify firewall rule creation and removal.
- Expand detection coverage beyond a single process-based use case.
- Improve false-positive handling and detection tuning.
- Document case management integration in more detail.
- Add separate test evidence for each active response workflow.

## Project Status

The process detection, file reputation enrichment and automated email notification workflow have been tested and documented.

I have also explored additional response automation capabilities that require further validation and improvement.

I built this project as part of my hands-on learning toward becoming a SOC analyst, and I plan to continue improving it as I gain more experience in security operations, detection engineering and incident response.
