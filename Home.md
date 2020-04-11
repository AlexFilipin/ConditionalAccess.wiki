# Quick-start

## Choose your policy set
First we have to find out which policy set is the right one, there are two aspects to this. You can find the policy sets [here](https://github.com/AlexFilipin/ConditionalAccess/tree/master/PolicySets), just take a quick look at the folder names to be familiar with them.

### Your zero trust maturity level
You can find more details about the zero trust maturity level in this [Microsoft blog](https://www.microsoft.com/security/blog/2019/11/11/zero-trust-strategy-what-good-looks-like/). The maturity level provides us with information about which signals we can include in a conditional access decision. When choosing a 'starter' set, however, this is primarily reduced to one question: **Are your devices already registered in Azure AD?**

You have rolled out [Hybrid Azure AD Join](https://docs.microsoft.com/en-us/azure/active-directory/devices/concept-azure-ad-join-hybrid) or your devices are managed via Intune to receive [device compliance](https://docs.microsoft.com/en-us/mem/intune/protect/device-compliance-get-started)? Then one of the three **'device trust'** policy sets are right for you.

Your devices are not yet registered in Azure AD? Immediately start work on that! In the interim the **'network trust'** policy sets can help you if you can name your companies internet breakouts.

There also is a 'bare minimum' policy set, I do not recommend it but it get's close to the deprecated [baseline policies](https://docs.microsoft.com/en-us/azure/active-directory/conditional-access/concept-baseline-protection), even in my 'bare minimum' policy set you would have do think about your internet breakouts.

If you do not want to spend any time with conditional access but still want security, go enable [security defaults](https://docs.microsoft.com/en-us/azure/active-directory/fundamentals/concept-fundamentals-security-defaults).

### Your licensing status
Both the network trust and the device trust policy set are available in three variants depending on your licensing.

All users are licensed with Azure AD Premium P2? Go with the **'AADP2'** version, it will target risk based policies to all users.

Only a subset of users are Azure AD Premium P2 licensed? Go with the **'AADP1 and AADP2'** version, it will traget risk based policies to a dynamic AADP2 user group.

No Azure AD Premium P2? Go with the **'AADP1'** version, it will not create any risk based policies.

### Note
All rules are created disabled, so if you choose a network trust policy set you could use the device trust policy set instead and only enable some of the policies. The device trust policy set includes all network trust policies. So while the rules are already in place they are deactivated and as soon as the devices are registered in Azure AD they can be activated, but this is a matter of taste.

## Deploy the policy set

## Post policy set deployment tasks

## Evaluation and roll-out