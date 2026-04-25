# TrionLR_A01: PCB with FPGA Efinix Trion T20 Q100 and USB
## License
* Copyright: 2026-2026 Lars Rockstroh <https://www.linkedin.com/in/larsrockstroh/>
* CERN-OHL-S <https://ohwr.org/cern_ohl_s_v2.txt>

## Features
* 23mm x 27mm PCB, only 37 parts
* BOM cost: 16 EUR (incl. PCB, FPGA, pinheader; MOQ 20; digikey)
* DCDC 1V2, LDO 3V3, 32x 100nF decouple, 3x BLM18
* USB-FS (bootloader planned), 2x LED, 2x pinheader (15pin 1.27mm, breadboard-compatible, 1x incl. programming, 1x PMOD-compatible pinout)
* Power-up and CRESET_N sequencing, USB diodes/ESD components
* Isolated PLL supply, dedicated bank for PLLin, isolated OSC supply
* Your favorite #AI tool can analyze the Markdown and provide diagrams of the circuits
* Kicad 9
![TopView](trionLR_Topview.png)
![BottomView](trionLR_Bottomview.png)

                                             
## BOM
| Instance      | Symbol       | Footprint       | Description                    -    | Part Number                 |Price |
|---------------|--------------| ----------------|-------------------------------------|-----------------------------|------|
| RA_JTAG1      | RA           | YC124_4x        | Res Array 4x 10k Ohm, 5%  isol. 1-8 | YC124-JR-0710KL             |  2.3 |
| RA_CFG1       | RA           | YC124_4x        | Res Array 4x 10k Ohm, 5%  isol. 1-8 | YC124-JR-0710KL             |  2.3 |
| RA_USBDATA1   | RA           | YC124_4x        | Res Array 4x 33 Ohm, 5%   isol. 1-8 | YC124-JR-0733RL             |  2.3 |
| RA_OSC1       | RA           | YC124_4x        | Res Array 4x 33 Ohm, 5%   isol. 1-8 | YC124-JR-0733RL             |  2.3 |
| CA_West1      | CA           | W2A_4x          | Cap Array 4x 100 nF       isol. 1-8 | W2A4YC104MAT2A              | 10.9 |
| CA_West2      | CA           | W2A_4x          | Cap Array 4x 100 nF       isol. 1-8 | W2A4YC104MAT2A              | 10.9 |
| CA_East1      | CA           | W2A_4x          | Cap Array 4x 100 nF       isol. 1-8 | W2A4YC104MAT2A              | 10.9 |
| CA_East2      | CA           | W2A_4x          | Cap Array 4x 100 nF       isol. 1-8 | W2A4YC104MAT2A              | 10.9 |
| CA_East3      | CA           | W2A_4x          | Cap Array 4x 100 nF       isol. 1-8 | W2A4YC104MAT2A              | 10.9 |
| CA_North1     | CA           | W2A_4x          | Cap Array 4x 100 nF       isol. 1-8 | W2A4YC104MAT2A              | 10.9 |
| CA_North2     | CA           | W2A_4x          | Cap Array 4x 100 nF       isol. 1-8 | W2A4YC104MAT2A              | 10.9 |
| CA_South1     | CA           | W2A_4x          | Cap Array 4x 100 nF       isol. 1-8 | W2A4YC104MAT2A              | 10.9 |
| Y_OSC1        | OSC          | SIT1602xxx1     | Oscillator 48 MHz                   | SIT1602BI-13-33E-48.000000  | 46   |
| RA_DCDC1      | RA           | YC124_4x        | Res Array 4x 10k Ohm, 1%  isol. 1-8 | YC124-FR-0710KL             | 10.0 |
| U_DCDC_1V2    | TPS62DDC     | TPS62DDC        | DC/DC, 1.2V                         | TPS62A02APDDCR              | 11.5 |
| L_DCDC1       | L            | L_2520          | Inductor , 1uH                      | TMS252012ALM-1R0MTAA        | 30.0 |
| C_DCDC_IN1    | C            | C_0603          | Capacitor 10 µF; 0603               | GRM188R6YA106MA73J          |  9.0 |
| C_DCDC_OUT1   | C            | C_0603          | Capacitor 22 µF; 0603               | GRM188R61A226ME15D          |  3.5 |
| C_LDO_IN1     | C            | C_0603          | Capacitor 10 µF; 0603               | GRM188R6YA106MA73J          |  9.0 |
| C_LDO_OUT1    | C            | C_0603          | Capacitor 22 µF; 0603               | GRM188R61A226ME15D          |  3.5 |
| U_LDO_3V3     | TLV755DBV    | TLV755DBV       | LDO, 3.3V                           | TLV75533PDBVR               | 20.0 |
| U_T20Q1       | T20Q100      | T20Q100         | Trion T20Q100                       | T20Q100F3C3                 | 806  |
| J_West1       | CONN15       | Pinheader127_15 | Pinheader 15x 1.27mmm               | HPH1-A-15                   | 55.3 |
| J_East1       | CONN15       | Pinheader127_15 | Pinheader 15x 1.27mmm               | HPH1-A-15                   | 55.3 |
| J_USB1        | USB4110      | USB4110         | USB-C connector                     | USB4110-GF-A                | 89.0 |
| D_USB1        | USBLC6-2SC6  | USBLC6-2SC6     | TVS diodes at USB connector         | USBLC6-2SC6 (from ST)       | 20.9 |
| RA_USBPULL1   | RA           | YC124_4x        | Res Array 4x 680 Ohm, 5%  isol. 1-8 | YC124-JR-07680RL            |  2.3 |
| RA_CFG2       | RA           | YC124_4x        | Res Array 4x 680 Ohm, 5%  isol. 1-8 | YC124-JR-07680RL            |  2.3 |
| RA_USBCC1     | RA           | YC124_4x        | Res Array 4x 10k Ohm, 5%  isol. 1-8 | YC124-JR-0710KL             |  2.3 |
| RA_USBSHIELD1 | RA           | YC124_4x        | Res Array 4x 10k Ohm, 5%  isol. 1-8 | YC124-JR-0710KL             |  2.3 |
| CA_USBSHIELD1 | CA           | W2A_4x          | Cap Array 4x 100 nF       isol. 1-8 | W2A4YC104MAT2A              | 10.9 |
| D_LED1        | LED          | C_0603          | LED RED, 0603, 2mA                  | APTD1608LSURCK              | 17.0 |
| D_LED2        | LED          | C_0603          | LED RED, 0603, 2mA                  | APTD1608LSURCK              | 17.0 |
| L_VCCA1       | L            | C_0603          | DCR 600 mOhm                        | BLM18AG102SN1D              |  5.0 |
| L_VBUS_DCDC1  | L            | C_0603          | DCR 600 mOhm                        | BLM18AG102SN1D              |  5.0 |
| L_VBUS_LDO1   | L            | C_0603          | DCR 600 mOhm                        | BLM18AG102SN1D              |  5.0 |
| PCB           | N/A          | N/A             | Multipcb, 4lyr, 1mm, 0.2/0.1/0.1mm  | TrionLR_A_01                | 270  |

