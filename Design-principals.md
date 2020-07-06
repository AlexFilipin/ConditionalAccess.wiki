# Exclusions
* Use groups for exclusions 
* Create a temporary exclusion group for each policy
* Create a permanent exclusion group for each policy
* Exclude your emergency access accounts from all policies with a emergency access account exclusion group
* Regularly review your exclusion group members (e.g. Access Reviews)
* Exclude your Azure AD Connect service accounts from policies that would prevent it from syncing with a AADC service accounts exclusion group
* Alert on significant member changes to your exclusion groups
* Protect your exclusion groups (How: TBD)

# Protections
* Apply a base protection to all apps and all users
* Limit your strong credential registration
* Protect privileged users in all M365 RBAC system
* Protect privileged systems (e.g. Azure Management, AWS, GCP, ...)
* Protect privileged users and systems with: TBD (e.g. Trusted Device + MFA + Cloud PAW)

