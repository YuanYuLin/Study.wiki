1. Clone Build Env

```bash
cd <working dir>
git clone https://github.com/YuanYuLin/Study.git
cd Study
````

2. Execute obmc.sh to fetch openbmc
```bash
./obmc.sh`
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