* All `RA` and all `CA` pairing: (1-8), (2-7), (3-6), (4-5)

## Connections of USB

|Instance       |Pin     |Function  |Net               |
|---------------|--------|----------|------------------|
| J_USB1        | A1B12  | GND1     | GND              |
| J_USB1        | A4B9   | VBUS1    | USB_VBUS         |
| J_USB1        | B8     | SBU2, NC |                  |
| J_USB1        | A5     | CC1      | USB_CC1          |
| J_USB1        | B7     | Dn2      | USB_DM_CONN      |
| J_USB1        | A6     | Dp1      | USB_DP_CONN      |
| J_USB1        | A7     | Dn1      | USB_DM_CONN      |
| J_USB1        | B6     | Dp2      | USB_DP_CONN      |
| J_USB1        | A8     | SBU1, NC |                  |
| J_USB1        | B5     | CC2      | USB_CC2          |
| J_USB1        | B4A9   | VBUS2    | USB_VBUS         |
| J_USB1        | B1A12  | GND2     | GND              |
| J_USB1        | SH     | Shell    | USB_SHELL        |
| RA_USBCC1     | 1      | 10k Ohm  | USB_CC2          |
| RA_USBCC1     | 2      | 10k Ohm  | USB_CC2          |
| RA_USBCC1     | 3      | 10k Ohm  | USB_CC1          |
| RA_USBCC1     | 4      | 10k Ohm  | USB_CC1          |
| RA_USBCC1     | 5      | /        | GND              |
| RA_USBCC1     | 6      | /        | GND              |
| RA_USBCC1     | 7      | /        | GND              |
| RA_USBCC1     | 8      | /        | GND              |
| D_USB1        | 1      | IO1_A    | USB_DM_DAMPED    |
| D_USB1        | 2      | GND      | GND              |
| D_USB1        | 3      | IO2_A    | USB_DP_DAMPED    |
| D_USB1        | 4      | IO2_B    | USB_DP_CONN      |
| D_USB1        | 5      | VBUS     | USB_VBUS         |
| D_USB1        | 6      | IO1_B    | USB_DM_CONN      |
| L_VBUS_DCDC1  | 1      | Iso/filt | USB_VBUS         |
| L_VBUS_DCDC1  | 2      | Iso/filt | VBUS_L_DCDC1     |
| L_VBUS_LDO1   | 1      | Iso/filt | USB_VBUS         |
| L_VBUS_LDO1   | 2      | Iso/filt | VBUS_L_LDO       |
| RA_USBSHIELD1 | 1      | 10k Ohm  | USB_SHELL        |
| RA_USBSHIELD1 | 2      | 10k Ohm  | USB_SHELL_20kO   |
| RA_USBSHIELD1 | 3      | 10k Ohm  | USB_SHELL_20kO   |
| RA_USBSHIELD1 | 4      | 10k Ohm  | GND              |
| RA_USBSHIELD1 | 5      | /        | USB_SHELL_30kO   |
| RA_USBSHIELD1 | 6      | /        | USB_SHELL_30kO   |
| RA_USBSHIELD1 | 7      | /        | USB_SHELL_10kO   |
| RA_USBSHIELD1 | 8      | /        | USB_SHELL_10kO   |
| CA_USBSHIELD1 | 1      | 100 nF   | USB_SHELL        |
| CA_USBSHIELD1 | 2      | 100 nF   | GND              |
| CA_USBSHIELD1 | 3      | 100 nF   | GND              |
| CA_USBSHIELD1 | 4      | 100 nF   | USB_SHELL        |
| CA_USBSHIELD1 | 5      | /        | USB_SHELL_C_Star |
| CA_USBSHIELD1 | 6      | /        | USB_SHELL_C_Star |
| CA_USBSHIELD1 | 7      | /        | USB_SHELL_C_Star |
| CA_USBSHIELD1 | 8      | /        | USB_SHELL_C_Star |




