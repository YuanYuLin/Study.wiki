> Q. Yocto repository and tested version.

A. Version : scarthgap(5.0).
   Repository : git://git.yoctoproject.org/poky 
   Host OS : Ubuntu 22.04
***

> Q. 如何建立自己的Distrobution?

A. Steps 
   1. 修改 ".templateconf" 檔案 或是 修改變數 "TEMPLATECONF".
***

> Q. 如何bundle initramfs with kernel?

A. 在 Yocto 設定 INITRAMFS_IMAGE 指定要打包的 initramfs image，並設 INITRAMFS_IMAGE_BUNDLE = "1"，kernel 建置時會把 initramfs 一併打包進 kernel image（fitImage）。

```
INITRAMFS_IMAGE = "obmc-phosphor-initramfs"
INITRAMFS_IMAGE_BUNDLE = "1"
```

OpenBMC 的 obmc-phosphor-image 產出的 fitImage-obmc-phosphor-initramfs-*.bin 即為已 bundle initramfs 的 kernel；部署方式見 Build Environment 頁的 TFTP 段落。
***
> Q. 在raspberry 開機過程發現:
[FAILED] Failed to start Enable Lin…ace events in the boot loader.
See 'systemctl status trace-enable.service' for details.

A. 可參考./meta-phosphor/recipes-phosphor/trace-enable/trace-enable.bb
   可從/sys/kernel/debug/tracing/available_events知道目前支援那些事件.

> Q. 當obmc-phosphor-image建立MTD image時, 會使用到的bbclass
A. meta-phosphor/classes/image_types_phosphor.bbclass