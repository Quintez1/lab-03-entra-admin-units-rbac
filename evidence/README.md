# Sanitized evidence index

[Back to project](../README.md) · [Validation matrix](../docs/validation.md) · [Evidence handling](../docs/security-and-limitations.md)

I curated the captures below from the actual lab activity. Their numeric names are repository evidence IDs, not a claim that every screenshot was taken in that exact sequence. Cropped excerpts and solid redaction blocks are intentional. The lab display names and meaningful non-secret details remain to support the documented tests.

## AU configuration and baseline delegation

| ID | Screenshot | What I validated |
| --- | --- | --- |
| E01 | [Baseline license label](01-baseline-license-label.png) | Baseline portal displayed Microsoft Entra ID Free; isolated label, not an entitlement audit. |
| E02 | [Finance AU configuration](02-finance-au-configuration.png) | Finance name, description and non-restricted configuration. |
| E03 | [Finance AU created](03-finance-au-created.png) | Finance AU listed with Assigned membership. |
| E04 | [Finance assigned members](04-finance-assigned-members.png) | Felicia Dennis and Freddy Diaz were directly listed as AU users. |
| E05 | [Sales AU review](05-sales-au-review.png) | Created Sales with a department-based membership design. |
| E06 | [Sales dynamic membership setting](06-sales-dynamic-membership-setting.png) | Selected Dynamic User membership. |
| E07 | [Sales dynamic rule](07-sales-dynamic-rule.png) | Department equals Sales and matching rule syntax. |
| E08 | [Sales dynamic member](08-sales-dynamic-member.png) | Sally Davis appeared as the dynamically evaluated Sales member. |
| E09 | [Finance-scoped role](09-finance-scoped-role.png) | India held Helpdesk Administrator with resource Finance, rather than Directory. |
| E10 | [Delegated dashboard license label](10-delegated-dashboard-license-label.png) | Later portal dashboard displayed Entra ID Premium P2; isolated label. |

## Authentication, authorization and audit

| ID | Screenshot | What I validated |
| --- | --- | --- |
| E11 | [Finance reset success](11-finance-password-reset-success.png) | Freddy Diaz password reset succeeded; the generated password is excluded. |
| E12 | [Sales reset denial](12-sales-password-reset-denial.png) | Sally Davis password reset blocked before remediation. |
| E13 | [Finance audit target and result](13-finance-audit-target-and-result.png) | Freddy Diaz was the target of a successful administrative reset event. |
| E14 | [Finance audit actor](14-finance-audit-actor.png) | Successful administrative reset details and lab actor alias; identifiers obscured. |
| E15 | [Authenticator registration](15-authenticator-registration.png) | India's registered Microsoft Authenticator method and system-preferred method status. |
| E16 | [Interactive sign-in results](16-interactive-sign-in-results.png) | Successful and interrupted sign-in events; sensitive sign-in metadata removed. |
| E17 | [MFA authentication details](17-mfa-authentication-details.png) | Security Defaults, previously satisfied authentication and succeeded status. |

## INC-IAM-003: investigation and change

| ID | Screenshot | What I validated |
| --- | --- | --- |
| E18 | [Initial contractor denial](18-contractor-reset-initial-denial.png) | Reproduced inability to reset Caleb's password. |
| E19 | [Contractor AU memberships before](19-contractor-au-membership-before.png) | No administrative units found. |
| E20 | [Finance-only role investigation](20-finance-only-role-investigation.png) | Confirmed Finance was the sole visible scoped role assignment at the time. |
| E21 | [IT AU created empty](21-it-au-created-empty.png) | New IT unit was present, initially with no members. |
| E22 | [IT assigned members](22-it-assigned-members.png) | Caleb and India were listed in the IT AU. |
| E23 | [IT Helpdesk role assignment](23-it-helpdesk-role-assignment.png) | India was listed for Helpdesk Administrator at the IT role-assignment view. |
| E24 | [Dual scoped role verification](24-dual-scoped-role-verification.png) | Two direct assignments, IT and Finance. |
| E25 | [Contractor post-remediation denial](25-contractor-post-remediation-denial.png) | Contractor reset still blocked; profile showed Disabled. |
| E26 | [IT test user selected](26-it-test-user-selected.png) | Selected the substitute identity for AU addition; selection alone does not prove save completion. |
| E27 | [Enabled IT test identity](27-enabled-it-test-identity.png) | Test user enabled with no assigned administrative roles visible. |

## INC-IAM-003: acceptance and audit

| ID | Screenshot | What I validated |
| --- | --- | --- |
| E28 | [IT reset success](28-it-password-reset-success.png) | Successful IT Test User password reset, with generated password excluded. |
| E29 | [Sales post-remediation denial](29-sales-post-remediation-denial.png) | Sales still blocked after the IT scope assignment. |
| E30 | [IT password reset audit trail](30-it-password-reset-audit-trail.png) | User-level audit list with successful administrative reset and supporting membership/directory events. |
| E31 | [IT reset audit actor](31-it-password-reset-audit-actor.png) | Successful administrative reset detail and the non-secret lab actor alias; sensitive identifiers obscured. |
| E32 | [IT reset audit target](32-it-password-reset-audit-target.png) | Target type User and display name IT Test User. |
| E33 | [Finance reset regression](33-finance-password-reset-regression.png) | Freddy Diaz reset still succeeded after the IT role was added; generated password excluded. |

## File integrity

[SHA256SUMS.txt](SHA256SUMS.txt) records the SHA-256 digests of these sanitized PNG copies so I can check whether they change after export. It is not an original-event authenticity or forensic chain-of-custody certificate. To confirm the image bytes on a POSIX system, navigate to this evidence directory and run:

```bash
sha256sum -c SHA256SUMS.txt
```
