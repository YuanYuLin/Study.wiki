## Power supplies:
##List PSUs
/redfish/v1/Chassis/{}/PowerSubsystem/PowerSupplies/{}
### getPowerSupplyState():
    getProperty(<service>, <objPath>, "xyz.openbmc_project.Inventory.Item", "Present")
### getPowerSupplyHealth():
    getProperty(<service>, <objPath>, "xyz.openbmc_project.State.Decorator.OperationalStatus", "Functional")
### getPowerSupplyAsset():
    getAllProperties(<service>, <objPath>, "xyz.openbmc_project.Inventory.Decorator.Asset")
### getPowerSupplyFirmwareVersion():
    getProperty(<service>, <objPath>, "xyz.openbmc_project.Software.Version", "Version")
### getPowerSupplyLocation():
    getProperty(<service>, <objPath>, "xyz.openbmc_project.Inventory.Decorator.LocationCode", "LocationCode")
### getEfficiencyPercent():
    getSubTree("/xyz/openbmc_project", 0, {"xyz.openbmc_project.Control.PowerSupplyAttributes"})
### getLocationIndicatorActive():
    getAssociatedSubTree(<objPath> + "/identifying", "/xyz/openbmc_project/led/groups", 0, "xyz.openbmc_project.Led.Group")