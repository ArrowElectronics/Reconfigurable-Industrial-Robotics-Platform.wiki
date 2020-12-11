## Install Required Hardware

The Servo Drive Demo Kit is comprised of three (3) components:
* Analog Devices [Servo Drive mezzanine board]
* Critical Link CMR Develpment Kit (includes MitySOM-5CSx, and AC/DC 12V@5A Power Supply)
* 24VDC Permanent Magnet Servo Motor ([M-2310P-LN-04D])

### Assemble the Hardware

#### 1. Remove the nuts from the mounting studs of FMC1
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/nuts.png" width=300 />

#### Note: Step 3 could be performed prior to step 2.

#### 2. Insert the Servo Motor Drive board into FMC1 by aligning the 2 holes to the 2 mounting studs and pressing the board into the FMC1 connector. Replace the nuts and tighten them.
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/studs.png" width=300 />

#### 3. Insert Motor Cables into Motor Drive board

Note: If step 2 was done first, support the bottom of the Servo Drive board while plugging in the connectors.

   - Insert the wide 12-pin connector into J3

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/insert_J3.png" width=300 />

   - Insert the 4-pin connector into J2
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/insert_J2.png" width=300 />

   - Insert the 3-pin Motor power connector into J1
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/insert_J1.png" width=300 />

#### All motor connectors are now in place.

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/all_connected.png" width=300 />

#### 4. Connect USB

Connect a micro-USB-B to J3 on the Critical Link CMR Dev. kit, and it USB-A end to a PC

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/hardware_usb.png" width=300 />

#### 4. Connect Dev. kit power

Use the supplied AC-DC 12V power supply and plug its barrel connector in J12

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/hardware_power.png" width=300 />

Slide Switch S7 in the direction indicated on the PCB to apply power to the kit.


***

__[Install Required Software](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Install-Required-Software)__  \
__[Return to Quick Start Guide](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Servo-Drive-Demo-Quick-Start-Guide)__

[Servo Drive mezzanine board]: <https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Servo-Drive-Platform-Board-Architecture#analog-devices-servo-drive-board>
[M-2310P-LN-04D]: <https://www.teknic.com/files/product_info/N23_Industrial_Grade_Motors_v6.3.pdf>