## Connections of T20 Configuration
|Instance       |Pin |Function        |Net           | Comments                   |
|---------------|----|----------------|--------------|----------------------------|
| U_T20Q1       | 53 | TEST_N         | VCCIO3V3     | Hardwired, Active x4       |
| U_T20Q1       | 57 | CBUS0          | VCCIO3V3     | Hardwired, Active x4       |
| U_T20Q1       | 58 | CBUS1          | GND          | Hardwired, Active x4       |
| U_T20Q1       | 59 | CBUS2          | VCCIO3V3     | Hardwired, Active x4       |
| U_T20Q1       | 12 | TDO            | TDO          | Pullup (10k) to VCCIO3V3   |
| U_T20Q1       | 13 | TCK            | TCK          | Pullup (10k) to VCCIO3V3   |
| U_T20Q1       | 16 | TMS            | TMS          | Pullup (10k) to VCCIO3V3   |
| U_T20Q1       | 17 | TDI            | TDI          | Pullup (10k) to VCCIO3V3   |
| U_T20Q1       |  6 | SPI_CS_N       | SS_N         | Pullup (10k) to VCCIO3V3   |
| U_T20Q1       | 24 | GPIOL_00_SS_N  | SS_N         | For internal Flash         |
| U_T20Q1       | 19 | CDI0           |              | NC, For internal Flash     |
| U_T20Q1       | 18 | CDI1           |              | NC, For internal Flash     |
| U_T20Q1       |  8 | CDI2           |              | NC, For internal Flash     |
| U_T20Q1       | 14 | CDI3           |              | NC, For internal Flash     |
| U_T20Q1       | 26 | CCK            |              | NC, For internal Flash     |
| U_T20Q1       | 88 | NSTATUS        |              | NC                         |
| U_T20Q1       | 22 | CSO            |              | NC                         |
| U_T20Q1       | 23 | CSI            | VCCIO3V3     | Hardwired                  |
| U_T20Q1       | 25 | CDONE          | CDONE        | Pullup (10k) to VCCIO3V3   |
| U_T20Q1       | 20 | CRESET_N       | CRESET_N     |                            |
| RA_JTAG1      | 1  | 10 kOhm        | VCCIO3V3     |                            |
| RA_JTAG1      | 2  | 10 kOhm        | VCCIO3V3     |                            |
| RA_JTAG1      | 3  | 10 kOhm        | VCCIO3V3     |                            |
| RA_JTAG1      | 4  | 10 kOhm        | VCCIO3V3     |                            |
| RA_JTAG1      | 5  | /              | TDO          |                            |
| RA_JTAG1      | 6  | /              | TCK          |                            |
| RA_JTAG1      | 7  | /              | TMS          |                            |
| RA_JTAG1      | 8  | /              | TDI          |                            |
| RA_CFG1       | 1  | 10 kOhm        | VCCIO3V3     |                            |
| RA_CFG1       | 2  | 10 kOhm        | VCCIO3V3     |                            |
| RA_CFG1       | 3  | 10 kOhm        |              | NC                         |
| RA_CFG1       | 4  | 10 kOhm        | GND          |                            |
| RA_CFG1       | 5  | /              | CRESET_CA    |                            |
| RA_CFG1       | 6  | /              |              | NC                         |
| RA_CFG1       | 7  | /              | CDONE        |                            |
| RA_CFG1       | 8  | /              | SS_N         |                            |
| RA_CFG2       | 1  | 680 Ohm        | RA_CFG2_12   |                            |
| RA_CFG2       | 2  | 680 Ohm        | RA_CFG2_12   |                            |
| RA_CFG2       | 3  | 680 Ohm        | RA_CFG2_34   |                            |
| RA_CFG2       | 4  | 680 Ohm        | RA_CFG2_34   |                            |
| RA_CFG2       | 5  | /              | CRESET_N     |                            |
| RA_CFG2       | 6  | /              | CRESET_CA    |                            |
| RA_CFG2       | 7  | /              | CRESET_CA    |                            |
| RA_CFG2       | 8  | /              | VCCIO3V3     |                            |


