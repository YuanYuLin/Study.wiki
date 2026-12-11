# Linux Kernel — Platform Driver 註冊流程

本頁整理 platform driver 從 module 載入到註冊完成的路徑，以及 `platform_bus_type` 各 callback 的分工。

重點流程（對照下方狀態圖）：

1. `module_platform_driver(dummy_driver)` 展開為 module 的 init/exit：載入時呼叫 `platform_driver_register`，卸載時呼叫 `platform_driver_unregister`。
2. `platform_driver_register` 把 driver 的 `bus` 指定為 `platform_bus_type`，再呼叫 `driver_register` 進入 driver core。
3. driver core 先以 `driver_find` 檢查同名 driver 是否已存在；不存在才 `bus_add_driver`，再 `driver_add_groups` 建立 sysfs 屬性群組。
4. 註冊完成後發出 `kobject_uevent` 通知 user space，並排入 deferred probe，之後由 bus 的 `match`（`platform_match`）配對 device 與 driver，配對成功呼叫 `probe`（`platform_probe`）。

`platform_bus_type` 的 callback 分工：`match` 決定 device 與 driver 是否配對；`probe`/`remove` 在綁定與解除綁定時執行；`uevent` 組裝 uevent 環境變數；`shutdown` 於系統關機時呼叫；`dma_configure`/`dma_cleanup` 處理 DMA 設定；`pm` 指向 power management ops。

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
state if_bus_add_driver <<choice>>
bus_add_driver --> if_bus_add_driver
if_bus_add_driver --> driver_add_groups : bus_add_driver == true
if_bus_add_driver --> [*] : bus_add_driver == false
state if_driver_add_groups <<choice>>
driver_add_groups --> if_driver_add_groups
if_driver_add_groups --> kobject_uevent : driver_add_groups == true
if_driver_add_groups --> bus_remove_driver : driver_add_groups == false
bus_remove_driver --> [*]
kobject_uevent --> deferred_probe_extend_timeout
deferred_probe_extend_timeout --> [*]

module_driver --> dummy_driver_exit:dummy_driver
dummy_driver_exit --> platform_driver_unregister
platform_driver_unregister --> driver_unregister

module_platform_driver 

```