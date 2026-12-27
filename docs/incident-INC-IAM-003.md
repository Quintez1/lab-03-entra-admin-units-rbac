# INC-IAM-003 | Delegated password management investigation

[Back to project](../README.md) · [Validation matrix](validation.md)

| Field | Record |
| --- | --- |
| Type | Simulated IAM service desk incident |
| Date | December 27, 2026 |
| Priority | P3 — Medium (lab classification) |
| Requester | India Douglas, IT support test identity |
| Affected identity | Caleb Dawson, IT contractor (disabled) |
| Initial assignment | Helpdesk Administrator, Finance AU |
| Status | Closed — delegated IT capability validated; contractor account preserved |

## Incident description

I simulated a ticket in which the IT support user was unable to reset the password of an IT contractor despite having the Helpdesk Administrator role. The business requirement in my lab was to enable authorized password support for IT users while preserving Finance support, preventing Sales administration, and maintaining the contractor offboarding state. Management approval was assumed for the simulation; this was not an actual production change approval.

## Investigation and reproduction

1. I signed in as India and attempted to reset Caleb's password. The portal denied the reset. [Evidence 18](../evidence/18-contractor-reset-initial-denial.png)
2. I verified India's assigned role. Helpdesk Administrator was present, but its only resource scope was Finance. [Evidence 20](../evidence/20-finance-only-role-investigation.png)
3. I opened Caleb's Administrative units page. It showed no administrative unit memberships. [Evidence 19](../evidence/19-contractor-au-membership-before.png)
4. I recognized that Caleb was disabled as part of my earlier offboarding lab. Resetting a disabled contractor's password or re-enabling that identity merely to make a test pass would not represent a justified production support action.

## Root cause and technical hypothesis

The primary scope mismatch was established: India's Finance-scoped role did not extend to Caleb. The initial error alone did not prove the entire causal chain. The disabled contractor account was a separate possible restriction.

I therefore separated role-scope remediation from the account lifecycle state instead of attempting to eliminate all restrictions indiscriminately.

## Remediation decision

| Option | My decision | Rationale |
| --- | --- | --- |
| Global Administrator | Rejected | Far broader privileges than the task required |
| Tenant-wide Helpdesk Administrator | Rejected | Would bypass the intended departmental boundaries |
| Add Caleb to Finance | Rejected | Misaligned with his IT department and business role |
| Re-enable Caleb | Rejected | Would undermine the prior offboarding control without a legitimate reason |
| Create an IT AU and assign a second scoped role | Implemented | Retains existing role level and allows approved IT support within an explicit scope |

I created an IT administrative unit with assigned membership, added Caleb and India, and assigned India a direct Helpdesk Administrator role scoped to IT, keeping the Finance assignment intact.

- [Empty IT unit](../evidence/21-it-au-created-empty.png)
- [Assigned members](../evidence/22-it-assigned-members.png)
- [IT role assignment](../evidence/23-it-helpdesk-role-assignment.png)
- [Two scoped assignments](../evidence/24-dual-scoped-role-verification.png)

## Post-remediation issue and controlled test

I attempted the contractor reset again. This time, the portal reported that the operation could not be completed due to insufficient permissions or a disabled account. Caleb was still disabled. [Evidence 25](../evidence/25-contractor-post-remediation-denial.png)

I avoided treating this message as proof that account status was the sole remaining blocker. Rather than restore access to the disabled contractor, I created an enabled nonadministrator test account in IT, selected it for AU membership, and verified the enabled account's overview. The IT Test User's audit trail subsequently included an Add member to administrative unit event and successful password reset activity.

- [IT test user selected](../evidence/26-it-test-user-selected.png)
- [Enabled account verification](../evidence/27-enabled-it-test-identity.png)
- [IT reset succeeded](../evidence/28-it-password-reset-success.png)
- [IT audit trail](../evidence/30-it-password-reset-audit-trail.png)

## Acceptance and regression tests

| Target | Final observed result | Interpretation |
| --- | --- | --- |
| IT Test User | Reset successful | Delegated password reset was working for the enabled IT comparison account |
| Freddy Diaz | Reset successful | The original Finance delegation was preserved |
| Sally Davis | Reset denied | The second assignment had not extended reset privileges to Sales in this test |
| Caleb Dawson | Reset denied, account disabled | The previous offboarding state was preserved; actual contractor reset remained unresolved |

[Sales negative retest](../evidence/29-sales-post-remediation-denial.png) · [Finance regression test](../evidence/33-finance-password-reset-regression.png)

## Audit accountability

I opened the IT Test User's audit trail and examined the successful administrative reset. The detail view showed **Reset password (by admin)**, UserManagement, Success, and a reason indicating successful completion. I reviewed the actor's lab alias and the Target(s) tab, which showed IT Test User.

The audit list displays a 2:59:21 PM administrative reset and supporting activity; the details panel displays a rounded 3:00 PM time. I did not assert that the two displays represent one exact second or that every supporting event was caused by the same request. In a production investigation I would retain exact event/correlation identifiers privately.

[Audit list](../evidence/30-it-password-reset-audit-trail.png) · [Actor details](../evidence/31-it-password-reset-audit-actor.png) · [Target details](../evidence/32-it-password-reset-audit-target.png)

## Closure statement

I closed the simulated incident as **delegated IT password support validated**, not as a successful password reset of Caleb Dawson. The scope correction was effective for an enabled IT user; the actual contractor remained disabled and its reset remained denied. The controlled comparison supports the account-state hypothesis but does not isolate every possible difference between the two identities.

I demonstrated how to troubleshoot a scoped permission failure without privilege escalation or reversing lifecycle controls. In a real service desk, I would obtain written change approval, confirm the support need and target's employment status, and obtain a separate authorization before changing an offboarded identity's access state.
