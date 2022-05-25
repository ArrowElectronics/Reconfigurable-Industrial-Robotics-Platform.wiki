## Building the preloader (u-boot-spl)

1. Open a Quartus Embedded Command Shell:   
   `~/intelFPGA_lite/18.1/embedded/embedded_command_shell.sh`

1. Open the bsp-editor to generate the BSP:   
   `bsp-editor&`

   - From the drop-down menu, do **File -> New IPS BSP**.
   - In the **Preloader settings directory**, navigate to the hardware handoff folder **system_bd_sys_hps**, then clik **OK**.

   <img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/GHRD_images/gen_bsp_VM.png" width="700" /> 

   This opens the BSP Editor. 

   <img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/GHRD_images/bsp_editor_VM.png" width="700" /> 

   - Select the **spl.boot** option you desire. SDMMC is selected by default. I am using **BOOT_FROM_QSPI**.
   - Use the **Advanced** settings to select other options like disabling the Watchdog, if desired.
   - Click **Generate**, then **Exit**.

1. Back in the embedded command shell, cd directory to the spl_bsp folder to compile the BSP.
   ```
   cd /home/soceds/najiCMR/quartus_project/software/spl_bsp/
   make
   ```


***

**[Next - Application Programs](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/application-program)**

**[Return to Platform Table of Contents](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki#table-of-contents)**
