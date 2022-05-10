## Add Video IP

This design uses the Analog Devices&reg; AXI_HDMI_TX IP core to implement the HDMI interface to the display monitor.\
Detailed information about the HDMI IP core can be found on the [Datastorm-DAQ-GHRD-hdmi](https://github.com/ArrowElectronics/data-storm-daq/wiki/Datastorm-DAQ-GHRD-hdmi) page.

The [HDMI](https://en.wikipedia.org/wiki/HDMI) interface requires multiple IP cores from the [IP Catalog](https://www.intel.com/content/www/us/en/programmable/quartushelp/18.1/index.htm#hdl/mega/mega_view_megawiz.htm)


###  Add HDMI PLL IP
- type `pll` in the _IP Catalog_ search bar and find the **PLL Intel FPGA** IP,
- Double click it to add it to the System Contents. 
- In the wizard, make the following settings:
   - In the **General** tab, insure the **Reference Clock Frequency** is set to 100.0 MHz,
   - Un-check the **Enable locked output port**,
   - Change the **outclk0** **Desired Frequency** to 148.5 MHz,
   - Click **Finish**.  
  
<br>  


<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_pll_VM.png" width="500" />  
  
<br>  
<br>  
  

- Rename it in the System Contents tab to **hdmi_pll** by right click the name -> Rename,
- Under **sys_hps**, connect its **refclk** port to the **h2f_user1_clock** spine,
- Under **sys_hps**, connect its **reset** port to the **clk_reset** spine,  
  
<br>  
  

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_pll_connections_VM.png" width="800" /> 


###  Add HDMI DMA IP
- Type `axi_dmac` in the _IP Catalog_ search bar to find it in the ___Analog Devices___ Library,
- Double click it to add it to the **System Contents**,
- In the wizard, make the following settings and click **Finish**:
   - Change the __Source__ Type to ___Memory-Mapped AXI___
   - Change the __Destination__ Type to ___Streaming AXI___
   - Check the __Features__ boxes for __Cyclic Transfer Support__ and __2D Transfer Support__, 
   - Check the __AXI Stream interface common configuration__ box for ___AXI Stream interface has TLAST___
   - Click __Finish__.  

<br>  
  
<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/axi_dmac_VM.png" width="500" />  
  
<br>  
<br>  
  

- Rename it in the System Contents tab to __hdmi_dmac_0__ by right clicking the name -> **Rename**,
- Under **sys_hps**, connect its __s_axi_clock__, __m_src_axi_clock__, and __if_m_axis_aclk__ ports to the __h2f_user1_clock__ port. 
- Under **sys_clk**, connect its __s_axi_reset__, and __m_src_axi_reset__  ports to the __clk_reset__ spine. 
- Under **sys_hps**, connect its __s_axi__ bus to the __h2f_lw_axi_master__ port. 
- Under **sys_hps**, connect its __interrupt_sender__ port to both the __f2h_irq0__ and __f2h_irq1__ ports.
- Under **sys_hps**, connect is __m_src_axi__ bus to the __f2h_sdram0_data__ bus.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_dmac_connections_VM.png" width="800" /> 

###  Add HDMI TX IP
- Type `axi_hdmi_tx` in the _IP Catalog_ search bar to find it in the ___Analog Devices___ Library, 
- Double-click it to add it to the __System Contents__, accept all default settings in the wizard, and Click __Finish__. 

- Under **sys_hps**, connect its __s_axi_clock__, and __vdma_clock__ ports to the __h2f_user1_clock__ port. 
- Under **sys_clk**,  connect its __s_axi_reset__, and __vdma_reset__  ports to the __clk_reset__ spine. 
- Under **hdmi_dmac_0**, connect its __vdma_if__ bus to the __m_axis__ bus.
- Under **sys_hps**,  connect its __s_axi__ bus to the __h2f_lw_axi_master__ bus.
- Under **hdmi_pll**, connect its __hdmi_clock__ to the __outclk0__ port.

- Double-click the __Export__ column of the ___hdmi_if___ and name it ___hdmi_out___.

<img src="https://github.com/ArrowElectronics/data-storm-daq/blob/master/ghrd_images/hdmi_tx_connections_VM.png" width="800" />  
  
<br>  
<br>  

***   
<br>  
<br>  

**[ Next - Adding Other Peripherals](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/CMR-GHRD-Adding-Other-Peripherals)**    
**[ Back to Create HPS](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/CMR-GHRD-create-hps)**  
**[ Back to GHRD top](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Golden-Hardware-Reference-Design)**  

