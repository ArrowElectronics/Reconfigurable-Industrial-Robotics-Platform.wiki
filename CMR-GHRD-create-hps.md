## Create the Processor System using _Platform Designer_

- Open _[Platform Designer](https://www.youtube.com/watch?v=6srZw3kGXA8&list=PL0pU5hg9yniZ2ka-XBXROXNR0pAEAEFCB&index=12)_ from [_Quartus Prime_](https://www.intel.com/content/www/us/en/programmable/documentation/yoq1529444104707.html) via one of the two methods below:   
  

   - `Tools -> Platform Designer` menu, or 
   - Click on its icon <img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/qsys_symbol.png" width="30" valign="middle"/> 
in the tool bar.&nbsp;&nbsp;A blank project is created with a default name of **unsaved.qsys**. 
- Do a `File -> Save As …` to give it the name **system_bd.qsys**. This saves the file in the project folder .../quartus_project/.
- When _Saving_ is done, click __Close__.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/system_bd_VM.png" width="800" /> 

### Add peripheral modules from the IP Catalog

#### Add the HPS IP (Hard Processor System IP)

Either type `HPS` in the _IP Catalog_ search bar or, expand the `Processors and Peripherals -> Hard Processor Systems` and double-click **Arria V/Cyclone V Hard Processor System** to add it to the system. 

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/add_hps_VM.png" width="800" />  
<br><br>  

This action opens the **HPS** configuration window.

- In the **FPGA Interfaces** tab, 
   - un-check all boxes.  
   - Leave the **AXI Bridges** set to their defaults.
   - In the **FPGA-to-HPS SDRAM Interface** section:
     - Change **f2h_sdram0** type to be **Avalon-MM Bidirectional** and keep it 64-bit. 
     - Use the `+` to add 2 more interfaces: **f2h_sdram1** and **f2h_sdram2** as type **AXI-3** 64-bit.
- In the Interrupts section, check the box to **Enable FPGA-to-HPS interrupts**.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/fpga_interfaces_VM.png" width="800" />  
<br><br>  

- Select the **Peripheral Pins** tab and set the peripheral pins as follows:  
     | Controller | Pin | Setting | Mode | Setting |
     |:---|:---|:---|:---|:--|  
     | Ethernet Media Access Controller |_EMAC1 pin_ | `HPS I/O Set 0`| _EMAC1 mode_ | `RGMII` |  
     | Quad SPI Flash Controller | _QSPI pin_ | `HPS I/O Set 0` | _QSPI mode_ | `1SS` |  
     | SD/MMC Controller | _SDIO pin_ | `HPS I/O Set 0` | _SDIO mode_ | `4-bit Data` |  
     | USB Controller | _USB1 pin_ | `HPS I/O Set 0` | _USB1 PHY interface mode_ | `SDR with PHY clock output mode` |  
     | UART Controller | _UART0 pin_ | `HPS I/O Set 0` | _UART0 mode_ | `No Flow Control` |  
     | I2C Controller | _I2C0 pin_ | `HPS I/O Set 1` | _I2C1 pin_ | `HPS I/O Set 0` |  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/peripheral_pins_VM.png" width="700" />  
<br><br>   

- Scroll down to the bottom of the **Peripheral Pins** window until the **Peripheral Mux Table** is visible.  
- Scroll the table to the right until the GPIO column is visible and click the following pins:
  - GPIO00  
  - GPIO09  
  - GPIO35  
  - GPIO40-44  
  - GPIO48  
  - GPIO53-59  
  - GPIO61  
  - GPIO65

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/peripheral_mx_table.png" width="800" />  
<br><br>  
 
- Select the **HPS Clocks** tab and keep all settings in the **Input Clocks** sub-tab at defaults.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/input_clocks_VM.png" width="500" />  
<br><br>  

- Select the **Output Clocks** sub-tab and change the following selections from their defaults: 
   - In the **Main PLL Output Clocks** section, change the **Configuration/HPS-to-FPGA user 0 clock frequency** to `80.0 MHz` 
   - In the **HPS-to-FPGA User Clocks** section, check only the box for **Enable HPS-to-FPGA user 1 clock**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/output_clocks_VM.png" width="500" />  
<br><br>  

- Select the **SDRAM** tab. 
   - In the **PHY Settings** sub-tab, set:    
      - **Memory clock frequency** to `333.3 MHz`  
      - **PLL reference clock frequency** to `25MHz`

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_phy_settings_VM.png" width="500" />  
<br><br>  

- Select the **Memory Parameters** sub-tab and set the following:  
  

   | Parameter | Setting |  
   |:--|:--|  
   | **Memory device speed grade** | 800.0 MHz |
   | **Total interface width** | 32 (which will automatically update the Number of DQS groups to 4)| 
   | **Row address width** | 15 | 
   | **Column address width** | 10 |   
   | **Memory CAS latency setting** | 5 | 
   | **ODT Rtt nominal value** | RZQ/6 |   
   | **Memory write CAS latency setting** | 5 |

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_memory_parameters_VM_rev03_hw.png" width="500" />  
<br><br>  

- Select the **Memory Timing** sub-tab and set the values as shown in the figure below:

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_memory_timing_VM.png" width="500" />  
<br><br>  

- Select the **Board Settings** sub-tab. 
   - In the **Board Skews** section change the setting to match the figure below:

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sdram_board_settings_VM.png" width="500" />  
<br><br>  

- Click **Finish** in the bottom right corner of the window.

In the **System Contents** tab do the following:
- Rename the **clk_0** module to **sys_clk** by right-clicking the name -> Rename,
- Rename the **hps_0** module to **sys_hps**, 
- Double-click in the **memory** row **Export** column and call it **sys_hps_memory**,
- Double-click in the **hps_io** row **Export** column and call it **sys_hps_hps_io**,
- Double-click in the **h2f_reset** row **Export** column and call it **sys_hps_h2f_reset**,
- Under **sys_clk** row, double-click the **Export** column in **clk_in** row and rename it **sys_clk**,
- Still under **sys_clk**, double-click in **Export** column in **clk_in_reset** row and rename it **sys_rst**,
- Form signal connections. \
__Note:__ For this and future steps, all signals with possible connection paths are shown with light grey line segments. Each possible connection point is shown as an empty bubble at the vertex of the line segments. Form a connection by clicking on this bubble and then the line turns dark black to show the completed connection. Hover the mouse over the vertex to see the names of the signals of the connection. 

   - Now connect the **sys_hps_h2f_user1_clock** to the following signals under the Hard Processor System **sys_hps**:
      - **f2h_sdram0_clock** 
      - **f2h_sdram1_clock**
      - **f2h_sdram2_clock**
      - **h2f_axi_clock**
      - **f2h_axi_clock**
      - **h2f_lw_axi_clock**

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/sys_hps_VM.png" width="700" />  
  
<br>  
<br>  

***
<br>  
<br>  

**[Next - Adding Display IP](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-add-display)**  
**[Back to Create the Project Framework](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-create-project)**  
**[Back to GHRD Top](https://github.com/ArrowElectronics/data-storm-daq/wiki/Golden-Hardware-Reference-Design)** 
