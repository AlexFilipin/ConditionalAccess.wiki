_**BoldItalic**_ parts need to be discussed for sure, other parts are still subject to discussion

## Protections
* Apply a base protection to all apps and all users: _**TBD**_ (e.g. Require Trusted Device OR Trusted Location OR Trusted Device - Full zero trust would be: Require Trusted Device)
* **Targeted vs. closed architecture (To "All Cloud Apps" or not)**
* Limit your strong credential registration (_**MFA or Trusted Location or Trusted Device**_)
* Block legacy authentication (including Active Sync)
* Limited use of block mode for general access, only if/where needed
* Protect privileged users in all M365 RBAC systems
* Protect privileged systems (e.g. Azure Management, AWS, GCP, ...)
* Protect privileged users and systems with: _**TBD**_ (e.g. Trusted Device + MFA + Cloud PAW + Block on any risk)
* Require MFA on medium (and above) risk sign-ins (exclude B2B kinda useless due to always MFA)
* Require MFA on low (and above) risk sign-ins for sensitive access (e.g. privileged access or sensitive data) (exclude B2B kinda useless due to always MFA)
* Always require MFA for highly regulated access (accept B2B impact)
* Require password change for high risk users
* Prevent persistent browser sessions on untrusted devices
* Apply a short sign-in frequency on untrusted devices
* Block access for unknown or unsupported device platforms (_**or limit to browser**_)
* **_Session controls based on risk?_**
* _**DLP controls (App enforced restrictions with granular controls per SP site, app protection level 2 & 3, )**_
* **_Should there be a common protection framework replicated in policies like: [Baseline, Sensitive and High regulated](https://docs.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-policies-configurations?view=o365-worldwide#applying-these-capabilities-across-the-three-tiers-of-protection) or is a granular policy set design like the CAasCode policy sets better_**
* **_Should guest and external users be excluded from user and sign-in risk policies?_**
* _**Plan for disruption**_
* _**Exclude countries from which you never expect a sign-in**_
* _**Block access by location**_

## Roll-out
* Ensure your policies cover the majority of your apps and users, if required use a ring based deployment model

## Exclusions
* Use groups for exclusions 
* Create a temporary exclusion group for each policy
* Create a permanent exclusion group for each policy
* Protect your exclusion groups so group admins cannot disable policies e.g. for admins by setting the IsAssignableToRole flag on the relevant exclusion groups
* Exclude your emergency access accounts from all policies with a emergency access account exclusion group
* Regularly review your exclusion group members (e.g. Access Reviews)
* Exclude your Azure AD Connect service accounts from policies that would prevent it from syncing with a AADC service accounts exclusion group

## Protect your exclusion groups (How: TBD)

## SIEM / SoC alerts
* Alert on policy state changes (e.g. policy disabled, deleted, ...)
* Alert on significant member changes to your exclusion groups

## Other
* Use a naming convention: (Unique Number) - (Ring) - (Category) - (Cloud apps or actions): (Control) For (Users and groups) When (Condition)
* Ensure your policies only apply to licensed users
* Minimize the number of CA policies