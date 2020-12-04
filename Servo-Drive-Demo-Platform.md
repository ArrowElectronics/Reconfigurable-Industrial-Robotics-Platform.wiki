## Introduction

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/servo_drive_kit.png" width="900" />

The Servo Drive Demo is based on the Arrow Reconfigurable Industrial Robotics Platform which uses the Critical Link [Connected Motion and Robotics (CMR) board] with an Intel&reg; Cyclone&reg; V SoC based SOM, and the Analog Devices [Servo Drive FMC mezzanine board]. 

The CMR board is designed to facilitate development of Connected Motion and Robotics using the Critical Link MitySoM System on Module and up to 4 FMC LPC Mezzanine daughter cards. 

The Analog Devices Servo Drive board has the logic needed to drive a 24VDC brushless servo motor. These components are an H-bridge with gate pre-drivers, current sense, and signal conditioning.

### Applications
  * Servo Motor Control


### Supported Devices
  * [ADP2384](https://www.analog.com/en/products/adp2384.html)
  * [LT4356-1](https://www.analog.com/en/products/lt4356-1.html)
  * [ADUM7701-8](https://www.analog.com/en/products/adum7701.html)
  * [ADN4662](https://www.analog.com/en/products/adn4662.html)
  * [AD8628](https://www.analog.com/en/products/ad8628.html)
  * [ADuM5000](https://www.analog.com/en/products/adum5000.html)
  * [IRS2336DSTR](http://www.irf.com/part/HIGH-VOLTAGE-HIGH-SPEED-POWER-MOSFET-AND-IGBT-DRIVER-FOR-3-PHASE-APPLICATIONS/_/A~IRS2336)



### Evaluation Boards
  * [Servo Drive FMC mezzanine board] (EV-MCS-LVDRV-FMCZ)

This platform is comprised of:
* SoC FPGA SOM
* Carrier card with FMC LPC connector
* ADI&reg; FMC Servo Drive board
* 24VDC Permanent Magnet Servo Motor
* 24VDC @ 5A Power Supply

Example designs include:
* FPGA HDL code 
* BareMetal software

Each platform is provided with a unique _Quick Start Guide_, ensuring a good out-of-box experience. Complete example design source code is provided in repositories.

The following platforms are available

* [Servo Drive Demo Platform User Guide](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Servo-Drive-Demo-Platform-User-Guide)


***

__[Return to Home Page](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Home)__
  
  
<br><br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[Servo Drive FMC mezzanine board]: <>
[Connected Motion and Robotics (CMR) board]: <https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/CL-CMR-block-diagrams>
[IIO Oscilloscope]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope>
[IIO]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio>
[LibIIO]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio>