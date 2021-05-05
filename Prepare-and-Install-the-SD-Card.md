This can be done with a Windows host.
Follow the instructions included in the case in which your kit was shipped to determine whether this step is required, or check the contents of the SD card on your host file system.  If you don't see the image already installed, then proceed with the instructions below.

### Copy the bootable image to the SD card using a Windows host
1. Download the SD card image [servo_demo_sd_card.tar.gz](https://s3.amazonaws.com/arrow_sjk/servo_demo_sd_card.tar.gz)

2. Extract the SD card image from the binaries archive using [7-Zip  ](https://www.7-zip.org/download.html)
  
 `Since the file is a tar.gz, two passes of 7-Zip will be required to extract the SD card image file.` 

3. Get disk imaging software [Win32diskimager](http://sourceforge.net/projects/win32diskimager)

4. Insert the SD Adaptor. Use Windows Explorer to determine the drive letter

5. Select the ___Image File___. Navigate to ___sd_card.img___

6. Press the ___Write___ button

<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/win32diskimager.jpg" hspace="40"/>

<br><br>

***

__[Next-Install Required Hardware](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Install-Required-Hardware)__ \
__[Return to Quick Start Guide](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Reconfigurable-Motion-and-Robotics-Demo-Quick-Start-Guide)__