## Connections of PDN
|Instance       |Pin |Function      | Net              | Comments                    |
|---------------|----|--------------|------------------|-----------------------------|
| U_T20Q1       | 11 | VCCIO1A_1B   | VCCIO3V3         | CA_West1,  2x 100nF to GND  |
| U_T20Q1       | 15 | VCC          | VCC1V2           | CA_West1,  2x 100nF to GND  |
| U_T20Q1       | 21 | VCCIO1A_1B   | VCCIO3V3         | CA_West2,  1x 100nF to GND  |
| U_T20Q1       | 31 | VCC          | VCC1V2           | CA_West2,  2x 100nF to GND  |
| U_T20Q1       | 76 | VCCIO3A      | VCCIO3V3         | CA_East1,  2x 100nF to GND  |
| U_T20Q1       | 75 | VCC          | VCC1V2           | CA_East1,  2x 100nF to GND  |
| U_T20Q1       | 69 | VCCIO3B_3C   | VCCIO3V3         | CA_East2,  2x 100nF to GND  |
| U_T20Q1       | 64 | VCC          | VCC1V2           | CA_East3,  2x 100nF to GND  |
| U_T20Q1       | 60 | VCCIO3D_3E   | VCCIO3V3         | CA_East3,  2x 100nF to GND  |
| U_T20Q1       | 82 | VCC          | VCC1V2           | CA_North1, 2x 100nF to GND  |
| U_T20Q1       | 83 | VCC          | VCC1V2           | CA_North1, 2x 100nF to GND  |
| U_T20Q1       | 91 | VCC          | VCC1V2           | CA_North2, 2x 100nF to GND  |
| U_T20Q1       | 96 | VCCIO1D      | VCCIO3V3         | CA_North2, 2x 100nF to GND  |
| U_T20Q1       | 45 | VCC          | VCC1V2           | CA_South1, 4x 100nF to GND  |
| U_T20Q1       | 50 | VCCA_BR      | VCC1V2           | PLL not used                |
| U_T20Q1       | 72 | VCCA_TR      | VCCA             | CA_East2,  2x 100nF to GND  |
| U_T20Q1       | 84 | VCCA_TL      | VCC1V2           | PLL not used                |
| U_T20Q1       | 34 | VCCIO4B      | VCCIO3V3         | Bank not used               |
| U_T20Q1       | 42 | VCCIO4A      | VCCIO3V3         | Bank not used               |
| U_T20Q1       |  1 | GND          | GND              |                             |
| U_T20Q1       | 28 | GND          | GND              |                             |
| U_T20Q1       | 39 | GND          | GND              |                             |
| U_T20Q1       | 61 | GND          | GND              |                             |
| U_T20Q1       | 70 | GND          | GND              |                             |
| U_T20Q1       | 81 | GND          | GND              |                             |
| U_T20Q1       | 90 | GND          | GND              |                             |
| U_T20Q1       | 97 | GND          | GND              |                             |
| CA_North2     | 1  | 100 nF       | GND              |                             |
| CA_North2     | 2  | 100 nF       | GND              |                             |
| CA_North2     | 3  | 100 nF       | GND              |                             |
| CA_North2     | 4  | 100 nF       | GND              |                             |
| CA_North2     | 5  | /            | VCC1V2           | T20 pin 91                  |
| CA_North2     | 6  | /            | VCC1V2           | T20 pin 91                  |
| CA_North2     | 7  | /            | VCCIO3V3         | T20 pin 96                  |
| CA_North2     | 8  | /            | VCCIO3V3         | T20 pin 96                  |
| CA_East1      | 1  | 100 nF       | VCCIO3V3         | T20 pin 76                  |
| CA_East1      | 2  | 100 nF       | VCCIO3V3         | T20 pin 76                  |
| CA_East1      | 3  | 100 nF       | VCCIO3V3         | T20 pin 76                  |
| CA_East1      | 4  | 100 nF       | VCC1V2           | T20 pin 75                  |
| CA_East1      | 5  | /            | GND              |                             |
| CA_East1      | 6  | /            | GND              |                             |
| CA_East1      | 7  | /            | GND              |                             |
| CA_East1      | 8  | /            | GND              |                             |
| CA_East2      | 1  | 100 nF       | GND              |                             |
| CA_East2      | 2  | 100 nF       | GND              |                             |
| CA_East2      | 3  | 100 nF       | GND              |                             |
| CA_East2      | 4  | 100 nF       | GND              |                             |
| CA_East2      | 5  | /            | VCCIO3V3         | T20 pin 69                  |
| CA_East2      | 6  | /            | VCCIO3V3         | T20 pin 69                  |
| CA_East2      | 7  | /            | VCCA             | T20 pin 72                  |
| CA_East2      | 8  | /            | VCCA             | T20 pin 72                  |
| CA_East3      | 1  | 100 nF       | GND              |                             |
| CA_East3      | 2  | 100 nF       | OSC_VCC          | 33 Ohm from VCIIO3V3        |
| CA_East3      | 3  | 100 nF       | OSC_VCC          | 33 Ohm from VCIIO3V3        |
| CA_East3      | 4  | 100 nF       | GND              |                             |
| CA_East3      | 5  | /            | VCCIO3V3         | T20 pin 60                  |
| CA_East3      | 6  | /            | GND              |                             |
| CA_East3      | 7  | /            | GND              |                             |
| CA_East3      | 8  | /            | VCC1V2           | T20 pin 64                  |
| CA_West1      | 1  | 100 nF       | GND              |                             |
| CA_West1      | 2  | 100 nF       | GND              |                             |
| CA_West1      | 3  | 100 nF       | GND              |                             |
| CA_West1      | 4  | 100 nF       | GND              |                             |
| CA_West1      | 5  | /            | VCCIO3V3         | T20 pin 11                  |
| CA_West1      | 6  | /            | VCCIO3V3         | T20 pin 11                  |
| CA_West1      | 7  | /            | VCC1V2           | T20 pin 15                  |
| CA_West1      | 8  | /            | VCC1V2           | T20 pin 15                  |
| CA_West2      | 1  | 100 nF       | GND              | T20 pin 31                  |
| CA_West2      | 2  | 100 nF       | CRESET_CA        |                             |
| CA_West2      | 3  | 100 nF       | CRESET_CA        |                             |
| CA_West2      | 4  | 100 nF       | VCCIO3V3         |                             |
| CA_West2      | 5  | /            | GND              | T20 pin 21                  |
| CA_West2      | 6  | /            | GND              |                             |
| CA_West2      | 7  | /            | GND              |                             |
| CA_West2      | 8  | /            | VCC1V2           |                             |
| CA_South1     | 1  | 100 nF       | GND              |                             |
| CA_South1     | 2  | 100 nF       | GND              |                             |
| CA_South1     | 3  | 100 nF       | GND              |                             |
| CA_South1     | 4  | 100 nF       | GND              |                             |
| CA_South1     | 5  | /            | VCCIO3V3         | T20 pin 42                  |
| CA_South1     | 6  | /            | VCC1V2           | T20 pin 45                  |
| CA_South1     | 7  | /            | VCC1V2           | T20 pin 45                  |
| CA_South1     | 8  | /            | VCC1V2           | T20 pin 45                  |
| CA_North1     | 1  | 100 nF       | GND              |                             |
| CA_North1     | 2  | 100 nF       | GND              |                             |
| CA_North1     | 3  | 100 nF       | GND              |                             |
| CA_North1     | 4  | 100 nF       | VCC1V2           |                             |
| CA_North1     | 5  | /            | GND              | T20 pin 81                  |
| CA_North1     | 6  | /            | VCC1V2           | T20 pin 82                  |
| CA_North1     | 7  | /            | VCC1V2           | T20 pin 83                  |
| CA_North1     | 8  | /            | VCC1V2           | T20 pin 84                  |


