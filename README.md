# NCDL | SOC Investigation Portfolio

![Case 001 — Active Directory Identity Compromise](case-001-cover.png)

**Case 001 · Active Directory privilege escalation and incident response**

An evidence-led investigation from an authorized, isolated home lab. By tracing a privileged-group membership alert back to excessive Active Directory delegation, I demonstrate the reasoning a SOC analyst needs: validate, correlate, assess impact, escalate appropriately, contain and verify.

[**Read the full technical report (PDF)**](NCDL-Case-001.pdf) · [Analyst case notes](analyst-notes.md)

## Incident at a glance

| Assessment | Finding |
|---|---|
| Classification | True positive (controlled lab simulation) |
| Analyst severity | **High** — privileged identity compromise on a DC |
| Detection | Wazuh rule 60159, level 12 |
| Confirmed scope | NCDL-DC01; two affected identities; Domain Admins |
| Root cause | Excessive delegated permission on privileged-group membership |
| Disposition | Accounts contained; identified delegation removed; ACL reviewed |
| Environment | Windows Server 2022 · Active Directory · Wazuh · BloodHound · Kali Linux |

## From alert to decision

```mermaid
flowchart LR
    A["Wazuh alert<br/>4728"] --> B["Validate group<br/>and actor"]
    B --> C["Correlate authentication<br/>4624"]
    C --> D["Identify account creation<br/>4720"]
    D --> E["Assess privilege risk<br/>and escalate"]
    E --> F["Contain identities<br/>and clean up"]
    F --> G["Remove excessive delegation<br/>and verify ACL"]
```

This is the **investigation workflow**, not an exact event-time reconstruction. Windows logon sessions were not conclusively joined by Logon ID.

## Evidence gallery

### 01 — Identifying the privilege exposure

![BloodHound evidence of the AddMember relationship](01-bloodhound-path.png)

*E04 — BloodHound's AddMember relationship helps identify a dangerous authorization path. The report separately verifies the excessive membership permission on Domain Admins.*

### 02 — Detection and alert validation

![Wazuh privileged-group membership alert](02-wazuh-alert.png)

*E08 — Wazuh rule 60159 surfaces privileged-group membership change. Its rule level of 12 is not the same thing as analyst-assessed incident severity.*

| Windows event | What it contributes | Analytical caution |
|---|---|---|
| 4728 | Member added to a security-enabled global group | Check actor, target group, member and authorization |
| 4624 | Successful network authentication | Type 3 / NTLM does not by itself prove WinRM or join two sessions |
| 4720 | User account created | Correlate identity, host and surrounding events |

### 03 — Containment and remediation

![Affected lab identities disabled](03-containment.png)

*E14 — Both affected lab identities were disabled. Subsequent account and membership cleanup is documented in the report.*

![Post-change access control list evidence](04-acl-verification.png)

![Additional post-change access control list evidence](05-acl-verification.png)

*E16–E17 — Post-change ACL review shows the identified excessive delegation is no longer present. A fresh end-to-end low-privilege retest is not evidenced.*

## What this demonstrates

- **Alert triage:** separate detection severity, business impact and incident classification.
- **Investigation:** connect directory permissions, identity telemetry and host context; distinguish an observation from an inference.
- **Incident response:** distinguish containment and account cleanup from fixing the cause.
- **Detection mindset:** identify useful enrichment fields, baselining and correlation opportunities.
- **Evidence discipline:** record what the artifacts establish and what they do not.

## MITRE ATT&CK mapping

| Technique | Case relevance |
|---|---|
| T1078.002 | Domain accounts (assumed valid account at exercise start) |
| T1087.002 | Domain account discovery |
| T1069.002 | Domain group discovery |
| T1098.007 | Additional local or domain groups |
| T1021.006 | Windows Remote Management |
| T1059.001 | PowerShell |
| T1136.002 | Domain account creation |

See the full report for supporting evidence and scope. The exercise assumes valid starting credentials; their acquisition is outside scope.

## Next steps

Proposed improvements, not implemented or validated in this exercise:

- Correlate privileged membership, account creation and authentication within a defined window; use SID, actor, host and session identifiers.
- Alert on unapproved modifications to privileged-group ACLs.
- Retest the permission path with a fresh low-privilege identity after remediation and review residual sessions.
- Retain native event exports, timestamps and hashes for a stronger evidence record.

## Repository

- [Case 001 technical report](NCDL-Case-001.pdf) — complete original 15-page report with 17 evidence exhibits.
- [Analyst notes](analyst-notes.md) — triage decision, evidence interpretation, response and verification.
- [Evidence gallery](#evidence-gallery) — selected original screenshots and case cover.

**Author:** Norah · N1CYS | Cybersecurity portfolio

This work documents an authorized home-lab simulation, not a production incident. It is shared for defensive security education. Screenshots are report exhibits, not native forensic exports; no real customer or employer environment is represented.
