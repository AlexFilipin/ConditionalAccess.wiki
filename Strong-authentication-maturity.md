Our goal is to establish a strong identity on a trustworthy device, in some edge-cases we might want to allow usage of an untrusted device but add additional controls e.g. DLP on top of it. The following is just one example how the journey could look like, the timing can also be slightly different e.g. trustworthy devices before the MFA rollout. 

# Maturity 1: No MFA rollout, maybe some trustworthy devices
* Trusted Location **OR** Trusted Device **OR** MFA
* **AND** Context based tightening 

# Maturity 2: MFA rollout, maybe some trustworthy devices
* Trusted Location **OR** Trusted Device
  * Context based **exceptions**, possibly with session controls or app protection
* **AND** Risk based MFA

# Maturity 3: MFA rollout & Modern Endpoint Management
* Trusted Device
  * Context based **exceptions**, possibly with session controls or app protection
* **AND** Risk based MFA

# Maturity 4: MFA rollout & Modern Endpoint Management & WHFB rollout
* Trusted Device
  * Context based **exceptions**, possibly with session controls or app protection
* **AND** Always MFA: Only with WHFB/FIDO2 login on devices for MFA claim in PRT, this prevents MFA fatigue