## Connections of T20 for Data, Clock, Pseudo-GND
|Instance       |Pin |Function               | Net             | Comments                |
|---------------|----|-----------------------|-----------------|-------------------------|
| U_T20Q1       | 27 | REF_RES               |                 | NC, no LVDS used        |
| U_T20Q1       | 54 | GPIOR_157_PLLIN       | FPGA_IO_54      | J_East1 , Data IO       |
| U_T20Q1       | 55 | GPIOR_155             | FPGA_IO_55      | J_East1 , Data IO       |
| U_T20Q1       | 56 | GPIOR_154             | FPGA_IO_56      | J_East1 , Data IO       |
| U_T20Q1       | 62 | GPIOR_133_CDI18       | FPGA_IO_62      | J_East1 , Data IO       |
| U_T20Q1       | 63 | GPIOR_132_CDI19       | FPGA_IO_63      | J_East1 , Data IO       |
| U_T20Q1       | 65 | GPIOR_123_CLK12_CDI20 | OSC_DAMPED_GCLK | Global clock in         |
| U_T20Q1       | 66 | GPIOR_122_CLK13_CDI21 | GND             | Pseudo-GND              |
| U_T20Q1       | 67 | GPIOR_117_CTRL14      | FPGA_IO_67      | J_East1 , Data IO       |
| U_T20Q1       | 68 | GPIOR_116_CTRL15      | FPGA_IO_68      | J_East1 , Data IO       |
| U_T20Q1       | 71 | GPIOR_94_CDI27        | FPGA_IO_71      | J_East1 , Data IO       |
| U_T20Q1       | 73 | GPIOR_88_CDI28        | FPGA_IO_73      | J_East1 , Data IO       |
| U_T20Q1       | 74 | GPIOR_87_CDI29        | FPGA_IO_74      | J_East1 , Data IO       |
| U_T20Q1       | 29 | GPIOB_TXP01           | GND             | Pseudo-GND              |
| U_T20Q1       | 30 | GPIOB_TXN01           | GND             | Pseudo-GND              |
| U_T20Q1       | 32 | GPIOB_TXP04           | GND             | Pseudo-GND              |
| U_T20Q1       | 33 | GPIOB_TXN04           | GND             | Pseudo-GND              |
| U_T20Q1       | 35 | GPIOB_TXP07           | GND             | Pseudo-GND              |
| U_T20Q1       | 36 | GPIOB_TXN07           | GND             | Pseudo-GND              |
| U_T20Q1       | 37 | GPIOB_TXP10           | GND             | Pseudo-GND              |
| U_T20Q1       | 38 | GPIOB_TXN10           | GND             | Pseudo-GND              |
| U_T20Q1       | 40 | GPIOB_RXP00           | GND             | Pseudo-GND              |
| U_T20Q1       | 41 | GPIOB_RXN00           | GND             | Pseudo-GND              |
| U_T20Q1       | 43 | GPIOB_RXN03           | GND             | Pseudo-GND              |
| U_T20Q1       | 44 | GPIOB_RXP03           | GND             | Pseudo-GND              |
| U_T20Q1       | 46 | GPIOB_RXP06           | GND             | Pseudo-GND              |
| U_T20Q1       | 47 | GPIOB_RXN06           | GND             | Pseudo-GND              |
| U_T20Q1       | 48 | GPIOB_RXN09           | GND             | Pseudo-GND              |
| U_T20Q1       | 49 | GPIOB_RXP09           | GND             | Pseudo-GND              |
| U_T20Q1       | 51 | GPIOB_CLKP0           | GND             | Pseudo-GND              |
| U_T20Q1       | 52 | GPIOB_CLKN0           | GND             | Pseudo-GND              |
| U_T20Q1       |  2 | GPIOL_41_CDI9         | FPGA_IO_2       | J_West1 , Data IO       |
| U_T20Q1       |  3 | GPIOL_40_CDI8         | FPGA_IO_3       | J_West1 , Data IO       |
| U_T20Q1       |  4 | GPIOL_32_CTRL4_CDI7   | FPGA_IO_4       | J_West1 , Data IO       |
| U_T20Q1       |  5 | GPIOL_31_CLK7_CDI6    | FPGA_IO_5       | J_West1 , Data IO       |
| U_T20Q1       |  7 | GPIOL_24_CLK0         | FPGA_IO_7       | J_West1 , Data IO       |
| U_T20Q1       |  9 | GPIOL_21_CTRL1_CDI5   | FPGA_IO_9       | J_West1 , Data IO       |
| U_T20Q1       | 10 | GPIOL_20_CTRL0_CDI4   | FPGA_IO_10      | J_West1 , Data IO       |
| U_T20Q1       | 77 | GPIOR_79_EXTFB1_CDI30 | GND             | Pseudo-GND              |
| U_T20Q1       | 78 | GPIOR_78_EXTFB0_CDI31 | GND             | Pseudo-GND              |
| U_T20Q1       | 79 | GPIOR_77_PLLIN1       | GND             | Pseudo-GND              |
| U_T20Q1       | 80 | GPIOR_76_PLLIN0       | OSC_DAMPED_PLL  | OSC                     |
| U_T20Q1       | 85 | GPIOL_75_PLLIN1       | GND             | Pseudo-GND              |
| U_T20Q1       | 86 | GPIOL_74_PLLIN0       | FPGA_DM         | RA_USBDATA1             |
| U_T20Q1       | 87 | GPIOL_73_EXTFB1_CDI15 | GND             | RA_USBDATA1             |
| U_T20Q1       | 89 | GPIOL_72_EXTFB0_CDI14 | FPGA_DP         | Pseudo-GND              |
| U_T20Q1       | 92 | GPIOL_70_CBSEL0       | GND             | Pseudo-GND              |
| U_T20Q1       | 93 | GPIOL_69_CBSEL1       | GND             | Pseudo-GND              |
| U_T20Q1       | 94 | GPIOL_67_CDI13        | GND             | Pseudo-GND              |
| U_T20Q1       | 95 | GPIOL_66_CDI12        | GND             | Pseudo-GND              |
| U_T20Q1       | 98 | GPIOL_53_CDI10        | FPGA_PULL_DP    | RA_USBPULL1             |
| U_T20Q1       | 99 | GPIOL_54_CDI11        | FPGA_LED2       | RA_USBPULL1             |
| U_T20Q1       |100 | GPIOL_46              | FPGA_LED1       | RA_USBPULL1             |

## Connections of LEDs and USBDATA
|Instance      |Pin  |Function               |Net              | Comments                |
|--------------|-----|-----------------------|-----------------|-------------------------|
| D_LED1       | 1   | cathode               | GND             |                         |
| D_LED1       | 2   | anode                 | LED1_A          |                         |
| D_LED2       | 1   | cathode               | GND             |                         |
| D_LED2       | 2   | anode                 | LED2_A          |                         |
| RA_USBDATA1  | 1   | 33 Ohm                | USB_DM_DAMPED   |                         |
| RA_USBDATA1  | 2   | 33 Ohm                | USB_DP_DAMPED   |                         |
| RA_USBDATA1  | 3   | 33 Ohm                | PULL_DP_3       |                         |
| RA_USBDATA1  | 4   | 33 Ohm                | PULL_DP_3       |                         |
| RA_USBDATA1  | 5   | /                     | PULL_DP_2       |                         |
| RA_USBDATA1  | 6   | /                     | FPGA_DP         |                         |
| RA_USBDATA1  | 7   | /                     | FPGA_DP         |                         |
| RA_USBDATA1  | 8   | /                     | FPGA_DM         |                         |
| RA_USBPULL1  | 1   | 680 Ohm               | PULL_DP_1       |                         |
| RA_USBPULL1  | 2   | 680 Ohm               | PULL_DP_1       |                         |
| RA_USBPULL1  | 3   | 680 Ohm               | LED2_A          |                         |
| RA_USBPULL1  | 4   | 680 Ohm               | LED1_A          |                         |
| RA_USBPULL1  | 5   | /                     | FPGA_LED1       |                         |
| RA_USBPULL1  | 6   | /                     | FPGA_LED2       |                         |
| RA_USBPULL1  | 7   | /                     | FPGA_PULL_DP    |                         |
| RA_USBPULL1  | 8   | /                     | PULL_DP_2       |                         |

