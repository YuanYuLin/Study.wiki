```
webui-vue -- tmp/work/all-openbmc-linux/webui-vue/1.0+gitAUTOINC+0f6147ca25-r1/git/src
bmcweb -- tmp/work/armv7ahf-vfpv4d16-openbmc-linux-gnueabi/bmcweb/1.0+gitAUTOINC+28f4b387a0-r0/git
```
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
    User->>web-vue: PageOnLoad
    web-vue->>+bmcweb.RedfishService: Get /redfish/v1/Managers/bmc
    bmcweb.RedfishService-->>-web-vue: requestRoutesManager(App)
    web-vue->>+bmcweb.RedfishService: Get /redfish/v1/Managers/bmc/NetworkProtocol
    bmcweb.RedfishService-->>-web-vue: requestRoutesNetworkProtocol(App)
    web-vue->>User: PageRender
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
note for timedated "systemd"
class timedated {
void method_set_ntp()
}
```
```mermaid
sequenceDiagram
    User->>web-vue: Click Save Settings
    web-vue->>bmcweb.RedfishService: Patch /redfish/v1/Managers/bmc/NetworkProtocol
    Note over web-vue,bmcweb.RedfishService: JSON Payload:<br/>{"NTP":{<br/>"ProtocolEnabled":true,<br/>"NTPServers":["clock.stdtime.gov.tw"]<br/>}}
    bmcweb.RedfishService->>DBUS: requestRoutesNetworkProtocol(App)
    Note over bmcweb.RedfishService,DBUS: async_method_call(<br/>"xyz.openbmc_project.Settings",<br/>"/xyz/openbmc_project/time/sync_method",<br/>"org.freedesktop.DBus.Properties",<br/>"Set",<br/>"xyz.openbmc_project.Time.Synchronization",<br/>"TimeSyncMethod"<br/>)
    DBUS->>phosphor-time-manager.Manager: onSettingsChanged()
    phosphor-time-manager.Manager->>+DBUS: updateNtpSetting()
    Note over phosphor-time-manager.Manager,DBUS: new_method_call(<br/>"org.freedesktop.timedate1",<br/>"/org/freedesktop/timedate1",<br/>"org.freedesktop.timedate1",<br/>"SetNTP"<br/>)
    DBUS-->>-systemd.timedated: method_set_ntp()
```

