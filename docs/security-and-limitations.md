# Security, evidence handling and limitations

[Back to project](../README.md) · [Evidence index](../evidence/README.md)

## How I prepared the public evidence

The screenshots in this repository are derived from my actual lab screenshots, not regenerated portal mockups. I selected 33 useful captures spanning the configuration, authentication, audit and incident stages. To make them safe for a public portfolio, I used cropped, flattened PNG copies with opaque pixel redactions where sensitive values were inside the evidentiary area. The source captures and training brief are not part of this repository.

I retained lab display names, department labels, role names, meaningful timestamps, operation results and the non-secret portion of a lab actor alias where useful for accountability. The following content was removed or obscured where it appeared in the selected images:

- Temporary password fields and generated credentials (the successful reset notification is preserved).
- Full user principal names, email addresses and tenant-specific domain information.
- Object identifiers, correlation identifiers, request identifiers and public IP addresses.
- Geographic sign-in details, personal/device details where unnecessary, browser chrome, unrelated bookmarks and account context.
- Unrelated detail from crowded administrative screens.

I used existing pixels only; no results, error messages, UI values or events were fabricated. Cropping can omit context, and the audit actor/target views must be interpreted with the surrounding lab evidence. The screenshots are public-facing excerpts, not complete forensic records. I retained no original, layered image, or raw OCR text in the archive.

## Pre-publication steps

I would complete the following steps before pushing this repository publicly:

- [ ] Rotate or invalidate all temporary credentials that appeared in the original screenshots; I have not documented a verified rotation of every exposed credential.
- [ ] Review all sanitized images at full size and ensure I am comfortable with the retained lab identity names, timestamps and alias fragments.
- [ ] Confirm the final GitHub repository contains only these flattened evidence files, the documentation and diagram sources—not original screenshots, lab notes with passwords, MFA setup codes or logs with private identifiers.
- [ ] Confirm the subscription/trial and per-user licensing requirements for the features used.

I would remove any unnecessary privileged lab assignments after completing the exercise, and keep disabled/offboarded identities disabled. I would choose eligible, time-bound privileged role assignments (PIM where available and properly licensed), access reviews and formal approvals in an enterprise deployment; I did not implement those controls in this lab.

## Scope and licensing

My findings describe the observed behavior in an isolated lab tenant on December 27, 2026. The two different license labels captured in the portal are not evidence of the actual entitlements of every account. I would verify requirements against current [Microsoft documentation](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/administrative-units).

I validated an AU-scoped password-reset use case, not all permissions of the Helpdesk Administrator role. I did not configure a custom Conditional Access policy, a restricted-management AU, PIM, automation, Microsoft Graph operations or production change control. The original contractor reset continued to fail after the IT scope was corrected, and I used a separate enabled identity to validate delegation without restoring contractor access.

## Repository hygiene

The included .gitignore excludes common secret files, raw evidence directories, and local editor/system artifacts. It is not a secret scanner; I would review a staged Git diff and use GitHub's security features before making a public push.