## Connections of Oscillator

|Instance      |Pin     |Function  |Net              | Comments                          |
|--------------|--------|----------|-----------------|-----------------------------------|
| Y_OSC1       | 1      | OE       | OSC_VCC         |                                   |
| Y_OSC1       | 2      | GND      | GND             |                                   | 
| Y_OSC1       | 3      | OUT      | OSC_OUT         |                                   |
| Y_OSC1       | 4      | VCC      | OSC_VCC         | 2x 33 Ohm parallel from VCCIO3V3  |
| RA_OSC1      | 1      | 33 Ohm   | VCCIO3V3        |                                   |
| RA_OSC1      | 2      | 33 Ohm   | VCCIO3V3        |                                   |
| RA_OSC1      | 3      | 33 Ohm   | OSC_DAMPED_GCLK | 1x 33 Ohm to OSC_DAMPED_GCLK      |
| RA_OSC1      | 4      | 33 Ohm   | OSC_DAMPED_PLL  | 1x 33 Ohm to OSC_DAMPED_PLL       |
| RA_OSC1      | 5      | /        | OSC_OUT         |                                   |
| RA_OSC1      | 6      | /        | OSC_OUT         |                                   |
| RA_OSC1      | 7      | /        | OSC_VCC         |                                   |
| RA_OSC1      | 8      | /        | OSC_VCC         |                                   |





