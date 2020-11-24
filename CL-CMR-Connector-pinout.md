# Critical Link CMR Connector Pin Assignments

This board has four (4) LPC FMC Connectors.

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/lpc_fmc_1.png" width="700">

<br><br>
## FMC #1 Pinout

| FMC Pin | FPGA Ball |Signal Name | | FMC Pin | FPGA Ball | Signal Name |
| --- | --- | --- | --- | --- | --- | --- |
| C1 | | GND | | D1 | | FMC_PG_C2M |
| C2 | | DP0_C2M_P | | D2 | | GND |
| C3 | | DP0_C2M_N | | D3 | | GND |
| C4 | | GND | | D4 | | GBTCLK0_M2C_P |
| C5 | | GND | | D5 | | GBTCLK0_M2C_N |
| C6 | | DP0_M2C_P | | D6 | | GND |
| C7 | | DP0_M2C_N | | D7 | | GND |
| C8 | | GND | | D8 | F15 | LA01_P_CC |
| C9 | | GND | | D9 | AF23 | LA01_N_CC |
| C10 | C12 | LA06_P | | D10 | | GND |
| C11 | B11 | LA06_N | | H13 | AG22 | LA05_P |
| C12 | | GND | | D12 | AH22 | LA05_N |
| C13 | | GND | | D13 | | GND |
| C14 | E8 | LA10_P | | D14 | E9 | LA09_P |
| C15 | D7 | LA10_N | | D15 | D9 | LA09_N |
| C16 | | GND | | D16 | | GND |
| C17 | | GND | | D17 | AB24 | LA13_P |
| C18 | AD21 | LA14_P | | D18 | AC25 | LA13_N |
| C19 | AE21 | LA14_N | | D19 | | GND |
| C20 | | GND | | D20 | AB27 | LA17_P_CC |
| C21 | | GND | | D21 | AC27 | LA17_N_CC |
| C22 | AD27 | LA18_P_CC | | D22 | | GND |
| C23 | AD28 | LA18_N_CC | | D23 | AH26 | LA23_P |
| C24 | | GND | | D24 | AH27 | LA23_N |
| C25 | | GND | | D25	 | | GND |
| C26 | AJ28 | LA27_P | | D26 | AK29 | LA26_P |
| C27 | AJ29 | LA27_N | | D27 | AK30 | LA26_N |
| C28 | | GND | | D28 | | GND |
| C29 | | GND | | D29 | | FMC_TCK |
| C30 | | SCL | | D30 | | FMC_TDI |
| C31 | | SDA | | D31 | | FMC_TDO |
| C32 | | GND | | D32 | | 3.3V_AUX |
| C33 | | GND | | D33 | | FMC_TMS |
| C34 | | GA0 | | D34 | | FMC_TRST_L |
| C35 | | 12.0V_FMC | | D35 | | GND |
| C36 | | GND | | D36 | | 3.3V_FMC |
| C37 | | 12.0V_FMC | | D37 | | GND |
| C38 | | GND | | D38 | | 3.3V_FMC |
| C39 | | 3.3V_FMC | | D39 | | GND |
| C40 | | GND | | D40 | | 3.3V_FMC |


| FMC Pin | FPGA Ball |Signal Name | | FMC Pin | FPGA Ball | Signal Name |
| --- | --- | --- | --- | --- | --- | --- |
| G1 | | GND | | H1 | | FMC_VREF_A_M2C |
| G2 | | CLK1_M2C_P | | H2 | | FMC_PRSNT_M2C_L |
| G3 | | CLK1_M2C_N | | H3 | | GND |
| G4 | | GND | | H4 | K14 | CLK0_M2C_P |
| G5 | | GND | | H5 | J14 | CLK0_M2C_N |
| G6 | C13 | LA00_CC_P | | H6 | | GND |
| G7 | B12 | LA00_CC_N | | H7 | A11 | LA02_P |
| G8 | | GND | | H8 | A10 | LA02_N |
| G9 | K12 | LA03_P | | H9 | | GND |
| G10 | J12 | LA03_N | | H10 | AH21 | LA04_P |
| G11 | | GND | | H11 | A13 | LA04_N |
| G12 | C10 | LA08_P | | H12 | | GND |
| G13 | C9 | LA08_N | | H13 | F11 | LA07_P |
| G14 | | GND | | H14 | E11 | LA07_N |
| G15 | AA20 | LA12_P | | H15 | | GND |
| G16 | AB20 | LA12_N | | H16 | F9 | LA11_P |
| G17 | | GND | | H17 | F8 | LA11_N |
| G18 | AC22 | LA16_P | | H18 | | GND |
| G19 | AD22 | LA16_N | | H19 | AC24 | LA15_P |
| G20 | | GND | | H20 | AD24 | LA15_N |
| G21 | AF26 | LA20_P | | H21 | | GND |
| G22 | AF27 | LA20_N | | H22 | AJ26 | LA19_P |
| G23 | | GND | | H23 | AK26 | LA19_N |
| G24 | AJ27 | LA22_P | | H24 | | GND |
| G25 | AK28 | LA22_N | | H25 | AG27 | LA21_P |
| G26 | | GND | | H26 | AG28 | LA21_N |
| G27 | AC26 | LA25_P | | H27 | | GND |
| G28 | AD26 | LA25_N | | H28 | AG30 | LA24_P |
| G29 | | GND | | H29 | AH30 | LA24_N |
| G30 | AE28 | LA29_P | | H30 | | GND |
| G31 | AF28 | LA29_N | | H31 | AE30 | LA28_P |
| G32 | | GND | | H32 | AF30 | LA28_N |
| G33 | AD29 | LA31_P | | H33 | | GND |
| G34 | AE29 | LA31_N | | H34 | AB29 | LA30_P |
| G35 | | GND | | H35 | AB30 | LA30_N |
| G36 | AC29 | LA33_P | | H36 | | GND |
| G37 | AC30 | LA33_N | | H37 | Y30 | LA32_P |
| G38 | | GND | | H38 | AA30 | LA32_N |
| G39 | | FMC_VADJ | | H39 | | GND |
| G40 | | GND | | H40 | | FMC_VADJ |

<br><br>
## PMOD Pinout

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/pmod_J9.png" width="500" hspace="40" />

| Pmod J9 Pin | Signal Schematic Name | FPGA Pin |
| --- | --- | --- |
| 1 | FMC2.18| B8A_TX_T4_N/FPLL_TL_CLKOUT1/FPLL_TL_CLKOUTn| 
| 2 | FMC2.20| B3A_TX_B6_P/NC| 
| 3 | FMC2.23| B5A_TX_R3_N/NC| 
| 4 | FMC2.25| B3B_TX_B29_P/DQ2B/B_A_10| 
| 5 | GND | |
| 6 | Vselect | |
| 7 | FMC2.31| B5A_TX_R3_P/NC| 
| 8 | FMC2.29| B3A_TX_B6_N/NC| 
| 9 | FMC2.26| B8A_TX_T4_P/FPLL_TL_CLKOUT0/FPLL_TL_CLKOUTp/FPLL_TL_FB| 
| 10 | FMC2.24| B5A_RX_R2_N/NC| 
| 11 | GND | |
| 12 | Vselect | |

Vselect is chosen via jumpers:

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/Vselect.png" width="500" hspace="40" />
