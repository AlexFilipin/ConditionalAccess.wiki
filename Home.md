# Quick-start
You don't have any conditional access policies yet and don't know which ones to create? You already have conditional access policies but you are not sure if they are 'right'? You already have conditional access policies but no overview anymore?

The following sections will help you to find a policy set that consists of several policies with the intention to secure your tenant in a holistic way without having to change the policies every day.

## Choose your policy set
You can find the policy sets [here](https://github.com/AlexFilipin/ConditionalAccess/tree/master/PolicySets), just take a quick look at the folder names to be familiar with them.

Since risk-based conditional access policies require Azure AD Premium P2 ([part of EMS E5, M365 E5 Security and M365 Security](https://m365maps.com/Microsoft%20365%20Enterprise.htm)) the right policy set for your organization will be determined based on your licensing. 

You have Azure AD Premium P2 for all users? Use [Category structure for AADP2](https://github.com/AlexFilipin/ConditionalAccess/tree/master/PolicySets/Category%20structure%20for%20AADP2)

Your users have a mixture of Azure AD Premium P1 and P2? Use [Category structure for AADP1 and AADP2 mixture](https://github.com/AlexFilipin/ConditionalAccess/tree/master/PolicySets/Category%20structure%20for%20AADP1%20and%20AADP2%20mixture)

You have Azure AD Premium P1 for all users? Use [Category structure for AADP1](https://github.com/AlexFilipin/ConditionalAccess/tree/master/PolicySets/Category%20structure%20for%20AADP1)

**Every organization is different and so is every conditional access concept. The policy sets should therefore be seen as a blueprint that can be further customized.**

### It's a blueprint
Even if you have decided on a policy set, this does not mean that it is already the perfect solution for your company. The following questions can help you to customize the policy set, many of the required alternatives are already available as policies in the [policy repository](https://github.com/AlexFilipin/ConditionalAccess/tree/master/PolicyRepository). These questions do not necessarily have to be clarified before the first deployment, some of them will have to be addressed at the latest in the [evaluation and roll-out phase](https://github.com/AlexFilipin/ConditionalAccess/wiki#evaluation-and-roll-out).

* The most important question will be where your company is in the [maturity level for strong authentication](https://github.com/AlexFilipin/ConditionalAccess/wiki/Strong-authentication-maturity), the policy sets are **only at maturity level 1 or 2 of 4**. 
* A second key part is your [BYOD approach](https://github.com/AlexFilipin/ConditionalAccess/wiki/BYOD-approaches), the policy sets are using [session controls and app protection policies for O365](https://github.com/AlexFilipin/ConditionalAccess/wiki/O365-data-loss-prevention).
* In addition, one question is how the policies are structured, the policy sets use a category structuring, for some companies a structure based on persona's makes more sense. Furthermore there are many other frameworks which can bring other structuring logic. The [framework structure](https://github.com/AlexFilipin/ConditionalAccess/wiki/Framework-structure) can give you some ideas.

In addition, there are numerous other factors that can influence the concept, fore more details and true deep-dive on the blueprint decisions you should take a look at the [Conditional Access guidance](https://github.com/AlexFilipin/ConditionalAccess/wiki/Conditional-access-guidance) and make yourself familiar with the [zero trust maturity level](https://www.microsoft.com/security/blog/2019/11/11/zero-trust-strategy-what-good-looks-like/).

### Finding your policy set

You have rolled out [Hybrid Azure AD Join](https://docs.microsoft.com/en-us/azure/active-directory/devices/concept-azure-ad-join-hybrid) or your devices are managed via Intune to receive [device compliance](https://docs.microsoft.com/en-us/mem/intune/protect/device-compliance-get-started)? Then one of the three **'device trust'** policy sets are right for you.

Your devices are not yet registered in Azure AD? Immediately start work on that! In the interim the **'network trust'** policy sets can help you if you can name your companies internet breakouts.

There also is a 'bare minimum' policy set, I do not recommend it but it get's close to the deprecated [baseline policies](https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/concept-baseline-protection), even in my 'bare minimum' policy set you would have do think about your internet breakouts.

If you do not want to spend any time with conditional access but still want security, go enable [security defaults](https://docs.microsoft.com/en-us/azure/active-directory/fundamentals/concept-fundamentals-security-defaults).

Both the network trust and the device trust policy set are available in three variants depending on your licensing.

All users are licensed with Azure AD Premium P2? Go with the **'AADP2'** version, it will target risk based policies to all users.

Only a subset of users are Azure AD Premium P2 licensed? Go with the **'AADP1 and AADP2'** version, it will traget risk based policies to a dynamic AADP2 user group.

No Azure AD Premium P2? Go with the **'AADP1'** version, it will not create any risk based policies.

### Note
All rules are created in report only mode, so if you choose a network trust policy set you could use the device trust policy set instead and only enable some of the policies. The device trust policy set includes all network trust policies. So while the rules are already in place they are deactivated and as soon as the devices are registered in Azure AD they can be activated, but this is a matter of taste. Do not deploy a policy set containing AADP2 if your tenant licensing level is only AADP1, it may fail.

![Implementation strategy pillars](https://i.imgur.com/rherm1i.png)

![Implementation strategy overview](https://i.imgur.com/WIPx8KP.png)

## Deploy the policy set
1. Download the [Deploy-Policies.ps1](https://github.com/AlexFilipin/ConditionalAccess/blob/master/Deploy-Policies.ps1) script
2. Download your desired [policy set](https://github.com/AlexFilipin/ConditionalAccess/tree/master/PolicySets)
3. The script requires the following [Microsoft Graph PowerShell Modules](https://docs.microsoft.com/en-us/graph/powershell/installation) which require PowerShell 5.1 or later (PowerShell 7 **is** supported):
     * Microsoft.Graph.Authentication
     * Microsoft.Graph.Groups
     * Microsoft.Graph.Identity.SignIns
4. The script connects with the delegated scopes "Policy.ReadWrite.ConditionalAccess", "Group.ReadWrite.All", "Policy.Read.All" and "Application.Read.All" hence you at least require the Conditional Access administrator and Groups administrator role and will have to consent to the Microsoft Graph PowerShell application. Note, even though it includes the "Application.Read.All" scope, you do NOT require Application administrator. However depending on your tenants [consent settings](https://docs.microsoft.com/en-us/azure/active-directory/manage-apps/configure-user-consent?tabs=azure-portal) you may initially require (Cloud) Application Administrator to consent the delegated permissions for the "Microsoft Graph PowerShell" application.
5. Run the Deploy-Policies.ps1 script e.g. .\Deploy-Policies.ps1 -Prefix "CA" -Ring "ALL" -PoliciesFolder "C:\Repos\ConditionalAccess\Policies" - **DISCLAIMER**: The policy sets are provided in [report-only mode](https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/concept-conditional-access-report-only) - Policies in report-only mode requiring compliant devices may prompt users on macOS, iOS, and Android to select a device certificate. You can either adjust the JSON templates to exclude the device platforms macOS, iOS and Android or adjust the JSON files to deploy the policies in [disabled state](https://github.com/AlexFilipin/ConditionalAccess/wiki/Policy-states) to get a better understanding first.

Note: The solution already supports updating existing policies based on a [policy id in the JSON file](https://github.com/AlexFilipin/ConditionalAccess/wiki/Updating-policy-sets).

## Post policy set deployment tasks
1. Add your emergency access account to the 'Exclusion_EmergencyAccessAccounts' group. If you do not have a emergency access account yet, [create one](https://docs.microsoft.com/en-us/azure/active-directory/users-groups-roles/directory-emergency-access).
2. Add your Azure AD Connect Service Account to the 'Exclusion_SynchronizationServiceAccounts' group. Display name in AAD is 'On-Premises Directory Synchronization Service Account'
3. Add your internet breakouts as [trusted locations](https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/location-condition) 
4. Enable the [combined security information registration](https://docs.microsoft.com/en-us/azure/active-directory/authentication/concept-registration-mfa-sspr-combined) otherwise the policy to restrict MFA registration will not work.
5. Ensure modern authentication is activated on Exchange Online via [M365 Admin Portal](https://docs.microsoft.com/en-us/microsoft-365/admin/security-and-compliance/set-up-multi-factor-authentication?view=o365-worldwide#turn-on-modern-authentication-for-your-organization) or [PowerShell](https://docs.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/enable-or-disable-modern-authentication-in-exchange-online) - For tenants created after August 1, 2017 it's on by default.
6. Ensure modern authentication is activated on [Skype for Business Online](https://social.technet.microsoft.com/wiki/contents/articles/34339.skype-for-business-online-enable-your-tenant-for-modern-authentication.aspx) - For tenants created after August 1, 2017 it's on by default.
7. Consider re-certification of exclusions, e.g. you could create [access reviews](https://docs.microsoft.com/en-us/azure/active-directory/governance/access-reviews-overview) for your exclusion groups
8. Define a [strategy](https://github.com/AlexFilipin/ConditionalAccess/wiki/Strong-authentication-registration-enforcement) how your users will register for MFA
9. If your policy set contains the O365 data protection policies, enable the app enforced restrictions on [Exchange Online](https://techcommunity.microsoft.com/t5/outlook-blog/conditional-access-in-outlook-on-the-web-for-exchange-online/ba-p/267069) and [SharePoint Online](https://docs.microsoft.com/en-us/sharepoint/control-access-from-unmanaged-devices). Note, this will create two policies that are enabled for all users, you can delete them as your policy set already contains them.
10. If your policy set contains the O365 data protection policies, create [App Protection Policies](https://docs.microsoft.com/en-us/mem/intune/apps/quickstart-create-assign-app-policy)
11. Consider audit log alerts for a) Emergency access account usage b) Conditional access configuration changes c) Accounts added to conditional access exclusion. You could achieve this with [Azure Sentinel](https://docs.microsoft.com/en-us/azure/sentinel/connect-azure-active-directory) or [Azure Monitor](https://docs.microsoft.com/en-us/azure/active-directory/reports-monitoring/concept-activity-logs-azure-monitor). Example KQL queries can be found [here](https://github.com/AlexFilipin/ConditionalAccess/wiki/Alerts).
12. The admin protection currently covers Azure AD roles as well as the Azure Management application, you may want to extend this protection.
     * This could mean to e.g. include AWS in the privileged systems applications.
     * It could also mean that users are considered privileged users in other M365 RBAC systems. These other systems require you to list the accounts to be protected. As of now Conditional Access can only target Azure AD roles, which is only one of several M365 RBAC systems. To do this, the automation creates an administrator group which is protected by the M365 admin protection [100 - 103]. This group must be filled and maintained.:
          * Exchange
          * Intune
          * Cloud App Security
          * Security & Compliance Center
          * Microsoft Defender Advanced Threat Protection
          * Azure AD Entitlement Management
          * Commerce
13. Make sure your Intune [compliance policy settings](https://i.imgur.com/IiEL1eT.png) are set to "Mark devices with no compliance policy assigned as: **Not Compliant**.
14. If you are using Intune compliance for your device trust make sure to create your [compliance policies](https://docs.microsoft.com/en-us/mem/intune/protect/create-compliance-policy)
15. Convert users from [per-user MFA to Conditional Access](https://docs.microsoft.com/en-us/azure/active-directory/authentication/howto-mfa-userstates#convert-users-from-per-user-mfa-to-conditional-access-based-mfa) based MFA
16. Enable [password writeback](https://docs.microsoft.com/en-us/azure/active-directory/authentication/tutorial-enable-sspr-writeback) for user risk policies
17. Enable [password hash sync](https://docs.microsoft.com/en-us/azure/active-directory/hybrid/whatis-phs) if you want to benefit from the [user risk policies / leaked credential detection](https://docs.microsoft.com/en-us/azure/active-directory/identity-protection/concept-identity-protection-risks#user-risk)
18. If you already know service accounts that need to be excluded from the policies, you can add them to the permanent exclude groups created for each policy. At the same time you should ask yourself if the process can be optimized, e.g. changing the service account to a service principle e.g. with certificate based authentication or a managed identity for Azure resources. If you are not sure which service accounts have to be excluded, don't worry, they will be identified in the evaluation and roll-out phase described in the next section. However, here is a list of potential accounts:
     * Azure Information Protection unified labeling scanner
19. Blocking legacy authentication with Conditional Access is great, disabling legacy authentication on service level (e.g. SharePoint or Exchange Online) is even better, [take a look](https://github.com/AlexFilipin/ConditionalAccess/wiki/Block-legacy-authentication-on-service-level).

## Evaluation and roll-out
I recommend to familiarize yourself with the rules in detail and to evaluate them first in [report-only mode](https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/concept-conditional-access-report-only). 

The process of a successful impact evaluation and rollout could look as follows:
1. Deploy your desired policy set in report-only mode to all users. In Deploy-Policies.ps1 this is possible with the parameter $RingTargeted NOT set or set to FALSE. In this case the policies will be targeted to ALL USERS.
2. Evaluate the impact of the policies using the [Conditional Access Insights Workbook](https://docs.microsoft.com/en-us/azure/active-directory/reports-monitoring/howto-use-azure-monitor-workbooks#conditional-access-insights).
3. Based on your evaluation you will find 
     * Policies you can enable immediately 
     * Policies you can enable for ALL USERS after minimal clarification / follow-ups with other teams 
     * Policies that will require testing and a ring based deployment method, e.g. IT first, KEYUSER next and finally the hole company.
4. Lets imagine you did deploy a policy set with 24 policies and let's assume for 5 of these policies you will require a ring based rollout / testing. You can now use the [ring-based](https://github.com/AlexFilipin/ConditionalAccess/wiki/Ring-based-deployment) deployment of this solution to deploy a second / third / X set of these 5 policies to bring the policies to your rings while keeping the initial 5 policies from your first deployment for report-only mode analysis.

## Documentation
If you use this solution to make [changes to your policies](https://github.com/AlexFilipin/ConditionalAccess/wiki/Updating-policy-sets), the JSON files serve as technical documentation that can be versioned and restored via source control.

In addition to this it can make sense to create an easy to read documentation, e.g. in form of an Excel sheet. [Nicola Suter](https://twitter.com/nicolonsky) offers a [script solution](https://github.com/nicolonsky/ConditionalAccessDocumentation) for this.

[Daniel Chronlund](https://twitter.com/DanielChronlund) also offers a [documentation solution](https://github.com/DanielChronlund/DCToolbox) in his DCToolBox.

Microsoft also released [Azure AD Exporter](https://github.com/microsoft/azureadexporter).

Fortigi offers a great Conditional Access [PowerShell Module](https://github.com/Fortigi/ConditionalAccess).

[Microsoft365DSC](https://microsoft365dsc.com/) is another great tool.