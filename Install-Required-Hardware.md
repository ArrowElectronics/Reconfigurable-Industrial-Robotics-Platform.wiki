# Install Required Hardware

The Servo Drive Demo Kit is comprised of three (4) components:
* [Analog Devices Servo Drive FMC Mezzanine Card](Servo-Drive-Platform-Board-Architecture#Analog-Devices-Servo-Drive-FMC-Mezzanine-Card)
* Critical Link [Reconfigurable Motion & Robotics Platform] (includes MitySOM-5CSx, and AC/DC 12V@5A Power Supply)
* Moons 24VDC Permanent Magnet Servo Motor ([SM0401HE4-KCD-NNV])
* AC-to-DC 24VDC@ 5A power supply for the Motor

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/servo_drive_kit_moons.png" width="900" />

## Switch Configuration

Booting from the SD Card requires that the BSEL pins be set tp 101b on the Cyclone-V SoC. This is done via SW1 (BOOT SELECT) where positions 1 and 3 are OFF and 2 is ON. Position 4 is not used and its default is ON.

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/boot_select.png" width=300 />

The CSEL and MSEL pins have been pre-configured for this kit at the factory as shown below:

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/cl_config.png" width=600 />

## Assemble the Hardware

### 1. Moons SM0401HE2-KCD-NNV 3-phase Permanent Magnet Servo Motor Wiring

The Servo Motor has two (2) wire harnesses which are terminated by Phoenix connectors.
<br><br>

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/SM0401HE2-KCD-NNV.png" width="400">

<br>

####    Servo Motor Encoder wiring connections

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/Motor_Encoder_moons.jpg" width="300">


|Signal|Wire Color|Connector Pin #|
| :-: | --- | :-: |
|+5V|Red|1|
|GND|Black|2|
|U+|Brown|3|
|U-|Brown/Black|NC|
|V+|Grey|4|
|V-|Grey/Black|NC|
|W+|White|5|
|W-|White/Black|NC|
|A+|Blue/Black|6|
|A-|Blue|7|
|B+|Green|8|
|B-|Green/Black|9|
|Z+|Yellow|10|
|Z-|Yellow/Black|11|
|Shield|Exposed Wire|NC|

<br><br>

####    Servo Motor Winding wiring connections

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/Motor_winding_moons.jpg" width="200">

|Signal|Wire Color|Connector Pin #|
| :-: | --- | :-: |
|U|Red|1|
|V|Yellow|2|
|W|Blue|3|
|Earth|Yellow/Green|4|

####    Servo Motor Power connections

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/motor_power.png" width="200">


|Signal|Wire Color|Connector Pin #|
| :-: | --- | :-: |
|GND|Black|1|
|NC |   | 2 |
|+24V|Red|3|

<br>

### 2. Insert Motor Cables into Motor Drive board

   - Insert the wide 12-pin connector into J3

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/insert_J3_moons.png" width=300 />

   - Insert the 4-pin connector into J2
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/insert_J2_moons.png" width=300 />

   - Insert the 3-pin Motor power connector into J1
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/insert_J1_moons.png" width=300 />

### 3. Remove the nuts from the mounting studs of FMC1
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/nuts.png" width=300 />

### 4. Insert the [Analog Devices Servo Drive FMC Mezzanine Card](Servo-Drive-Platform-Board-Architecture#Analog-Devices-Servo-Drive-FMC-Mezzanine-Card) into FMC1 

Align the 2 holes on the Servo Drive board to the 2 mounting studs and pressing the board into the __FMC1__ connector. Replace the nuts and tighten them.
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/studs_moons.png" width=300 />

### 5. Connect USB

Connect a micro-USB-B to J3 on the Platform board, and it USB-A end to a PC

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/hardware_usb.png" width=300 />

### 6. Connect Dev. kit power

Use the supplied AC-DC 12V power supply and plug its barrel connector in J12

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/hardware_power.png" width=300 />

Slide Switch S7 in the direction indicated on the PCB to apply power to the kit.

### 7. Plug the Motor's AC to 24VDC supply in an AC outlet.

<br>

***

__[Run the Demonstration](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Run-the-Demonstration)__  \
__[Return to Quick Start Guide](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Reconfigurable-Motion-and-Robotics-Demo-Quick-Start-Guide)__

[Reconfigurable Motion & Robotics Platform]: <https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Servo-Drive-Platform-Board-Architecture#critical-link-cmr-development-kit>
[SM0401HE4-KCD-NNV]: <https://www.moonsindustries.com/p/m2dc-series-dc-low-voltage-servo-motors/sm0401he4-kcd-nnv-000004611170000383>

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
