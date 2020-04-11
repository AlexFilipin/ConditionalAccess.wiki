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


## Deploy the policy set

## Post policy set deployment tasks

## Evaluation and roll-out