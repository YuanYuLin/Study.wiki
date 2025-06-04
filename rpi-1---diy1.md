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
    A[["Virtual BMC(RPI + x86_64)"]]:3
	RPI space x86_64
	RPI --"Remote PowerOn/Off"--> x86_64
```
```mermaid
block-beta
    columns 3
    block:group1:1
        RPI
    end
    block:group3:1
        columns 2
        Container KVM
        OS["OBMC Linux"]:2
        x86_64:2
    end    
```