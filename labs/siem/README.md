# Mini SIEM Lab (Elastic or Splunk Free)

## Goal
Collect Windows logs (Sysmon) → ship via Elastic Agent/Winlogbeat → detections for:
1) Suspicious PowerShell
2) New local admin added
3) Unsigned binary execution

## Steps (outline)
1. Provision Windows VM + snapshot
2. Install Sysmon with a good config (e.g., SwiftOnSecurity)
3. Install Elastic Agent **or** Winlogbeat
4. Stand up Elastic stack or use Elastic Cloud trial
5. Create 3 rules (KQL or EQL) and test using Atomic Red Team
6. Capture alerts, your triage steps, and remediation notes
7. Export dashboards/panel screenshots (redacted)

## Evidence to commit
- `detections/` (rule exports)
- `dashboards/` (ndjson or screenshots)
- `runbook.md` (your steps, gotchas)
