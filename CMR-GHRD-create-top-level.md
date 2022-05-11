## Top-Level design

- In [Quartus Prime](https://www.youtube.com/watch?v=f2UQjNAfcOY), Add the **system_bd.qsys** to the project.
   - `Click Project -> Add/Remove Files in Project...` 
   - Navigate to the __/home/soceds/najiCMR/quartus_project__ folder and select the **system_bd.qsys** file and click **Open**,
   - Click **OK** in the **Settings - system_top** window.

- Before pin assignment can be done, the design has to at least be analyzed. To do so, perform the **Analysis & Synthesis** by pressing the <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/synthesis_symbol.png" width="25" valign="middle" /> symbol,
- After the above step is completed, Open a Tcl Console in [Quartus Prime](https://www.youtube.com/watch?v=f2UQjNAfcOY) by selecting `View -> Utility Windows -> Tcl Console`,
- At the tcl prompt, type (or copy and paste from here) to run the Tcl script which assigns the FPGA pins
<div style="width:150px;">
    <table border="0" cellpadding="3px">
         <tr>
            <td nowrap="nowrap"> &nbsp;&nbsp;&nbsp;<code>$ source ~/najiCMR/sources/pin_constraints.tcl </code>  </td>
        </tr>
    </table>
</div>
 


- Finish compiling the project by pressing the __Start Compilation__ symbol <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/compile_symbol.png" width="20" valign="middle" />. A % completion status can be observed in the bottom right corner of the Quartus window.
  
<br>  

***
<br>  

**[Next - Build Bootloader](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Bootloader)**  
**[Back to Making Connections in Platform Designer](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/CMR-GHRD-finish-qsys)**  
**[Back to Building the GHRD](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Golden-Hardware-Reference-Design)**


