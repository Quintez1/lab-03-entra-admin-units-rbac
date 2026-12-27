# Lab 03 | Administrative Units & Scoped RBAC

**Microsoft Entra ID · Identity & Access Management Portfolio**  
**Author:** Quintez Pearson | **Completed:** December 27, 2026 | **Environment:** Dedicated lab tenant

## Project overview

I implemented and tested department-scoped delegated administration in Microsoft Entra ID. My goal was to give an IT support identity the ability to reset passwords for authorized users without granting directory-wide administrative privileges.

I created assigned and dynamic administrative units (AUs), delegated the built-in Helpdesk Administrator role to a test identity, validated MFA and audit activity, and investigated a simulated access incident. I expanded administrative scope only where the simulated support requirement justified it, then performed positive, negative and regression testing.

**Outcome:** I validated Finance and IT password support, confirmed continued denial outside the assigned scopes, and preserved a disabled contractor account. I did not reactivate the contractor or successfully reset that account's password.

## Architecture

![Final department-scoped RBAC architecture](diagrams/final-rbac-architecture.png)

| Administrative unit | Membership model | Lab identities |
| --- | --- | --- |
| Finance | Assigned | Felicia Dennis, Freddy Diaz |
| Sales | Dynamic User | Sally Davis |
| IT | Assigned | Caleb Dawson (disabled), India Douglas, IT Test User |

I assigned India Douglas two separate, direct Helpdesk Administrator role assignments, scoped to Finance and IT. I did not assign a Directory-wide role. The IT AU contains India as a member, but I did not test or claim that the role permits resetting her own password or that every object in scope is resettable.

The dynamic membership rule for Sales was:

```text
(user.department -eq "Sales")
```

Administrative units scope management authority; they are not a general directory visibility boundary.

## Key results

| Scenario | Observed outcome | Validation |
| --- | --- | --- |
| Finance reset before remediation | Success — Freddy Diaz | [Evidence 11](evidence/11-finance-password-reset-success.png) |
| Sales reset before remediation | Denied — Sally Davis | [Evidence 12](evidence/12-sales-password-reset-denial.png) |
| IT reset before remediation | Denied — Caleb Dawson | [Evidence 18](evidence/18-contractor-reset-initial-denial.png) |
| Disabled contractor after remediation | Denied; account remained disabled | [Evidence 25](evidence/25-contractor-post-remediation-denial.png) |
| Enabled IT test identity after remediation | Success | [Evidence 28](evidence/28-it-password-reset-success.png) |
| Sales after remediation | Still denied | [Evidence 29](evidence/29-sales-post-remediation-denial.png) |
| Finance after remediation | Success — regression test | [Evidence 33](evidence/33-finance-password-reset-regression.png) |

All four final acceptance outcomes were observed: Finance success, enabled IT success, Sales denial, and continued denial for the disabled contractor. I used the enabled IT account as a controlled comparison, not as proof that disabled account status was the sole cause.

### Scoped assignment evidence

![India Douglas assigned Helpdesk Administrator at Finance and IT scope](evidence/24-dual-scoped-role-verification.png)

### Authorization evidence

| In-scope IT password reset | Out-of-scope Sales reset |
| --- | --- |
| ![IT Test User password reset success](evidence/28-it-password-reset-success.png) | ![Sally Davis password reset denied](evidence/29-sales-post-remediation-denial.png) |

## Incident response: INC-IAM-003

I reproduced India's password reset failure for an IT contractor, determined that her original role was scoped only to Finance, and verified that the contractor had no AU membership. Instead of granting a broader role or misclassifying the contractor as Finance, I created an assigned-membership IT AU and delegated a second scoped role.

The original contractor reset still failed. I preserved the account's disabled status, added an enabled non-admin IT test identity, and reproduced the intended support operation successfully. I confirmed that Sales remained outside the role scope, and that existing Finance support still worked. The audit details recorded the successful actor and target for the IT test.

The simulated incident was closed for **delegation capability validated**; the contractor itself remained offboarded. See my [incident report](docs/incident-INC-IAM-003.md) for the investigation, decision rationale, and limits.

## Repository guide

| Document | Contents |
| --- | --- |
| [Implementation walkthrough](docs/implementation.md) | Configuration decisions, verification, licensing observations, authentication and audit investigation |
| [Architecture](docs/architecture.md) | Final AU topology and incident decision flow |
| [Incident report](docs/incident-INC-IAM-003.md) | Reproduction, evidence, remediation, controlled comparison and closure |
| [Validation matrix](docs/validation.md) | Expected versus actual results, acceptance criteria and qualifications |
| [Evidence index](evidence/README.md) | All 33 curated, sanitized screenshots with descriptions |
| [Sanitization and limitations](docs/security-and-limitations.md) | What I removed, what I retained, and checks still required before public release |

## Skills I demonstrated

- Microsoft Entra ID administrative units and attribute-driven membership
- Scoped role-based access control and least-privilege delegation
- Microsoft Authenticator registration and interpretation of sign-in authentication details
- Positive, negative and regression authorization testing
- Audit log investigation and actor/target correlation
- IAM incident reproduction, diagnosis and least-privilege remediation
- Identity lifecycle control preservation during troubleshooting

## Key takeaway

I learned that a role assignment is only one component of effective administrative authorization. The scope, the target's membership, the target account's state, and operation-specific restrictions all matter. I validated what the delegated administrator could do and what remained blocked, and I treated audit evidence as part of the control rather than an optional afterthought.

This is an isolated, educational lab—not a production deployment or a claim of an organization-wide RBAC audit. I used built-in roles, did not configure a custom Conditional Access policy, and did not implement PIM in this lab. All public-facing screenshots are cropped or redacted copies of the original lab evidence. See [security and limitations](docs/security-and-limitations.md) before publishing.
