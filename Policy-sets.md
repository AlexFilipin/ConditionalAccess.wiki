# Design principals
You can find the basic principals my policy sets are following [here](https://github.com/AlexFilipin/ConditionalAccess/wiki/Design-principals).

# Philosophy
My policy sets all follow a granular principle in which policies complement each other. Let's see what this means using parts of the policy set 'Device trust with AADP1' as example.

## Complement
First we create a **base protection**

> Base protection - All apps Require MFA or trusted device or trusted location

> Base protection - Register security information Require trusted device or location For internal users

You notice that this will require MFA **or** trusted device **or** trusted location for all apps. But for some apps this will not be enough. This base protection is now extended by the **application protection** and we can add this on top of the base protection, e.g.

> Application protection - Specific apps Require trusted device

So if we have an app for which the base protection is not sufficient, we can simply add it to one of the application protection policies for additional protection, but this would be a conscious decision. Our base protection, on the other hand, is aimed at all applications and when we add a new application we only have to ask ourselves, does the app require more than the base protection?

## Granular
If we take a closer look at the policies, we see that I do not have policies with controls that are logically ANDed. Instead I have them granular split into separate policies.

Here in the admin protection

> Admin protection - All apps Require MFA For M365 admins

> Admin protection - All apps Require trusted device For M365 admins

> Admin protection - All apps Require trusted location For M365 admins

Why? It gives us flexibility, let's imagine that normally we would have liked to switch on all three of the above mentioned controls. But now we work with an external consultant who also has admin rights. In the granular structure we can simply exclude them from the 'trusted device' and 'trusted location' policy and still get the MFA protection. If all controls were in one policy we would have a problem because we would also have to exempt them from the MFA requirement.

And here in the application protection

> Application protection - Specific apps Require MFA

> Application protection - Specific apps Require trusted device

> Application protection - Specific apps Require trusted location

Instead of building fixed application classifications that require specific combinations of controls, the granular approach applies here as well. So when we are dealing with an application, we simply ask ourselves, "Is the base  protection sufficient? If not, we can ask ourselves, do we need MFA, do we need a trusted device, do we need a trusted location. Depending on how the questions turn out, we simply add the application to the policies, very granular and individual, a kind of tagging.

# MFA registration enforcement
The base protection includes the following two policies:
> Base protection - All apps Require MFA or trusted device or trusted location

> Base protection - Register security information Require trusted device or location For internal users

The second policy prevents attackers to perform MFA registration for a user whose username and password are breached. Enable the [combined security information registration](https://docs.microsoft.com/en-us/azure/active-directory/authentication/concept-registration-mfa-sspr-combined) otherwise the policy to restrict MFA registration will not work. But with these two policies, it is quite possible that employees do not have to register for MFA, as they always fulfill the base protection by a trusted device or trusted location. However, we have to expect that at some point this situation will no longer be the case, the employee will exceptionally work from home or instead of the base protection, for example, a risk-based policy could be triggered. In this case, however, they could not successfully complete the MFA challenge, as in this situation they are no longer distinguishable from an attacker.

So we have to think about how to get our employees registered for MFA even though they will very rarely receive MFA queries. The following options are available to us

* [Identity Protection Multi-Factor Authentication registration policy](https://docs.microsoft.com/en-us/azure/active-directory/identity-protection/howto-identity-protection-configure-mfa-policy) - allows the user to skip the registration for up to 14 days but require AADP2
* Azure Active Directory self-service password reset registration settings - user is forced to complete the registration immediately
* Proactive end-user communication - User is not forced, has as much time as they want
* Short term MFA enforcement without exceptions - user is forced to complete the registration immediately
* Prepopulate MFA information with the [Microsoft Graph authentication methods API](https://msendpointmgr.com/2020/10/23/prepopulate-mfa-phone-authentication-solution/), example community solutions: [MSEndpointMgr](https://msendpointmgr.com/2020/10/23/prepopulate-mfa-phone-authentication-solution/) & [Jan Bakker](https://janbakker.tech/prepopulate-phone-methods-using-a-custom-connector-in-power-automate/)

You can find the policy sets [here](https://github.com/AlexFilipin/ConditionalAccess/tree/master/PolicySets).