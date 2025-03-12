Page Event - Page OnLoad:
```URL
* Get /redfish/v1/Managers/bmc
```
```C++
RedfishService::requestRoutesManager(App)
```
* Get /redfish/v1/Managers/bmc/NetworkProtocol
```C++
RedfishService::requestRoutesNetworkProtocol(App)
```

Page Event - Click Save Settings:
```URL
Patch /redfish/v1/Managers/bmc/NetworkProtocol
Payload:
    {"NTP":{"ProtocolEnabled":true,"NTPServers":["clock.stdtime.gov.tw"]}}
```
```C++
RedfishService::requestRoutesNetworkProtocol(App)
```

NTP update 流程:
``` Flow
bmcweb:::RedfishService::requestRoutesNetworkProtocol(App) -> phosphor-time-manager:::Manager::onSettingsChanged()
```