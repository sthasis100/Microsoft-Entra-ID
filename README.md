# Microsoft Entra ID: Identity & Access Management Lab

A hands-on walkthrough of the identity tasks an Entra ID administrator does every day: creating users one by one and in bulk, inviting external partners, building assigned and dynamic groups, and connecting a SaaS app (Salesforce) with SAML 2.0 single sign-on.

![Entra ID](https://img.shields.io/badge/Microsoft-Entra%20ID-0078D4?logo=microsoftazure&logoColor=white)
![SAML](https://img.shields.io/badge/SSO-SAML%202.0-6f42c1)
![B2B](https://img.shields.io/badge/Guest%20access-B2B-0a7bbb)
![Zero Trust](https://img.shields.io/badge/Model-Zero%20Trust-2e7d32)

## What the lab covers

```mermaid
flowchart LR
    CSV["YallaUsers.csv<br/>25 employees"] -->|Bulk create| DIR[(Entra ID<br/>directory)]
    NEW["New user wizard"] --> DIR
    GUEST["External partner"] -->|B2B invite| DIR
    DIR --> HR["HR<br/>assigned security group"]
    DIR --> IT["IT Users<br/>dynamic group"]
    IT -->|assigned to| SF["Salesforce<br/>enterprise app"]
    SF <-->|SAML 2.0 SSO| DIR
```

| Area | What was done |
|---|---|
| **User lifecycle** | Created users manually, then **bulk-imported 25 users from CSV** for a fictional company across six departments and three office locations |
| **B2B collaboration** | Invited an external partner as a **guest user**: their identity stays with their home tenant, and this tenant controls only access |
| **Assigned groups** | Built an **HR** security group with hand-picked members |
| **Dynamic groups** | Built an **IT Users** group whose membership is calculated automatically from user attributes |
| **Enterprise apps & SSO** | Added **Salesforce** from the app gallery and configured **SAML 2.0 SSO**: Entity ID, Reply URL, attributes and claims, signing certificate, and a live test |
| **Access automation** | Assigned the dynamic IT Users group to Salesforce, so **new IT hires get access automatically** |

## Screenshots

<table>
<tr>
<td><img src="docs/images/bulk-imported-users.png" alt="Users imported in bulk from CSV"><br><sub>Users imported in bulk from CSV (sign-in names blurred)</sub></td>
<td><img src="docs/images/dynamic-group.png" alt="Creating a dynamic user group"><br><sub>Creating the IT Users group with Dynamic User membership</sub></td>
</tr>
<tr>
<td><img src="docs/images/dynamic-membership-rule.png" alt="Dynamic membership rule builder"><br><sub>Rule builder: department equals IT, or job title starts with IT</sub></td>
<td><img src="docs/images/salesforce-saml-sso.png" alt="Salesforce SAML-based sign-on configuration"><br><sub>SAML-based sign-on for the Salesforce enterprise app</sub></td>
</tr>
</table>

The dynamic membership rule from the lab:

```text
(user.department -eq "IT") or (user.jobTitle -startsWith "IT")
```

## Key concepts

- **Security groups vs Microsoft 365 groups.** Security groups grant access to apps and resources. Microsoft 365 groups also provision a shared mailbox, calendar, SharePoint site and Teams.
- **Why dynamic membership matters.** Combined with group-based licensing and app assignment, it automates onboarding and offboarding: change a user's department and their access follows. (Dynamic groups need Entra ID P1.)
- **Why SSO is a security control, not just a convenience.** One strong, MFA-protected identity replaces a password per app, and disabling one account removes access everywhere.
- **Zero Trust foundation.** SSO, dynamic groups and Conditional Access (for example, requiring MFA for Salesforce off-network) together form the identity layer of a Zero Trust model.

## Skills demonstrated

Microsoft Entra ID administration · bulk provisioning from CSV · B2B guest access · RBAC with Entra roles · assigned and dynamic groups · enterprise applications · SAML 2.0 SSO (claims mapping, certificates, testing) · Conditional Access concepts

## Next steps

Conditional Access policies, MFA enforcement, Privileged Identity Management for just-in-time admin roles, access reviews, and automatic user provisioning (SCIM) to SaaS apps.

## Full report

The complete walkthrough is in [`Microsoft_Entra_ID_Hands_On_Comprehensive.docx`](Microsoft_Entra_ID_Hands_On_Comprehensive.docx).

---

**Author:** [Aashish Shrestha](https://github.com/sthasis100) · M.S. Cybersecurity & Digital Forensics, University at Albany (SUNY)
