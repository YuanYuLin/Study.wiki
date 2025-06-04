> 需求:
- 能測試 SPI, I2C, CAN, serial, GPIO...等介面

> 目前有的HW:
- Arduino, 
- STM32F4 Discovery(Zephyr)
- AST2600 SSP(Zephyr)

> booting firmware for raspberry pi
- [firmwares](https://github.com/raspberrypi/firmware/tree/master/boot)
- [Config.txt](https://github.com/Evilpaul/RPi-config?tab=readme-ov-file)

> 想法:
- Raspberry Pi 1連接 Arduino/STM32F4 Discovery
---
SPI interface
```mermaid
sequenceDiagram
    RPI1->>Arduino: SPI Master send
    Arduino->>RPI1: SPI slave send
```
I2C interface
```mermaid
sequenceDiagram
    RPI1->>Arduino: I2C Master send
    Arduino->>RPI1: I2C slave send
```
GPIO
```mermaid
sequenceDiagram
    RPI1->>Arduino: GPIO output
    Arduino->>RPI1: GPIO input
```
MTD
```mermaid
sequenceDiagram
    RPI1->>Arduino: MTD read
    Arduino->>RPI1: MTD write
```
Virtual BMC
```mermaid
block-beta
        columns 3
	R1["RPI"] blockArrowId1<["Remote PowerOn/Off"]>(x) X1["x86_64"]
        R2["RPI"] blockArrowId2<["Remote KVM"]>(x) X2["QEMU"]
```
> Remote Power On/Off:
- GPIO: Power button
- GPIO: Power Reset
```mermaid
block-beta
    columns 3
    block:group1:1
        columns 1
        RPI["OBMC RPI"]
    end
    block:group3:1
        columns 2
        Container QEMU
        x86_64["OBMC x86_64"]:2
    end    
```