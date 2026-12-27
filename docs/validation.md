# Validation matrix

[Back to project](../README.md) · [Incident report](incident-INC-IAM-003.md)

I used isolated administrator and delegated-user sessions and recorded the expected and actual results. A PASS means the observed result matched that test's expectation, including an expected denial. It is not a claim that a denied request succeeded.

## Baseline and initial delegation

| ID | Test | Expected | Observed | Result | Evidence |
| --- | --- | --- | --- | --- | --- |
| V-01 | Finance AU | Assigned membership | Finance exists with two direct users | PASS | [03](../evidence/03-finance-au-created.png), [04](../evidence/04-finance-assigned-members.png) |
| V-02 | Sales AU | Dynamic membership using department | Sales rule saved and Sally displayed | PASS | [06](../evidence/06-sales-dynamic-membership-setting.png), [07](../evidence/07-sales-dynamic-rule.png), [08](../evidence/08-sales-dynamic-member.png) |
| V-03 | India role | Finance-scoped Helpdesk Administrator | Finance resource name, no directory-wide assignment shown | PASS | [09](../evidence/09-finance-scoped-role.png) |
| V-04 | Authentication registration | Authenticator usable | Authenticator registered, notification default | PASS | [15](../evidence/15-authenticator-registration.png) |
| V-05 | Authentication context | Successful interactive sign-in and MFA satisfaction | Interactive success; previously satisfied MFA under Security Defaults | PASS | [16](../evidence/16-interactive-sign-in-results.png), [17](../evidence/17-mfa-authentication-details.png) |
| V-06 | Finance positive reset | Reset succeeds | Freddy Diaz reset successful | PASS | [11](../evidence/11-finance-password-reset-success.png) |
| V-07 | Sales negative reset | Reset denied | Sally Davis reset blocked | PASS | [12](../evidence/12-sales-password-reset-denial.png) |
| V-08 | Finance audit accountability | Successful reset recorded with actor and target | Admin reset successful; Freddy target and lab actor alias visible in audit records | PASS | [13](../evidence/13-finance-audit-target-and-result.png), [14](../evidence/14-finance-audit-actor.png) |
| V-09 | Reproduce contractor issue | Denial outside Finance | Caleb reset denied, no AU membership, India Finance-scoped | PASS | [18](../evidence/18-contractor-reset-initial-denial.png), [19](../evidence/19-contractor-au-membership-before.png), [20](../evidence/20-finance-only-role-investigation.png) |

## Post-remediation verification

| ID | Test | Expected | Observed | Result | Evidence |
| --- | --- | --- | --- | --- | --- |
| V-10 | IT scope change | India holds Finance and IT roles, no Directory assignment shown | Two direct scoped assignments | PASS | [23](../evidence/23-it-helpdesk-role-assignment.png), [24](../evidence/24-dual-scoped-role-verification.png) |
| V-11 | Original contractor retry | Determine whether scope change alone permits reset while account stays disabled | Reset denied; portal cited privileges or disabled status | BLOCKED — diagnosis continued | [25](../evidence/25-contractor-post-remediation-denial.png) |
| V-12 | Comparison identity | Enabled non-admin IT test identity | Enabled, assigned roles zero; AU selection and audit evidence | PASS | [26](../evidence/26-it-test-user-selected.png), [27](../evidence/27-enabled-it-test-identity.png), [30](../evidence/30-it-password-reset-audit-trail.png) |
| V-13 | Enabled IT reset | Allowed | IT Test User reset successful | PASS | [28](../evidence/28-it-password-reset-success.png) |
| V-14 | Sales regression (negative) | Denied | Sally Davis reset blocked | PASS | [29](../evidence/29-sales-post-remediation-denial.png) |
| V-15 | Finance regression (positive) | Allowed | Freddy Diaz reset successful | PASS | [33](../evidence/33-finance-password-reset-regression.png) |
| V-16 | Preserve contractor offboarding | Keep Caleb disabled | Disabled account and denied reset captured together | PASS | [25](../evidence/25-contractor-post-remediation-denial.png) |
| V-17 | IT audit accountability | Successful administrative reset event with actor and target | Success reason, lab actor alias and IT Test User target documented | PASS | [30](../evidence/30-it-password-reset-audit-trail.png), [31](../evidence/31-it-password-reset-audit-actor.png), [32](../evidence/32-it-password-reset-audit-target.png) |

## Final acceptance results (4/4 observed as intended)

| Target | Before second IT role | Final result |
| --- | --- | --- |
| Freddy Diaz (Finance) | Allowed | Allowed — regression passed |
| Sally Davis (Sales) | Denied | Denied — boundary preserved |
| Caleb Dawson (IT, disabled) | Denied | Denied — account not reactivated |
| IT Test User (IT, enabled) | Not present; not tested | Allowed — comparison account |

The fourth identity did not exist at baseline, so I did not invent a pre-remediation denial for it. The failed contractor retry remains separately reported as BLOCKED even though the revised acceptance criterion of preserving the disabled account was met.

## What I did not test

I did not claim a password reset for every Finance or IT member. I did not test India resetting her own password, targets with privileged administrator roles, changes outside password management, conditional access policy enforcement, or prevention of directory visibility. Nor did I prove that disabled status alone caused Caleb's continued denial, prove a rejected portal action created an audit entry, or verify a contractor sign-in attempt after the remediation.

I would expand the matrix with a formally approved business change, exact event record IDs retained privately, additional controlled target states, and entitlement reviews in a production deployment.
