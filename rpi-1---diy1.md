需求:
能測試 SPI, I2C, CAN, serial, GPIO...等介面
目前手上有的HW:
Arduino, STM32F4 Discovery
想法:
Raspberry Pi 1連接 Arduino/STM32F4 Discovery
```mermaid
sequenceDiagram
    RPI1->>Arduino: SPI Master send
    Arduino->>RPI1: SPI slave send
```