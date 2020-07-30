# Policy repository update 2020-07-30
All JSONs templates have been updated with clientAppTypes related to the upcoming clientAppTypes changes (Link to Microsoft Blog will be added once available)

Before this change most policies have been targeted only to Modern Authentication via

`        "clientAppTypes": []`

Before this change the JSON templates and also the Conditional Access user interface did not show, that policies only applied to Modern Authentication. The Conditional Access UI will now show if policies only apply to Modern Authentication and so will all JSON templates in this repository

`        "clientAppTypes": [`
            `"browser",`
            `"mobileAppsAndDesktopClients"`
        `]`

![Client apps](https://i.imgur.com/5IguiaK.png)

All policy sets already include policies to block Legacy Authentication as long as you make blocking legacy authentication one of your priorities you should not be concerned that all other policies only apply to Modern Authentication.

# Policy repository update 2020-07-22
* Long-term Require app protection policy will replace Require approved client app. There will be no need to require both in the future. Before this update the policy sets have required BOTH an app protection policy and approved client app for O365. Since not all applications support app protection policies yet, this may have caused problems in the previous policy sets. I have now removed the policy to require a approved client app from all policy sets (it's still in the [repository](https://github.com/AlexFilipin/ConditionalAccess/blob/master/PolicyRepository/Data%20protection/503%20-%20RING%20-%20Data%20protection%20-%20O365%20Require%20approved%20client%20app%20When%20using%20modern%20authentication%20clients%20on%20iOS%20or%20Android.json)). Instead policy [502](https://github.com/AlexFilipin/ConditionalAccess/blob/master/PolicyRepository/Data%20protection/502%20-%20RING%20-%20Data%20protection%20-%20O365%20Require%20app%20protection%20policy%20or%20approved%20client%20app%20When%20using%20modern%20authentication%20clients%20on%20iOS%20or%20Android.json) does now require a app protection policy OR approved client app. The behavior will be that apps that support the app protection policy grant, will need to have an app protection policy, but the apps that don't support it yet will have to be on the [approved app list](https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/concept-conditional-access-grant#require-approved-client-app). Once all apps support app protection policies I will switch 502 back to only require app protection policies.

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