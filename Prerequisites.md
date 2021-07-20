The following items are required in order to build the reference design.

A Linux host running Ubuntu 16.04 LTS  is required to build the hardware and compile the software.
A Virtual Machine (_VM_) is provided to the reader for this purpose. For convenience, the VM also includes the Quartus and SoC EDS development tools.

## Micro SD Card

A Micro SD Card with at least 8GB of capacity is required.

## USB to Micro SD Card Adapter

A USB to Micro SD card adapter is required. [One like this](https://www.amazon.com/Anker-Portable-Reader-RS-MMC-Micro/dp/B006T9B6R2/ref=sr_1_4?crid=23EE0ALWFOPI3&dchild=1&keywords=usb+to+micro+sd+card+reader+adapter&qid=1608830596&sprefix=usb++to+micro+sd+card+reader%2Caps%2C177&sr=8-4) can be used.


## Install the VM 

- A core i5 or i7 machine running Windows is required with at least 50 Gbytes of free disk space. 
- The machine must support Virtualization and be enabled in the BIOS.

### Getting a VM
1. Download a [VMware Workstation Player&reg;](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html) and install it.
1. Download the Arrow [Ubuntu-64bit](https://s3.amazonaws.com/arrow_sjk/Ubuntu+64-bit+(ADI+50GB+CMR).7z) VM and unzip it.
1. Open the VMware Workstation Player.
    1. Click on the \"*Open a Virtual Machine*\"
    2. Navigate to the unzipped \"*Ubuntu 64-bit.vmx*\" file and double-click it.

   **Note:** The default VM is configured for 32GB memory and 8 Processors. If your machine has less resources, make adjustments in the **_Edit virtual machine settings_**.

4. Click \"*Play virtual machine*\". You will be asked about copying or moving it, select \"*I Copied it*\"
You should see the Ubuntu 64-bit VM in the image below:

5. The password for this Virtual Machine is *soceds1*
<img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/Ubuntu.png" width="700" hspace="40"/> 


<br>

***

**[Next - Build Demo](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Reconfigurable-Motion-and-Robotics-Demo-Build)**   

**[Return to Build the Example Design](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Reconfigurable-Motion-and-Robotics-Demo-Platform-Build-the-Example-Design)**  
**[Return to Reconfigurable Industrial Robotics Platform User Guide](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Servo-Drive-Demo-Platform-User-Guide)**
