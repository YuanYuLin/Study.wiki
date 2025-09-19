Building System functions:
* Create [**_Target CrossCompiler_**] from Host
* Build [**_Bootloader(u-boot)_**] by Target CrossCompiler
* Build [**_Linux Kernel(FitImage)_**] by Target CrossCompiler
* Create [**_Root filesystem_**] by Target CrossCompiler

***
Configuration of OpenBmc Building System - Yocto 
* Target CrossCompiler
    * DEFAULTTUNE ?= "arm1176jzfshf"
    * include properly ARCH file(meta/conf/machine/include/)
* Bootloader(u-boot)
    * PREFERRED_PROVIDER_virtual/bootloader ?= "u-boot"
    * UBOOT_MACHINE = "rpi_config" # configs
    * UBOOT_ENTRYPOINT = "0x00008000"
    * UBOOT_DEVICETREE = "bcm2835-rpi-a"
* Linux Kernel(FitImage)
    * PREFERRED_PROVIDER_virtual/kernel ?= "linux-abc"
    * KERNEL_IMAGETYPE ?= "fitImage"
    * KERNEL_CLASSES ?= "kernel-fitimage"
    * KERNEL_DEVICETREE ?= "broadcom/bcm2835-rpi-a.dtb"
* Root filesystem

***
* Debug 
    * bitbake -e obmc-phosphor-image : output building scripts and variables
***
---
System porting
---
```mermaid
classDiagram
meta-common --* meta-plat_ast2600
meta-common --* meta-plat_rpi1a
meta-plat_rpi1a --* meta-plat_rpi1a_pmc
meta-common --* meta-plat_rpi2b
meta-plat_rpi2b --* meta-plat_rpi2b_pmc
meta-common --* meta-plat_x86_64
```