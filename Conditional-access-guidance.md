**EARLY WORK IN PROGRESS**

# Newly structured guidance

## Principals
1. Follow zero trust principals
2. Plan for disruption
3. Build a governance model
4. Establish quality assurance processes
5. Structure policies on the basis of a framework

## Goals / Best practices / ?
1. Ensure you protect every user and app
2. Limit your strong credential registration
3. Respond to potentially compromised accounts
4. Respond to suspicious sign-ins
5. Require strong authentication (This does not have to mean always requesting MFA)
6. Require trusted devices (This does not have to mean always requesting a trusted device)
7. Protect privileged users in all M365 RBAC systems
8. Protect privileged systems (e.g. Azure Management, AWS, GCP, ...)
9. The framework you choose to structure your policies should balance between the least amount of policies and an efficient way to get policies enabled
10. Establish a naming convention for your policies

## Approach / Implementation factors and details / ?
1. Depending on your Identity Proofing process decide how you can limit your strong auth credential registration
2. Depending on your risk tolerance, decide whether you want to block potentially compromised accounts or request a secure password change. Prior to blocking, strongly consider reacting to low risk instead to avoid dead ends for your users. React to low/medium/high risk based on your risk tolerance.
3. Depending on your risk tolerance, decide whether you want to block suspicious sign-ins or require MFA.  Prior to blocking, strongly consider reacting to low risk instead to avoid dead ends for your users. React to low/medium/high risk based on your risk tolerance.
4. Always requiring MFA will increase MFA fatigue, the above mentioned risk based protection is very good and _better_ than causing MFA fatigue. However, if your users are mostly accessing apps from devices with strong authentication (WHFB or FIDO2) you can consider a "always MFA" policy because the strong device based SSO will prevent the MFA fatigue.
5. Depending on your device journey maturity you can require compliant devices (Intune compliance) or hybrid joined device (trust in on-prem config) Establishing device trust in most cases is preferred, however you may have some use-cases on untrusted devices that can but must not have session or app protection controls.
6. Decide how you can protect privileged users and systems, at a minimum you should require MFA but additional protection is recommended (Trusted Device / Cloud PAW)
7. The framework you choose to structure your policies can include the following elements, depending your organizational complexity only a subset of these may be required:
    1. **Personas** (e.g. General, Admins, Internals (Employees), Externals (with Corp identity), ExternalAdmins (with Corp identity), Guests, GuestAdmins)
    2. **Categories** (e.g. Base protection, Attack surface reduction, Data protection and application protection that may be sub-categorised in sensitivity, Compliance, Admin protection)
    3. **Rings** (e.g. Pilot group 1, Pilot group 2, ...)
8. Your naming convention should fit to the framework you choose to structure your policies. The most complex could look like this: (Unique Number) - (Persona) - (Category) - (Ring) - (Cloud apps or actions): (Control) For (Users and groups) When (Condition)



# Old structured guidance

## Protections
* Apply a base protection to all apps and all users: _**TBD**_ (e.g. Require Trusted Device OR Trusted Location OR Trusted Device - Full zero trust would be: Require Trusted Device)
* **Targeted vs. closed architecture (To "All Cloud Apps" or not)**
* Block legacy authentication (including Active Sync)
* Limited use of block mode for general access, only if/where needed
* Require MFA on medium (and above) risk sign-ins (exclude B2B kinda useless due to always MFA)
* Require MFA on low (and above) risk sign-ins for sensitive access (e.g. privileged access or sensitive data) (exclude B2B kinda useless due to always MFA)
* Always require MFA for highly regulated access
* Require password change for high risk users (_**accept B2B impact**_)
* Prevent persistent browser sessions on untrusted devices
* Apply a short sign-in frequency on untrusted devices
* Block access for unknown or unsupported device platforms (_**or limit to browser**_)
* **_Session controls based on risk?_**
* _**DLP controls (App enforced restrictions with granular controls per SP site, app protection level 2 & 3, )**_
* **_Should there be a common protection framework replicated in policies like: [Baseline, Sensitive and High regulated](https://docs.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-policies-configurations?view=o365-worldwide#applying-these-capabilities-across-the-three-tiers-of-protection) or is a granular policy set design like the CAasCode policy sets better_**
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

## SIEM / SoC alerts
* Alert on policy state changes (e.g. policy disabled, deleted, ...)
* Alert on significant member changes to your exclusion groups

## Other
* Use a naming convention: (Unique Number) - (Ring) - (Category) - (Cloud apps or actions): (Control) For (Users and groups) When (Condition)
* _**Ensure your policies only apply to licensed humans**_
* Minimize the number of CA policies