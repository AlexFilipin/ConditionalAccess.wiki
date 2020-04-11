# Policy approach
My policy sets all follow a granular principle in which policies complement each other. Let's see what this means using the policy set example 'Device trust with AADP1'.

## Complement
First we create a **base protection**

> Base protection - All apps Require MFA or trusted device or trusted location

> Base protection - Register security information Require trusted device or location For internal users

You notice that this will require MFA **or** trusted device **or** trusted location for all apps. But for some apps this will not be enough. This base protection is now extended by the **application protection** and we can add this on top of the base protection, e.g.

> Application protection - Specific apps Require trusted device

So if we have an app for which the base protection is not sufficient, we can simply add it to one of the application protection policies for additional protection, but this would be a conscious decision. Our base protection, on the other hand, is aimed at all applications and when we add a new application we only have to ask ourselves, does the app require more than the base protection?

## Granular



You can find the policy sets [here](https://github.com/AlexFilipin/ConditionalAccess/tree/master/PolicySets).