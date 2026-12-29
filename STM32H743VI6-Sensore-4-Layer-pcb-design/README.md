# STM32H743VI6 Sensor 4-Layer PCB design

1. **MCU**: STM32H743VITx (U7)
2. **3.3V Buck Converter**: TPS62132 (U4)
3. **3.3V Analog LDO Regulator**: LP5907MFX-3.3 (U1)
4. **3.3V Backup LDO Regulator**: LT1762-3.3 (U2)
5. **Li-Ion Battery Charger**: BQ25601 (U9)
6. **Barometric Pressure Sensor**: BMP280 (U3)
7. **6-Axis IMU (Gyroscope & Accelerometer)**: ICM-20602 (U6)
8. **3-Axis Magnetometer**: MMC5883MA (U10)
9. **Temperature and Humidity Sensor**: SHT4x (U11)
10. **SPI NOR Flash Memory**: W25X40CLSN (U8)
11. **USB Type-C Connector**: USB_C_Receptacle_USB2.0_14P (J2)
12. **USB ESD Protection Array**: USBLC6-2SC6 (U5)
13. **SWD Debug Header**: Conn_02x05_Odd_Even (J1)
    
![scheme](./images/STM32H7_scheme.svg)
![pcb](./images/STM32H7_PCB.png)