## Connections of Pinheaders

|Instance  |Pin |Net              |
|----------|----|-----------------|
| J_West1  |  1 | VBUS_L_DCDC1    |
| J_West1  |  2 | GND             |
| J_West1  |  3 | FPGA_IO_2       |
| J_West1  |  4 | FPGA_IO_3       |
| J_West1  |  5 | FPGA_IO_4       |
| J_West1  |  6 | FPGA_IO_5       |
| J_West1  |  7 | FPGA_IO_7       |
| J_West1  |  8 | FPGA_IO_9       |
| J_West1  |  9 | FPGA_IO_10      |
| J_West1  | 10 | TDO             |
| J_West1  | 11 | TCK             |
| J_West1  | 12 | TMS             |
| J_West1  | 13 | TDI             |
| J_West1  | 14 | CRESET_N        |
| J_West1  | 15 | SS_N            |
| J_East1  |  1 | VCCIO3V3        |
| J_East1  |  2 | VCCIO3V3        |
| J_East1  |  3 | GND             |
| J_East1  |  4 | GND             |
| J_East1  |  5 | FPGA_IO_74      |
| J_East1  |  6 | FPGA_IO_73      |
| J_East1  |  7 | FPGA_IO_71      |
| J_East1  |  8 | FPGA_IO_68      |
| J_East1  |  9 | FPGA_IO_67      |
| J_East1  | 10 | FPGA_IO_63      |
| J_East1  | 11 | FPGA_IO_62      |
| J_East1  | 12 | FPGA_IO_56      |
| J_East1  | 13 | FPGA_IO_55      |
| J_East1  | 14 | FPGA_IO_54      |
| J_East1  | 15 | GND             |

## Connections of Power rails

|Instance     |Pin |Function  |Net              |
|-------------|----|----------|-----------------|
| C_DCDC_IN1  | 1  | /        | VBUS_L_DCDC1    |
| C_DCDC_IN1  | 2  | /        | GND             |
| U_DCDC_1V2  | 1  | EN       | VBUS_L_DCDC1    |
| U_DCDC_1V2  | 2  | GND      | GND             |
| U_DCDC_1V2  | 3  | SW       | DCDC_SW         |
| U_DCDC_1V2  | 4  | VIN      | VBUS_L_DCDC1    |
| U_DCDC_1V2  | 5  | PG       | DCDC_PG         |
| U_DCDC_1V2  | 6  | FB       | DCDC_FB         |
| L_DCDC1     | 1  | /        | DCDC_SW         |
| L_DCDC1     | 2  | /        | VCC1V2          |
| C_DCDC_OUT1 | 1  | /        | VCC1V2          |
| C_DCDC_OUT1 | 2  | /        | GND             |
| L_VCCA1     | 1  | Filt     | VCC1V2          |
| L_VCCA1     | 2  | Filt     | VCCA            |
| RA_DCDC1    | 2  | DCDC_R1  | VCC1V2          |
| RA_DCDC1    | 7  | DCDC_R1  | DCDC_FB         |
| RA_DCDC1    | 3  | DCDC_R2  | GND             |
| RA_DCDC1    | 6  | DCDC_R2  | DCDC_FB         |
| RA_DCDC1    | 4  | PG_PULL  | VBUS_L_DCDC1    |
| RA_DCDC1    | 5  | PG_PULL  | DCDC_PG         |
| RA_DCDC1    | 1  | Bleed    | VCC1V2          |
| RA_DCDC1    | 8  | Bleed    | GND             |
| C_LDO_IN1   | 1  | /        | VBUS_L_LDO      |
| C_LDO_IN1   | 2  | /        | GND             |
| U_LDO_3V3   | 1  | IN       | VBUS_L_LDO      |
| U_LDO_3V3   | 2  | GND      | GND             |
| U_LDO_3V3   | 3  | EN       | DCDC_PG         |
| U_LDO_3V3   | 4  | NC       |                 |
| U_LDO_3V3   | 5  | OUT      | VCCIO3V3        |
| C_LDO_OUT1  | 1  | /        | VCCIO3V3        |
| C_LDO_OUT1  | 2  | /        | GND             |



