# Create the project framework

- Open [Quartus&reg; 20.1](https://www.youtube.com/watch?v=Ah6XQUHTumo)

        $ ~/intelFPGA_lite/20.1/quartus/bin/quartus &

    __Note:__ The very first time you open Quartus Lite Edition after creating the Virtual Machine, a pop-up asks about a license. Select "Run the Quartus Prime Software"

- Use the **New Project Wizard** to create a new project.

        File --> New Project Wizard 

- Set the project’s working directory to __/home/soceds/najiCMR/quartus_project__ . Set the project name to be **system_top**, and click **Next**.

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/GHRD_images/project_name.png" width="700" />  
  
- On the next screen select **Empty project** and click **Next**.  

- On the **Add Files** screen, navigate to the /home/soceds/najiCMR/sources folder in the repository and select the `dev_5cs_top.vhd` and `dev_5cs.sdc` files. Click __Open__.  

  ___Note:___ _Only the `.vhd` file may be visible.  In the File Name category, select __All Files__ to see all files._  

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/GHRD_images/add_files2.png" width="700" />  
<br>    

- click **Next** to add files.  
  

- On the next screen, select a device. Use the filtering boxes or scroll through the list of available **[Cyclone&reg; V SX Extended Features](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_51001.pdf) SoC** devices to arrive at the **5CSXFC5C6U23I7** and select it. Then click **Next**, then **Finish**.

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/GHRD_images/device_selection3.png" width="700" />  
<br><br>  

<!--
- Add the Analog Devices&reg; libraries to [Quartus Prime](https://www.youtube.com/watch?v=Ah6XQUHTumo)
   - In Quartus, click the __Assignments__ drop-down menu and select __Settings__
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/GHRD_images/assignment_settings1.png" width="300" />

   - Select the ___IP Catalog Search Locations___ in the left margin under the ___IP Settings___
   - In both panes, type __/home/soceds/datastorm_daq/hdl/library/**/*__ and Click the __Add__ button, as shown below.
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/GHRD_images/IP_search_path3.png" width="700" />  
<br>

   - Click __OK__.
<br>  
<br>  
-->

***


**[Next - Create Processor System](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/CMR-GHRD-create-hps)**  
**[Back to Datastorm DAQ GHRD Top Level Files](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/CMR-GHRD-top-level-files)**  
**[Back to GHRD top](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Golden-Hardware-Reference-Design)**  