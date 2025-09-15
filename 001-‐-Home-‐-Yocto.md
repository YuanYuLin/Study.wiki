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
* Linux Kernel(FitImage)
    * PREFERRED_PROVIDER_virtual/kernel ?= "linux-abc"
    * KERNEL_IMAGETYPE ?= "fitImage"
    * KERNEL_CLASSES ?= "kernel-fitimage"
* Root filesystem
