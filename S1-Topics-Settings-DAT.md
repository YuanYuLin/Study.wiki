```mermaid
classDiagram
note for RedfishService "bmcweb"
class RedfishService {
void requestRoutesManager(App)
void requestRoutesNetworkProtocol(App)
}
```
Page Event - Page OnLoad:

```mermaid
sequenceDiagram
    User->>WebGui: PageOnLoad
    WebGui->>+RedfishService: Get /redfish/v1/Managers/bmc
    RedfishService-->>-WebGui: requestRoutesManager(App)
    WebGui->>+RedfishService: Get /redfish/v1/Managers/bmc/NetworkProtocol
    RedfishService-->>-WebGui: requestRoutesNetworkProtocol(App)
    WebGui->>User: PageRender
```

Page Event - Click Save Settings:
```URL
Patch /redfish/v1/Managers/bmc/NetworkProtocol
Payload:
    {"NTP":{"ProtocolEnabled":true,"NTPServers":["clock.stdtime.gov.tw"]}}
```
```mermaid
classDiagram
note for Manager "phosphor-time-manager"
class Manager{
void onSettingsChanged()
}
```
```mermaid
sequenceDiagram
    User->>WebGui: Click Save Settings
    WebGui->>RedfishService: Patch /redfish/v1/Managers/bmc/NetworkProtocol
    Note over WebGui,RedfishService: JSON Payload:<br/>{"NTP":{<br/>"ProtocolEnabled":true,<br/>"NTPServers":["clock.stdtime.gov.tw"]<br/>}}
    RedfishService->>DBUS: requestRoutesNetworkProtocol(App)
    Note over RedfishService,DBUS: async_method_call(<br/>"xyz.openbmc_project.Settings",<br/>"/xyz/openbmc_project/time/sync_method",<br/>"org.freedesktop.DBus.Properties",<br/>"Set",<br/>"xyz.openbmc_project.Time.Synchronization",<br/>"TimeSyncMethod"<br/>)
    DBUS->>Manager: onSettingsChanged()
```

