# Introduction

This section describes how to download the HDL design from the github repository. The designs can be built by using *make* in a *shell*. The following steps describe how to do this which conclude by calling a makefile with the make command.
	
This will build the **Platform Designer&trade;** (formerly called *QSys&trade;*) and **Quartus&reg;** projects, and then generate and compile them. This approach guarantees quality of results for anyone initially working with these designs.

# Building A Cloned HDL Project

### 1 - Create a working directory

Create a directory where all the project repositories can be cloned from github.

- Open a shell in the VM player (Ctrl+Alt+T)

        $ cd ~
        $ mkdir servo_motor
  
### 2 - Launch a Nios II Command Shell  

        $ ~/intelFPGA_lite/20.1/nios2eds/nios2_command_shell.sh

### 2 - Clone the HDL repository  
- navigate to the directory where the project will be stored  
  
        $ cd servo_motor
        $ git clone  https://github.com/CriticalLink/ArrowCMR.git 
  
- then do the following to update the files in the working tree...  

        $ cd ArrowCMR/hw/fpga/cmr_motor_demo
        $ git checkout moons_motor

### 3 - Execute the build  

        $ make rbf  
        $ make uboot ubootenv
  
This will actually build 4 components that are required to boot.

| Name | Description |
|:----|:----|
|output_files/dev_5cs.rbf|FPGA bitstream file|
|software/preloader/preloader-mkpimage.bin | Preloader executable |
| software/preloader/uboot-socfpga/u-boot.img | u-boot executable |
| software/preloader/ubootenv.bin | u-boot environment |

As the preloader is responsible for configuring the FPGA IO pins, you will need to update this image if you change any IO assignments. You will only need to rebuild uboot if you are adding functionality to it. The same is true for the ubootenv target, the default setup will load cmr.bin from the FAT filesystem. If you change the executable name or want to change other boot settings, this target will update the binary uboot environment file, which you can reload onto the sd card.

<br>  
   
***  

**[Next - Build Linux / Devicetree](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Build-Linux-&-the-Devicetree)**  

**[Return to Build the Example Design](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-Build-the-Example-Design)**  
**[Return to AD40xx Platform User Guide](https://github.com/ArrowElectronics/data-storm-daq/wiki/AD40xx-Platform-User-Guide)**  

