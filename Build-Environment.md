1. Clone Build Env

```bash
cd <working dir>
git clone https://github.com/YuanYuLin/Study.git
cd Study
```

2. Execute obmc-2.18.0.sh to fetch openbmc
```bash
./obmc-2.18.0.sh
```

3. Change to "Study/obmc"
```bash
cd <working dir>/Study/obmc
```
4. list platforms
```bash
 source setup
```
<details>
<summary>console output</summary>

```output
Target machine must be specified. Use one of:

plat_rpi1
plat_ast2600
```
</details>

5. setup build environment for platform 
```bash
source setup plat_rpi1 <working dir>/build_plat_rpi1_20250313
```
<details>
<summary>console output</summary>

```output
Machine plat_rpi1 found in meta-abc/meta-rpi1
Common targets are:
     obmc-phosphor-image
```
</details>

6. build
```bash
bitbake obmc-phosphor-image
```


***
Software Requirement:\
TFTP Server with build server
For RaspberryPi
```bash
cp tmp/deploy/images/plat_*/fitImage-obmc-phosphor-initramfs-plat_*.bin /srv/tftp/fitimage.rpi1
cp tmp/deploy/images/plat_*/obmc-phosphor-image-plat_*.rootfs.squashfs-xz /srv/tftp/rootfs.squashfs.rpi1
```
```u-boot
tftp 0x5000000 fitimage.rpi1
bootm 0x5000000
```
For AST2600
```bash
cp tmp/deploy/images/plat_*/fitImage-obmc-phosphor-initramfs-plat_*.bin /srv/tftp/fitimage.ast2600
cp tmp/deploy/images/plat_*/obmc-phosphor-image-plat_*.rootfs.squashfs-xz /srv/tftp/rootfs.squashfs.ast2600
```
```u-boot
tftp 0x83000000 fitimage.ast2600
bootm 0x83000000
```