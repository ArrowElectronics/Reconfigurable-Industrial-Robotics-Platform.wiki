## Introduction

This document describes the No-OS software used to control the AD4003 part and includes an example of how to initialize a AD4003 part.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/images/data_storm_daq_dk.png" width="900" />


The [AD4003](https://www.analog.com/en/products/ad4003.html)/[AD4007](https://www.analog.com/en/products/ad4007.html)/[AD4011](https://www.analog.com/en/products/ad4011.html)/[AD4020](https://www.analog.com/en/products/ad4020.html) are low noise, low power, high speed, 18-bit, precision successive approximation register (SAR) analog-to-digital converters (ADCs). The [AD4003](https://www.analog.com/en/products/ad4003.html), [AD4007](https://www.analog.com/en/products/ad4007.html), and [AD4011](https://www.analog.com/en/products/ad4011.html) offer 2 MSPS, 1 MSPS, and 500 kSPS throughputs, respectively. They incorporate ease of use features that reduce signal chain power consumption, reduce signal chain complexity, and enable higher channel density. The high-Z mode, coupled with a long acquisition phase, eliminates the need for a dedicated high power, high speed ADC driver, thus broadening the range of low power precision amplifiers that can drive these ADCs directly while still achieving optimum performance. The input span compression feature enables the ADC driver amplifier and the ADC to operate off common supply rails without the need for a negative supply while preserving the full ADC code range. The _serial peripheral interface (SPI)_ low clock rate requirement reduces the digital input/output power consumption, broadens processor options, and simplifies the task of sending data across digital isolation. 

The [ADAQ4003](https://www.analog.com/en/products/adaq4003.html) is an 18/20-bit precision data acquisition sub-system SiP design on a laminate that includes the AD4003 ADC with a fully differential driver the [ADA4945](https://www.analog.com/en/products/ada4945-1.html), a reference buffer (the [ADA4807](https://www.analog.com/en/products/ada4807-1.html)), a precision resistor iPassive network on a separate die along with discrete capacitors and resistors. The device solves many design challenges for a wide range of applications similar to AD400x, yet it still provides flexibility. It offers over 75% area savings compared to a discrete design (i.e. Increased channel density and reduced signal chain BOM) and reduces TTM.

### Applications
  * Automatic test equipment
  * Machine automation
  * Medical equipment
  * Battery-powered equipment
  * Precision data acquisition systems 

### Supported Devices
  * [AD4003](https://www.analog.com/en/products/ad4003.html)
  * [AD4007](https://www.analog.com/en/products/ad4007.html)
  * [AD4011](https://www.analog.com/en/products/ad4011.html)
  * [AD4020](https://www.analog.com/en/products/ad4020.html)
  * [ADAQ4003](https://www.analog.com/en/products/adaq4003.html)


### Evaluation Boards
  * [EVAL-AD400x-FMCZ](https://www.analog.com/en/design-center/evaluation-hardware-and-software/evaluation-boards-kits/EVAL-AD400x-FMCZ.html#eb-overview)

A platform is typically comprised of:
* SoC FPGA SOM
* Carrier card with FMC HPC connector
* ADI&reg; FMC converter board

Example designs include:
* FPGA HDL code 
* Linux operating system
* Custom [IIO] Linux device drivers with [LibIIO] libraries  
* [IIO Oscilloscope], a Linux user space application 

Each platform is provided with a unique _Quick Start Guide_, ensuring a good out-of-box experience. Complete example design source code is provided in repositories. This includes source for Linux and FPGA HDL code. 

The following platforms are available

* [AD40xx/ADAQ40xx Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-User-Guide)


  
#### [Next- XXXX](https://github.com/ArrowElectronics/data-storm-daq/wiki)
#### [Return to Table of Contents](https://github.com/ArrowElectronics/data-storm-daq/wiki#table-of-contents)
#### [Return to Top of Page](https://github.com/ArrowElectronics/data-storm-daq/wiki)
  
<br><br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>

[IIO Oscilloscope]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio-oscilloscope>
[IIO]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/iio>
[LibIIO]: <https://github.com/ArrowElectronics/arrow-adi-intel-psg/wiki/libiio>