# Reconfigurable Motion & Robotics Platform Block Diagram

The Reconfigurable Motion & Robotics Platform is comprised of a carrier board containing a 314-pin card edge connector for a MitySOM-5CSx module (included), Four (4) LPC FMC expansion connectors, Ethernet, USB-A, microUSB-B, HDMI, PMOD, and SD Card connections.


<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/CL_bd.png" width="700" hspace="20">

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/CL_n.png" width="700">

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_1.png" valign="middle" />  [MitySoM-5CSx Module](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/CL-CMR-block-diagrams#mitysom-5csx-module) \
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_2.png" valign="middle" />  LPC FMC #4  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_3.png" valign="middle" />  LPC FMC #3  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_4.png" valign="middle" />  LPC FMC #2  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_5.png" valign="middle" />  LPC FMC #1  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_6.png" valign="middle" />  Power Conversion  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_7.png" valign="middle" />  FMC Voltage Selector  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_8.png" valign="middle" />  Boot Select Switches  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_9.png" valign="middle" />  Reset Buttons  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_10.png" valign="middle" />  User LED's  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_11.png" valign="middle" />  JTAG Connector  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_12.png" valign="middle" />  microUSB Console Connector  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_13.png" valign="middle" />  USB-UART bridge  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_14.png" valign="middle" />  HDMI Connector  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_15.png" valign="middle" />  [HDMI Transmitter]  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_16.png" valign="middle" />  RJ45 Ethernet Connector  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_17.png" valign="middle" />  [Ethernet PHY]  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_18.png" valign="middle" />  FMC-1 JTAG Jumpers  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_19.png" valign="middle" />  FMC-2 JTAG Jumpers  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_20.png" valign="middle" />  FMC-3 JTAG Jumpers  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_21.png" valign="middle" />  FMC-4 JTAG Jumpers  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_22.png" valign="middle" />  4x Push Buttons  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_23.png" valign="middle" />  Power Switch  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_24.png" valign="middle" />  Power Jack (+12V Center)  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_25.png" valign="middle" />  PMOD Connector  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_26.png" valign="middle" />  2x USB-A Host Connectors  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_27.png" valign="middle" />  [USB HUB]  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_28.png" valign="middle" />  micro-SD Card Connector  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/dot_29.png" valign="middle" />  [I2C Temp. Sensor]  
</tr><table>

### [MitySoM 5CSx Module] (5CSX-H5-4YA-RI)
  - Intel&reg; Cyclone&reg; V SX:
    -	Dual ARM Cortex&reg; A9 MPU
    -   800MHz clock speed
    -   Dual NEON SIMD Coprocessors
    -   6 High-speed (3.125GHz) Transceivers
    -   85KLE FPGA Fabric
  - Memory
    -   1GB DDR3 HPS RAM (x32 + 8-bit ECC)
    -   16MB Boot QSPI NOR Flash
    -   16MB QSPI NOR Flash

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/MitySom_5CSX-H5-4YA_bd.png" width="800" hspace="20">

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/MitySom_5CSX-H5-4YA.png" width="800" hspace="20">

***

#### [Return to Developer Resources Page](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki#developer-resources)


[MitySoM 5CSx Module]: <https://www.criticallink.com/product/mitysom-5csx/>
[HDMI Transmitter]: <https://www.analog.com/en/products/adv7511W.html#>
[Ethernet PHY]: <https://www.analog.com/en/products/adin1300.html>
[USB HUB]: <https://www.microchip.com/wwwproducts/en/USB2512B>
[I2C Temp. Sensor]: <https://www.analog.com/en/products/ad7415.html>
