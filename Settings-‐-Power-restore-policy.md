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
    bmcweb.RedfishService-->>-web-vue: BMCWEB_ROUTE(app, "/redfish/v1/Systems/<str>/").privileges(redfish::privileges::getComputerSystem).methods(boost::beast::http::verb::get)
    web-vue->>User: PageRender
```