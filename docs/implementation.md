# Implementation walkthrough

[Back to project](../README.md)

## 1. Design and baseline

I built this project on the dedicated Microsoft Entra ID environment used in my earlier identity lifecycle and group-management labs. I adapted the training scenario to my existing lab identities rather than creating unrelated examples.

I used an administrative account to configure AUs and role assignments, and a separate lab identity, India Douglas, to perform delegated helpdesk operations. I kept these sessions separate so I could test with the delegated user's permissions rather than accidentally using my global administrator privileges.

My first design was intentionally small: Finance support only. Sales served as the out-of-scope control. I used ordinary administrative units (not restricted-management administrative units), and explicitly added Finance users rather than adding a group object and assuming that its users would be governed.

**Licensing caveat:** My baseline view displayed an Entra ID Free label ([01](../evidence/01-baseline-license-label.png)), while the delegated dashboard later displayed Entra ID Premium P2 ([10](../evidence/10-delegated-dashboard-license-label.png)). Both advanced features worked in this lab. Those labels are observations, not independent verification of subscription status, seat allocations, or entitlement. Microsoft's documented requirements include P1 for AU-scoped administrators and each dynamically included AU member (P2 also includes P1 features). I would verify the actual subscription/trial and applicable assignments before production use.

## 2. Create Finance and configure assigned membership

In the Entra admin center I navigated to **Entra ID → Roles & admins → Admin units** and created Finance.

| Property | Configuration |
| --- | --- |
| Name | Finance |
| Description | Finance department users. Password support delegated to IT support. |
| Restricted management | No |
| Membership | Assigned |
| Initial role assignments | None |

I opened Finance → Users and added Felicia Dennis and Freddy Diaz directly. The membership list displayed two users.

- [Finance configuration](../evidence/02-finance-au-configuration.png)
- [Finance AU created](../evidence/03-finance-au-created.png)
- [Assigned members](../evidence/04-finance-assigned-members.png)

## 3. Create Sales with dynamic membership

I created a separate Sales AU and selected Dynamic User in its properties. I added and saved a membership query based on the department attribute:

```text
(user.department -eq "Sales")
```

After processing, the Sales Users page showed Sally Davis. I did not add Sally manually. The membership-management controls and rule page supported the dynamic model.

- [Review Sales AU](../evidence/05-sales-au-review.png)
- [Dynamic User setting](../evidence/06-sales-dynamic-membership-setting.png)
- [Rule configuration](../evidence/07-sales-dynamic-rule.png)
- [Processed membership](../evidence/08-sales-dynamic-member.png)

I chose assigned membership for Finance to exercise direct control and dynamic membership for Sales to exercise attribute-driven administration. In production, a dynamic AU depends on the integrity of the department attribute and timely processing; I would govern who can change that attribute and monitor membership changes.

## 4. Delegate Finance password support

I opened Finance → Roles and administrators → Helpdesk Administrator, assigned India Douglas the built-in role, and verified her assigned roles page.

The resource name was Finance. I deliberately avoided assigning the role at directory scope. The screenshot at this stage showed one assignment.

[Finance-scoped role assignment](../evidence/09-finance-scoped-role.png)

According to Microsoft's role guidance, the AU-scoped Helpdesk Administrator can reset passwords for nonadministrators in its assigned AU, subject to role and operation-specific constraints. An AU is not a read-isolation control; default directory visibility can still allow users to browse outside it.

## 5. Validate authentication and MFA

I signed in as India using an isolated private browsing session. I reviewed her registered authentication methods and the interactive sign-in records.

| Observation | Result |
| --- | --- |
| Registered usable method | Microsoft Authenticator |
| Default sign-in method | Authenticator notification |
| Interrupted Azure Portal sign-in | Error 50055; consistent with password expiration/change flow |
| Subsequent interactive sign-in | Success, error code 0 |
| Authentication Details | Previously satisfied; succeeded true |
| Authentication policies applied | Security Defaults |

The successful sign-in was displayed at 2:27:25 PM in the portal. Authentication Details showed a previously satisfied authentication method and a truncated result indicating the MFA requirement was satisfied. I treated that as evidence of MFA satisfaction for the session, not evidence that a new MFA challenge occurred on that exact sign-in or that I configured a custom Conditional Access policy.

- [Registered authentication method](../evidence/15-authenticator-registration.png)
- [Interactive sign-in records](../evidence/16-interactive-sign-in-results.png)
- [Authentication Details](../evidence/17-mfa-authentication-details.png)

## 6. Verify the Finance authorization boundary

In India's session, I reset Freddy Diaz's password successfully. I then attempted the same operation against Sally Davis of Sales and received an administrative-privilege denial.

I returned to my administrative session and reviewed Freddy's audit logs. The successful event appeared as **Reset password (by admin)**, categorized as UserManagement. The target was Freddy Diaz and the details recorded a successful operation. The initiating user's lab account alias was visible in the event details (tenant-specific address and other identifiers are redacted in the public copy).

- [Finance success](../evidence/11-finance-password-reset-success.png)
- [Sales denial](../evidence/12-sales-password-reset-denial.png)
- [Finance target and success audit record](../evidence/13-finance-audit-target-and-result.png)
- [Finance audit actor detail](../evidence/14-finance-audit-actor.png)

I did not assume that an unsuccessful portal action would necessarily produce a matching directory audit event; the denial evidence here is the portal's operation result.

## 7. Resolve the simulated scope issue

I investigated INC-IAM-003 in a controlled exercise. India was assigned only Finance scope and could not reset Caleb Dawson's password. Caleb was an offboarded, disabled IT contractor, with no AU membership at the start.

I created an IT AU with assigned membership, added Caleb and India, and gave India an additional IT-scoped Helpdesk Administrator assignment. I retained the Finance assignment. Subsequent testing still denied the disabled contractor's reset. I did not reactivate him.

To validate the IT delegation independently, I created an enabled nonadministrator IT Test User and selected it for the IT AU. I validated the successful password reset, confirmed Sales remained blocked, and retested Finance successfully. See my [incident report](incident-INC-IAM-003.md) for the detailed evidence and controlled comparison.

## 8. Final verification

I completed my test matrix, reviewed the successful IT Test User audit records and actor/target tabs, confirmed that India held the two intended scoped assignments, and documented the original contractor's continuing denial. I also recorded the limits of what I actually tested.

[Validation matrix](validation.md) | [Evidence index](../evidence/README.md)

## Technical references

- [Microsoft Learn — Administrative units in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/administrative-units)
- [Microsoft Learn — Assign Microsoft Entra roles with administrative unit scope](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/manage-roles-portal)
- [Microsoft Learn — Sign-in logs for MFA events](https://learn.microsoft.com/en-us/entra/identity/authentication/howto-mfa-reporting)
- [Microsoft Learn — Sign-in log activity details](https://learn.microsoft.com/entra/identity/monitoring-health/concept-sign-in-log-activity-details)

I used the Module 03 Administrative Units training brief as the initial lab outline and adapted the ticket scenario to preserve the existing offboarding control.
