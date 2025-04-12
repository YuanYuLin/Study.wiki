```
webui-vue -- tmp/work/all-openbmc-linux/webui-vue/1.0+gitAUTOINC+0f6147ca25-r1/git/src
bmcweb -- tmp/work/armv7ahf-vfpv4d16-openbmc-linux-gnueabi/bmcweb/1.0+gitAUTOINC+28f4b387a0-r0/git
```
```mermaid
classDiagram
note for RedfishService "bmcweb"
class RedfishService {
void requestRoutesSystems(App)
}
```
Page Event - Page OnLoad:
```mermaid
sequenceDiagram
    User->>web-vue: PageOnLoad
    web-vue->>+bmcweb.RedfishService: Get /redfish/v1/JsonSchemas/ComputerSystem/ComputerSystem.json
    bmcweb.RedfishService-->>-web-vue: response ComputerSystem.json
    web-vue->>+bmcweb.RedfishService: Get /redfish/v1/Systems/system
    bmcweb.RedfishService-->>+bmcweb.RedfishService: getPowerRestorePolicy()
    bmcweb.RedfishService-->>+DBUS: getPowerRestorePolicy()
    Note over bmcweb.RedfishService,DBUS: getProperty(<br/>"xyz.openbmc_project.Settings", <br/>"/xyz/openbmc_project/control/host0/power_restore_policy", <br/>"xyz.openbmc_project.Control.Power.RestorePolicy", <br/>"PowerRestorePolicy"
    bmcweb.RedfishService-->>-web-vue: BMCWEB_ROUTE(app, "/redfish/v1/Systems/<str>/").privileges(redfish::privileges::getComputerSystem).methods(boost::beast::http::verb::get)
    web-vue->>User: PageRender
```