# Critical Link CMR Connector Pin Assignments

This board has four (4) LPC FMC Connectors.

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/lpc_fmc_1.png" width="700">

<br><br>
## FMC #1 Pinout

|FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball||FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|J5-C1|GND|GND||||J5-D1|PG_C2M|PG_MODULE|||
|J5-C2|DP0_C2M_P|||||J5-D2|GND|GND|||
|J5-C3|DP0_C2M_N|||||J5-D3|GND|GND|||
|J5-C4|GND|GND||||J5-D4|GBTCLK0_M2C_P||||
|J5-C5|GND|GND||||J5-D5|GBTCLK0_M2C_N||||
|J5-C6|DP0_M2C_P|||||J5-D6|GND|GND|||
|J5-C7|DP0_M2C_N|||||J5-D7|GND|GND|||
|J5-C8|GND|GND||||J5-D8|LA01_P_CC|FMC1.42|B4A_RX_B67_P|AD23|
|J5-C9|GND|GND||||J5-D9|LA01_N_CC|FMC1.44|B4A_RX_B67_N|AE22|
|J5-C10|LA06_P|FMC1.23|B4A_RX_B78_P|AF25||J5-D10|GND|GND|||
|J5-C11|LA06_N|FMC1.25|B4A_RX_B78_N|AG25||J5-D11|LA05_P|FMC1.18|B4A_RX_B66_P|AF22|
|J5-C12|GND|GND||||J5-D12|LA05_N|FMC1.20|B4A_RX_B66_N|AF21|
|J5-C13|GND|GND||||J5-D13|GND|GND|||
|J5-C14|LA10_P|FMC1.35|B4A_RX_B75_P|AC22||J5-D14|LA09_P|FMC1.30|B4A_RX_B62_P|AE20|
|J5-C15|LA10_N|FMC1.37|B4A_RX_B75_N|AC23||J5-D15|LA09_N|FMC1.32|B4A_RX_B62_N|AD20|
|J5-C16|GND|GND||||J5-D16|GND|GND|||
|J5-C17|GND|GND||||J5-D17|LA13_P|FMC1.81|B4A_TX_B77_P|AG28|
|J5-C18|LA14_P|FMC1.74|B4A_TX_B60_P|AG18||J5-D18|LA13_N|FMC1.76|B4A_TX_B60_N|AH18|
|J5-C19|LA14_N|FMC1.75|B4A_TX_B80_N|AF28||J5-D19|GND|GND|||
|J5-C20|GND|GND||||J5-D20|LA17_P_CC|FMC1.47|B4A_RX_B58_P|AE19|
|J5-C21|GND|GND||||J5-D21|LA17_N_CC|FMC1.49|B4A_RX_B58_N|AD19|
|J5-C22|LA18_P_CC|FMC1.48|B4A_RX_B70_P|AG23||J5-D22|GND|GND|||
|J5-C23|LA18_N_CC|FMC1.50|B4A_RX_B70_N|AF23||J5-D23|LA23_P|FMC1.53|B4A_RX_B55_P|Y15|
|J5-C24|GND|GND||||J5-D24|LA23_N|FMC1.38|B4A_TX_B65_P|AG21|
|J5-C25|GND|GND||||J5-D25|GND|GND|||
|J5-C26|LA27_P|||||J5-D26|LA26_P||||
|J5-C27|LA27_N|||||J5-D27|LA26_N||||
|J5-C28|GND|GND||||J5-D28|GND|GND|||
|J5-C29|GND|GND||||J5-D29|TCK|JTAG_TCK|||
|J5-C30|SCL|FMC_SCL||||J5-D30|TDI|JTAG_TDI|||
|J5-C31|SDA|FMC_SDA||||J5-D31|TDO|FMC_TDO1|||
|J5-C32|GND|GND||||J5-D32|3P3VAUX|3v3|||
|J5-C33|GND|GND||||J5-D33|TMS|JTAG_TMS|||
|J5-C34|GA0|GA0_1||||J5-D34|TRST_L||||
|J5-C35|12P0V|12v_FMC||||J5-D35|GA1|GA1_1|||
|J5-C36|GND|GND||||J5-D36|3P3V|3v3|||
|J5-C37|12P0V|12v_FMC||||J5-D37|GND|GND|||
|J5-C38|GND|GND||||J5-D38|3P3V|3v3|||
|J5-C39|3P3V|3v3||||J5-D39|GND|GND|||
|J5-C40|GND|GND||||J5-D40|3P3V|3v3|||

|FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball||FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|J5-G1|GND|GND||||J5-H1|VREF_A_M2C||||
|J5-G2|CLK1_M2C_P|||||J5-H2|PRSNT_M2C_L|FMC3.36|||
|J5-G3|CLK1_M2C_N|||||J5-H3|GND|GND|||
|J5-G4|GND|GND||||J5-H4|CLK0_M2C_P||||
|J5-G5|GND|GND||||J5-H5|CLK0_M2C_N||||
|J5-G6|LA00_P_CC|FMC1.41|B4A_RX_B54_P|AD17||J5-H6|GND|GND|||
|J5-G7|LA00_N_CC|FMC1.43|B4A_RX_B54_N|AE17||J5-H7|LA02_P|FMC1.11|B4A_TX_B76_N|AH26|
|J5-G8|GND|GND||||J5-H8|LA02_N|FMC1.13|B4A_TX_B73_P|AG26|
|J5-G9|LA03_P|FMC1.12|B4A_RX_B51_P|W14||J5-H9|GND|GND|||
|J5-G10|LA03_N|FMC1.14|B4A_RX_B51_N|V13||J5-H10|LA04_P|FMC1.17|B4A_TX_B72_P|AG24|
|J5-G11|GND|GND||||J5-H11|LA04_N|FMC1.19|B4A_TX_B72_N|AH24|
|J5-G12|LA08_P|FMC1.29|B4A_RX_B50_P|AF17||J5-H12|GND|GND|||
|J5-G13|LA08_N|FMC1.31|B4A_RX_B50_N|AG16||J5-H13|LA07_P|FMC1.24|B4A_TX_B69_P|AH23|
|J5-G14|GND|GND||||J5-H14|LA07_N|FMC1.26|B4A_TX_B69_N|AH22|
|J5-G15|LA12_P|FMC1.82|B4A_RX_B42_N|AF13||J5-H15|GND|GND|||
|J5-G16|LA12_N|FMC1.83|B4A_TX_B77_N|AH27||J5-H16|LA11_P|FMC1.36|B4A_TX_B68_N|AH21|
|J5-G17|GND|GND||||J5-H17|LA11_N|FMC1.84|B3B_RX_B38_P|AE12|
|J5-G18|LA16_P|FMC1.67|B4A_RX_B46_P|AF15||J5-H18|GND|GND|||
|J5-G19|LA16_N|FMC1.69|B4A_RX_B46_N|AE15||J5-H19|LA15_P|FMC1.62|B4A_TX_B64_P|AF20|
|J5-G20|GND|GND||||J5-H20|LA15_N|FMC1.64|B4A_TX_B64_N|AG20|
|J5-G21|LA20_P|FMC1.73|B4A_TX_B80_P|AF27||J5-H21|GND|GND|||
|J5-G22|LA20_N|FMC1.63|B4A_RX_B74_N|AE23||J5-H22|LA19_P|FMC1.68|B4A_TX_B61_P|AG19|
|J5-G23|GND|GND||||J5-H23|LA19_N|FMC1.70|B4A_TX_B61_N|AH19|
|J5-G24|LA22_P|FMC1.54|B4A_RX_B59_P|AA19||J5-H24|GND|GND|||
|J5-G25|LA22_N|FMC1.55|B4A_RX_B55_N|AA15||J5-H25|LA21_P|FMC1.61|B4A_RX_B74_P|AE24|
|J5-G26|GND|GND||||J5-H26|LA21_N|FMC1.56|B4A_RX_B59_N|AA18|
|J5-G27|LA25_P|||||J5-H27|GND|GND|||
|J5-G28|LA25_N|||||J5-H28|LA24_P|FMC1.9|B4A_TX_B57_P|AF18|
|J5-G29|GND|GND||||J5-H29|LA24_N|FMC1.10|B4A_TX_B56_P|AH17|
|J5-G30|LA29_P|||||J5-H30|GND|GND|||
|J5-G31|LA29_N|||||J5-H31|LA28_P||||
|J5-G32|GND|GND||||J5-H32|LA28_N||||
|J5-G33|LA31_P|||||J5-H33|GND|GND|||
|J5-G34|LA31_N|||||J5-H34|LA30_P||||
|J5-G35|GND|GND||||J5-H35|LA30_N||||
|J5-G36|LA33_P|||||J5-H36|GND|GND|||
|J5-G37|LA33_N|||||J5-H37|LA32_P||||
|J5-G38|GND|GND||||J5-H38|LA32_N||||
|J5-G39|VADJ|Vselect||||J5-H39|GND|GND|||
|J5-G40|GND|GND||||J5-H40|VADJ|Vselect|||

<br><br>

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/lpc_fmc_2.png" width="700">
<br><br>

## FMC #2 Pinout

|FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball||FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

|FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball||FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

<br><br>

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/lpc_fmc_3.png" width="700">
<br><br>

## FMC #3 Pinout

|FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball||FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

|FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball||FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

<br><br>

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/lpc_fmc_4.png" width="700">
<br><br>

## FMC #4 Pinout

|FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball||FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

|FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball||FMC Pin|FMC Signal name|Signal Name|FPGA Pin|FPGA Ball|
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

<br><br>
## PMOD Pinout

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/pmod_J9.png" width="500" hspace="40" />

| Pmod J9 Pin | Signal Schematic Name | FPGA Pin Name | FPGA Pin |
| --- | --- | --- | --- |
| 1 | FMC2.18| B8A_TX_T4_N| D8 |
| 2 | FMC2.20| B3A_TX_B6_P| AC4 |
| 3 | FMC2.23| B5A_TX_R3_N| AD26 |
| 4 | FMC2.25| B3B_TX_B29_P| AE8 |
| 5 | GND | |
| 6 | Vselect | |
| 7 | FMC2.31| B5A_TX_R3_P| AE25 |
| 8 | FMC2.29| B3A_TX_B6_N| AD4 |
| 9 | FMC2.26| B8A_TX_T4_P| E8 |
| 10 | FMC2.24| B5A_RX_R2_N| Y19 |
| 11 | GND | |
| 12 | Vselect | |

Vselect is chosen via jumpers:

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/Vselect.png" width="500" hspace="40" />
