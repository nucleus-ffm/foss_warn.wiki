**Draft. Not ready for production**

# What is UnifiedPush?
[UnifiedPush](https://unifiedpush.org/) is a set of tool for push-notifications. Instead of polling, the client receive a push-notification and wakes up to perform an action. FOSSWarn uses unifiedPush to inform the client that an alert for the subscription occurred and the client can inform the user about that.

# Why do I need to install one. What is different to previous versions of FOSSWarn
In previous version of FOSSWarn, the app has used a polling service to check if there are alerts for the user. This has some downsides and drains you battery and produces a delay until you receive a notifications. Since version 1.0 FOSSWarn uses the FOSS Public Alert Server to receive alerts and notifications. In order to receive these near real time notifications the server uses UnifiedPush and the client to.

# Why not use goggle' push infrastructure
The whole project is about implementing a free and opensource infrastructure whithout the need for proprietary components. But you can select a Distributor which uses goggle if you really want.  

# Install a distributor
## Android
If you already have a distributor installed choose this distributor in the selection menu. If you do not have a distributor installed, take a look at the overview which distributors are available for your platform. [To the overview](https://unifiedpush.org/users/distributors). If you don't know which one to choose, try `nfty`.

### for nfty: Which default server should I use?
**Do not use the default (ntfy.sh) server.** This server has a rate limit of 250 notifications per day for each publisher. We can therefore not accept subscriptions with this push server. Please change the default server in the settings of the ntfy app and select, e.g., `https://unifiedpush.kde.org`. 

If you don't change the server, the default FOSS Public Alert Server instance will not accept any subscriptions with this server. So if you get the error message `Your UnifiedPush Server ntfy.sh is blocked`, please check the ntfy app and change the default server. You can reset the push configuration in FOSS Warn under developer options and "troubleshoot notifications."

### Conversations as distributor
Please note that there is an issue with Conversations as UP distributor for FOSSWarn. This issue is tracked in [#226](https://github.com/nucleus-ffm/foss_warn/issues/226). We are trying to fix that soon. In the meantime, please use a different UnifiedPush distributor.


## Linux
For Linux there is only `kunifiedpush` available. The package is available for most platforms. [Here](https://repology.org/project/kunifiedpush/versions), you can check if your distro has the package. (you need at least version `25.04.0`)
