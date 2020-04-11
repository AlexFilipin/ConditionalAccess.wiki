# Policy approach
My policy sets all follow a granular principle in which policies complement each other. Let's see what this means using the policy set example 'Device trust with AADP1'.

## Complement
First we create a basic protection with some policies from the following categories

### Admin protection
Admin protection - All apps Require MFA For M365 admins

### Attack surface reduction
Attack surface reduction - All apps Block access When using active sync
Attack surface reduction - All apps Block access When using legacy authentication
Attack surface reduction - All apps Block access When using unknown or unsupported device platforms

### Base protection
Base protection - All apps Require MFA or trusted device or trusted location
Base protection - Register security information Require trusted device or location For internal users

## Granular



You can find the policy sets [here](https://github.com/AlexFilipin/ConditionalAccess/tree/master/PolicySets).