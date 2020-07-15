# Policy repository update 2020-07-15
* Added user risk policies

# Policy repository update 2020-07-13
* Added new policies to limit legacy auth to trusted locations, security quick win while you are working on blocking
* Renamed risk policies to SIGN-IN risk policies in preparation for the upcoming USER risk in Conditional Access

# Script V1.3
* Added a endpoint parameter to specify which Graph endpoint should be used (V1.0, Beta, Canary) - defaults to V1.0

# Script V1.2
* The automation now creates a AAD group for administrative accounts that will be targeted in the M365 admin protection. This group can be used for administrative accounts that do NOT have a AAD privileged role. For example this could be a admin in one of the other M365 RBAC systems, e.g. Security and Compliance Center. You will have to manually populate this group.

# Script V1.1

This version contains breaking changes which do not make it possible to update existing V1.0 deployments.

* Added support for ring based deployment
* Added support for permanent and temporary exclusion group per policy
* Added new M365 admin roles to protection (Hybrid identity administrator, Network administrator, Printer administrator, Printer technician)
* Adjusted templates from 'deviceStates' to 'devices'
* Each policy in the repository now has a well known assigned number
* Switched repository to report only mode
* Updating policies is no longer based on display Name it now requires the policy id in the JSON file

# V1.0
Initial release