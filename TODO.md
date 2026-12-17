# Follow-up checklist — SOC Automation lab

Reviewed December 17, 2026. This is a learning project, not a production deployment. The documented September 30 test confirms detection, file enrichment and email notification; it does not establish successful credential dumping or containment.

## Repository cleanup
- [x] Clarify verified results versus experimental features in README.
- [x] Record the rule 100002/100003 discrepancy and response limitations.
- [ ] Review all screenshots and Git history for secrets, webhook URLs, credentials and unnecessary personal details. Rotate any exposed secrets before relying on redaction.
- [ ] Recover final deployed configurations, scripts and sanitized Shuffle workflow export; compare with these historical examples.
- [ ] Standardize file names and directory structure after recovering the originals; check links.

## Priority 1 — Detection configuration
- [ ] Export the actual deployed rule 100003 and its parent rule from the Wazuh 4.7.5 manager; verify rule ID, decoded field name, severity and MITRE mapping against a sanitized alert.
- [ ] Determine whether rule 100002 is an earlier iteration, a separate rule or a transcription error; do not blindly renumber it.
- [ ] Validate XML syntax and use the version-appropriate Wazuh rule-testing facility with saved benign/lab events. Record positive and negative test results.
- [ ] Confirm which rule is routed to Shuffle and which (if any) is mapped to active response.

## Priority 2 — Active response (isolated lab only)
- [ ] Review the Wazuh 4.x active-response JSON/stdin protocol, command configuration, executable placement and timeout behavior against the installed version.
- [ ] Replace path-only process matching with carefully scoped, validated event-to-process identification; guard against unintended termination. Test with harmless fixtures before any controlled security test.
- [ ] Validate process response separately and record before/after state, intended target, outcome and logs.
- [ ] Validate IP enrichment and the alert-to-response decision path; use a harmless test destination and a safe allowlist.
- [ ] Correct the response lifecycle so one component owns timing; verify creation and removal of the intended firewall rule, including duplicate and failure handling.
- [ ] Decide whether inbound blocking is needed; the current example is outbound only.
- [ ] Verify analyst approval/one-click response separately and document authorization and audit evidence.

## Priority 3 — Evidence and documentation
- [ ] Document TheHive case creation and integration, if actually implemented.
- [ ] Export sanitized alert, workflow execution, enrichment and notification evidence for the tested rule.
- [ ] Document each response test separately with expected versus observed result; mark failures and gaps.
- [ ] Expand detection coverage and false-positive testing.
- [ ] Update README claims only after validating each capability.

## Job-application scope
I can already showcase the documented custom detection, Wazuh–Shuffle integration, SHA-256 enrichment, email notification and evidence-based triage. I will describe active response as a prototype until separately validated.

Reference: [Wazuh active-response documentation and 4.x migration notes](https://documentation.wazuh.com/current/user-manual/capabilities/active-response/migrating-active-response-scripts.html). Use documentation matching the installed version.
