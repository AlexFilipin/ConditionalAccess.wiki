# Official recommendations

## Plan a Conditional Access deployment
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/plan-conditional-access

## Create a resilient access control management strategy with Azure Active Directory
* https://docs.microsoft.com/en-us/azure/active-directory/authentication/concept-resilient-controls

## Best practices for Conditional Access in Azure Active Directory
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/best-practices

## Common Conditional Access policies
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/howto-conditional-access-policy-block-legacy
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/howto-conditional-access-policy-admin-mfa
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/howto-conditional-access-policy-azure-management
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/howto-conditional-access-policy-all-users-mfa
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/howto-conditional-access-policy-risk
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/howto-conditional-access-policy-risk-user
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/howto-conditional-access-policy-registration
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/howto-conditional-access-policy-location
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/howto-conditional-access-policy-compliant-device
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/howto-conditional-access-policy-block-access

## Five steps to securing your identity infrastructure: Step 3 - Automate threat response
* https://docs.microsoft.com/en-us/azure/security/fundamentals/steps-secure-identity#step-3---automate-threat-response

## How To: Configure and enable risk policies
* https://docs.microsoft.com/en-us/azure/active-directory/identity-protection/howto-identity-protection-configure-risk-policies

## Identity and device access configurations: Applying these capabilities across the three tiers of protection
* https://docs.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-policies-configurations?view=o365-worldwide#applying-these-capabilities-across-the-three-tiers-of-protection

## Common identity and device access policies
* https://docs.microsoft.com/en-us/microsoft-365/enterprise/identity-access-policies?view=o365-worldwide

## What you should avoid doing
* https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/best-practices#what-you-should-avoid-doing

# Summary

# DISCLAIMER: ALPHA DRAFT - SUBJECT TO DISCUSSION

_**BoldItalic**_ parts need to be discussed for sure, other parts are still subject to discussion

## Protections
* Apply a base protection to all apps and all users: _**TBD**_ (e.g. Require Trusted Device OR Trusted Location OR Trusted Device - Full zero trust would be: Require Trusted Device)
* Limit your strong credential registration
* Block legacy authentication
* Limited use of block mode for general access, only if/where needed
* Protect privileged users in all M365 RBAC systems
* Protect privileged systems (e.g. Azure Management, AWS, GCP, ...)
* Protect privileged users and systems with: _**TBD**_ (e.g. Trusted Device + MFA + Cloud PAW + Block on any risk)
* Require MFA on medium (and above) risk sign-ins
* Require MFA on low (and above) risk sign-ins for sensitive access (e.g. privileged access or sensitive data)
* Require password change for high risk users
* Prevent persistent browser sessions on untrusted devices
* Apply a short sign-in frequency on untrusted devices
* **_Session controls based on risk?_**
* Block access for unknown or unsupported device platforms
* _**DLP controls**_
* **_Should there be a common protection framework replicated in policies like: [Baseline, Sensitive and High regulated](https://docs.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-policies-configurations?view=o365-worldwide#applying-these-capabilities-across-the-three-tiers-of-protection)_**
* **_Should guest and external users be excluded from user and sign-in risk policies?_**

## Roll-out
* Ensure your policies cover the majority of your apps and users, if required use a ring based deployment model

## Exclusions
* Use groups for exclusions 
* Create a temporary exclusion group for each policy
* Create a permanent exclusion group for each policy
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