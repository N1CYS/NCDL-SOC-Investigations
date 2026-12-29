# Case 001 — Analyst decision record

**Scenario:** Authorized Active Directory home lab | **Analyst verdict:** True positive | **Severity:** High

## Triage decision

The SIEM alert concerns a change to a highly privileged group on a domain controller. Validate the affected identity, actor, group and host; check whether the change was an approved administrative action. In the controlled case, excessive delegated rights allow the initial low-privileged identity to modify Domain Admins membership. This matters because the affected security boundary is domain administration, not simply one endpoint or a failed login.

## Evidence interpretation

| Evidence | Observation | Decision or limitation |
|---|---|---|
| E04–E05 | BloodHound relationship and delegated permission evidence | Investigate the membership authorization path |
| E08–E09 | Wazuh privileged-group alert and Windows 4728 | Validate the actor, target member and privileged group |
| E10 | Windows 4624 network logon | Account-level correlation; differing Logon IDs prevent a confirmed single-session join |
| E11 | Remote administration evidence | Separate exhibit supports WinRM use; 4624 alone does not identify the protocol |
| E12–E13 | Account creation (4720) and privileged group addition (4728) | A second privileged identity is established in the exercise |
| E14–E15 | Containment and account cleanup | Both accounts disabled; membership removed and created account deleted |
| E16–E17 | ACL review after removing the identified delegation | Finding remediated in the observed ACL; fresh end-to-end retest remains outstanding |

## SOC escalation handoff

- **What happened:** A lab identity obtained privileged group membership through excessive AD delegation. A second privileged identity was created.
- **Where:** NCDL-DC01, an isolated Windows Server 2022 domain controller.
- **Why it matters:** The confirmed exposure concerns Domain Admins membership, a critical identity boundary.
- **What is known:** Alert and corresponding identity events, affected accounts, permission exposure, containment and observed ACL remediation.
- **What is not known:** Exact single-session correlation, credential acquisition, complete cross-host scope, residual session revocation, and end-to-end retest.
- **Recommended priority:** Escalate as high priority; in a live environment, coordinate any identity and directory changes with an authorized incident lead and AD owner.

## Detection engineering opportunities

This is a proposal, not a deployed or validated detection pack.

| Signal | Enrichment | Suggested analyst decision |
|---|---|---|
| 4728 targeting a privileged group | Group SID, member SID, actor SID, domain controller, approval context | Escalate unapproved membership changes |
| 4720 followed by privileged group addition | Newly created SID, creating actor, target group, timestamps | Examine suspected privileged persistence |
| 4624 near privileged identity events | Account, source, logon type, host, Logon ID | Correlate carefully; do not assert a common session without matching identifiers |
| Permission modifications | Object identity, changed rights, actor, approved change record | Assess potential recurrence of excessive delegation |

## Verification checklist

- [x] Reviewed privileged membership evidence.
- [x] Documented affected identities.
- [x] Documented disabling both identities and cleaning up membership/created account.
- [x] Reviewed the ACL after removing the identified delegation.
- [ ] Perform a fresh low-privilege retest.
- [ ] Verify residual sessions and credentials where applicable.
- [ ] Preserve native exported event records and hashes for future exercises.
- [ ] Validate proposed detection logic with controlled test cases.

[Original report](NCDL-Case-001.pdf)
