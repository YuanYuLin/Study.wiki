```C
module_platform_driver(dummy_driver);
struct bus_type platform_bus_type = {
    .name       = "platform",
    .dev_groups = platform_dev_groups,
    .match      = platform_match,
    .uevent     = platform_uevent,
    .probe      = platform_probe,
    .remove     = platform_remove,
    .shutdown   = platform_shutdown,
    .dma_configure  = platform_dma_configure,
    .dma_cleanup    = platform_dma_cleanup,
    .pm     = &platform_dev_pm_ops,
};
EXPORT_SYMBOL_GPL(platform_bus_type);
```
```mermaid
stateDiagram
[*] --> module_platform_driver:dummy_driver
module_platform_driver --> module_driver

module_driver --> dummy_driver_init:dummy_driver
dummy_driver_init  --> platform_driver_register
platform_driver_register --> driver_register
note right of driver_register
    assigned struct platform_bus_type to bus
end note
driver_register --> driver_find
state if_driver_find <<choice>>
driver_find --> if_driver_find 
if_driver_find  --> bus_add_driver : driver_find == true
if_driver_find  --> [*] : driver_find == false
bus_add_driver --> driver_add_groups

module_driver --> dummy_driver_exit:dummy_driver
dummy_driver_exit --> platform_driver_unregister
platform_driver_unregister --> driver_unregister

module_platform_driver 

```