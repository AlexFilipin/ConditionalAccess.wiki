The data protection policies used in the policy sets can be confusing on first sight. The polices cover internal and external users and make sure there is no gap on the device platforms neither on the client apps.

# Internal users
## iOS & Android
|Client app|Access control|
|-|-|
|Browser|Trusted device or app enforced restrictions|
|Modern authentication clients|App protection policy or approved client app|

--> App protection policies even on a trusted iOS/Android device, worth a DLP discussion. Data loss via browser on the trusted device? Rather no DLP controls at all on a trusted device?
## MacOS & Windows
|Client app|Access control|
|-|-|
|Browser|Trusted device or app enforced restrictions|
|Modern authentication clients|Trusted device|

--> Data loss on trusted device would be possible
## Unknown
|Client app|Access control|
|-|-|
|Browser|Indirect app enforced restrictions (cannot be on trusted device) unless blocked via 302|
|Modern authentication clients|Direct block|
# External users
## iOS & Android
|Client app|Access control|
|-|-|
|Browser|Indirect App enforced restrictions (cannot be on trusted device)|
|Modern authentication clients|Direct block|
## MacOS & Windows
|Client app|Access control|
|-|-|
|Browser|Indirect App enforced restrictions (cannot be on trusted device)|
|Modern authentication clients|Indirect block (cannot be on trusted device)|
## Unknown
|Client app|Access control|
|-|-|
|Browser|Indirect App enforced restrictions (cannot be on trusted device) unless blocked via 302|
|Modern authentication clients|Direct block|