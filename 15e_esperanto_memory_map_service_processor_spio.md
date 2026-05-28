**15.2.3** **SPIO** **Region** **Address** **Spaces**


The following subsections describe the various address spaces within the Service Processor address region listed in Table 15-36.




**15.2.3.1** **SPIO** **—** **Service** **Processor** **ROM** **Address** **Space** **(R_SP_ROM)**


This 128 KB space contains the boot code for the Service Processor (SP). This ROM is for use by the SP only and is not accessible by any other agent.




**15.2.3.2** **SPIO** **—** **Service** **Processor** **User** **0** **ESR** **Address** **Space** **(R_SP_U0ESR)**


Table 15-38 defines the registers for the 4-KByte R_SP_U0ESR address space shown in Table 15-36 above.


**Table** **15-38** **Description** **of** **SPIO** **U0ESR** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_U0ESR <br>(4 KB)|0x00_4008_0000|32|User 0 USB2 PHY FSEL register. Bit 2:0 are used to set <br>the FSEL strapping pins on the USB2 PHY, which select <br>the PLL reference clock frequency.|
|R_SP_U0ESR <br>(4 KB)|0x00_4008_0004|32|User 0 USB2 PHY reference clock select register. Bits 1:0 <br>are used to set the REFCLKSEL strapping pins on the <br>USB2 PHY. The REFCLKSEL strapping pins selects the <br>PLL reference clock signal.|
|R_SP_U0ESR <br>(4 KB)|0x00_4008_0008|32|User 0 USB2 PHY PLL integral path tune register. Bits 1:0 <br>are used to set the PLLITUNE strapping pins on the USB2 <br>PHY. The PLLITUNE strapping pins set the PLL integral <br>path tune.|
|R_SP_U0ESR <br>(4 KB)|0x00_4008_000C|32|User 0 USB2 PHY PLL proportional path tune register. <br>Bits 1:0 are used to set the PLLPTUNE strapping pins on <br>the USB2 PHY. The PLLPTUNE strapping pins set the <br>PLL proportional path tune.|
|R_SP_U0ESR <br>(4 KB)|0x00_4008_0010|32|User 0 USB2 PHY PLL bandwidth path tune register. Bits <br>1:0 are used to set the PLLBTUNE strapping pins on the <br>USB2 PHY. The PLLBTUNE strapping pins set the PLL <br>bandwidth adjustment.|
|R_SP_U0ESR <br>(4 KB)|0x00_4008_0014|32|User 0 USB2 PHY PLL comp disconnect tune register. <br>Bits 1:0 set the COMPDISTUNE strapping pins on the <br>USB2 PHY. The COMPDISTUNE strapping pins set the <br>disconnect threshold adjustment.|
|R_SP_U0ESR <br>(4 KB)|0x00_4008_0018|32|User 0 USB2 PHY squelch threshold adjustment register. <br>Bits 2:0 set the SQRXTUNE strapping pins on the USB2 <br>PHY. The SQRXTUNE strapping pins sets the squelch <br>threshold adjustment.|
|R_SP_U0ESR <br>(4 KB)|0x00_4008_001C|32|User 0 USB2 PHY voltage data reference register. Bits 1:0 <br>set the VDATREFTUNE strapping pins on the USB2 PHY. <br>The VDATREFTUNE strapping pins sets the data detect <br>voltage adjustment.|
|R_SP_U0ESR <br>(4 KB)|0x00_4008_0020|32|User 0 USB2 PHY VBUS valid threshold register. Bits 2:0 <br>set the OTGTUNE strapping pins on the USB2 PHY. The <br>OTGTUNE strapping pins sets the VBUS valid threshold <br>adjustment.|
|R_SP_U0ESR <br>(4 KB)|0x00_4008_0024|32|User 0 USB2 PHY transmitter high speed cross-over <br>adjustment register. Bits 1:0 set the TXHSXVTUNE strap- <br>ping pins on the USB2 PHY. The TXHSXVTUNE strapping <br>pins set the transmitter high-speed crossover adjustment.|
|R_SP_U0ESR <br>(4 KB)|0x00_4008_0028|32|User 0 USB2 PHY transmitter low speed cross-over <br>adjustment register. Bits 1:0 set the TXFSLSTUNE strap- <br>ping pins on the USB2 PHY. The TXFSLSTUNE strapping <br>pins set the full-speed/low-speed source impedance <br>adjustment.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_U0ESR<br>(Continued)|0x00_4008_002C|32|User 0 USB2 PHY high speed DC voltage adjustment reg- <br>ister. Bits 1:0 set the TXVREFTUNE strapping pins on the <br>USB2 PHY. The TXVREFTUNE strapping pins set the <br>high-speed DC voltage level adjustment.|
|R_SP_U0ESR<br>(Continued)|0x00_4008_0030|32|User 0 USB2 PHY high speed transmitter rise/fall adjust- <br>ment register. Bits 1:0 set the TXRISETUNE strapping <br>pins on the USB2 PHY. The TXRISETUNE strapping pins <br>set the high-speed transmitter rise/fall time adjustment.|
|R_SP_U0ESR<br>(Continued)|0x00_4008_0034|32|User 0 USB2 PHY source impedance adjustment register. <br>Bits 1:0 set the TXRESTUNE strapping pins on the USB2 <br>PHY. The TXRESTUNE strapping pins set the USB <br>source impedance adjustment.|
|R_SP_U0ESR<br>(Continued)|0x00_4008_0038|32|User 0 USB2 PHY pre-emphasis current control register. <br>Bits 1:0 set the TXPREEMPAMPTUNE strapping pins on <br>the USB2 PHY. The TXPREEMPAMPTUNE strapping <br>pins set the high-speed transmitter pre-emphasis current <br>control.|
|R_SP_U0ESR<br>(Continued)|0x00_4008_003C|32|User 0 USB2 PHY pre-emphasis duration control register. <br>Bits 1:0 set the TXPREEMPPULSETUNE strapping pins <br>on the USB2 PHY. The TXPREEMPPULSETUNE strap- <br>ping pins set the high-speed transmitter pre-emphasis <br>duration control.|




**15.2.3.3** **SPIO** **—** **Service** **Processor** **User** **1** **ESR** **Address** **Space** **(R_SP_U1ESR)**


Table 15-39 defines the registers for the 4-KByte R_SP_U1ESR address space shown in Table 15-36 above.


**Table** **15-39** **Description** **of** **SPIO** **U1ESR** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_U1ESR <br>(4 KB)|0x00_4008_1000|32|User 1 USB2 PHY FSEL register. Bit 2:0 are used to set <br>the FSEL strapping pins on the USB2 PHY, which select <br>the PLL reference clock frequency.|
|R_SP_U1ESR <br>(4 KB)|0x00_4008_1004|32|User 1 USB2 PHY reference clock select register. Bits 1:0 <br>are used to set the REFCLKSEL strapping pins on the <br>USB2 PHY. The REFCLKSEL strapping pins selects the <br>PLL reference clock signal.|
|R_SP_U1ESR <br>(4 KB)|0x00_4008_1008|32|User 1 USB2 PHY PLL integral path tune register. Bits 1:0 <br>are used to set the PLLITUNE strapping pins on the USB2 <br>PHY. The PLLITUNE strapping pins set the PLL integral <br>path tune.|
|R_SP_U1ESR <br>(4 KB)|0x00_4008_100C|32|User 1 USB2 PHY PLL proportional path tune register. <br>Bits 1:0 are used to set the PLLPTUNE strapping pins on <br>the USB2 PHY. The PLLPTUNE strapping pins set the <br>PLL proportional path tune.|
|R_SP_U1ESR <br>(4 KB)|0x00_4008_1010|32|User 1 USB2 PHY PLL bandwidth path tune register. Bits <br>1:0 are used to set the PLLBTUNE strapping pins on the <br>USB2 PHY. The PLLBTUNE strapping pins set the PLL <br>bandwidth adjustment.|
|R_SP_U1ESR <br>(4 KB)|0x00_4008_1014|32|User 1 USB2 PHY PLL comp disconnect tune register. <br>Bits 1:0 set the COMPDISTUNE strapping pins on the <br>USB2 PHY. The COMPDISTUNE strapping pins set the <br>disconnect threshold adjustment.|
|R_SP_U1ESR <br>(4 KB)|0x00_4008_1018|32|User 1 USB2 PHY squelch threshold adjustment register. <br>Bits 2:0 set the SQRXTUNE strapping pins on the USB2 <br>PHY. The SQRXTUNE strapping pins sets the squelch <br>threshold adjustment.|
|R_SP_U1ESR <br>(4 KB)|0x00_4008_101C|32|User 1 USB2 PHY voltage data reference register. Bits 1:0 <br>set the VDATREFTUNE strapping pins on the USB2 PHY. <br>The VDATREFTUNE strapping pins sets the data detect <br>voltage adjustment.|
|R_SP_U1ESR <br>(4 KB)|0x00_4008_1020|32|User 1 USB2 PHY VBUS valid threshold register. Bits 2:0 <br>set the OTGTUNE strapping pins on the USB2 PHY. The <br>OTGTUNE strapping pins sets the VBUS valid threshold <br>adjustment.|
|R_SP_U1ESR <br>(4 KB)|0x00_4008_1024|32|User 1 USB2 PHY transmitter high speed cross-over <br>adjustment register. Bits 1:0 set the TXHSXVTUNE strap- <br>ping pins on the USB2 PHY. The TXHSXVTUNE strapping <br>pins set the transmitter high-speed crossover adjustment.|
|R_SP_U1ESR <br>(4 KB)|0x00_4008_1028|32|User 1 USB2 PHY transmitter low speed cross-over <br>adjustment register. Bits 1:0 set the TXFSLSTUNE strap- <br>ping pins on the USB2 PHY. The TXFSLSTUNE strapping <br>pins set the full-speed/low-speed source impedance <br>adjustment.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_U1ESR<br>(Continued)|0x00_4008_102C|32|User 1 USB2 PHY high speed DC voltage adjustment reg- <br>ister. Bits 1:0 set the TXVREFTUNE strapping pins on the <br>USB2 PHY. The TXVREFTUNE strapping pins set the <br>high-speed DC voltage level adjustment.|
|R_SP_U1ESR<br>(Continued)|0x00_4008_1030|32|User 1 USB2 PHY high speed transmitter rise/fall adjust- <br>ment register. Bits 1:0 set the TXRISETUNE strapping <br>pins on the USB2 PHY. The TXRISETUNE strapping pins <br>set the high-speed transmitter rise/fall time adjustment.|
|R_SP_U1ESR<br>(Continued)|0x00_4008_1034|32|User 1 USB2 PHY source impedance adjustment register. <br>Bits 1:0 set the TXRESTUNE strapping pins on the USB2 <br>PHY. The TXRESTUNE strapping pins set the USB <br>source impedance adjustment.|
|R_SP_U1ESR<br>(Continued)|0x00_4008_1038|32|User 1 USB2 PHY pre-emphasis current control register. <br>Bits 1:0 set the TXPREEMPAMPTUNE strapping pins on <br>the USB2 PHY. The TXPREEMPAMPTUNE strapping <br>pins set the high-speed transmitter pre-emphasis current <br>control.|
|R_SP_U1ESR<br>(Continued)|0x00_4008_103C|32|User 1 USB2 PHY pre-emphasis duration control register. <br>Bits 1:0 set the TXPREEMPPULSETUNE strapping pins <br>on the USB2 PHY. The TXPREEMPPULSETUNE strap- <br>ping pins set the high-speed transmitter pre-emphasis <br>duration control.|




**15.2.3.4** **SPIO** **—** **Service** **Processor** **I/O** **Register** **Bus** **(R_SP_SPIO_REGBUS)**


The SPIO_REGBUS is a 1 MB space that maps to address spaces 0x00_4010_0000 to 0x00_401F_FFFF. The SPIO_REGBUS is
an internal IP block that contains configuration registers used to communicate with the I/O Shire, the Maxion Shire, and the
PCIe register bus.


The registers in this space are set by the boot code at reset and should not need to be accessed by the user. If access to these registers is required, please contact Esperanto for more information on this address space.




**15.2.3.5** **SPIO** **—** **Service** **Processor** **Main** **Register** **Bus** **Address** **Space** **(R_SP_PU_MAIN_REGBUS)**


The PU_MAIN_REGBUS is a 1 MB space that maps to address spaces 0x00_4020_0000 to 0x00_402F_FFFF. The
PU_MAIN_REGBUS is a proprietary IP block that contains configuration registers used to communicates with the four router
clocks, I/O Shire, and Maxion Shire.


The registers in this space are set by the boot code at reset and should not need to be accessed by the user. If access to these registers is required, please contact Esperanto for more information on this address space.




**15.2.3.6** **SPIO** **—** **Service** **Processor** **PCIe** **Shire** **Register** **Bus** **Address** **Space** **(R_SP_PSHIRE_REGBUS)**


The SP_PSHIRE_REGBUS is a 1 MB space that maps to address spaces 0x00_4030_0000 to 0x00_403F_FFFF. The
SP_PSHIRE_REGBUS is a proprietary IP block that contains configuration registers used to communicate with all ET-Minion
cores, PCIe Endpoints, and the PCIe Root.


The PCIe is factory-configured for Endpoint operation. If Root operation is desired, the customer should contact Esperanto for
details.


The registers in this space are set by the boot code at reset and should not need to be accessed by the user. If access to these registers is required, please contact Esperanto for more information on this address space.




**15.2.3.7** **SPIO** **—** **Service** **Processor** **SRAM** **Address** **Space** **(R_SP_SRAM)**


This 1 MB space is used for temporary storage by the SP. This memory is for use by the SP only and is not available to any other
agent.




**15.2.3.8** **SPIO** **—** **Service** **Processor** **Main** **NOC** **Register** **Bus** **Address** **Space** **(R_SP_MAIN_NOC_REGBUS)**


The SP_MAIN_NOC_REGBUS is a 32 MB space that maps to address spaces 0x00_4200_0000 to 0x00_43FF_FFFF. The
SP_MAIN_NOC_REGBUS is a proprietary IP block that contains configuration registers used to communicate with all ETMinion cores, the I/O Shire, the PCIe Shire, and the eight Memory Shires.


The registers in this space are set by the boot code at reset and should not need to be accessed by the user. If access to these registers is required, please contact Esperanto for more information on this address space.




**15.2.3.9** **SPIO** **—** **Service** **Processor** **PLIC** **Address** **Space** **(R_SP_PLIC)**


Table 15-40 defines the registers for the 32-MByte R_SP_PLIC address space shown in Table 15-36 above.


**Table** **15-40** **Description** **of** **SPIO** **PLIC** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0000|32|Priority for SP PLIC interrupt source 0. Because source 0 <br>is the special “never interrupt” source, its priority is hard- <br>wired to 0.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0004|32|Priority for SP PLIC interrupt source 1 — I2C.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0008|32|Priority for SP PLIC interrupt source 2 — SPI.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_000C|32|Priority for SP PLIC interrupt source 3 — UART0.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0010|32|Priority for SP PLIC interrupt source 4 — GPIO flag.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0014|32|Priority for SP PLIC interrupt source 5 — Watchdog timer.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0018|32|Priority for SP PLIC interrupt source 6 — Timer 0.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_001C|32|Priority for SP PLIC interrupt source 7 — Timer 1.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0020|32|Priority for SP PLIC interrupt source 8 — Timer 2.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0024|32|Priority for SP PLIC interrupt source 9 — Timer 3.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0028|32|Priority for SP PLIC interrupt source 10 — Timer 4.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_002C|32|Priority for SP PLIC interrupt source 11 — Timer 5.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0030|32|Priority for SP PLIC interrupt source 12 — Timer 6.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0034|32|Priority for SP PLIC interrupt source 13 — Timer 7.|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0038|32|Priority for SP PLIC interrupt source 14 — I3C|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_003C|32|Priority for SP PLIC interrupt source 15 — UART1|
|R_SP_PLIC1 <br>(32 MB)|0x00_5000_0040|32|Priority for SP PLIC interrupt source 16 — PCIe 0 DMA <br>done 0|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0044|32|Priority for SP PLIC interrupt source 17 — PCIe 0 DMA <br>done 1|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0048|32|Priority for SP PLIC interrupt source 18 — PCIe 0 DMA <br>done 2|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_004C|32|Priority for SP PLIC interrupt source 19 — PCIe 0 DMA <br>done 3|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0050|32|Priority for SP PLIC interrupt source 20 — PCIe 0 DMA <br>done 4|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0054|32|Priority for SP PLIC interrupt source 21 — PCIe 0 DMA <br>done 5|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0058|32|Priority for SP PLIC interrupt source 22 — PCIe 0 DMA <br>done 6|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_005C|32|Priority for SP PLIC interrupt source 23 — PCIe 0 DMA <br>done 7|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0060|32|Priority for SP PLIC interrupt source 24 — PCIe MSI con- <br>trol|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0064|32|Priority for SP PLIC interrupt source 25 — USB 0 control|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0068|32|Priority for SP PLIC interrupt source 26 — USB 1 control|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_006C|32|Priority for SP PLIC interrupt source 27 — SP DMA|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0070|32|Priority for SP PLIC interrupt source 28 — eMMC memory|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0074|32|Priority for SP PLIC interrupt source 29 — PCIe interrupt <br>A|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0078|32|Priority for SP PLIC interrupt source 30 — PCIe interrupt <br>B|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_007C|32|Priority for SP PLIC interrupt source 31 — PCIe interrupt <br>C|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0080|32|Priority for SP PLIC interrupt source 32 — PCIe interrupt <br>D|
|R_SP_PLIC <br>(32 MB)<br>(Continued)|0x00_5000_0084|32|Priority for SP PLIC interrupt source 33 — PCIe message <br>interrupt|



1. For each of the registers in this subregion, bits 2:0 are the valid bits and encode one of eight interrupt priorities, with 0x1

being the lowest priority and 0x7 being the highest priority.




**15.2.3.10** **SPIO** **—** **Service** **Processor** **Vault** **Address** **Space** **(R_SP_VAULT)**


Table 15-41 defines the registers for the 128-KByte R_SP_VAULT address space shown in Table 15-36 above. All addresses not
shown are reserved.


**Table** **15-41** **Description** **of** **SPIO** **VAULT** **Memory** **Space**










|Region Name|Address|Width|Description|
|---|---|---|---|
|R_SP_VAULT <br>(128 KB)|0x00_5200_0000 - <br>0x00_5200_00FF|256|MAILBOX1_IN / MAILBOX1_OUT. Mailbox 1 input regis- <br>ter or mailbox 1 output register. On a write the mailbox is <br>in input mode. On a read the mailbox is in output mode.|
|R_SP_VAULT <br>(128 KB)|0x00_5200_0400 - <br>0x00_5200_04FF|256|MAILBOX2_IN / MAILBOX2_OUT. Mailbox 2 input regis- <br>ter or mailbox 2 output register. On a write the mailbox is <br>in input mode. On a read the mailbox is in output mode.|
|R_SP_VAULT <br>(128 KB)|0x00_5200_0800 - <br>0x00_5200_08FF|256|MAILBOX3_IN / MAILBOX3_OUT. Mailbox 3 input regis- <br>ter or mailbox 3 output register. On a write the mailbox is <br>in input mode. On a read the mailbox is in output mode.|
|R_SP_VAULT <br>(128 KB)|0x00_5200_0C00 - <br>0x00_5200_0CFF|256|MAILBOX4_IN / MAILBOX4_OUT. Mailbox 4 input regis- <br>ter or mailbox 4 output register. On a write the mailbox is <br>in input mode. On a read the mailbox is in output mode.|
|R_SP_VAULT <br>(128 KB)|0x00_5200_3E00|32|AIC_POL_CTRL. Interrupt polarity select for bits 8:0.<br>0 = low level or falling edge<br>1 = high level or rising edge|
|R_SP_VAULT <br>(128 KB)|0x00_5200_3E04|32|AIC_TYPE_CTRL. Interrupt type select for bits 8:0. <br>0: level sensitive mode<br>1: edge sensitive mode|
|R_SP_VAULT <br>(128 KB)|0x00_5200_3E08|32|AIC_ENABLE_CTRL. Interrupt enables for bits 8:0 <br>0: Disabled<br>1: Enabled|
|R_SP_VAULT <br>(128 KB)|0x00_5200_3E0C|32|AIC_RAW_STATUS / AIC_ENABLE_SET. Individual<br>On a read, provides raw interrupt status. A ‘1’ indicates an <br>interrupt is pending<br>On a write, provides individual enable set bits per inter- <br>rupt. A ‘1’ sets the corresponding bit.|
|R_SP_VAULT <br>(128 KB)|0x00_5200_3E10|32|AIC_ENABLED_STAT / AIC_ACK.<br>On a read, provides enabled status. <br>On a write, provides acknowledge|
|R_SP_VAULT <br>(128 KB)|0x00_5200_3E14|32|AIC_ENABLE_CLR. Clear each interrupt on bits 8:0.|
|R_SP_VAULT <br>(128 KB)|0x00_5200_3E18|32|AIC_OPTIONS. Bits 5:0 of this register indicates the num- <br>ber of interrupt inputs configured for this AIC.|
|R_SP_VAULT <br>(128 KB)|0x00_5200_3E1C|32|AIC_VERSION.<br>27:24 = major version number <br>23:20 = minor version number <br>19:16 = patch level<br>15:8 = Bit-by-bit complement of EIP number <br>7:0 = EIP number|














|Region Name|Address|Width|Description|
|---|---|---|---|
|R_SP_VAULT<br>(Continued)|0x00_5200_3F00|32|MAILBOX_STAT / MAILBOX_CTRL.<br>On a read, provides mailbox status. <br>On a write, provides mailbox control|
|R_SP_VAULT<br>(Continued)|0x00_5200_3F04|32|MAILBOX_RAWSTAT / MAILBOX_RESET.<br>On a read, provides mailbox raw unmasked status. <br>On a write, overriding ‘master’ host mailbox control.|
|R_SP_VAULT<br>(Continued)|0x00_5200_3F08|32|MAILBOX_LINKID.<br>Mailbox status – linked Host IDs|
|R_SP_VAULT<br>(Continued)|0x00_5200_3F0C|32|MAILBOX_OUTID.<br>Mailbox status – output Host IDs|
|R_SP_VAULT<br>(Continued)|0x00_5200_3F10|32|MAILBOX_LOCKOUT.<br>Host/Mailbox 1...4 lockout control|
|R_SP_VAULT<br>(Continued)|0x00_5200_3FE0|32|MODULE_STATUS.<br>Module status register. Contains fatal error, CRC, and <br>FIPS mode status.|
|R_SP_VAULT<br>(Continued)|0x00_5200_3FF4|32|EIP_OPTIONS2.<br>Contains VaultIP configuration options.|
|R_SP_VAULT<br>(Continued)|0x00_5200_3FF8|32|EIP_OPTIONS.<br>Contains VaultIP configuration options.|
|R_SP_VAULT<br>(Continued)|0x00_5200_3FFC|32|VAULTIP-1XX_VERSION.<br>Has same bit assignments as AIC_VERSION register <br>above.|
|R_SP_VAULT<br>(Continued)|0x00_5200_4000 - <br>0x00_5201_BFFC|32|Firmware RAM write data space. A Host can only write to <br>the firmware memory when it is linked to Mailbox 1.|




**15.2.3.11** **SPIO** **—** **Service** **Processor** **I2C0** **Address** **Space** **(R_SP_I2C0)**


Table 15-42 defines the registers for the 4-KByte R_SP_I2C address space shown in Table 15-36 above.


**Table** **15-42** **Description** **of** **SPIO** **I2C** **Port** **0** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0000|32|I2C0 control register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0004|32|I2C0 target address register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0008|32|I2C0 slave address register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0010|32|I2C0 Rx/Tx data buffer and command register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0014|32|I2C0 standard speed clock high count register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0018|32|I2C0 standard speed clock low count register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_001C|32|I2C0 fast mode or fast mode plus clock high count regis- <br>ter.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0020|32|I2C0 fast mode or fast mode plus clock low count register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_002C|32|I2C0 interrupt status register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0030|32|I2C0 interrupt mask register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0034|32|I2C0 raw interrupt status register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0038|32|I2C0 receive FIFO threshold register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_003C|32|I2C0 transmit FIFO threshold register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0040|32|I2C0 clear combined and individual interrupt register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0044|32|I2C0 clear RX_UNDER interrupt register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0048|32|I2C0 clear RX_OVER interrupt register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_004C|32|I2C0 clear TX_OVER interrupt register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0050|32|I2C0 clear RD_REQ interrupt register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0054|32|I2C0 clear TX_ABRT interrupt register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0058|32|I2C0 clear RX_DONE interrupt register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_005C|32|I2C0 clear ACTIVITY interrupt register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0060|32|I2C0 clear STOP_DET interrupt register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0064|32|I2C0 clear START_DET interrupt register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0068|32|I2C0 clear GEN_CALL interrupt register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_006C|32|I2C0 enable register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0070|32|I2C0 status register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0074|32|I2C0 transmit FIFO level register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0078|32|I2C0 receive FIFO level register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_007C|32|I2C0 SDA hold time length register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0080|32|I2C0 transmit abort source register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0094|32|I2C0 SDA setup register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_0098|32|I2C0 ACK general call register.|
|R_SP_I2C0 <br>(4 KB)|0x00_5202_009C|32|I2C0 enable status register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00A0|32|I2C0 SS, FS, or FM+ spike suppression register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00AC|32|I2C0 SCL stuck at low time-out register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00B0|32|I2C0 SDA stuck at low time-out register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00B4|32|I2C0 SCL stuck at low detect interrupt register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00BC|32|SMBus slave clock extend time-out register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00C0|32|SMBus master clock extend time-out register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00C4|32|SMBus THIGH max bus idle count register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00C8|32|SMBus interrupt status register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00CC|32|SMBus interrupt mask register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00D0|32|SMBus raw interrupt status register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00D4|32|SMBus clear interrupt register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00F0|32|Time-out reset counter register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00F4|32|Component parameter register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00F8|32|I2C0 Component version register.|
|R_SP_I2C0 <br>(4 KB)<br>(Continued)|0x00_5202_00FC|32|I2C0 Component type register.|




**15.2.3.12** **SPIO** **—** **Service** **Processor** **SPI0** **Address** **Space** **(R_SP_SPI0)**


Table 15-43 defines the registers for the 4-KByte R_SP_SPI0 address space shown in Table 15-36 above.


**Table** **15-43** **Description** **of** **SPIO** **SPI** **Port** **0** **Address** **Space**










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1000|32|SPI0 control register 0. Controls size, polarity, format, and <br>phase of the transfer.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1004|32|SPI0 control register 1. Number of data frames. Only visi- <br>ble in SPI master mode.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1008|32|SPI0 enable register. Bit 0 controls enable/disable.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_100C|32|SPI0 Microwire control register.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1010|32|SPI0 slave enable register. Only visible in SPI master <br>mode.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1014|32|SPI0 baud rate register. Provides clock divider ratio. Only <br>visible in SPI master mode.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1018|32|SPI0 transmit FIFO threshold register. Lower 8 bits valid.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_101C|32|SPI0 receive FIFO threshold register. Lower 8 bits valid.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1020|32|SPI0 transmit FIFO level register. Lower 9 bits valid.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1024|32|SPI0 receive FIFO level register. Lower 9 bits valid.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1028|32|SPI0 status register.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_102C|32|SPI0 interrupt mask register. Lower 6 bits valid.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1030|32|SPI0 interrupt status register. Lower 6 bits valid.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1034|32|SPI0 raw interrupt status register. Lower 6 bits valid.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1038|32|SPI0 transmit FIFO overflow interrupt clear register. Bit 0 <br>clears overflow interrupt.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_103C|32|SPI0 receive FIFO overflow interrupt clear register. Bit 0 <br>clears overflow interrupt.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1040|32|SPI0 receive FIFO underflow interrupt clear register. Bit 0 <br>clears underflow interrupt.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1044|32|SPI0 multi-master interrupt clear register. Bit 0 clears <br>interrupt.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1048|32|SPI0 interrupt clear register. Bit 0 clears interrupt.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1058|32|SPI0 identification register.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_105C|32|SPI0 version ID register.|
|R_SP_SPI0 <br>(4 KB)|0x00_5202_1060<br>........<br>0x00_5202_10EC|32|SPI0 data registers. This block contains thirty-six 32-bit <br>data registers, DR0 - DR35.|




**15.2.3.13** **SPIO** **—** **Service** **Processor** **UART0** **Address** **Space** **(R_SP_UART0)**


Table 15-44 defines the registers for the 4-KByte R_SP_UART0 address space shown in Table 15-36 above.


**Table** **15-44** **Description** **of** **SPIO** **UART0** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2000|32|UART0 receive buffer / divisor latch low / transmit holding <br>register. Functionality depends on configuration. Lower 8 <br>bits contains value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2004|32|UART0 interrupt enable / divisor latch high register. Func- <br>tionality depends on configuration. Lower 8 bits contains <br>value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2008|32|UART0 interrupt identification / FIFO control register. <br>Functionality depends on configuration. Lower 8 bits con- <br>tains value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_200C|32|Line control register. Lower 8 bits contains valid values.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2010|32|Modem control register. Lower 7 bits contains valid values.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2014|32|Line status register. Lower 9 bits contains valid values.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2018|32|Modem status register. Lower 8 bits contains valid values.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_201C|32|Scratch pad register. Lower 8 bits contains valid value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2030|32|Shadow receive buffer 0 / shadow transmit holding 0 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2034|32|Shadow receive buffer 1 / shadow transmit holding 1 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2038|32|Shadow receive buffer 2 / shadow transmit holding 2 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_203C|32|Shadow receive buffer 3 / shadow transmit holding 3 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2040|32|Shadow receive buffer 4 / shadow transmit holding 4 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2044|32|Shadow receive buffer 5 / shadow transmit holding 5 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2048|32|Shadow receive buffer 6 / shadow transmit holding 6 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_204C|32|Shadow receive buffer 7 / shadow transmit holding 7 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART0 <br>(4 KB)|0x00_5202_2050|32|Shadow receive buffer 8 / shadow transmit holding 8 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2054|32|Shadow receive buffer 9 / shadow transmit holding 9 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2058|32|Shadow receive buffer 10 / shadow transmit holding 10 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_205C|32|Shadow receive buffer 11 / shadow transmit holding 11 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2060|32|Shadow receive buffer 12 / shadow transmit holding 12 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2064|32|Shadow receive buffer 13 / shadow transmit holding 13 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2068|32|Shadow receive buffer 14 / shadow transmit holding 14 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_206C|32|Shadow receive buffer 15 / shadow transmit holding 15 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2070|32|FIFO access register. Bit 0 contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2074|32|Transmit FIFO register. Bits 7:0 contain valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2078|32|Receive FIFO write register. Bits 9:0 contain valid values.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_207C|32|UART0 status register. Bits4:0 contain valid values.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2080|32|Transmit FIFO level register. Bits 6:0 contain valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2084|32|Receive FIFO level register. Bits 6:0 contain valid values.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2088|32|Software reset register. Bits 2:0 contain valid values.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_208C|32|Shadow request to send register. Bit 0 contains valid <br>value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2090|32|Shadow break control register. Bit 0 contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2094|32|Shadow DMA mode register. Bit 0 contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_2098|32|Shadow FIFO enable register. Bit 0 contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_209C|32|Shadow RCVR trigger register. Bits 1:0 contain valid <br>value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20A0|32|Shadow transmit empty trigger register. Bits 1:0 contain <br>valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20A4|32|Halt transmit register. Bit 0 contains valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20A8|32|DMA software acknowledge register. Bit 0 contains valid <br>value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20C0|32|Divisor latch fraction register. Bits 3:0 contain valid value.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20D4|32|Time-out counter reset value register. Bits 3:0 contain <br>valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20F4|32|Component parameter register. Bits 31:0 contain valid val- <br>ues.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20F8|32|UART0 component version register.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20FC|32|UART0 component type register.|




**15.2.3.14** **SPIO** **—** **Service** **Processor** **GPIO** **Address** **Space** **(R_SP_GPIO)**


Table 15-25 defines the registers for the 4-KByte R_PU_DMA_CFG address space shown in Table 15-6 above.


**Table** **15-45** **Description** **of** **DMA** **Address** **Space**






|Region Name|Address|Width|Description|
|---|---|---|---|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3000|32|Port A data register.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3004|32|Port A data direction register. Control the I/O directionality for each <br>GPIO pin on port A.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3030|32|Interrupt register. Allows each bit of port A to be configured for inter- <br>rupts.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3034|32|Interrupt mask register. Allows each bit of port A to be masked for <br>interrupts.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3038|32|Interrupt type level register. 0 = level sensitive, 1 = edge sensitive.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_303C|32|Interrupt polarity register. 0 = falling edge, 1 = rising edge.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3040|32|Interrupt status register. Status of each interrupt on port A.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3044|32|Raw interrupt status register. Status of unmasked bits.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3048|32|Debounce enable register. When set, incoming interrupt is <br>debounced to avoid spurious interrupts.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_304C|32|Port A clear interrupt register. Controls the clearing of edge type <br>interrupts from Port A.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3050|32|External port A register. Reflect signal status on external port A.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3060|32|Synchronization level register. Setting bit 0 results in all level-sensi- <br>tive interrupts being synchronized to pclk_intr.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3064|32|GPIO ID code register. User-specified ID code.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_306C|32|GPIO component version register.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3070|32|GPIO configuration register 2.|
|R_SP_GPIO <br>(4 KB)|0x00_5202_3074|32|GPIO configuration register 1.|




**15.2.3.15** **SPIO** **—** **Service** **Processor** **Watchdog** **Timer** **Address** **Space** **(R_SP_WDT)**


Table 15-46 defines the registers for the 4-KByte R_SP_WDT address space shown in Table 15-36 above.


**Table** **15-46** **Description** **of** **WDT** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_WDT <br>(4 KB)|0x00_5202_4000|32|Watchdog timer control register.|
|R_SP_WDT <br>(4 KB)|0x00_5202_4004|32|Watchdog timer time-out range register.|
|R_SP_WDT <br>(4 KB)|0x00_5202_4008|32|Watchdog timer current counter value register.|
|R_SP_WDT <br>(4 KB)|0x00_5202_400C|32|Watchdog timer counter restart register. Lower 8 bits.|
|R_SP_WDT <br>(4 KB)|0x00_5202_4010|32|Watchdog timer interrupt status register. Bit 0 contains <br>valid value.|
|R_SP_WDT <br>(4 KB)|0x00_5202_4014|32|Watchdog timer interrupt clear register. Bit 0 contains valid <br>value.|
|R_SP_WDT <br>(4 KB)|0x00_5202_40E4|32|Watchdog timer component parameters register 5.|
|R_SP_WDT <br>(4 KB)|0x00_5202_40E8|32|Watchdog timer component parameters register 4.|
|R_SP_WDT <br>(4 KB)|0x00_5202_40EC|32|Watchdog timer component parameters register 3.|
|R_SP_WDT <br>(4 KB)|0x00_5202_40F0|32|Watchdog timer component parameters register 2.|
|R_SP_WDT <br>(4 KB)|0x00_5202_40F4|32|Watchdog timer component parameters register 1.|
|R_SP_WDT <br>(4 KB)|0x00_5202_40F8|32|Watchdog timer component version register.|
|R_SP_WDT <br>(4 KB)|0x00_5202_40FC|32|Watchdog timer component type register.|




**15.2.3.16** **SPIO** **—** **Service** **Processor** **Timer** **Address** **Space** **(R_SP_TIMER)**


Table 15-47 defines the registers for the 4-KByte R_SP_TIMER address space shown in Table 15-36 above.


**Table** **15-47** **Description** **of** **TIMER** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5000|32|Timer 1 load count register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5004|32|Timer 1 current value register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5008|32|Timer 1 control register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_500C|32|Timer 1 end-of-interrupt register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5010|32|Timer 1 interrupt status register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5014|32|Timer 2 load count register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5018|32|Timer 2 current value register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_501C|32|Timer 2 control register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5020|32|Timer 2 end-of-interrupt register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5024|32|Timer 2 interrupt status register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5028|32|Timer 3 load count register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_502C|32|Timer 3 current value register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5030|32|Timer 3 control register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5033|32|Timer 3 end-of-interrupt register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5038|32|Timer 3 interrupt status register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_503C|32|Timer 4 load count register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5040|32|Timer 4 current value register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5044|32|Timer 4 control register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5048|32|Timer 4 end-of-interrupt register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_504C|32|Timer 4 interrupt status register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5050|32|Timer 5 load count register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5054|32|Timer 5 current value register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5058|32|Timer 5 control register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_505C|32|Timer 5 end-of-interrupt register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5060|32|Timer 5 interrupt status register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5064|32|Timer 6 load count register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5068|32|Timer 6 current value register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_506C|32|Timer 6 control register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5070|32|Timer 6 end-of-interrupt register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5074|32|Timer 6 interrupt status register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5078|32|Timer 7 load count register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_507C|32|Timer 7 current value register.|
|R_SP_TIMER <br>(4 KB)|0x00_5202_5080|32|Timer 7 control register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_5084|32|Timer 7 end-of-interrupt register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_5088|32|Timer 7 interrupt status register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_508C|32|Timer 8 load count register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_5090|32|Timer 8 current value register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_5094|32|Timer 8 control register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_5098|32|Timer 8 end-of-interrupt register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_509C|32|Timer 8 interrupt status register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50A0|32|Timers interrupt status register. Status of all timers. Bits <br>7:0 contain valid values for timers 1 - 8.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50A4|32|Timers end-of-interrupt register. Clears all timers. Bits 7:0 <br>contain valid values for timers 1 - 8.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50A8|32|Timers raw interrupt status register. Status of unmasked <br>interrupts. Bits 7:0 contain valid values.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50AC|32|Timers component register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50B0|32|Timer 1 load count 2 register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50B4|32|Timer 2 load count 2 register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50B8|32|Timer 3 load count 2 register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50B9|32|Timer 4 load count 2 register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50C0|32|Timer 5 load count 2 register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50C4|32|Timer 6 load count 2 register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50C8|32|Timer 7 load count 2 register.|
|R_SP_TIMER <br>(4 KB)<br>(Continued)|0x00_5202_50CC|32|Timer 8 load count 2 register.|




**15.2.3.17** **SPIO** **—** **Service** **Processor** **EFUSE** **Address** **Space** **(R_SP_EFUSE)**


Table 15-48 defines the registers for the 4-KByte R_SP_EFUSE address space shown in Table 15-36 above. The entries and
associated address ranges have been grouped based on their functionality.


**Table** **15-48** **Description** **of** **EFUSE** **Address** **Space**
















|Region Name|Address Range|Start<br>Bit|Stop<br>Bit|Width|Description|
|---|---|---|---|---|---|
|R_SP_EFUSE <br>(8 KB)|0x00_5202_6000 - <br>0x00_5202_600C|0|127|128|Reserved,|
|R_SP_EFUSE <br>(8 KB)|0x00_5202_6010 - <br>0x00_5202_6030|128|415|288|Shire cache status. These fuses will indicate whether there <br>are any unrepairable defects in each half of cache memory <br>on a per bank basis in each shire. Each half of each bank <br>of each Minion Shire is 4 bits. The 288 fuse bits are <br>divided as follows:<br> <br>34 Minion Shires * 4-banks * 2-halves: 272 bits (128:399) <br>1 Maxion: 8 bits (400:407)<br>Silicon revision major: 4 bits (408:411)<br>SIlicon revision minor: 4 bits (412:415) <br>For each bit:<br>0: No Defects or Repairable bank <br>1: Defective Bank|
|R_SP_EFUSE <br>(8 KB)|0x00_5202_6034 - <br>0x00_5202_6044|416|575|160|Neighborhood status. 1-bit per neighborhood to indicate <br>whether each neighborhood is functional or defective. The <br>fuse bits are divided as follows:<br> <br>34 Minion Shires x4 = 136 Neighborhood bits: (416:551)<br>1 Maxion x4 = 4 Neighborhood bits: (552:555) <br>Graphic status -- 1 bit. bits: (556)<br>Machine Learning -- 1 bit. bits: (557) <br>Reserved — 2 bits: (558:559)<br>Shire Master ID: 8 bits: (560 - 567)<br>SKU_ID: 8 bits: (568 - 575)<br> <br>0: Functional; 1: Defective|
|R_SP_EFUSE <br>(8 KB)|0x00_5202_6048 - <br>0x00_5202_605C|576|735|160|Shire Speed -- Encoded 4-bit speed for each Shire (34 <br>Minion Shires + Maxion) bits: (576:715)<br>MX — 4 bits: (716:719)<br>Maxion Vmin at 3 different frequencies. bits: (720:735)|
|R_SP_EFUSE <br>(8 KB)|0x00_5202_6060 - <br>0x00_5202_6090|736|1151|416|Shire Vmin -- Encoded Vmin for 3 potential operating fre- <br>quencies 3 frequenices: F1, F2, F3 bits: (736:1143) <br>Reserved bits: (1133 - 1151)|
|R_SP_EFUSE <br>(8 KB)|0x00_5202_6094 - <br>0x00_5202_6098|1152|1215|64|ECID -- Electronic Chip ID (64 bits), which encodes <br>TSMC Lot ID: 36 bits:(1152:1187)<br>Wafer ID: 5 bits: (1188:1192)<br>X coordinate: 8 bits: (1193:1200)<br>Y coordinate: 8 bits: (1201:1208)<br>Reserved: 7 bits: (1209 - 1215)|


























|Region Name|Address Range|Start<br>Bit|Stop<br>Bit|Width|Description|
|---|---|---|---|---|---|
|R_SP_EFUSE<br>(Continued)|0x00_5202_609C|1216|1247|32|Bump type: 5 bits: 1216:1220<br>Package type: 5 bits: 1221:1225<br>Substrate vendor: 5 bits: 1226:1230 <br>Assembly vendor:5 bits: 1231:1235<br>Thermal calib.:(bit 1236) = 1: Calibrated; 0:Un-Cal. <br>Voltage calib. (bit 1237) = 1:Calibrated; 0:Un-Cal. <br>CP Fused Bit: (bit 1238) ==> 1: Fuses Prog. at CP <br>FT Fused Bit: (bit 1239) ==> 1: Fuses Prog. at FT <br>Reserved: 8 bits: (1240:1247)|
|R_SP_EFUSE<br>(Continued)|0x00_5202_60A0|1248|1279|32|Assembly date-code: 20 bits: 1248:1267<br>Frequency bin -- 5 bits: 1268:1272<br>Power bin -- 5 bits: 1273:1277<br>Reserved: 2 bits: 1278:1279|
|R_SP_EFUSE<br>(Continued)|0x00_5202_60A4|1280|1311|32|CP test program rev. (ex: A0, A1, B0…): 8 bits: 1280:1287 <br>FT test program rev. (ex: A0, A1, B0…) 8 bits: 1288:1295 <br>CP HW bin (ex: 1, 2, 3…) 4 bits:1296:1299<br>FT HW bin (ex: 1, 2, 3….) 4bits: 1300:1303<br>Reserved: 8 bits 1304:1311|
|R_SP_EFUSE<br>(Continued)|0x00_5202_60A8 - <br>0x00_5202_60C4|1312|1567|256|Voltage Monitor Calibration Values<br>Size needed: 8 VM, 2 sets of 16 bits for each VM = 256 <br>bits: 1312:1567|
|R_SP_EFUSE<br>(Continued)|0x00_5202_60C8 - <br>0x00_5202_6150|1568|2687|1120|Thermal Sensor Calibration Values<br>Size needed: 35 Thermal sensors, 2 sets of 16 bits for <br>each sensor = 1120 bits: 1568:2687|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6154 - <br>0x00_5202_6158|2688|2751|64|Voltage Monitors: 64 bits (fuses to store T0 process info) <br>(bits 2688:2751)|
|R_SP_EFUSE<br>(Continued)|0x00_5202_615C - <br>0x00_5202_61D0|2752|3583|832|Voltage ID. There is a 24-bit ID value for each Minion <br>Shire. The first 24 bits are for Minion Shire 0, the next 24 <br>bits are for Minion Shire 1, and so on. The last sixteen bits <br>are unused. Each 24-bit field sets the optimal voltage(s) <br>for a given Minion to meet power and frequency require- <br>ments.<br> <br>24 bits per Minion x 34 Minions = 816 bits (2752:3567)<br>Reserved 16-bits: (3568:3583)|
|R_SP_EFUSE<br>(Continued)|0x00_5202_61D4 - <br>0x00_5202_6200|3584|3967|384|Unused bits.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_61D4 - <br>0x00_5202_6200|3968|4991|1024|PCIE / NOC config fuses -- 1024 bits. Reserved for Firm- <br>ware Workaround of Boot ROM.<br> <br>Space is divided into sixteen 64-bit registers. For each reg- <br>ister, the lower 32 bits contains the white list attributes, and <br>the upper 32 bits contains the white list offset.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6204 - <br>0x00_5202_6210|4992|5119|128|Unused bits.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6214|5120|5151|32|Special customer bits. Lower 8 bits contain value. Upper <br>24 bits are unused.|
























|Region Name|Address Range|Start<br>Bit|Stop<br>Bit|Width|Description|
|---|---|---|---|---|---|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6218|5152|5183|32|Chicken bits. Bits 0 - 3 and 6 - 11 are chicken bits. All other <br>bits are unused.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_621C|5184|5215|32|Miscellaneous configuration bits.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6220|5216|5247|32|UART configuration override bits.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6224|5248|5279|32|SPI configuration override bit when PLL’s are set to 100%.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6228|5280|5311|32|SPI configuration override bit when PLL’s are set to 75%.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_622C|5312|5343|32|SPI configuration override bit when PLL’s are set to 50%.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6230|5344|5375|32|SPI configuration override bit when PLL’s are set to OFF.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6234 - <br>0x00_5202_6240|5376|5503|128|SPI Flash configuration override bits.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6244 - <br>0x00_5202_6280|5504|6015|512|PLL configuration registers override bits. Divided into six- <br>teen 32-bit override values. Each 32-bit value contains a <br>16-bit override value, a 6-bit register index, and individual <br>bits for the type of PLL and if the PLL is set to 100%, 75%, <br>50%, or OFF.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6284 - <br>0x00_5202_62A0|6016|6271|256|Vault IP firmware.<br>VaultIP firmware check start timeout: bits (6016:6047) <br>VaultIP firmware accepted timeout: bits (6048:6079) <br>VaultIP Read Output Token Timeout 1: (System Informa- <br>tion): bits (6080:6111)<br>VaultIP Read Output Token Timeout 2: (FIPS Self-Test): <br>bits (6112:6143)<br>VaultIP Read Output Token Timeout 3: (Other tokens): bits <br>(6144:6175)<br>VaultIP Read Output Token Timeout 4: bits (6176:6207) <br>VaultIP Read Output Token Timeout 5: bits (6208:6239) <br>VaultIP Clock Switch Input Token: bits (6240:6271)|
|R_SP_EFUSE<br>(Continued)|0x00_5202_62A4 - <br>0x00_5202_6320|6272|7295|1024|Critical patch. This space is divided into eight 128 bit <br>patches organized as follows:<br>Bits 0:31: Bits 39:32 of the 40-bit patch address, 3-bit <br>sequence, 12-bit mask, 6-bit mask offset, 2-bit write size, <br>and 1-bit IGN.<br>Bits 32:63: Bits 0:31 of patch address <br>Bits 64:95: Patch data bits 63:32<br>Bits 96:127: Patch data bits 31:0|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6224 - <br>0x00_5202_6380|7296|8063|768|Unused bits.|
|R_SP_EFUSE<br>(Continued)|0x00_5202_6284 - <br>0x00_5202_6388|8064|8127|64|Lock bits. 64 lock bits, one per bank. For each bit; <br>0: Bank is unlocked<br>1: Bank is locked|
|R_SP_EFUSE<br>(Continued)|0x00_5202_628C - <br>0x00_5202_6390|8128|8191|64|Unused bits.|




**15.2.3.18** **SPIO** **—** **Service** **Processor** **CRU** **Address** **Space** **(R_SP_CRU)**


The external clock is used to generate several low-frequency fixed clock for peripherals. These peripherals include:


     - 10 Mhz: used by I2C


     - 25 Mhz: used as UART clock


     - clk_ios_apb: this is the clock use for boot FSM and IO Shire APB buses


The PLLs in the I/O Shire are allocated as follows:


     - PLL0: generate a set of IOShire core clocks


     - PLL1: generate a set of fixed high-frequency device clocks


     - PLL2: generate a clock used by the NOC


     - PLL4: generate a stepping clock for Minions


Table 15-49 defines the registers for the 4-KByte R_SP_CRU address space shown in Table 15-36 above.


**Table** **15-49** **Description** **of** **SPIO** **CRU** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_CRU <br>(4 KB)|**Clock** **Manager** **Registers**|**Clock** **Manager** **Registers**|**Clock** **Manager** **Registers**|
|R_SP_CRU <br>(4 KB)|0x00_5202_8000|32|cm_pll0_ctrl. Clock manager PLL0 control. Bits 1 and 0 <br>enable the loss and lock interrupts respectively. All other <br>bits are reserved.|
|R_SP_CRU <br>(4 KB)|0x00_5202_8004|32|cm_pll1_ctrl. Clock manager PLL1 control. Bits 1 and 0 <br>enable the loss and lock interrupts respectively. Bit 4 is <br>used to either bypass PLL1 (0), or use PLL1 (1) as the <br>output clock. All other bits are reserved.|
|R_SP_CRU <br>(4 KB)|0x00_5202_8008|32|cm_pll2_ctrl. Clock manager PLL2 control. Bits 1 and 0 <br>enable the loss and lock interrupts respectively. Bit 4 is <br>used to either bypass PLL2 (0), or use PLL2 (1) as the <br>output clock. All other bits are reserved.|
|R_SP_CRU <br>(4 KB)|0x00_5202_8010|32|cm_pll4_ctrl. Clock manager PLL4 control. Bits 1 and 0 <br>enable the loss and lock interrupts respectively. Bit 4 is <br>used to either bypass PLL4 (0), or use PLL4 (1) as the <br>output clock. All other bits are reserved.|
|R_SP_CRU <br>(4 KB)|0x00_5202_8020|32|cm_pll0_status. PLL0 status. Bits 1 and 0 indicate the <br>PLL0 loss and PLL0 lock status respectively. A 0 indicates <br>the loss or lock has not happened. A 1 indicates the loss <br>or lock has occurred. All other bits are reserved.|
|R_SP_CRU <br>(4 KB)|0x00_5202_8024|32|cm_pll1_status. PLL1 status. Bits 1 and 0 indicate the <br>PLL1 loss and PLL1 lock status respectively. A 0 indicates <br>the loss or lock has not happened. A 1 indicates the loss <br>or lock has occurred. All other bits are reserved.|
|R_SP_CRU <br>(4 KB)|0x00_5202_8028|32|cm_pll2_status. PLL2 status. Bits 1 and 0 indicate the <br>PLL2 loss and PLL2 lock status respectively. A 0 indicates <br>the loss or lock has not happened. A 1 indicates the loss <br>or lock has occurred. All other bits are reserved.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_CRU<br>(Continued)|0x00_5202_8030|32|cm_pll4_status. PLL4 status. Bits 1 and 0 indicate the <br>PLL4 loss and PLL4 lock status respectively. A 0 indicates <br>the loss or lock has not happened. A 1 indicates the loss <br>or lock has occurred. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8044|32|cm_ios_ctrl. Clock manager I/O Shire control. Bit 0 selects <br>the clock source. A 0 selects the external slow boot clock. <br>A 1 selects the Mission clock. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8048|32|cm_clk_500mhz. Clock manager control. Bit 0 enables the <br>500 MHz clock when 0, and disables it when 1. Bit 1 indi- <br>cates if the clock is stable (1) or not stable (0). All other <br>bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_804C|32|cm_clk_200mhz. Clock manager control. Bit 0 enables the <br>200 MHz clock when 0, and disables it when 1. Bit 1 indi- <br>cates if the clock is stable (1) or not stable (0). All other <br>bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8050|32|cm_clk_main_wrck. Clock manager main clock control. Bit <br>0 enables (0) or disables (1) the corresponding main <br>clock. Bit 1 indicates if the main clock is stable (1) or not <br>stable (0). Bit 4 selects the 10 MHz clock (0) or the 100 <br>MHz clock (1). All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8054|32|cm_clk_vault_wrck. Clock manager vault clock control. Bit <br>0 enables (0) or disables (1) the corresponding vault <br>clock. Bit 1 indicates if the vault clock is stable (1) or not <br>stable (0). Bit 4 selects the 10 MHz clock (0) or the 100 <br>MHz clock (1). All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8100|32|cm_max. Clock manager max clock control. Bit 0 and bits <br>9:4 control the max core and max uncore clock parame- <br>ters.|
|R_SP_CRU<br>(Continued)|**Reset** **Manager** **Registers**|**Reset** **Manager** **Registers**|**Reset** **Manager** **Registers**|
|R_SP_CRU<br>(Continued)|0x00_5202_8200|32|rm_memshire_cold. Bit 0 asserts cold reset to all Mem- <br>Shires when 0, and deasserts cold reset when 1. All other <br>bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8204|32|rm_memshire_warm. Bits 7:0 asserts warm reset to the <br>corresponding MemShire when 0, and deasserts the cor- <br>responding MemShire when 1. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8208|32|rm_pshire_cold. Bit 0 asserts cold reset to the PCIe Shire <br>when 0, and deasserts cold reset when 1. All other bits are <br>reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_820C|32|rm_pshire_warm. Bits 0 asserts warm reset to the PCIe <br>Shire when 0, and deasserts the PCIe Shire when 1. Bit 1 <br>asserts (0) and deasserts (1) the debug reset pin. All other <br>bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8210|32|rm_max_cold. Bit 0 asserts cold reset to the Maxion core <br>when 0, and deasserts the Maxion core reset when 1. All <br>other bits are reserved.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_CRU<br>(Continued)|0x00_5202_8214|32|rm_max_warm. Bits 0, 7:4, and 12 control the uncore <br>reset, the four Maxion core resets, and the debug reset <br>parameters respectively. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8240|32|rm_minion. Bit 0 asserts all Minion cold resets when 0, <br>and deasserts all cold resets when 1. Bit 1 asserts all Min- <br>ion warm resets when 0, and deasserts all Minion warm <br>resets when 1. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8244|32|rm_minion_warm_a. Bit 31:0 assert warm resets to Min- <br>ions 31:0 when 0, and deasserts warm resets to Minions <br>31:0 when 1.|
|R_SP_CRU<br>(Continued)|0x00_5202_8248|32|rm_minion_warm_b. Bit 1:0 assert warm resets to Minions <br>33:32 when 0, and deasserts warm resets to Minions <br>33:32 when 1. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_824C|32|rm_intr. When bit 0 is 0, a low voltage is driven onto the <br>spio_plic interrupt wire. When 1, a high voltage is driven <br>onto the spio_plic interrupt wire. All other bits are <br>reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8250|32|rm_status. This register provides status information about <br>the state of the boot process, and the state of the eFuse <br>one-time sample values.|
|R_SP_CRU<br>(Continued)|0x00_5202_8254|32|rm_status2. Bits 10:0 of this register provides status infor- <br>mation about various boot pins. Bits 21:16 provide boot <br>status error information.|
|R_SP_CRU<br>(Continued)|0x00_5202_8258|32|rm_misc. Bit 0 control the behavior of the etl2axi bridge: <br>When 0, the bridge serializes all transactions. When 1. the <br>bridge can parallel either reads or writes. but not both. All <br>other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8300|32|rm_ios_sp. When bit 0 is 0, an active-low cold reset is <br>asserted to the SP. When bit 0 is 1, the reset is deas- <br>serted. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8304|32|rm_ios_vault. When bit 0 is 0, an active-low soft reset is <br>asserted to the vault. Bit 1 deasserts (0) or asserts (1) a <br>vault abort request. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8308|32|rm_main_noc. When bit 0 is 0, an active-low reset is <br>asserted to the main NOC. When bit 0 is 1, the reset is <br>deasserted. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_830C|32|rm_debug_noc. When bit 0 is 0, an active-low reset is <br>asserted to the debug NOC. When bit 0 is 1, the reset is <br>deasserted. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8310|32|rm_ios_pll0. When bit 0 is 0, an active-low reset is <br>asserted to PLL0. When bit 0 is 1, the reset is deasserted. <br>All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8314|32|rm_ios_pll1. When bit 0 is 0, an active-low reset is <br>asserted to PLL1. When bit 0 is 1, the reset is deasserted. <br>All other bits are reserved.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_CRU<br>(Continued)|0x00_5202_8318|32|rm_ios_pll2. When bit 0 is 0, an active-low reset is <br>asserted to PLL2. When bit 0 is 1, the reset is deasserted. <br>All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_831C|32|rm_ios_pll3. When bit 0 is 0, an active-low reset is <br>asserted to PLL3. When bit 0 is 1, the reset is deasserted. <br>All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8320|32|rm_ios_pll4. When bit 0 is 0, an active-low reset is <br>asserted to PLL4. When bit 0 is 1, the reset is deasserted. <br>All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8324|32|rm_ios_periph. When bit 0 is 0, an active-low reset is <br>asserted to all I/O Shire peripherals. When bit 0 is 1, the <br>reset is deasserted. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8328|32|rm_max. When bit 0 is 0, an active-low reset is asserted to <br>the Maxion uncore. When bit 0 is 1, the reset is deas- <br>serted. When bit 1 is 0, an active-low reset is asserted to <br>the Maxion core. When bit 1 is 1, the reset is deasserted. <br>All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_832C|32|rm_sys_reset_config. Bits 6:0 set the pulse width of <br>cru_sys_reset from 1 - 128 clock cycles: A value 0x00 = 1- <br>cycle active-high reset. A value of 0x7F = 128 cycles.<br> <br>Bit 8 controls PERSTn assertion. If 0, software asserts <br>PERSTn. If 1, hardware asserts PERSTn. All other bits <br>are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8330|32|rm_sys_reset_ctrl. Writing a 1 to bit 0 generates a system <br>reset cru_sys_reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8400|32|rm_usb2_0. Bits 7:0 control resets for the various logic <br>blocks within USB0. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8404|32|rm_usb2_1. Bits 7:0 control resets for the various logic <br>blocks within USB1. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8408|32|rm_emmc. Bits 3:0 control resets for the various clock <br>domains within the eMMC. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_840C|32|rm_spio_i2c0. Bit 0 resets the I2C0 port. 0 = assert reset, <br>1 = deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8410|32|rm_spio_i2c1. Bit 0 resets the I2C1 port. 0 = assert reset, <br>1 = deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8414|32|rm_spio_dma. Bit 0 resets the DMA controller. 0 = assert <br>reset, 1 = deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8418|32|rm_spio_spi0. Bit 0 resets SPI port 0. 0 = assert reset, 1 = <br>deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_841C|32|rm_spio_spi1. Bit 0 resets SPI port 1. 0 = assert reset, 1 = <br>deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8420|32|rm_spio_gpio. Bit 0 resets the GPIO pins. 0 = assert reset, <br>1 = deassert reset. All other bits are reserved.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_CRU<br>(Continued)|0x00_5202_8424|32|rm_spio_uart0. Bit 0 resets UART port 0. 0 = assert reset, <br>1 = deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8428|32|rm_spio_uart1. Bit 0 resets UART port 1. 0 = assert reset, <br>1 = deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_842C|32|rm_spio_timers. Bits 7:0 reset timers 7:0 respectively. <br>0 = assert reset, 1 = deassert reset. All other bits are <br>reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8430|32|rm_spio_wdt. Bit 0 resets the Watchdog timer.<br>0 = assert reset, 1 = deassert reset. All other bits are <br>reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8500|32|rm_pu_wdt. Bit 0 resets the PU GPIO pins. 0 = assert <br>reset, 1 = deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8504|32|rm_pu_wdt. Bit 0 resets the PU Watchdog timer.<br>0 = assert reset, 1 = deassert reset. All other bits are <br>reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8508|32|rm_pu_timers. Bits 7:0 reset PU timers 7:0 respectively. <br>0 = assert reset, 1 = deassert reset. All other bits are <br>reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_850C|32|rm_pu_uart0. Bit 0 resets PU UART port 0. 0 = assert <br>reset, 1 = deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8510|32|rm_pu_uart1. Bit 0 resets PU UART port 1. 0 = assert <br>reset, 1 = deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8514|32|rm_pu_i2c. Bit 0 resets PU I2C port. 0 = assert reset, <br>1 = deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8518|32|rm_pu_i3c. Bit 0 resets PU I3C port. 0 = assert reset, <br>1 = deassert reset. All other bits are reserved.|
|R_SP_CRU<br>(Continued)|0x00_5202_8518|32|rm_pu_spi. Bit 0 resets PU SPI port. 0 = assert reset, <br>1 = deassert reset. All other bits are reserved.|




**15.2.3.19** **SPIO** **—** **Service** **Processor** **Miscellaneous** **Address** **Space** **(R_SP_MISC)**


The SPIO Miscellaneous Esperanto System Registers (ESRs) are a block of registers instantiated in the Service Processor and I/
O (SPIO) neighborhood that are only accessible by the Service Processor (SP). They provide miscellaneous functionality for
various peripherals in the SPIO as well as the SoC in general that require privileged access by the SP.


Table 15-50 defines the registers for the 4-KByte R_SP_MISC address space shown in Table 15-36 above.


**Table** **15-50** **Description** **of** **SPIO** **MISC** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_MISC <br>(4 KB)|0x00_5202_9000|32|VAULT_DMA_R_RELOC. Bits 7:0 are used to set the top <br>8-bits of the VaultIP-130 AXI master interface read chan- <br>nel address.|
|R_SP_MISC <br>(4 KB)|0x00_5202_9004|32|VAULT_DMA_WR_RELOC. Bits 7:0 are used to set the <br>top 8-bits of the VaultIP-130 AXI master interface write <br>channel address.|
|R_SP_MISC <br>(4 KB)|0x00_5202_9008|32|DMCTRL. This register mimics the contents of the Debug <br>Control register. For more information, refer to the DMC- <br>TRL register description in the _ET-SoC-1_ _Data_ _Book_.|
|R_SP_MISC <br>(4 KB)|0x00_5202_900C|32|AndOrTreeL2. This register mimics the contents of the <br>AndOrTreeL2 debug register. For more information, refer <br>to the AndOrTreeL2 register description in the _ET-SoC-1_ <br>_Data_ _Book_.|
|R_SP_MISC <br>(4 KB)|0x00_5202_9010|32|SECURITY_RW1S. This is a read, write '1' to set register. <br>Writing to this register results in an atomic bit-wise OR of <br>the current state of the register and the value to be written <br>to the register. Reading the register returns it's current <br>value.<br> <br>Bit 0 of this register is a SPIO ROM lock bit, which when <br>set to 1 causes reads to the SPIO ROM to return all 0s. <br>The rest of the 31 bits in this register are unused and can <br>be used for miscellaneous purposes.|
|R_SP_MISC <br>(4 KB)|0x00_5202_9014|32|SP_BYPASS_CACHE. When bit 0 is set the SP bypasses <br>the instruction cache. When bit 1 is set the SP bypasses <br>the data cache. Both bits are set by default. Other bits are <br>not used.|
|R_SP_MISC <br>(4 KB)|0x00_5202_9018|32|SP_ICACHE_ECC_INT_PEND. Bit 0 is the SP instruction <br>cache ECC error interrupt pending bit. Other bits not used.|
|R_SP_MISC <br>(4 KB)|0x00_5202_901C|32|SP_ICACHE_ECC_INT_CLEAR. Write a ‘1’ to bit 0 clears <br>the SP instruction cache ECC error interrupt. Read always <br>returns 0. Other bits are not used.|
|R_SP_MISC <br>(4 KB)|0x00_5202_9020|32|SP_ICACHE_ECC_INT_CAUSE_LO. Contains informa- <br>tion on single-bit, double-bit, address, and set/way errors. <br>Note the contents of this register are only valid when the <br>SP_ICACHE_ECC_INT_PEND interrupt pending bit is <br>set.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_MISC<br>(Continued)|0x00_5202_9024|32|SP_ICACHE_ECC_INT_CAUSE_HI. Contains informa- <br>tion on instruction cache address error and interrupt over- <br>flow errors. Contents are valid only when the <br>SP_ICACHE_ECC_INT_PEND interrupt pending bit is <br>set.|
|R_SP_MISC<br>(Continued)|0x00_5202_9028|32|MAX_RESET_BOOT_VECTOR_LO. Contains the lower <br>32 bits of 40-bit Maxion reset boot vector. Sets the location <br>Maxion cores vector to after deasserting reset.|
|R_SP_MISC<br>(Continued)|0x00_5202_902C|32|MAX_RESET_BOOT_VECTOR_HI. Contains the upper 8 <br>bits of 40-bit Maxion reset boot vector. Sets the location <br>Maxion cores vector to after deasserting reset.|
|R_SP_MISC<br>(Continued)|0x00_5202_9030|32|MAXSHIRE_L2HPF_CTRL. Bits 4:0 control the Maxion <br>Shire L2 prefetcher. Used to disable or flush hardware <br>prefetcher, clear the count after so many accesses, and <br>enable/disable next line prefetching,|
|R_SP_MISC<br>(Continued)|0x00_5202_9034|32|PU_USB20P_UST_EN. Bit 0 controls the ust_usb2_en_ip <br>pin on the USB communicator hub. If this bit is cleared to <br>0, the USB communicator hub is completely bypassed and <br>the USB PHY is connected directly to the USB controller.<br> <br>If this bit is set to 1, the USB communicator hub is not <br>bypassed and the USB controller can be accessed. All <br>other bits are unused.|
|R_SP_MISC<br>(Continued)|0x00_5202_9038|32|MAXSHIRE_DEFEATURE_PROBES. When bit 0 is set, <br>disable probing in the Maxion shire broadcast hub. This <br>effectively puts the Shire in single core mode and disables <br>cache coherence, which improves L2 access latency. All <br>other bits are unused.|




**15.2.3.20** **SPIO** **—** **Service** **Processor** **RISC-V** **Timer** **Address** **Space** **(R_SP_RVTIM)**


The RISC-V timer block in the SPIO contains two registers, _mtime_ and _mtimecmp_ . These two registers work together to determine when a RISC-V timer interrupt should be generated.


Table 15-51 defines the registers for the 4-KByte R_SP_RVTIM address space shown in Table 15-36 above.


**Table** **15-51** **Description** **of** **SPIO** **RVTIM** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_RVTIM <br>(4 KB)|0x00_5210_0000|32|_mtime_. 64-bit timer counter. This timer increments in 100 <br>ns intervals. The _mtimecmp_ register is compared to the <br>value in this register. When the two are equal, an RV timer <br>interrupt is generated.|
|R_SP_RVTIM <br>(4 KB)|0x00_5210_0008|32|_mtimecmp_. 64-bit timer counter compare. Software sets <br>the desired timer interval using this register. The value is <br>then compared to the value in the _mtime_ register. When <br>the two are equal, an RV timer interrupt is generated.|




**15.2.3.21** **SPIO** **—** **Service** **Processor** **PVT0** **Address** **Space** **(R_SP_PVT0)**


Table 15-52 defines the registers for the 64-KByte R_SP_PVT0 address space shown in Table 15-36 above.


**Table** **15-52** **Description** **of** **SPIO** **PVT0** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PVT0 <br>(64 KB)|**PVT0** **Common** **Registers**|**PVT0** **Common** **Registers**|**PVT0** **Common** **Registers**|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0000|32|PVT_COMP_ID. PVT0 controller ID and revision register. <br>Contains component ID, revision major, and revision <br>minor values.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0004|32|PVT_IP_CONFIG. PVT0 controller IP configuration regis- <br>ter. Contains number of macros and number of VM and <br>PD IP macros connected.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0008|32|PVT_ID_NUM. PVT0 customer ID revision register. For <br>PVT0, this value is 0x0000_0000|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_000C|32|PVT_TM_SCRATCH. PVT0 scratch test register. 32-bit <br>scratch register.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0010|32|PVT_REG_LOCK. PVT0 software lock register. Any write <br>to this register locks the IP macro registers. Software lock <br>can be removed by writing 0x1ACCE551.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0014|32|PVT_REG_LOCK_STATUS. PVT0 lock status register. <br>Bits 1:0 indicate the hardware and software lock status <br>respectively.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0018|32|PVT_TAM_STATUS. PVT0 test access (TAM) status reg- <br>ister. Setting bit 0 indicates the TAM has been active.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_001C|32|PVT_TAM_CLEAR. PVT0 test access (TAM) clear regis- <br>ter. Setting bit 0 clears the TAM status.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0020|32|PVT_TMR_CTRL. PVT0 timer control register. Bit 16 is <br>the timer enable. Bits 15:0 are the timer delay value.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0024|32|PVT_TMR_STATUS. PVT0 timer status register. Bit 1:0 <br>indicate the timer Done and Busy status respectively.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0028|32|PVT_TME_IRQ_CLEAR. PVT0 timer IRQ clear register. <br>Timer interrupt clear. Set while the counter is active.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_002C|32|PVT_TME_IRQ_TEST. PVT0 timer IRQ test register. IRQ <br>interrupt test. Set while the counter is active.|
|R_SP_PVT0 <br>(64 KB)|**PVT0** **Interrupt** **Registers**|**PVT0** **Interrupt** **Registers**|**PVT0** **Interrupt** **Registers**|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0040|32|PVT0 timer interrupt request enable. Bits 3:0 enable the <br>PD, VM, TS, and TMR interrupt requests respectively.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0050|32|PVT0 timer interrupt request mask. When bit 0 is set, <br>interrupt request is masked.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0054|32|PVT0 TS interrupt request mask. Set to mask TS inter- <br>rupts. Valid bits depends on the number of interrupts.|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_0058|32|PVT0 VM interrupt request mask. Set to mask VM inter- <br>rupts. Valid bits depends on the number of interrupts,|
|R_SP_PVT0 <br>(64 KB)|0x00_5400_005C|32|PVT0 PD interrupt request mask. Set to mask PD inter- <br>rupts. Valid bits depends on the number of interrupts.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PVT0<br>(Continued)|0x00_5400_0060|32|PVT0 timer interrupt status after mask. Bit 0 indicates <br>timer IRQ status after the mask has been applied.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0064|32|PVT0 TS IRQ status after mask has been applied. Valid <br>bits depends on the number of interrupts,|
|R_SP_PVT0<br>(Continued)|0x00_5400_0068|32|PVT0 VM IRQ status after mask has been applied. Valid <br>bits depends on the number of interrupts,|
|R_SP_PVT0<br>(Continued)|0x00_5400_006C|32|PVT0 PD IRQ status after mask has been applied. Valid <br>bits depends on the number of interrupts,|
|R_SP_PVT0<br>(Continued)|0x00_5400_0070|32|PVT0 timer raw interrupt request before mask. Bit 0 indi- <br>cates raw IRQ status before the mask has been applied.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0074|32|PVT0 TS raw IRQ status before mask has been applied. <br>Valid bits depends on the number of interrupts.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0078|32|PVT0 VM raw IRQ status before mask has been applied. <br>Valid bits depends on the number of interrupts.|
|R_SP_PVT0<br>(Continued)|0x00_5400_007C|32|PVT0 PD raw IRQ status before mask has been applied. <br>Valid bits depends on the number of interrupts.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Temperature** **Sensor** **(TS)** **0 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **0 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **0 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0080|32|TS_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0084|32|TS_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0088|32|TS_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_008C|32|TS_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0090|32|TS_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0094|32|TS_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00A0|32|TS_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00A4|32|TS_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00A8|32|TS_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Temperature** **Sensor** **(TS)** **1 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **1 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **1 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_00C0|32|TS_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00C4|32|TS_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00C8|32|TS_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00CC|32|TS_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00D0|32|TS_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00D4|32|TS_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00E0|32|TS_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00E4|32|TS_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00E8|32|TS_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Temperature** **Sensor** **(TS)** **2 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **2 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **2 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0100|32|TS_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0104|32|TS_SDIF_DISABLE. SDIF disable register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PVT0<br>(Continued)|0x00_5400_0108|32|TS_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_010C|32|TS_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0110|32|TS_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0114|32|TS_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0120|32|TS_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0124|32|TS_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0128|32|TS_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Temperature** **Sensor** **(TS)** **3 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **3 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **3 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0140|32|TS_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0144|32|TS_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0148|32|TS_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_014C|32|TS_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0150|32|TS_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0154|32|TS_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0060|32|TS_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0164|32|TS_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0168|32|TS_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Temperature** **Sensor** **(TS)** **4 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **4 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **4 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0180|32|TS_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0184|32|TS_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0188|32|TS_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_018C|32|TS_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0190|32|TS_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0194|32|TS_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00A0|32|TS_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_01A4|32|TS_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_01A8|32|TS_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Temperature** **Sensor** **(TS)** **5 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **5 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **5 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_01C0|32|TS_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_01C4|32|TS_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_01C8|32|TS_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_01CC|32|TS_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_01D0|32|TS_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_01D4|32|TS_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_00E0|32|TS_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_01E4|32|TS_SMPL_CLR. SMPL clear register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PVT0<br>(Continued)|0x00_5400_01E8|32|TS_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Temperature** **Sensor** **(TS)** **6 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **6 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **6 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0200|32|TS_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0204|32|TS_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0208|32|TS_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_020C|32|TS_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0210|32|TS_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0214|32|TS_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0220|32|TS_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0224|32|TS_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0228|32|TS_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Temperature** **Sensor** **(TS)** **7 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **7 **|**PVT0** **—** **Temperature** **Sensor** **(TS)** **7 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0240|32|TS_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0244|32|TS_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0248|32|TS_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_024C|32|TS_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0250|32|TS_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0254|32|TS_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0260|32|TS_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0264|32|TS_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0268|32|TS_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Process** **Detector** **(PD)** **0 **|**PVT0** **—** **Process** **Detector** **(PD)** **0 **|**PVT0** **—** **Process** **Detector** **(PD)** **0 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0280|32|PD_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0284|32|PD_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0288|32|PD_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_028C|32|PD_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0290|32|PD_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0294|32|PD_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_02A0|32|PD_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_02A4|32|PD_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_02A8|32|PD_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Process** **Detector** **(PD)** **1 **|**PVT0** **—** **Process** **Detector** **(PD)** **1 **|**PVT0** **—** **Process** **Detector** **(PD)** **1 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_02C0|32|PD_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_02C4|32|PD_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_02C8|32|PD_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_02CC|32|PD_SDIF. SDIF register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PVT0<br>(Continued)|0x00_5400_02D0|32|PD_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_02D4|32|PD_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_02E0|32|PD_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_02E4|32|PD_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_02E8|32|PD_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Process** **Detector** **(PD)** **2 **|**PVT0** **—** **Process** **Detector** **(PD)** **2 **|**PVT0** **—** **Process** **Detector** **(PD)** **2 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0300|32|PD_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0304|32|PD_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0308|32|PD_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_030C|32|PD_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0310|32|PD_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0314|32|PD_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0320|32|PD_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0324|32|PD_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0328|32|PD_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Process** **Detector** **(PD)** **3 **|**PVT0** **—** **Process** **Detector** **(PD)** **3 **|**PVT0** **—** **Process** **Detector** **(PD)** **3 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0340|32|PD_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0344|32|PD_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0348|32|PD_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_034C|32|PD_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0350|32|PD_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0354|32|PD_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0360|32|PD_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0364|32|PD_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0368|32|PD_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Process** **Detector** **(PD)** **4 **|**PVT0** **—** **Process** **Detector** **(PD)** **4 **|**PVT0** **—** **Process** **Detector** **(PD)** **4 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0380|32|PD_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0384|32|PD_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0388|32|PD_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_038C|32|PD_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0390|32|PD_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0394|32|PD_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_03A0|32|PD_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_03A4|32|PD_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_03A8|32|PD_SMPL_CNT. SMPL count register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Process** **Detector** **(PD)** **5 **|**PVT0** **—** **Process** **Detector** **(PD)** **5 **|**PVT0** **—** **Process** **Detector** **(PD)** **5 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_03C0|32|PD_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_03C4|32|PD_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_03C8|32|PD_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_03CC|32|PD_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_03D0|32|PD_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_03D4|32|PD_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_03E0|32|PD_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_03E4|32|PD_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_03E8|32|PD_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Process** **Detector** **(PD)** **6 **|**PVT0** **—** **Process** **Detector** **(PD)** **6 **|**PVT0** **—** **Process** **Detector** **(PD)** **6 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0400|32|PD_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0404|32|PD_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0408|32|PD_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_040C|32|PD_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0410|32|PD_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0414|32|PD_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0420|32|PD_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0424|32|PD_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0428|32|PD_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Process** **Detector** **(PD)** **7 **|**PVT0** **—** **Process** **Detector** **(PD)** **7 **|**PVT0** **—** **Process** **Detector** **(PD)** **7 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0440|32|PD_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0444|32|PD_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0448|32|PD_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_044C|32|PD_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0450|32|PD_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0454|32|PD_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0460|32|PD_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0464|32|PD_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0468|32|PD_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Voltage** **Monitor** **(VM)** **0 **|**PVT0** **—** **Voltage** **Monitor** **(VM)** **0 **|**PVT0** **—** **Voltage** **Monitor** **(VM)** **0 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0B80|32|VM_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0B84|32|VM_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0B88|32|VM_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0B8C|32|VM_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0B90|32|VM_SDIF_HALT. SDIF halt register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PVT0<br>(Continued)|0x00_5400_0B94|32|VM_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BA0|32|VM_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BA4|32|VM_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BA8|32|VM_SMPL_CNT. SMPL count register.|
|R_SP_PVT0<br>(Continued)|**PVT0** **—** **Voltage** **Monitor** **(VM)** **1 **|**PVT0** **—** **Voltage** **Monitor** **(VM)** **1 **|**PVT0** **—** **Voltage** **Monitor** **(VM)** **1 **|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BC0|32|VM_CLK_SYNTH. Clock synthesizer control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BC4|32|VM_SDIF_DISABLE. SDIF disable register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BC8|32|VM_SDIF_STATUS. SDIF status register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BCC|32|VM_SDIF. SDIF register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BD0|32|VM_SDIF_HALT. SDIF halt register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BD4|32|VM_SDIF_CTRL. SDIF control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BE0|32|VM_SMPL_CTRL. SMPL control register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BE4|32|VM_SMPL_CLR. SMPL clear register.|
|R_SP_PVT0<br>(Continued)|0x00_5400_0BE8|32|VM_SMPL_CNT. SMPL count register.|




**15.2.3.22** **SPIO** **—** **Service** **Processor** **PVT1** **Address** **Space** **(R_SP_PVT1)**


Table 15-53 defines the registers for the 64-KByte R_SP_PVT1 address space shown in Table 15-36 above.


**Table** **15-53** **Description** **of** **SPIO** **PVT1** **Address** **Space**








|Region Name|Address Range|Width|Description|
|---|---|---|---|
|R_SP_PVT1 <br>(64 KB)|**PVT1** **Common** **Registers**|**PVT1** **Common** **Registers**|**PVT1** **Common** **Registers**|
|R_SP_PVT1 <br>(64 KB)|0x00_5401_0000 - <br>0x00_5401_002C|32|The register map for this section is identical to the _PVT0_ <br>_Common_ register set described in Section 15.2.3.21 <br>above.|
|R_SP_PVT1 <br>(64 KB)|**PVT1** **Interrupt** **Registers**|**PVT1** **Interrupt** **Registers**|**PVT1** **Interrupt** **Registers**|
|R_SP_PVT1 <br>(64 KB)|0x00_5401_0040 - <br>0x00_5401_007C|32|The register map for this section is identical to the _PVT0_ <br>_Interrupt_ register set described in Section 15.2.3.21 <br>above.|
|R_SP_PVT1 <br>(64 KB)|**PVT1** **—** **Temperature** **Sensor** **(TS)** **0 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **0 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **0 **|
|R_SP_PVT1 <br>(64 KB)|0x00_5401_0080 - <br>0x00_5401_00A8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _0_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT1 <br>(64 KB)|**PVT1** **—** **Temperature** **Sensor** **(TS)** **1 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **1 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **1 **|
|R_SP_PVT1 <br>(64 KB)|0x00_5401_00C0 - <br>0x00_5401_00E8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _1_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT1 <br>(64 KB)|**PVT1** **—** **Temperature** **Sensor** **(TS)** **2 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **2 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **2 **|
|R_SP_PVT1 <br>(64 KB)|0x00_5401_0100 - <br>0x00_5401_0128|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _2_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT1 <br>(64 KB)|**PVT1** **—** **Temperature** **Sensor** **(TS)** **3 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **3 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **3 **|
|R_SP_PVT1 <br>(64 KB)|0x00_5401_0140 - <br>0x00_5401_0168|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _3_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT1 <br>(64 KB)|**PVT1** **—** **Temperature** **Sensor** **(TS)** **4 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **4 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **4 **|
|R_SP_PVT1 <br>(64 KB)|0x00_5401_0180 - <br>0x00_5401_01A8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _4_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT1 <br>(64 KB)|**PVT1** **—** **Temperature** **Sensor** **(TS)** **5 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **5 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **5 **|
|R_SP_PVT1 <br>(64 KB)|0x00_5401_01C0 - <br>0x00_5401_01E8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _5_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT1 <br>(64 KB)|**PVT1** **—** **Temperature** **Sensor** **(TS)** **6 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **6 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **6 **|
|R_SP_PVT1 <br>(64 KB)|0x00_5401_0200 - <br>0x00_5401_0228|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _6_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT1 <br>(64 KB)|**PVT1** **—** **Temperature** **Sensor** **(TS)** **7 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **7 **|**PVT1** **—** **Temperature** **Sensor** **(TS)** **7 **|
|R_SP_PVT1 <br>(64 KB)|0x00_5401_0240 - <br>0x00_5401_0268|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _7_ register set described in <br>Section 15.2.3.21 above.|












|Region Name|Address Range|Width|Description|
|---|---|---|---|
|R_SP_PVT1<br>(Continued)|**PVT1** **—** **Process** **Detector** **(PD)** **0 **|**PVT1** **—** **Process** **Detector** **(PD)** **0 **|**PVT1** **—** **Process** **Detector** **(PD)** **0 **|
|R_SP_PVT1<br>(Continued)|0x00_5401_0280 - <br>0x00_5401_02A8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _0_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT1<br>(Continued)|**PVT1** **—** **Process** **Detector** **(PD)** **1 **|**PVT1** **—** **Process** **Detector** **(PD)** **1 **|**PVT1** **—** **Process** **Detector** **(PD)** **1 **|
|R_SP_PVT1<br>(Continued)|0x00_5401_02C0 - <br>0x00_5401_02E8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _1_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT1<br>(Continued)|**PVT1** **—** **Process** **Detector** **(PD)** **2 **|**PVT1** **—** **Process** **Detector** **(PD)** **2 **|**PVT1** **—** **Process** **Detector** **(PD)** **2 **|
|R_SP_PVT1<br>(Continued)|0x00_5401_0300 - <br>0x00_5401_0328|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _2_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT1<br>(Continued)|**PVT1** **—** **Process** **Detector** **(PD)** **3 **|**PVT1** **—** **Process** **Detector** **(PD)** **3 **|**PVT1** **—** **Process** **Detector** **(PD)** **3 **|
|R_SP_PVT1<br>(Continued)|0x00_5401_0340 - <br>0x00_5401_0368|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _3_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT1<br>(Continued)|**PVT1** **—** **Process** **Detector** **(PD)** **4 **|**PVT1** **—** **Process** **Detector** **(PD)** **4 **|**PVT1** **—** **Process** **Detector** **(PD)** **4 **|
|R_SP_PVT1<br>(Continued)|0x00_5401_0380 - <br>0x00_5401_03A8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _4_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT1<br>(Continued)|**PVT1** **—** **Process** **Detector** **(PD)** **5 **|**PVT1** **—** **Process** **Detector** **(PD)** **5 **|**PVT1** **—** **Process** **Detector** **(PD)** **5 **|
|R_SP_PVT1<br>(Continued)|0x00_5401_03C0 - <br>0x00_5401_03E8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _5_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT1<br>(Continued)|**PVT1** **—** **Process** **Detector** **(PD)** **6 **|**PVT1** **—** **Process** **Detector** **(PD)** **6 **|**PVT1** **—** **Process** **Detector** **(PD)** **6 **|
|R_SP_PVT1<br>(Continued)|0x00_5401_0400 - <br>0x00_5401_0428|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _6_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT1<br>(Continued)|**PVT1** **—** **Process** **Detector** **(PD)** **7 **|**PVT1** **—** **Process** **Detector** **(PD)** **7 **|**PVT1** **—** **Process** **Detector** **(PD)** **7 **|
|R_SP_PVT1<br>(Continued)|0x00_5401_0440 - <br>0x00_5401_0468|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _7_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT1<br>(Continued)|**PVT1** **—** **Voltage** **Monitor** **(VM)** **0 **|**PVT1** **—** **Voltage** **Monitor** **(VM)** **0 **|**PVT1** **—** **Voltage** **Monitor** **(VM)** **0 **|
|R_SP_PVT1<br>(Continued)|0x00_5401_0B80 - <br>0x00_5401_0BA8|32|The register map for this section is identical to the _PVT0_ <br>_Voltage_ _Monitor_ _(VM)_ _0_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT1<br>(Continued)|**PVT1** **—** **Voltage** **Monitor** **(VM)** **1 **|**PVT1** **—** **Voltage** **Monitor** **(VM)** **1 **|**PVT1** **—** **Voltage** **Monitor** **(VM)** **1 **|
|R_SP_PVT1<br>(Continued)|0x00_5401_0BC0 - <br>0x00_5401_0BE8|32|The register map for this section is identical to the _PVT0_ <br>_Voltage_ _Monitor_ _(VM)_ _1_ register set described in Section <br>15.2.3.21 above.|




**15.2.3.23** **SPIO** **—** **Service** **Processor** **PVT2** **Address** **Space** **(R_SP_PVT2)**


Table 15-54 defines the registers for the 64-KByte R_SP_PVT2 address space shown in Table 15-36 above.


**Table** **15-54** **Description** **of** **SPIO** **PVT2** **Address** **Space**








|Region Name|Address Range|Width|Description|
|---|---|---|---|
|R_SP_PVT2 <br>(64 KB)|**PVT2** **Common** **Registers**|**PVT2** **Common** **Registers**|**PVT2** **Common** **Registers**|
|R_SP_PVT2 <br>(64 KB)|0x00_5402_0000 - <br>0x00_5402_002C|32|The register map for this section is identical to the _PVT0_ <br>_Common_ register set described in Section 15.2.3.21 <br>above.|
|R_SP_PVT2 <br>(64 KB)|**PVT2** **Interrupt** **Registers**|**PVT2** **Interrupt** **Registers**|**PVT2** **Interrupt** **Registers**|
|R_SP_PVT2 <br>(64 KB)|0x00_5402_0040 - <br>0x00_5402_007C|32|The register map for this section is identical to the _PVT0_ <br>_Interrupt_ register set described in Section 15.2.3.21 <br>above.|
|R_SP_PVT2 <br>(64 KB)|**PVT2** **—** **Temperature** **Sensor** **(TS)** **0 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **0 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **0 **|
|R_SP_PVT2 <br>(64 KB)|0x00_5402_0080 - <br>0x00_5402_00A8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _0_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT2 <br>(64 KB)|**PVT2** **—** **Temperature** **Sensor** **(TS)** **1 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **1 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **1 **|
|R_SP_PVT2 <br>(64 KB)|0x00_5402_00C0 - <br>0x00_5402_00E8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _1_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT2 <br>(64 KB)|**PVT2** **—** **Temperature** **Sensor** **(TS)** **2 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **2 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **2 **|
|R_SP_PVT2 <br>(64 KB)|0x00_5402_0100 - <br>0x00_5402_0128|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _2_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT2 <br>(64 KB)|**PVT2** **—** **Temperature** **Sensor** **(TS)** **3 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **3 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **3 **|
|R_SP_PVT2 <br>(64 KB)|0x00_5402_0140 - <br>0x00_5402_0168|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _3_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT2 <br>(64 KB)|**PVT2** **—** **Temperature** **Sensor** **(TS)** **4 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **4 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **4 **|
|R_SP_PVT2 <br>(64 KB)|0x00_5402_0180 - <br>0x00_5402_01A8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _4_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT2 <br>(64 KB)|**PVT2** **—** **Temperature** **Sensor** **(TS)** **5 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **5 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **5 **|
|R_SP_PVT2 <br>(64 KB)|0x00_5402_01C0 - <br>0x00_5402_01E8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _5_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT2 <br>(64 KB)|**PVT2** **—** **Temperature** **Sensor** **(TS)** **6 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **6 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **6 **|
|R_SP_PVT2 <br>(64 KB)|0x00_5402_0200 - <br>0x00_5402_0228|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _6_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT2 <br>(64 KB)|**PVT2** **—** **Temperature** **Sensor** **(TS)** **7 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **7 **|**PVT2** **—** **Temperature** **Sensor** **(TS)** **7 **|
|R_SP_PVT2 <br>(64 KB)|0x00_5402_0240 - <br>0x00_5402_0268|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _7_ register set described in <br>Section 15.2.3.21 above.|












|Region Name|Address Range|Width|Description|
|---|---|---|---|
|R_SP_PVT2<br>(Continued)|**PVT2** **—** **Process** **Detector** **(PD)** **0 **|**PVT2** **—** **Process** **Detector** **(PD)** **0 **|**PVT2** **—** **Process** **Detector** **(PD)** **0 **|
|R_SP_PVT2<br>(Continued)|0x00_5402_0280 - <br>0x00_5402_02A8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _0_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT2<br>(Continued)|**PVT2** **—** **Process** **Detector** **(PD)** **1 **|**PVT2** **—** **Process** **Detector** **(PD)** **1 **|**PVT2** **—** **Process** **Detector** **(PD)** **1 **|
|R_SP_PVT2<br>(Continued)|0x00_5402_02C0 - <br>0x00_5402_02E8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _1_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT2<br>(Continued)|**PVT2** **—** **Process** **Detector** **(PD)** **2 **|**PVT2** **—** **Process** **Detector** **(PD)** **2 **|**PVT2** **—** **Process** **Detector** **(PD)** **2 **|
|R_SP_PVT2<br>(Continued)|0x00_5402_0300 - <br>0x00_5402_0328|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _2_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT2<br>(Continued)|**PVT2** **—** **Process** **Detector** **(PD)** **3 **|**PVT2** **—** **Process** **Detector** **(PD)** **3 **|**PVT2** **—** **Process** **Detector** **(PD)** **3 **|
|R_SP_PVT2<br>(Continued)|0x00_5402_0340 - <br>0x00_5402_0368|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _3_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT2<br>(Continued)|**PVT2** **—** **Process** **Detector** **(PD)** **4 **|**PVT2** **—** **Process** **Detector** **(PD)** **4 **|**PVT2** **—** **Process** **Detector** **(PD)** **4 **|
|R_SP_PVT2<br>(Continued)|0x00_5402_0380 - <br>0x00_5402_03A8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _4_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT2<br>(Continued)|**PVT2** **—** **Process** **Detector** **(PD)** **5 **|**PVT2** **—** **Process** **Detector** **(PD)** **5 **|**PVT2** **—** **Process** **Detector** **(PD)** **5 **|
|R_SP_PVT2<br>(Continued)|0x00_5402_03C0 - <br>0x00_5402_03E8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _5_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT2<br>(Continued)|**PVT2** **—** **Process** **Detector** **(PD)** **6 **|**PVT2** **—** **Process** **Detector** **(PD)** **6 **|**PVT2** **—** **Process** **Detector** **(PD)** **6 **|
|R_SP_PVT2<br>(Continued)|0x00_5402_0400 - <br>0x00_5402_0428|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _6_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT2<br>(Continued)|**PVT2** **—** **Process** **Detector** **(PD)** **7 **|**PVT2** **—** **Process** **Detector** **(PD)** **7 **|**PVT2** **—** **Process** **Detector** **(PD)** **7 **|
|R_SP_PVT2<br>(Continued)|0x00_5402_0440 - <br>0x00_5402_0468|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _7_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT2<br>(Continued)|**PVT2** **—** **Voltage** **Monitor** **(VM)** **0 **|**PVT2** **—** **Voltage** **Monitor** **(VM)** **0 **|**PVT2** **—** **Voltage** **Monitor** **(VM)** **0 **|
|R_SP_PVT2<br>(Continued)|0x00_5402_0B80 - <br>0x00_5402_0BA8|32|The register map for this section is identical to the _PVT0_ <br>_Voltage_ _Monitor_ _(VM)_ _0_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT2<br>(Continued)|**PVT2** **—** **Voltage** **Monitor** **(VM)** **1 **|**PVT2** **—** **Voltage** **Monitor** **(VM)** **1 **|**PVT2** **—** **Voltage** **Monitor** **(VM)** **1 **|
|R_SP_PVT2<br>(Continued)|0x00_5402_0BC0 - <br>0x00_5402_0BE8|32|The register map for this section is identical to the _PVT0_ <br>_Voltage_ _Monitor_ _(VM)_ _1_ register set described in Section <br>15.2.3.21 above.|




**15.2.3.24** **SPIO** **—** **Service** **Processor** **PVT3** **Address** **Space** **(R_SP_PVT3)**


Table 15-55 defines the registers for the 64-KByte R_SP_PVT3 address space shown in Table 15-36 above.


**Table** **15-55** **Description** **of** **SPIO** **PVT3** **Address** **Space**








|Region Name|Address Range|Width|Description|
|---|---|---|---|
|R_SP_PVT3 <br>(64 KB)|**PVT3** **Common** **Registers**|**PVT3** **Common** **Registers**|**PVT3** **Common** **Registers**|
|R_SP_PVT3 <br>(64 KB)|0x00_5403_0000 - <br>0x00_5403_002C|32|The register map for this section is identical to the _PVT0_ <br>_Common_ register set described in Section 15.2.3.21 <br>above.|
|R_SP_PVT3 <br>(64 KB)|**PVT3** **Interrupt** **Registers**|**PVT3** **Interrupt** **Registers**|**PVT3** **Interrupt** **Registers**|
|R_SP_PVT3 <br>(64 KB)|0x00_5403_0040 - <br>0x00_5403_007C|32|The register map for this section is identical to the _PVT0_ <br>_Interrupt_ register set described in Section 15.2.3.21 <br>above.|
|R_SP_PVT3 <br>(64 KB)|**PVT3** **—** **Temperature** **Sensor** **(TS)** **0 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **0 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **0 **|
|R_SP_PVT3 <br>(64 KB)|0x00_5403_0080 - <br>0x00_5403_00A8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _0_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT3 <br>(64 KB)|**PVT3** **—** **Temperature** **Sensor** **(TS)** **1 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **1 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **1 **|
|R_SP_PVT3 <br>(64 KB)|0x00_5403_00C0 - <br>0x00_5403_00E8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _1_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT3 <br>(64 KB)|**PVT3** **—** **Temperature** **Sensor** **(TS)** **2 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **2 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **2 **|
|R_SP_PVT3 <br>(64 KB)|0x00_5403_0100 - <br>0x00_5403_0128|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _2_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT3 <br>(64 KB)|**PVT3** **—** **Temperature** **Sensor** **(TS)** **3 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **3 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **3 **|
|R_SP_PVT3 <br>(64 KB)|0x00_5403_0140 - <br>0x00_5403_0168|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _3_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT3 <br>(64 KB)|**PVT3** **—** **Temperature** **Sensor** **(TS)** **4 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **4 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **4 **|
|R_SP_PVT3 <br>(64 KB)|0x00_5403_0180 - <br>0x00_5403_01A8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _4_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT3 <br>(64 KB)|**PVT3** **—** **Temperature** **Sensor** **(TS)** **5 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **5 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **5 **|
|R_SP_PVT3 <br>(64 KB)|0x00_5403_01C0 - <br>0x00_5403_01E8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _5_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT3 <br>(64 KB)|**PVT3** **—** **Temperature** **Sensor** **(TS)** **6 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **6 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **6 **|
|R_SP_PVT3 <br>(64 KB)|0x00_5403_0200 - <br>0x00_5403_0228|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _6_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT3 <br>(64 KB)|**PVT3** **—** **Temperature** **Sensor** **(TS)** **7 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **7 **|**PVT3** **—** **Temperature** **Sensor** **(TS)** **7 **|
|R_SP_PVT3 <br>(64 KB)|0x00_5403_0240 - <br>0x00_5403_0268|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _7_ register set described in <br>Section 15.2.3.21 above.|












|Region Name|Address Range|Width|Description|
|---|---|---|---|
|R_SP_PVT3<br>(Continued)|**PVT3** **—** **Process** **Detector** **(PD)** **0 **|**PVT3** **—** **Process** **Detector** **(PD)** **0 **|**PVT3** **—** **Process** **Detector** **(PD)** **0 **|
|R_SP_PVT3<br>(Continued)|0x00_5403_0280 - <br>0x00_5403_02A8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _0_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT3<br>(Continued)|**PVT3** **—** **Process** **Detector** **(PD)** **1 **|**PVT3** **—** **Process** **Detector** **(PD)** **1 **|**PVT3** **—** **Process** **Detector** **(PD)** **1 **|
|R_SP_PVT3<br>(Continued)|0x00_5403_02C0 - <br>0x00_5403_02E8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _1_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT3<br>(Continued)|**PVT3** **—** **Process** **Detector** **(PD)** **2 **|**PVT3** **—** **Process** **Detector** **(PD)** **2 **|**PVT3** **—** **Process** **Detector** **(PD)** **2 **|
|R_SP_PVT3<br>(Continued)|0x00_5403_0300 - <br>0x00_5403_0328|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _2_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT3<br>(Continued)|**PVT3** **—** **Process** **Detector** **(PD)** **3 **|**PVT3** **—** **Process** **Detector** **(PD)** **3 **|**PVT3** **—** **Process** **Detector** **(PD)** **3 **|
|R_SP_PVT3<br>(Continued)|0x00_5403_0340 - <br>0x00_5403_0368|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _3_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT3<br>(Continued)|**PVT3** **—** **Process** **Detector** **(PD)** **4 **|**PVT3** **—** **Process** **Detector** **(PD)** **4 **|**PVT3** **—** **Process** **Detector** **(PD)** **4 **|
|R_SP_PVT3<br>(Continued)|0x00_5403_0380 - <br>0x00_5403_03A8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _4_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT3<br>(Continued)|**PVT3** **—** **Process** **Detector** **(PD)** **5 **|**PVT3** **—** **Process** **Detector** **(PD)** **5 **|**PVT3** **—** **Process** **Detector** **(PD)** **5 **|
|R_SP_PVT3<br>(Continued)|0x00_5403_03C0 - <br>0x00_5403_03E8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _5_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT3<br>(Continued)|**PVT3** **—** **Process** **Detector** **(PD)** **6 **|**PVT3** **—** **Process** **Detector** **(PD)** **6 **|**PVT3** **—** **Process** **Detector** **(PD)** **6 **|
|R_SP_PVT3<br>(Continued)|0x00_5403_0400 - <br>0x00_5403_0428|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _6_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT3<br>(Continued)|**PVT3** **—** **Process** **Detector** **(PD)** **7 **|**PVT3** **—** **Process** **Detector** **(PD)** **7 **|**PVT3** **—** **Process** **Detector** **(PD)** **7 **|
|R_SP_PVT3<br>(Continued)|0x00_5403_0440 - <br>0x00_5403_0468|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _7_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT3<br>(Continued)|**PVT3** **—** **Voltage** **Monitor** **(VM)** **0 **|**PVT3** **—** **Voltage** **Monitor** **(VM)** **0 **|**PVT3** **—** **Voltage** **Monitor** **(VM)** **0 **|
|R_SP_PVT3<br>(Continued)|0x00_5403_0B80 - <br>0x00_5403_0BA8|32|The register map for this section is identical to the _PVT0_ <br>_Voltage_ _Monitor_ _(VM)_ _0_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT3<br>(Continued)|**PVT3** **—** **Voltage** **Monitor** **(VM)** **1 **|**PVT3** **—** **Voltage** **Monitor** **(VM)** **1 **|**PVT3** **—** **Voltage** **Monitor** **(VM)** **1 **|
|R_SP_PVT3<br>(Continued)|0x00_5403_0BC0 - <br>0x00_5403_0BE8|32|The register map for this section is identical to the _PVT0_ <br>_Voltage_ _Monitor_ _(VM)_ _1_ register set described in Section <br>15.2.3.21 above.|




**15.2.3.25** **SPIO** **—** **Service** **Processor** **PVT3** **Address** **Space** **(R_SP_PVT4)**


Table 15-56 defines the registers for the 64-KByte R_SP_PVT4 address space shown in Table 15-36 above.


**Table** **15-56** **Description** **of** **SPIO** **PVT4** **Address** **Space**








|Region Name|Address Range|Width|Description|
|---|---|---|---|
|R_SP_PVT4 <br>(64 KB)|**PVT4** **Common** **Registers**|**PVT4** **Common** **Registers**|**PVT4** **Common** **Registers**|
|R_SP_PVT4 <br>(64 KB)|0x00_5404_0000 - <br>0x00_5404_002C|32|The register map for this section is identical to the _PVT0_ <br>_Common_ register set described in Section 15.2.3.21 <br>above.|
|R_SP_PVT4 <br>(64 KB)|**PVT4** **Interrupt** **Registers**|**PVT4** **Interrupt** **Registers**|**PVT4** **Interrupt** **Registers**|
|R_SP_PVT4 <br>(64 KB)|0x00_5404_0040 - <br>0x00_5404_007C|32|The register map for this section is identical to the _PVT0_ <br>_Interrupt_ register set described in Section 15.2.3.21 <br>above.|
|R_SP_PVT4 <br>(64 KB)|**PVT4** **—** **Temperature** **Sensor** **(TS)** **0 **|**PVT4** **—** **Temperature** **Sensor** **(TS)** **0 **|**PVT4** **—** **Temperature** **Sensor** **(TS)** **0 **|
|R_SP_PVT4 <br>(64 KB)|0x00_5404_0080 - <br>0x00_5404_00A8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _0_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT4 <br>(64 KB)|**PVT4** **—** **Temperature** **Sensor** **(TS)** **1 **|**PVT4** **—** **Temperature** **Sensor** **(TS)** **1 **|**PVT4** **—** **Temperature** **Sensor** **(TS)** **1 **|
|R_SP_PVT4 <br>(64 KB)|0x00_5404_00C0 - <br>0x00_5404_00E8|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _1_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT4 <br>(64 KB)|**PVT4** **—** **Temperature** **Sensor** **(TS)** **2 **|**PVT4** **—** **Temperature** **Sensor** **(TS)** **2 **|**PVT4** **—** **Temperature** **Sensor** **(TS)** **2 **|
|R_SP_PVT4 <br>(64 KB)|0x00_5404_0100 - <br>0x00_5404_0128|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _2_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT4 <br>(64 KB)|**PVT4** **—** **Temperature** **Sensor** **(TS)** **3 **|**PVT4** **—** **Temperature** **Sensor** **(TS)** **3 **|**PVT4** **—** **Temperature** **Sensor** **(TS)** **3 **|
|R_SP_PVT4 <br>(64 KB)|0x00_5404_0140 - <br>0x00_5404_0168|32|The register map for this section is identical to the _PVT0_ <br>_Temperature_ _Sensor_ _(TS)_ _3_ register set described in <br>Section 15.2.3.21 above.|
|R_SP_PVT4 <br>(64 KB)|**PVT4** **—** **Process** **Detector** **(PD)** **0 **|**PVT4** **—** **Process** **Detector** **(PD)** **0 **|**PVT4** **—** **Process** **Detector** **(PD)** **0 **|
|R_SP_PVT4 <br>(64 KB)|0x00_5404_0280 - <br>0x00_5404_02A8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _0_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT4 <br>(64 KB)|**PVT4** **—** **Process** **Detector** **(PD)** **1 **|**PVT4** **—** **Process** **Detector** **(PD)** **1 **|**PVT4** **—** **Process** **Detector** **(PD)** **1 **|
|R_SP_PVT4 <br>(64 KB)|0x00_5404_02C0 - <br>0x00_5404_02E8|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _1_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT4 <br>(64 KB)|**PVT4** **—** **Process** **Detector** **(PD)** **2 **|**PVT4** **—** **Process** **Detector** **(PD)** **2 **|**PVT4** **—** **Process** **Detector** **(PD)** **2 **|
|R_SP_PVT4 <br>(64 KB)|0x00_5404_0300 - <br>0x00_5404_0328|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _2_ register set described in Section <br>15.2.3.21 above.|
|R_SP_PVT4 <br>(64 KB)|**PVT4** **—** **Process** **Detector** **(PD)** **3 **|**PVT4** **—** **Process** **Detector** **(PD)** **3 **|**PVT4** **—** **Process** **Detector** **(PD)** **3 **|
|R_SP_PVT4 <br>(64 KB)|0x00_5404_0340 - <br>0x00_5404_0368|32|The register map for this section is identical to the _PVT0_ <br>_Process_ _Detector_ _(PD)_ _3_ register set described in Section <br>15.2.3.21 above.|




**15.2.3.26** **SPIO** **—** **Service** **Processor** **I2C1** **Address** **Space** **(R_SP_I2C1)**


Table 15-57 defines the registers for the 4-KByte R_SP_I2C1 address space shown in Table 15-36 above.


**Table** **15-57** **Description** **of** **SPIO** **I2C** **Port** **1** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0000|32|I2C1 control register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0004|32|I2C1 target address register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0008|32|I2C1 slave address register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0010|32|I2C1 Rx/Tx data buffer and command register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0014|32|I2C1 standard speed clock high count register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0018|32|I2C1 standard speed clock low count register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_001C|32|I2C1 fast mode or fast mode plus clock high count regis- <br>ter.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0020|32|I2C1 fast mode or fast mode plus clock low count register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_002C|32|I2C1 interrupt status register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0030|32|I2C1 interrupt mask register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0034|32|I2C1 raw interrupt status register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0038|32|I2C1 receive FIFO threshold register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_003C|32|I2C1 transmit FIFO threshold register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0040|32|I2C1 clear combined and individual interrupt register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0044|32|I2C1 clear RX_UNDER interrupt register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0048|32|I2C1 clear RX_OVER interrupt register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_004C|32|I2C1 clear TX_OVER interrupt register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0050|32|I2C1 clear RD_REQ interrupt register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0054|32|I2C1 clear TX_ABRT interrupt register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0058|32|I2C1 clear RX_DONE interrupt register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_005C|32|I2C1 clear ACTIVITY interrupt register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0060|32|I2C1 clear STOP_DET interrupt register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0064|32|I2C1 clear START_DET interrupt register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0068|32|I2C1 clear GEN_CALL interrupt register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_006C|32|I2C1 enable register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0070|32|I2C1 status register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0074|32|I2C1 transmit FIFO level register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0078|32|I2C1 receive FIFO level register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_007C|32|I2C1 SDA hold time length register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0080|32|I2C1 transmit abort source register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0094|32|I2C1 SDA setup register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_0098|32|I2C1 ACK general call register.|
|R_SP_I2C1 <br>(4 KB)|0x00_5205_009C|32|I2C1 enable status register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00A0|32|I2C1 SS, FS, or FM+ spike suppression register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00AC|32|I2C1 SCL stuck at low time-out register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00B0|32|I2C1 SDA stuck at low time-out register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00B4|32|I2C1 SCL stuck at low detect interrupt register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00BC|32|SMBus slave clock extend time-out register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00C0|32|SMBus master clock extend time-out register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00C4|32|SMBus THIGH max bus idle count register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00C8|32|SMBus interrupt status register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00CC|32|SMBus interrupt mask register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00D0|32|SMBus raw interrupt status register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00D4|32|SMBus clear interrupt register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00F0|32|Time-out reset counter register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00F4|32|Component parameter register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00F8|32|I2C1 Component version register.|
|R_SP_I2C1 <br>(4 KB)<br>(Continued)|0x00_5205_00FC|32|I2C1 Component type register.|




**15.2.3.27** **SPIO** **—** **Service** **Processor** **SPI1** **Address** **Space** **(R_SP_SPI1)**


Table 15-58 defines the registers for the 4-KByte R_SP_SPI1 address space shown in Table 15-36 above.


**Table** **15-58** **Description** **of** **SPIO** **SPI** **Port** **1** **Address** **Space**










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1000|32|SPI1 control register 0. Controls size, polarity, format, and <br>phase of the transfer.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1004|32|SPI1 control register 1. Number of data frames. Only visi- <br>ble in SPI master mode.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1008|32|SPI1 enable register. Bit 0 controls enable/disable.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_100C|32|SPI1 Microwire control register.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1010|32|SPI1 slave enable register. Only visible in SPI master <br>mode.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1014|32|SPI1 baud rate register. Provides clock divider ratio. Only <br>visible in SPI master mode.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1018|32|SPI1 transmit FIFO threshold register. Lower 8 bits valid.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_101C|32|SPI1 receive FIFO threshold register. Lower 8 bits valid.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1020|32|SPI1 transmit FIFO level register. Lower 9 bits valid.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1024|32|SPI1 receive FIFO level register. Lower 9 bits valid.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1028|32|SPI1 status register.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_102C|32|SPI1 interrupt mask register. Lower 6 bits valid.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1030|32|SPI1 interrupt status register. Lower 6 bits valid.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1034|32|SPI1 raw interrupt status register. Lower 6 bits valid.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1038|32|SPI1 transmit FIFO overflow interrupt clear register. Bit 0 <br>clears overflow interrupt.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_103C|32|SPI1 receive FIFO overflow interrupt clear register. Bit 0 <br>clears overflow interrupt.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1040|32|SPI1 receive FIFO underflow interrupt clear register. Bit 0 <br>clears underflow interrupt.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1044|32|SPI1 multi-master interrupt clear register. Bit 0 clears <br>interrupt.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1048|32|SPI1 interrupt clear register. Bit 0 clears interrupt.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1058|32|SPI1 identification register.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_105C|32|SPI1 version ID register.|
|R_SP_SPI1 <br>(4 KB)|0x00_5205_1060<br>........<br>0x00_5205_10EC|32|SPI1 data registers. This block contains thirty-six 32-bit <br>data registers, DR0 - DR35.|




**15.2.3.28** **SPIO** **—** **Service** **Processor** **UART1** **Address** **Space** **(R_SP_UART1)**


Table 15-44 defines the registers for the 4-KByte R_SP_UART1 address space shown in Table 15-36 above.


**Table** **15-59** **Description** **of** **SPIO** **UART1** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2000|32|UART1 receive buffer / divisor latch low / transmit holding <br>register. Functionality depends on configuration. Lower 8 <br>bits contains value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2004|32|UART1 interrupt enable / divisor latch high register. Func- <br>tionality depends on configuration. Lower 8 bits contains <br>value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2008|32|UART1 interrupt identification / FIFO control register. <br>Functionality depends on configuration. Lower 8 bits con- <br>tains value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_200C|32|Line control register. Lower 8 bits contains valid values.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2010|32|Modem control register. Lower 7 bits contains valid values.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2014|32|Line status register. Lower 9 bits contains valid values.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2018|32|Modem status register. Lower 8 bits contains valid values.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_201C|32|Scratchpad register. Lower 8 bits contains valid value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2030|32|Shadow receive buffer 0 / shadow transmit holding 0 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2034|32|Shadow receive buffer 1 / shadow transmit holding 1 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2038|32|Shadow receive buffer 2 / shadow transmit holding 2 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_203C|32|Shadow receive buffer 3 / shadow transmit holding 3 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2040|32|Shadow receive buffer 4 / shadow transmit holding 4 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2044|32|Shadow receive buffer 5 / shadow transmit holding 5 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2048|32|Shadow receive buffer 6 / shadow transmit holding 6 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_204C|32|Shadow receive buffer 7 / shadow transmit holding 7 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART1 <br>(4 KB)|0x00_5205_2050|32|Shadow receive buffer 8 / shadow transmit holding 8 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2054|32|Shadow receive buffer 9 / shadow transmit holding 9 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2058|32|Shadow receive buffer 10 / shadow transmit holding 10 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_205C|32|Shadow receive buffer 11 / shadow transmit holding 11 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2060|32|Shadow receive buffer 12 / shadow transmit holding 12 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2064|32|Shadow receive buffer 13 / shadow transmit holding 13 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2068|32|Shadow receive buffer 14 / shadow transmit holding 14 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_206C|32|Shadow receive buffer 15 / shadow transmit holding 15 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2070|32|FIFO access register. Bit 0 contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2074|32|Transmit FIFO register. Bits 7:0 contain valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2078|32|Receive FIFO write register. Bits 9:0 contain valid values.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_207C|32|UART1 status register. Bits4:0 contain valid values.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2080|32|Transmit FIFO level register. Bits 6:0 contain valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2084|32|Receive FIFO level register. Bits 6:0 contain valid values.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2088|32|Software reset register. Bits 2:0 contain valid values.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_208C|32|Shadow request to send register. Bit 0 contains valid <br>value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2090|32|Shadow break control register. Bit 0 contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2094|32|Shadow DMA mode register. Bit 0 contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_2098|32|Shadow FIFO enable register. Bit 0 contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_209C|32|Shadow RCVR trigger register. Bits 1:0 contain valid <br>value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20A0|32|Shadow transmit empty trigger register. Bits 1:0 contain <br>valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20A4|32|Halt transmit register. Bit 0 contains valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20A8|32|DMA software acknowledge register. Bit 0 contains valid <br>value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20C0|32|Divisor latch fraction register. Bits 3:0 contain valid value.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20D4|32|Time-out counter reset value register. Bits 3:0 contain <br>valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20F4|32|Component parameter register. Bits 31:0 contain valid val- <br>ues.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20F8|32|UART1 component version register.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20FC|32|UART1 component type register.|




**15.2.3.29** **SPIO** **—** **Service** **Processor** **PLL0** **Address** **Space** **(R_SP_PLL0)**


Table 15-60 defines the registers for the 4-KByte R_SP_PLL0 address space shown in Table 15-36 above. All addresses not
shown are reserved. For each register, note that bits 31:16 are reserved.


**Table** **15-60** **Description** **of** **SPIO** **PLL0** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3000|32|PLL0 configuration register. Used to enable the various func- <br>tions of PLL0.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3004|32|PLL0 pre-divider. Bits 7:0 used to scale input refclk.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3008|32|PLL0 frequency multiplier. Bits 9:0 indicate the frequency <br>multiplier integer.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_300C|32|PLL0 control word. Bits 16:0 indicate the frequency control <br>word fractional value equal to 216.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3010|32|PLL0 filter proportional gain. Bits 13:0 indicate the loop filter <br>proportional gain when locked.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3014|32|PLL0 filter integral gain. Bits 13:0 indicate the loop filter inte- <br>gral gain when locked.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3018|32|PLL0 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when locked.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_301C|32|PLL0 filter proportional gain. Bits 13:0 indicate the loop filter <br>proportional gain when not locked.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3020|32|PLL0 filter integral gain. Bits 13:0 indicate the loop filter inte- <br>gral gain when not locked.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3024|32|PLL0 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when not locked.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3028|32|PLL0 locked clock count. Bits 7:0 provide the number of suc- <br>cessive locked clocks before asserting lock_detect.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_302C|32|PLL0 maximum phase differential. Bits 15:0 indicate maxi- <br>mum allowed phase difference between output clock and <br>input clock before the clock is considered `locked`.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3030|32|PLL0 DCO gain. Bits 11:0 indicate ratio of DCO gain to refer- <br>ence frequency. Used for frequency acquisition.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3034|32|PLL0 dither control. Bits 5:0 indicate the width and position <br>of the dither.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3038|32|PLL0 post divider value. Bits 7:0 indicate the scaling down <br>factor of the divider after the PLL.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_303C|32|PLL0 post divider 0 power-down. When bit 14 is set, the out- <br>put clock is disabled. All other bits are reserved.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3040|32|PLL0 post divider bypass. Bits 0 is the bypass enable, and <br>bit 2 is the clksel bypass. All other bits are reserved.|
|R_SP_PLL0 <br>(4 KB)|0x00_5405_3044|32|PLL0 open loop code. Bits 10:0 provide code to drive the <br>DCO when in open loop bypass mode.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLL0<br>(Continued)|0x00_5405_3048|32|PLL0 manufacturing test bits. Bits 9:0 should always be set <br>to 0.|
|R_SP_PLL0<br>(Continued)|0x00_5405_304C|32|PLL0 lock monitor. Bits 1:0 are the lock monitor clear and <br>sample strobe bits respectively.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3050|32|PLL0 mute. Bits 3 indicates the oscillator power mode. Buts <br>2:0 are the trim capacitance. Value depends on the fre- <br>quency setting.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3054|32|PLL0 oscillator configuration. Bits 1:0 are the mute force and <br>mute auto bits respectively.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3058|32|PLL0 phase obs. Bits 4:0 indicate the phase obs select and <br>enable.|
|R_SP_PLL0<br>(Continued)|0x00_5405_305C|32|PLL0 frequency monitor. Bits 15:0 contain frequency monitor <br>enable, clk divide, clkref divide, and clock select.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3060|32|PLL0 frequency monitor clkref count. Bits 15:0 contain fre- <br>quency monitor clkref count.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3064|32|PLL0 frequency monitor clock count 0. Bits 15:0 contain fre- <br>quency monitor clock count.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3068|32|PLL0 frequency monitor clock count 1. Bits 15:0 contain fre- <br>quency monitor clock count.|
|R_SP_PLL0<br>(Continued)|0x00_5405_306C|32|PLL0 DCO normalization threshold. Bits 9:0 contain fre- <br>quency threshold and iteration limits.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3070|32|PLL0 dynamic normalization threshold. Bits 15:0 contain <br>dynamic normalization maximum delta and interval.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3074|32|PLL0 lock monitor. Bits 15:0 contain lock monitor informa- <br>tion.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3078|32|PLL0 code acquired. Bits 15:0 contain PLL0 code acquired <br>information.|
|R_SP_PLL0<br>(Continued)|0x00_5405_307C|32|PLL0 code loop filter.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3080|32|PLL0 differential slow ki normalized.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3084|32|PLL0 differential slow kp normalized.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3088|32|PLL0 differential fast ki normalized.|
|R_SP_PLL0<br>(Continued)|0x00_5405_308C|32|PLL0 differential fast kp normalized.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3090|32|PLL0 update strobe. Setting bit 0 set causes register update.|
|R_SP_PLL0<br>(Continued)|0x00_5405_3094|32|PLL0 lock detect status. Contains lock detect and frequency <br>monitor pass/done status.|




**15.2.3.30** **SPIO** **—** **Service** **Processor** **PLL1** **Address** **Space** **(R_SP_PLL1)**


Table 15-61 defines the registers for the 4-KByte R_SP_PLL1 address space shown in Table 15-36 above. The PLL1 block is
accessed using a 16-bit bus. Each address increment on the bus accesses the subsequent register. As such, the addresses in the
table below are incremented by 1, with each increment corresponding to a new register. All addresses not shown are reserved.


**Table** **15-61** **Description** **of** **SPIO** **PLL1** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4000|16|PLL1 configuration register. Used to enable the various func- <br>tions of PLL1.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4001|16|PLL1 pre-divider. Bits 7:0 used to scale input refclk.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4002|16|PLL1 frequency multiplier. Bits 9:0 indicate the frequency <br>multiplier integer.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4003|16|PLL1 control word. Bits 16:0 indicate the frequency control <br>word fractional value equal to 216.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4004|16|PLL1 filter proportional gain. Bits 13:0 indicate the loop filter <br>proportional gain when locked.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4005|16|PLL1 filter integral gain. Bits 13:0 indicate the loop filter inte- <br>gral gain when locked.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4006|16|PLL1 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when locked.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4007|16|PLL1 filter proportional gain. Bits 13:0 indicate the loop filter <br>proportional gain when not locked.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4008|16|PLL1 filter integral gain. Bits 13:0 indicate the loop filter inte- <br>gral gain when not locked.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4009|16|PLL1 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when not locked.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_400A|16|PLL1 locked clock count. Bits 7:0 provide the number of suc- <br>cessive locked clocks before asserting lock_detect.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_400B|16|PLL1 maximum phase differential. Bits 15:0 indicate maxi- <br>mum allowed phase difference between output clock and <br>input clock before the clock is considered `locked`.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_400C|16|PLL1 DCO gain. Bits 11:0 indicate ratio of DCO gain to refer- <br>ence frequency. Used for frequency acquisition.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_400D|16|PLL1 dither control. Bits 5:0 indicate the width and position <br>of the dither.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_400E|16|PLL1 post divider value. Bits 7:0 indicate the scaling down <br>factor of the divider after the PLL.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4012|16|PLL1 post divider 0 power-down. When bit 14 is set, the out- <br>put clock is disabled. All other bits are reserved.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4016|16|PLL1 post divider bypass. Bits 0 is the bypass enable, and <br>bit 2 is the clksel bypass. All other bits are reserved.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4017|16|PLL1 open loop code. Bits 10:0 provide code to drive the <br>DCO when in open loop bypass mode.|
|R_SP_PLL1 <br>(4 KB)|0x00_5405_4018|16|PLL1 manufacturing test bits. Bits 9:0 should always be set <br>to 0.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLL1<br>(Continued)|0x00_5405_4019|16|PLL1 lock monitor. Bits 1:0 are the lock monitor clear and <br>sample strobe bits respectively.|
|R_SP_PLL1<br>(Continued)|0x00_5405_401A|16|PLL1 mute. Bits 3 indicates the oscillator power mode. Buts <br>2:0 are the trim capacitance. Value depends on the fre- <br>quency setting.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4020|16|PLL1 oscillator configuration. Bits 1:0 are the mute force and <br>mute auto bits respectively.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4021|16|PLL1 phase obs. Bits 4:0 indicate the phase obs select and <br>enable.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4023|16|PLL1 frequency monitor. Bits 15:0 contain frequency monitor <br>enable, clk divide, clkref divide, and clock select.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4024|16|PLL1 frequency monitor clkref count. Bits 15:0 contain fre- <br>quency monitor clkref count.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4025|16|PLL1 frequency monitor clock count 0. Bits 15:0 contain fre- <br>quency monitor clock count.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4026|16|PLL1 frequency monitor clock count 1. Bits 15:0 contain fre- <br>quency monitor clock count.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4027|16|PLL1 DCO normalization threshold. Bits 9:0 contain fre- <br>quency threshold and iteration limits.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4028|16|PLL1 dynamic normalization threshold. Bits 15:0 contain <br>dynamic normalization maximum delta and interval.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4030|16|PLL1 lock monitor. Bits 15:0 contain lock monitor informa- <br>tion.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4031|16|PLL1 code acquired. Bits 15:0 contain PLL1 code acquired <br>information.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4032|16|PLL1 code loop filter.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4033|16|PLL1 differential slow ki normalized.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4034|16|PLL1 differential slow kp normalized.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4035|16|PLL1 differential fast ki normalized.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4036|16|PLL1 differential fast kp normalized.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4038|16|PLL1 update strobe. Setting bit 0 set causes register update.|
|R_SP_PLL1<br>(Continued)|0x00_5405_4039|16|PLL1 lock detect status. Contains lock detect and frequency <br>monitor pass/done status.|




**15.2.3.31** **SPIO** **—** **Service** **Processor** **PLL2** **Address** **Space** **(R_SP_PLL2)**


Table 15-62 defines the registers for the 4-KByte R_SP_PLL2 address space shown in Table 15-36 above. The PLL2 block is
accessed using a 16-bit bus. Each address increment on the bus accesses the subsequent register. As such, the addresses in the
table below are incremented by 1, with each increment corresponding to a new register. All addresses not shown are reserved.


**Table** **15-62** **Description** **of** **SPIO** **PLL2** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5000|16|PLL2 configuration register. Used to enable the various func- <br>tions of PLL2.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5001|16|PLL2 pre-divider. Bits 7:0 used to scale input refclk.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5002|16|PLL2 frequency multiplier. Bits 9:0 indicate the frequency <br>multiplier integer.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5003|16|PLL2 control word. Bits 16:0 indicate the frequency control <br>word fractional value equal to 216.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5004|16|PLL2 filter proportional gain. Bits 13:0 indicate the loop filter <br>proportional gain when locked.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5005|16|PLL2 filter integral gain. Bits 13:0 indicate the loop filter inte- <br>gral gain when locked.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5006|16|PLL2 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when locked.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5007|16|PLL2 filter proportional gain. Bits 13:0 indicate the loop filter <br>proportional gain when not locked.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5008|16|PLL2 filter integral gain. Bits 13:0 indicate the loop filter inte- <br>gral gain when not locked.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5009|16|PLL2 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when not locked.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_500A|16|PLL2 locked clock count. Bits 7:0 provide the number of suc- <br>cessive locked clocks before asserting lock_detect.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_500B|16|PLL2 maximum phase differential. Bits 15:0 indicate maxi- <br>mum allowed phase difference between output clock and <br>input clock before the clock is considered `locked`.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_500C|16|PLL2 DCO gain. Bits 11:0 indicate ratio of DCO gain to refer- <br>ence frequency. Used for frequency acquisition.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_500D|16|PLL2 dither control. Bits 5:0 indicate the width and position <br>of the dither.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_500E|16|PLL2 post divider value. Bits 7:0 indicate the scaling down <br>factor of the divider after the PLL.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5012|16|PLL2 post divider 0 power-down. When bit 14 is set, the out- <br>put clock is disabled. All other bits are reserved.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5016|16|PLL2 post divider bypass. Bits 0 is the bypass enable, and <br>bit 2 is the clksel bypass. All other bits are reserved.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5017|16|PLL2 open loop code. Bits 10:0 provide code to drive the <br>DCO when in open loop bypass mode.|
|R_SP_PLL2 <br>(4 KB)|0x00_5405_5018|16|PLL2 manufacturing test bits. Bits 9:0 should always be set <br>to 0.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLL2<br>(Continued)|0x00_5405_5019|16|PLL2 lock monitor. Bits 1:0 are the lock monitor clear and <br>sample strobe bits respectively.|
|R_SP_PLL2<br>(Continued)|0x00_5405_501A|16|PLL2 mute. Bits 3 indicates the oscillator power mode. Buts <br>2:0 are the trim capacitance. Value depends on the fre- <br>quency setting.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5020|16|PLL2 oscillator configuration. Bits 1:0 are the mute force and <br>mute auto bits respectively.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5021|16|PLL2 phase obs. Bits 4:0 indicate the phase obs select and <br>enable.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5023|16|PLL2 frequency monitor. Bits 15:0 contain frequency monitor <br>enable, clk divide, clkref divide, and clock select.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5024|16|PLL2 frequency monitor clkref count. Bits 15:0 contain fre- <br>quency monitor clkref count.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5025|16|PLL2 frequency monitor clock count 0. Bits 15:0 contain fre- <br>quency monitor clock count.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5026|16|PLL2 frequency monitor clock count 1. Bits 15:0 contain fre- <br>quency monitor clock count.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5027|16|PLL2 DCO normalization threshold. Bits 9:0 contain fre- <br>quency threshold and iteration limits.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5028|16|PLL2 dynamic normalization threshold. Bits 15:0 contain <br>dynamic normalization maximum delta and interval.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5030|16|PLL2 lock monitor. Bits 15:0 contain lock monitor informa- <br>tion.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5031|16|PLL2 code acquired. Bits 15:0 contain PLL2 code acquired <br>information.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5032|16|PLL2 code loop filter.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5033|16|PLL2 differential slow ki normalized.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5034|16|PLL2 differential slow kp normalized.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5035|16|PLL2 differential fast ki normalized.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5036|16|PLL2 differential fast kp normalized.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5038|16|PLL2 update strobe. Setting bit 0 set causes register update.|
|R_SP_PLL2<br>(Continued)|0x00_5405_5039|16|PLL2 lock detect status. Contains lock detect and frequency <br>monitor pass/done status.|




**15.2.3.32** **SPIO** **—** **Service** **Processor** **PLL3** **Address** **Space** **(R_SP_PLL3)**


Table 15-63 defines the registers for the 4-KByte R_SP_PLL3 address space shown in Table 15-36 above. The PLL3 block is
accessed using a 16-bit bus. Each address increment on the bus accesses the subsequent register. As such, the addresses in the
table below are incremented by 1, with each increment corresponding to a new register. All addresses not shown are reserved.


**Table** **15-63** **Description** **of** **SPIO** **PLL3** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6000|16|PLL3 configuration register. Used to enable the various func- <br>tions of PLL3.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6001|16|PLL3 pre-divider. Bits 7:0 used to scale input refclk.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6002|16|PLL3 frequency multiplier. Bits 9:0 indicate the frequency <br>multiplier integer.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6003|16|PLL3 control word. Bits 16:0 indicate the frequency control <br>word fractional value equal to 216.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6004|16|PLL3 filter proportional gain. Bits 13:0 indicate the loop filter <br>proportional gain when locked.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6005|16|PLL3 filter integral gain. Bits 13:0 indicate the loop filter inte- <br>gral gain when locked.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6006|16|PLL3 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when locked.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6007|16|PLL3 filter proportional gain. Bits 13:0 indicate the loop filter <br>proportional gain when not locked.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6008|16|PLL3 filter integral gain. Bits 13:0 indicate the loop filter inte- <br>gral gain when not locked.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6009|16|PLL3 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when not locked.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_600A|16|PLL3 locked clock count. Bits 7:0 provide the number of suc- <br>cessive locked clocks before asserting lock_detect.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_600B|16|PLL3 maximum phase differential. Bits 15:0 indicate maxi- <br>mum allowed phase difference between output clock and <br>input clock before the clock is considered `locked`.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_600C|16|PLL3 DCO gain. Bits 11:0 indicate ratio of DCO gain to refer- <br>ence frequency. Used for frequency acquisition.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_600D|16|PLL3 dither control. Bits 5:0 indicate the width and position <br>of the dither.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_600E|16|PLL3 post divider value. Bits 7:0 indicate the scaling down <br>factor of the divider after the PLL.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6012|16|PLL3 post divider 0 power-down. When bit 14 is set, the out- <br>put clock is disabled. All other bits are reserved.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6016|16|PLL3 post divider bypass. Bits 0 is the bypass enable, and <br>bit 2 is the clksel bypass. All other bits are reserved.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6017|16|PLL3 open loop code. Bits 10:0 provide code to drive the <br>DCO when in open loop bypass mode.|
|R_SP_PLL3 <br>(4 KB)|0x00_5405_6018|16|PLL3 manufacturing test bits. Bits 9:0 should always be set <br>to 0.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLL3<br>(Continued)|0x00_5405_6019|16|PLL3 lock monitor. Bits 1:0 are the lock monitor clear and <br>sample strobe bits respectively.|
|R_SP_PLL3<br>(Continued)|0x00_5405_601A|16|PLL3 mute. Bits 3 indicates the oscillator power mode. Buts <br>2:0 are the trim capacitance. Value depends on the fre- <br>quency setting.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6020|16|PLL3 oscillator configuration. Bits 1:0 are the mute force and <br>mute auto bits respectively.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6021|16|PLL3 phase obs. Bits 4:0 indicate the phase obs select and <br>enable.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6023|16|PLL3 frequency monitor. Bits 15:0 contain frequency monitor <br>enable, clk divide, clkref divide, and clock select.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6024|16|PLL3 frequency monitor clkref count. Bits 15:0 contain fre- <br>quency monitor clkref count.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6025|16|PLL3 frequency monitor clock count 0. Bits 15:0 contain fre- <br>quency monitor clock count.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6026|16|PLL3 frequency monitor clock count 1. Bits 15:0 contain fre- <br>quency monitor clock count.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6027|16|PLL3 DCO normalization threshold. Bits 9:0 contain fre- <br>quency threshold and iteration limits.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6028|16|PLL3 dynamic normalization threshold. Bits 15:0 contain <br>dynamic normalization maximum delta and interval.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6030|16|PLL3 lock monitor. Bits 15:0 contain lock monitor informa- <br>tion.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6031|16|PLL3 code acquired. Bits 15:0 contain PLL3 code acquired <br>information.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6032|16|PLL3 code loop filter.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6033|16|PLL3 differential slow ki normalized.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6034|16|PLL3 differential slow kp normalized.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6035|16|PLL3 differential fast ki normalized.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6036|16|PLL3 differential fast kp normalized.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6038|16|PLL3 update strobe. Setting bit 0 set causes register update.|
|R_SP_PLL3<br>(Continued)|0x00_5405_6039|16|PLL3 lock detect status. Contains lock detect and frequency <br>monitor pass/done status.|




**15.2.3.33** **SPIO** **—** **Service** **Processor** **PLL4** **Address** **Space** **(R_SP_PLL4)**


Table 15-64 defines the registers for the 4-KByte R_SP_PLL4 address space shown in Table 15-36 above. The PLL4 block is
accessed using a 16-bit bus. Each address increment on the bus accesses the subsequent register. As such, the addresses in the
table below are incremented by 1, with each increment corresponding to a new register. All addresses not shown are reserved.


**Table** **15-64** **Description** **of** **SPIO** **PLL4** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7000|16|PLL4 configuration register. Used to enable the various func- <br>tions of PLL4.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7001|16|PLL4 pre-divider. Bits 7:0 used to scale input refclk.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7002|16|PLL4 frequency multiplier. Bits 9:0 indicate the frequency <br>multiplier integer.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7003|16|PLL4 control word. Bits 16:0 indicate the frequency control <br>word fractional value equal to 216.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7004|16|PLL4 filter proportional gain. Bits 13:0 indicate the loop filter <br>proportional gain when locked.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7005|16|PLL4 filter integral gain. Bits 13:0 indicate the loop filter inte- <br>gral gain when locked.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7006|16|PLL4 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when locked.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7007|16|PLL4 filter proportional gain. Bits 13:0 indicate the loop filter <br>proportional gain when not locked.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7008|16|PLL4 filter integral gain. Bits 13:0 indicate the loop filter inte- <br>gral gain when not locked.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7009|16|PLL4 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when not locked.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_700A|16|PLL4 locked clock count. Bits 7:0 provide the number of suc- <br>cessive locked clocks before asserting lock_detect.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_700B|16|PLL4 maximum phase differential. Bits 15:0 indicate maxi- <br>mum allowed phase difference between output clock and <br>input clock before the clock is considered `locked`.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_700C|16|PLL4 DCO gain. Bits 11:0 indicate ratio of DCO gain to refer- <br>ence frequency. Used for frequency acquisition.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_700D|16|PLL4 dither control. Bits 5:0 indicate the width and position <br>of the dither.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_700E|16|PLL4 post divider value. Bits 7:0 indicate the scaling down <br>factor of the divider after the PLL.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7012|16|PLL4 post divider 0 power-down. When bit 14 is set, the out- <br>put clock is disabled. All other bits are reserved.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7016|16|PLL4 post divider bypass. Bits 0 is the bypass enable, and <br>bit 2 is the clksel bypass. All other bits are reserved.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7017|16|PLL4 open loop code. Bits 10:0 provide code to drive the <br>DCO when in open loop bypass mode.|
|R_SP_PLL4 <br>(4 KB)|0x00_5405_7018|16|PLL4 manufacturing test bits. Bits 9:0 should always be set <br>to 0.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLL4<br>(Continued)|0x00_5405_7019|16|PLL4 lock monitor. Bits 1:0 are the lock monitor clear and <br>sample strobe bits respectively.|
|R_SP_PLL4<br>(Continued)|0x00_5405_701A|16|PLL4 mute. Bits 3 indicates the oscillator power mode. Buts <br>2:0 are the trim capacitance. Value depends on the fre- <br>quency setting.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7020|16|PLL4 oscillator configuration. Bits 1:0 are the mute force and <br>mute auto bits respectively.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7021|16|PLL4 phase obs. Bits 4:0 indicate the phase obs select and <br>enable.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7023|16|PLL4 frequency monitor. Bits 15:0 contain frequency monitor <br>enable, clk divide, clkref divide, and clock select.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7024|16|PLL4 frequency monitor clkref count. Bits 15:0 contain fre- <br>quency monitor clkref count.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7025|16|PLL4 frequency monitor clock count 0. Bits 15:0 contain fre- <br>quency monitor clock count.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7026|16|PLL4 frequency monitor clock count 1. Bits 15:0 contain fre- <br>quency monitor clock count.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7027|16|PLL4 DCO normalization threshold. Bits 9:0 contain fre- <br>quency threshold and iteration limits.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7028|16|PLL4 dynamic normalization threshold. Bits 15:0 contain <br>dynamic normalization maximum delta and interval.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7030|16|PLL4 lock monitor. Bits 15:0 contain lock monitor informa- <br>tion.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7031|16|PLL4 code acquired. Bits 15:0 contain PLL4 code acquired <br>information.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7032|16|PLL4 code loop filter.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7033|16|PLL4 differential slow ki normalized.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7034|16|PLL4 differential slow kp normalized.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7035|16|PLL4 differential fast ki normalized.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7036|16|PLL4 differential fast kp normalized.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7038|16|PLL4 update strobe. Setting bit 0 set causes register update.|
|R_SP_PLL4<br>(Continued)|0x00_5405_7039|16|PLL4 lock detect status. Contains lock detect and frequency <br>monitor pass/done status.|




**15.2.3.34** **SPIO** **—** **Service** **Processor** **DMA** **Relocation** **Address** **Space** **(R_SP_DMA_RELOC)**


Table 15-65 defines the registers for the 4-KByte R_SP_DMA_RELOC address space shown in Table 15-36 above.


**Table** **15-65** **Description** **of** **SPIO** **DMA_RELOC** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8000|32|Relocation address 0. Contains 12-bit output relocation <br>address for lookup table 0 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8004|32|Relocation address 1. Contains 12-bit output relocation <br>address for lookup table 1 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8008|32|Relocation address 2. Contains 12-bit output relocation <br>address for lookup table 2 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_800C|32|Relocation address 3. Contains 12-bit output relocation <br>address for lookup table 3 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8010|32|Relocation address 4. Contains 12-bit output relocation <br>address for lookup table 4 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8014|32|Relocation address 5. Contains 12-bit output relocation <br>address for lookup table 5 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8018|32|Relocation address 6. Contains 12-bit output relocation <br>address for lookup table 6 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_801C|32|Relocation address 7. Contains 12-bit output relocation <br>address for lookup table 7 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8020|32|Relocation address 8. Contains 12-bit output relocation <br>address for lookup table 8 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8024|32|Relocation address 9. Contains 12-bit output relocation <br>address for lookup table 9 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8028|32|Relocation address 10. Contains 12-bit output relocation <br>address for lookup table 10 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_802C|32|Relocation address 11. Contains 12-bit output relocation <br>address for lookup table 11 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8030|32|Relocation address 12. Contains 12-bit output relocation <br>address for lookup table 12 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8034|32|Relocation address 13. Contains 12-bit output relocation <br>address for lookup table 13 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_8038|32|Relocation address 14. Contains 12-bit output relocation <br>address for lookup table 14 of the SPIO DMA controller.|
|R_SP_DMA_RELOC <br>(4 KB)|0x00_5405_803C|32|Relocation address 15. Contains 12-bit output relocation <br>address for lookup table 15 of the SPIO DMA controller.|




**15.2.3.35** **SPIO** **—** **Service** **Processor** **DMA** **Address** **Space** **(R_SP_DMA)**


Table 15-66 defines the registers for the 4-KByte R_SP_DMA address space shown in Table 15-36 above.


**Table** **15-66** **Description** **of** **SPIO** **DMA** **Configuration** **Address** **Space**






|Region Name|Address|Channel|Width|Description|
|---|---|---|---|---|
|R_SP_DMA <br>(4 KB)|0x00_5600_7000|0|64|Channel 0 source address register. The starting source <br>address is programmed by software before the DMA channel <br>is enabled,|
|R_SP_DMA <br>(4 KB)|0x00_5600_7008|0|64|Channel 0 destination address register. The starting destina- <br>tion address is programmed by software before the DMA <br>channel is enabled,|
|R_SP_DMA <br>(4 KB)|0x00_5600_7010|0|64|Channel 0 linked list pointer register.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7018|0|64|Channel 0 control register. Contains information that controls <br>the DMA transfer. Must be programmed prior to enabling <br>channel 0.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7020|0|64|Channel 0 source status register. After each block transfer <br>completes, hardware can retrieve the source status informa- <br>tion from the address pointed to by the channel 0 Source Sta- <br>tus Address register below.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7028|0|64|Channel 0 destination status register. After each block trans- <br>fer completes, hardware can retrieve the destination status <br>information from the address pointed to by the channel 0 <br>Destination Status Address register below.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7030|0|64|Channel 0 source status address register. After each block <br>transfer completes, hardware can retrieve the source status <br>information from the address pointed to by the this register <br>and place it into the channel 0 Source Status register above.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7038|0|64|Channel 0 destination status register. After each block trans- <br>fer completes, hardware can retrieve the destination status <br>information from the address pointed to by this register and <br>place it into the channel 0 Destination Status register above.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7040|0|64|Channel 0 configuration register. Contains fields used to con- <br>figure the channel 0 DMA transfer.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7048|0|64|Channel 0 source gather register. Specifies the number of <br>contiguous source transfers and whether the address incre- <br>ments or decrements.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7050|0|64|Channel 0 destination scatter register. Specifies the number <br>of contiguous destination transfers and whether the address <br>increments or decrements.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7058|1|64|Channel 1 source address register.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7060|1|64|Channel 1 destination address register.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7068|1|64|Channel 1 linked list pointer register.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7070|1|64|Channel 1 control register.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7078|1|64|Channel 1 source status register.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7080|1|64|Channel 1 destination status register.|
|R_SP_DMA <br>(4 KB)|0x00_5600_7088|1|64|Channel 1 source status address register.|










|Region Name|Address|Channel|Width|Description|
|---|---|---|---|---|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7090|1|64|Channel 1 destination status register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7098|1|64|Channel 1 configuration register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70A0|1|64|Channel 1 source gather register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70A8|1|64|Channel 1 destination scatter register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70B0|2|64|Channel 2 source address register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70B8|2|64|Channel 2 destination address register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70C0|2|64|Channel 2 linked list pointer register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70C8|2|64|Channel 2 control register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70D0|2|64|Channel 2 source status register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70D8|2|64|Channel 2 destination status register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70E0|2|64|Channel 2 source status address register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70E8|2|64|Channel 2 destination status register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70F0|2|64|Channel 2 configuration register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_70F8|2|64|Channel 2 source gather register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7100|2|64|Channel 2 destination scatter register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7108|3|64|Channel 3 source address register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7110|3|64|Channel 3 destination address register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7118|3|64|Channel 3 linked list pointer register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7120|3|64|Channel 3 control register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7128|3|64|Channel 3 source status register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7130|3|64|Channel 3 destination status register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7138|3|64|Channel 3 source status address register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7140|3|64|Channel 3 destination status register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7148|3|64|Channel 3 configuration register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7150|3|64|Channel 3 source gather register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7158|3|64|Channel 3 destination scatter register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_72C0||64|Raw status for interrupt transfer register. Interrupt events are <br>stored in this register before masking.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_72C8||64|Raw status for IntBlock Interrupt register. Interrupt events are <br>stored in this register before masking.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_72D0||64|Raw status for IntSrcTran interrupt source register. Interrupt <br>events are stored in this register before masking.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_72D8||64|Raw status for IntDestTran interrupt destination register. <br>Interrupt events are stored in this register before masking.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_72E0||64|Raw status for IntErr Interrupt. Interrupt events are stored in <br>this register before masking.|










|Region Name|Address|Channel|Width|Description|
|---|---|---|---|---|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_72E8||64|Status for IntTfr interrupt register. Channel DMA transfer <br>complete interrupt event from all channels is stored in this <br>register after masking.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_72F0||64|Status for IntBlock Interrupt register. Channel block complete <br>interrupt event from all channels is stored in this register after <br>masking.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_72F8||64|Status for IntSrcTran Interrupt. Channel source transaction <br>complete interrupt event from all channels is stored in this <br>register after masking.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7300||64|Status for IntDestTran Interrupt. Channel destination transac- <br>tion complete interrupt event from all channels is stored in <br>this register after masking.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7308||64|Status for IntErr Interrupt. Channel error interrupt event from <br>all channels is stored in this register after masking.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7310||64|Mask for IntTfr Interrupt. The contents of the Raw Status reg- <br>ister ‘RawTfr’ above is masked with the contents of this mask <br>register (MaskTfr).|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7318||64|Mask for IntBlock Interrupt. The contents of the Raw Block <br>register ‘RawBlock’ above is masked with the contents of this <br>mask register (MaskBlock).|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7320||64|Mask for interrupt source transaction Interrupt. The contents <br>of the Raw Status register ‘RawSrcTran’ above is masked <br>with the contents of this Mask register (MaskSrcTran).|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7328||64|Mask for interrupt destination transaction Interrupt. The con- <br>tents of the Raw Status register ‘RawDestTran’ above is <br>masked with the contents of this Mask register (MaskDest- <br>Tran).|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7330||64|Mask for error interrupt IntErr register. The contents of the <br>Raw Status register ‘RawErr’ above are masked with the con- <br>tents of this register (MaskErr).|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7338||64|Clear for interrupt transfer (IntTfr) register. Each bit in the <br>Raw Transfer (RawTfr) and Status Transfer (StatusTfr) regis- <br>ters above are cleared on the same cycle by writing a 1 to the <br>corresponding location in this register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7340||64|Clear for interrupt block (IntBlock) register Each bit in the <br>Raw Block (RawBlock) and Status Block (StatusBlock) regis- <br>ters above will be cleared on the same cycle by setting the <br>corresponding bit in this register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7348||64|Clear for interrupt source transaction (IntSrcTran) register. <br>Each bit in the Raw Source Transaction (RawSrcTran) and <br>Status Source Transaction (StatusSrcTran) is cleared on the <br>same cycle by setting the corresponding bit in this register.|










|Region Name|Address|Channel|Width|Description|
|---|---|---|---|---|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7350||64|Clear for interrupt destination transaction (IntDestTran) regis- <br>ter. Each bit in the Raw DestinationTransaction (RawDest- <br>Tran) and Status Destination Transaction (StatusDestTran) is <br>cleared on the same cycle by setting the corresponding bit in <br>this register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7358||64|Clear for interrupt error (IntErr) register. Each bit in the Raw <br>Error (RawErr) and Status Error (StatusErr) is cleared on the <br>same cycle by setting the corresponding bit in this register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7360||64|Status for each Interrupt type. The contents of each of the <br>five Status registers (StatusTfr, StatusBlock, StatusSrcTran, <br>StatusDstTran, StatusErr) are logically ORed to produce a <br>single bit for each interrupt type in this register (StatusInt).|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7368||64|Source software transaction request register. One bit per <br>channel.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7370||64|Destination software transaction request register. One bit per <br>channel.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7370||64|Source single transaction request register. One bit per chan- <br>nel.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7378||64|Destination single transaction request register. One bit per <br>channel.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7380||64|Source last transaction request register. One bit per channel.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7388||64|Destination last transaction request register. One bit per <br>channel.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_7398||64|DMAC configuration register. Must be programmed before <br>any channel is enabled.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73A0||64|DMAC channel enable register. Software reads this register <br>to determine which channels are currently inactive, then <br>enable the channel by setting the corresponding bit.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73A8||64|DMAC ID register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73B0||64|DMAC test register.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73C8||64|DMAC component parameters register 6. Contains encoded <br>information about the component parameter settings for DMA <br>channel 7.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73D0||64|DMAC component parameters register 5. Contains encoded <br>information about the component parameter settings for DMA <br>channels 5 and 6.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73D8||64|DMAC component parameters register 4. Contains encoded <br>information about the component parameter settings for DMA <br>channels 3 and 4.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73E0||64|DMAC component parameters register 3. Contains encoded <br>information about the component parameter settings for DMA <br>channels 1 and 2.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73E8||64|DMAC component parameters register 2. Contains encoded <br>information about the component parameter settings.|










|Region Name|Address|Channel|Width|Description|
|---|---|---|---|---|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73F0||64|DMAC component parameters register 1. Contains encoded <br>information about the component parameter settings.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73F8||64|DMAC component ID register. Contains encoded information <br>about the component version in the upper 32 bits, and com- <br>ponent type in the lower 32 bits.|




**15.2.3.36** **SPIO** **—** **Service** **Processor** **AXI** **Communicator** **Address** **Space** **(R_SP_AXI_COMM)**


The AXI Communicator module allows the Service Processor (SP) to talk with the debug modules directly, without going
through the USB or JTAG interface. This allows the SP to configure debug features such as Status Monitor or Bus Monitor filters.


Table 15-67 defines the registers for the 1-MByte R_SP_AXI_COMM address space shown in Table 15-36 above. All addresses
not shown are reserved.


**Table** **15-67** **Description** **of** **SPIO** **AXI** **COMM** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_0000|32|us_ctl. Upstream general control register. Bits 6:0 are used to <br>enable or clear the upstream buffer, stall the upstream mes- <br>sage, and provide interrupt enable, type, and polarity for the <br>message.|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_0004|32|us_int_ctl. Upstream interrupt control register. Bit 2:0 are used <br>to enable error, buffer not full, and buffer empty interrupts <br>respectively.|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_0008|32|us_int_sts. Upstream interrupt status register. Bits 2:0 provide <br>interrupt status for the int_ctl register at 0x04 above. Bit assign- <br>ments are the same. All other bits are reserved.|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_000C|32|us_data. Upstream message data register.|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_0010|32|us_buf_sts. Upstream buffer status register. Bits 1:0 indicate is <br>the upstream buffer is empty or full respectively. Bits 3:2 indicate <br>if the write or read is ongoing, and bits 26:16 indicates the num- <br>ber of whole messages in the upstream buffer.|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_0014|32|us_wr_sts. Upstream write status register. Bits 15:0 indicates if <br>the buffer contains a complete message (0), a partial message <br>(1), the number of words in the message (7:4), and header infor- <br>mation (15:8).|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_0018|32|us_gp. Upstream general purpose register. Bit 7:0 indicate the <br>general purpose location. All other bits are reserved.|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_001C|32|us_evt. Upstream event register. Bits 7:0 contain the event num- <br>ber of the upstream event. Bit 8 indicates event valid.|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_0030|32|cfg_mgi. Configuration message general information register. <br>Bits 7:0 indicate message generation. Bits 15:8 indicate the <br>index length of the system.|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_0080|32|ds_ctl. Downstream general control register. Bits 6:0 are used to <br>enable or clear the buffer, stall the downstream message, and <br>provide interrupt enable, type, and polarity for the message,|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_0084|32|ds_int_ctl. Downstream interrupt control register. Bits 4:0 pro- <br>vides enables for downstream errors, buffer full, buffer not <br>empty, event, and event FIFO overflow interrupts respectively.|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_0088|32|ds_int_sts. Downstream interrupt status register. Bits 4:0 pro- <br>vide the status of the control register at 0x84 above. Bit assign- <br>ments are the same.|
|R_SP_AXI_COMM <br>(1 MB)|0x00_5610_008C|32|ds_data. Downstream message data register. All 32-bits of this <br>register are used to store the downstream data.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_0090|32|ds_buf_sts. Downstream buffer status register. Indicates full/ <br>empty status of buffer, status of the read/write operation, and <br>number of messages contained in the buffer.|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_0094|32|ds_rd_sts. Downstream read status register. Bits 15:0 contain <br>general read status, including message status, number of words <br>in the message, and header information.|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_009C|32|ds_evt. Downstream event register. Bits 7:0 contain the event <br>number of the downstream event. Bit 8 indicates event valid.|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_00A0|32|ds_evt_ctl. Downstream event control register. Bits 1:0 contain <br>the event FIFO enable and flush FIFO signals respectively.|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_00A4|32|ds_evt_sts. Downstream event status register. Bits 7:0 indicate <br>the number of events in the downstream FIFO. Bit 8 indicates <br>FIFO empty, and bit 9 indicates FIFO full.|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_00A8|32|ds_evt_filter. Downstream event filter register. Bits 7:0 are the <br>filter mask, and bits 15:8 are the filter match.|




**15.2.3.37** **SPIO** **—** **Service** **Processor** **PLL** **Maxion** **0** **Address** **Space** **(R_SP_PLLMX0)**


Table 15-68 defines the registers for the 4-KByte R_SP_PLLMX0 address space shown in Table 15-36 above. The PLLMX0
block is accessed using a 16-bit bus. Each address increment on the bus accesses a subsequent register. As such, addresses in the
table below are incremented by 1, with each increment corresponding to a new register. All addresses not shown are reserved.


**Table** **15-68** **Description** **of** **SPIO** **Maxion** **PLL0** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0000|16|PLLMX0 configuration register. Used to enable the various <br>functions of MXPLLMX0.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0001|16|PLLMX0 pre-divider. Bits 7:0 used to scale input refclk.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0002|16|PLLMX0 frequency multiplier. Bits 9:0 indicate the frequency <br>multiplier integer.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0003|16|PLLMX0 control word. Bits 16:0 indicate the frequency con- <br>trol word fractional value equal to 216.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0004|16|PLLMX0 filter proportional gain. Bits 13:0 indicate the loop <br>filter proportional gain when locked.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0005|16|PLLMX0 filter integral gain. Bits 13:0 indicate the loop filter <br>integral gain when locked.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0006|16|PLLMX0 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when locked.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0007|16|PLLMX0 filter proportional gain. Bits 13:0 indicate the loop <br>filter proportional gain when not locked.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0008|16|PLLMX0 filter integral gain. Bits 13:0 indicate the loop filter <br>integral gain when not locked.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0009|16|PLLMX0 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when not locked.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_000A|16|PLLMX0 locked clock count. Bits 7:0 provide the number of <br>successive locked clocks before asserting lock_detect.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_000B|16|PLLMX0 maximum phase differential. Bits 15:0 indicate <br>maximum allowed phase difference between output clock <br>and input clock before the clock is considered `locked`.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_000C|16|PLLMX0 DCO gain. Bits 11:0 indicate ratio of DCO gain to <br>reference frequency. Used for frequency acquisition.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_000D|16|PLLMX0 dither control. Bits 5:0 indicate the width and posi- <br>tion of the dither.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_000E|16|PLLMX0 post divider value. Bits 7:0 indicate the scaling <br>down factor of the divider after the PLL.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0012|16|PLLMX0 post divider 0 power-down. When bit 14 is set, the <br>output clock is disabled. All other bits are reserved.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0016|16|PLLMX0 post divider bypass. Bits 0 is the bypass enable, <br>and bit 2 is the clksel bypass. All other bits are reserved.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0017|16|PLLMX0 open loop code. Bits 10:0 provide code to drive the <br>DCO when in open loop bypass mode.|
|R_SP_PLLMX0 <br>(4 KB)|0x00_5800_0018|16|PLLMX0 manufacturing test bits. Bits 9:0 should always be <br>set to 0.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0019|16|PLLMX0 lock monitor. Bits 1:0 are the lock monitor clear and <br>sample strobe bits respectively.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_001A|16|PLLMX0 mute. Bits 3 indicates the oscillator power mode. <br>Buts 2:0 are the trim capacitance. Value depends on the fre- <br>quency setting.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0020|16|PLLMX0 oscillator configuration. Bits 1:0 are the mute force <br>and mute auto bits respectively.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0021|16|PLLMX0 phase obs. Bits 4:0 indicate the phase obs select <br>and enable.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0023|16|PLLMX0 frequency monitor. Bits 15:0 contain frequency <br>monitor enable, clk divide, clkref divide, and clock select.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0024|16|PLLMX0 frequency monitor clkref count. Bits 15:0 contain <br>frequency monitor clkref count.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0025|16|PLLMX0 frequency monitor clock count 0. Bits 15:0 contain <br>frequency monitor clock count.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0026|16|PLLMX0 frequency monitor clock count 1. Bits 15:0 contain <br>frequency monitor clock count.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0027|16|PLLMX0 DCO normalization threshold. Bits 9:0 contain fre- <br>quency threshold and iteration limits.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0028|16|PLLMX0 dynamic normalization threshold. Bits 15:0 contain <br>dynamic normalization maximum delta and interval.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0030|16|PLLMX0 lock monitor. Bits 15:0 contain lock monitor infor- <br>mation.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0031|16|PLLMX0 code acquired. Bits 15:0 contain PLLMX0 code <br>acquired information.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0032|16|PLLMX0 code loop filter.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0033|16|PLLMX0 differential slow ki normalized.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0034|16|PLLMX0 differential slow kp normalized.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0035|16|PLLMX0 differential fast ki normalized.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0036|16|PLLMX0 differential fast kp normalized.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0038|16|PLLMX0 update strobe. Setting bit 0 set causes register <br>update.|
|R_SP_PLLMX0<br>(Continued)|0x00_5800_0039|16|PLLMX0 lock detect status. Contains lock detect and fre- <br>quency monitor pass/done status.|




**15.2.3.38** **SPIO** **—** **Service** **Processor** **PLL** **Maxion** **1** **Address** **Space** **(R_SP_PLLMX1)**


Table 15-69 defines the registers for the 4-KByte R_SP_PLLMX1 address space shown in Table 15-36 above. The PLLMX1
block is accessed using a 16-bit bus. Each address increment on the bus accesses a subsequent register. As such, addresses in the
table below are incremented by 1, with each increment corresponding to a new register. All addresses not shown are reserved.


**Table** **15-69** **Description** **of** **SPIO** **Maxion** **PLLMX1** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1000|16|PLLMX1 configuration register. Used to enable the various <br>functions of MXPLLMX1.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1001|16|PLLMX1 pre-divider. Bits 7:0 used to scale input refclk.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1002|16|PLLMX1 frequency multiplier. Bits 9:0 indicate the frequency <br>multiplier integer.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1003|16|PLLMX1 control word. Bits 16:0 indicate the frequency con- <br>trol word fractional value equal to 216.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1004|16|PLLMX1 filter proportional gain. Bits 13:0 indicate the loop <br>filter proportional gain when locked.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1005|16|PLLMX1 filter integral gain. Bits 13:0 indicate the loop filter <br>integral gain when locked.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1006|16|PLLMX1 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when locked.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1007|16|PLLMX1 filter proportional gain. Bits 13:0 indicate the loop <br>filter proportional gain when not locked.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1008|16|PLLMX1 filter integral gain. Bits 13:0 indicate the loop filter <br>integral gain when not locked.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1009|16|PLLMX1 filter impulse gain. Bits 13:0 indicate the loop filter <br>impulse gain when not locked.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_100A|16|PLLMX1 locked clock count. Bits 7:0 provide the number of <br>successive locked clocks before asserting lock_detect.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_100B|16|PLLMX1 maximum phase differential. Bits 15:0 indicate <br>maximum allowed phase difference between output clock <br>and input clock before the clock is considered `locked`.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_100C|16|PLLMX1 DCO gain. Bits 11:0 indicate ratio of DCO gain to <br>reference frequency. Used for frequency acquisition.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_100D|16|PLLMX1 dither control. Bits 5:0 indicate the width and posi- <br>tion of the dither.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_100E|16|PLLMX1 post divider value. Bits 7:0 indicate the scaling <br>down factor of the divider after the PLL.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1012|16|PLLMX1 post divider 0 power-down. When bit 14 is set, the <br>output clock is disabled. All other bits are reserved.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1016|16|PLLMX1 post divider bypass. Bits 0 is the bypass enable, <br>and bit 2 is the clksel bypass. All other bits are reserved.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1017|16|PLLMX1 open loop code. Bits 10:0 provide code to drive the <br>DCO when in open loop bypass mode.|
|R_SP_PLLMX1 <br>(4 KB)|0x00_5800_1018|16|PLLMX1 manufacturing test bits. Bits 9:0 should always be <br>set to 0.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1019|16|PLLMX1 lock monitor. Bits 1:0 are the lock monitor clear and <br>sample strobe bits respectively.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_101A|16|PLLMX1 mute. Bits 3 indicates the oscillator power mode. <br>Buts 2:0 are the trim capacitance. Value depends on the fre- <br>quency setting.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1020|16|PLLMX1 oscillator configuration. Bits 1:0 are the mute force <br>and mute auto bits respectively.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1021|16|PLLMX1 phase obs. Bits 4:0 indicate the phase obs select <br>and enable.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1023|16|PLLMX1 frequency monitor. Bits 15:0 contain frequency <br>monitor enable, clk divide, clkref divide, and clock select.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1024|16|PLLMX1 frequency monitor clkref count. Bits 15:0 contain <br>frequency monitor clkref count.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1025|16|PLLMX1 frequency monitor clock count 0. Bits 15:0 contain <br>frequency monitor clock count.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1026|16|PLLMX1 frequency monitor clock count 1. Bits 15:0 contain <br>frequency monitor clock count.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1027|16|PLLMX1 DCO normalization threshold. Bits 9:0 contain fre- <br>quency threshold and iteration limits.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1028|16|PLLMX1 dynamic normalization threshold. Bits 15:0 contain <br>dynamic normalization maximum delta and interval.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1030|16|PLLMX1 lock monitor. Bits 15:0 contain lock monitor infor- <br>mation.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1031|16|PLLMX1 code acquired. Bits 15:0 contain PLLMX1 code <br>acquired information.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1032|16|PLLMX1 code loop filter.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1033|16|PLLMX1 differential slow ki normalized.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1034|16|PLLMX1 differential slow kp normalized.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1035|16|PLLMX1 differential fast ki normalized.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1036|16|PLLMX1 differential fast kp normalized.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1038|16|PLLMX1 update strobe. Setting bit 0 set causes register <br>update.|
|R_SP_PLLMX1<br>(Continued)|0x00_5800_1039|16|PLLMX1 lock detect status. Contains lock detect and fre- <br>quency monitor pass/done status.|




**15.2.3.39** **SPIO** **—** **Service** **Processor** **PCIe** **ESR** **Address** **Space** **(R_PCIE_ESR)**


Table 15-70 defines the registers for the 4-KByte R_PCIE_ESR address space shown in Table 15-36 above. All addresses not
shown are reserved.


**Table** **15-70** **Description** **of** **SPIO** **PCIE** **ESR** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_0000|32|PSHIRE_CTRL. When set, bit 2 selects the AXI data source <br>as AXI_INT_SEL, bit selects even parity, and bit 0 bypasses <br>PLL0. All other bits are reserved.|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_0004|32|PSHIRE_RESET. Reset for PCIe subsystem + Controller + <br>PHY. 0: Active, 1: Inactive. All other bits are reserved.|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_0008|32|PSHIRE_STAT. Bits 8:0 contain the PCIE Shire status for <br>PLL0, PLL lock, subsystem mode, operating mode, number <br>of uncorrectable errors, and PCIE0 wake status.|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_000C|32|INT_AXI_LO_ADDR. Address[31:0] of AXI write to convey <br>interrupts enabled by |(INT_AXI_STAT & INT_AXI_EN).|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_0010|32|INT_AXI_HI_ADDR. Address[39:32] of AXI write to convey <br>interrupts enabled by |(INT_AXI_STAT & INT_AXI_EN)|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_0014|32|INT_AXI_LO_DATA. LSB data of AXI write to convey inter- <br>rupts enabled by |(INT_AXI_STAT & INT_AXI_EN)|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_0018|32|INT_AXI_HI_DATA. MSB data of AXI write to convey inter- <br>rupts enabled by |(INT_AXI_STAT & INT_AXI_EN)|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_001C|32|INT_AXI_STAT. Bits 7:0 indicate status of edma_int. Bits <br>11:8 indicate the Status of the DMA_RD_XFER_DONE <br>count for each channel, Bits 15:12 indicate the Status of the <br>DMA_WR_XFER_DONE count for each channel. Bit 16 is <br>status of msi_ctrl_int.|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_0020|32|INT_AXI_EN. Same bit assignments as INT_AXI_STAT <br>above. When each bit is set, enables AXI writes to be gener- <br>ated. A ‘0’ disables AXI writes.|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_0024|32|INT_AXI_SET. Same bit assignments as INT_AXI_STAT <br>above. When each bit of this register is set, the correspond- <br>ing bit in IN_AXI_STAT is set. Setting any bit to 0 has no <br>effect on INT_AXI_STAT.|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_0028|32|MSI_RX_VEC. Bits 7:0 are a read-only field which contains <br>the vector captured when msi_ctrl_int was asserted, All <br>other bits are reserved.|
|R_PCIE_ESR <br>(4 KB)|0x00_5820_002C|32|NOC_INT_STAT. When set, indicates the source of the inter- <br>rupt. Bit assignments are as follows:<br>8:0: Main data NOC rounter 8:0.<br>9: Main data NOC AXI slave bridge.<br>10: Main data NOC AXI master toL3 bridge. <br>11: Main data NOC AXI master toSys bridge. <br>12: Debug NOC router.<br>13: Debug NOC bridge. <br>14: PCIe Shire NOC.|




**15.2.3.40** **SPIO** **—** **Service** **Processor** **PCIe** **PLL0** **Address** **Space** **(R_PCIE_PLL0)**


Table 15-68 defines the registers for the 4-KByte R_PCIE_PLL0 address space shown in Table 15-36 above. The PCIE PLL
block is accessed using a 16-bit bus. Each address increment on the bus accesses a subsequent register. As such, addresses in the
table below are incremented by 1, with each increment corresponding to a new register. All addresses not shown are reserved.


**Table** **15-71** **Description** **of** **SPIO** **PCIe** **PLL0** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1000|16|PCIE_PLL0 configuration register. Used to enable the vari- <br>ous functions of MXPCIE_PLL0.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1001|16|PCIE_PLL0 pre-divider. Bits 7:0 used to scale input refclk.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1002|16|PCIE_PLL0 frequency multiplier. Bits 9:0 indicate the fre- <br>quency multiplier integer.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1003|16|PCIE_PLL0 control word. Bits 16:0 indicate the frequency <br>control word fractional value equal to 216.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1004|16|PCIE_PLL0 filter proportional gain. Bits 13:0 indicate the <br>loop filter proportional gain when locked.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1005|16|PCIE_PLL0 filter integral gain. Bits 13:0 indicate the loop fil- <br>ter integral gain when locked.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1006|16|PCIE_PLL0 filter impulse gain. Bits 13:0 indicate the loop fil- <br>ter impulse gain when locked.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1007|16|PCIE_PLL0 filter proportional gain. Bits 13:0 indicate the <br>loop filter proportional gain when not locked.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1008|16|PCIE_PLL0 filter integral gain. Bits 13:0 indicate the loop fil- <br>ter integral gain when not locked.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1009|16|PCIE_PLL0 filter impulse gain. Bits 13:0 indicate the loop fil- <br>ter impulse gain when not locked.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_100A|16|PCIE_PLL0 locked clock count. Bits 7:0 provide the number <br>of successive locked clocks before asserting lock_detect.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_100B|16|PCIE_PLL0 maximum phase differential. Bits 15:0 indicate <br>maximum allowed phase difference between output clock <br>and input clock before the clock is considered `locked`.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_100C|16|PCIE_PLL0 DCO gain. Bits 11:0 indicate ratio of DCO gain <br>to reference frequency. Used for frequency acquisition.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_100D|16|PCIE_PLL0 dither control. Bits 5:0 indicate the width and <br>position of the dither.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_100E|16|PCIE_PLL0 post divider value. Bits 7:0 indicate the scaling <br>down factor of the divider after the PLL.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1012|16|PCIE_PLL0 post divider 0 power-down. When bit 14 is set, <br>the output clock is disabled. All other bits are reserved.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1016|16|PCIE_PLL0 post divider bypass. Bits 0 is the bypass enable, <br>and bit 2 is the clksel bypass. All other bits are reserved.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1017|16|PCIE_PLL0 open loop code. Bits 10:0 provide code to drive <br>the DCO when in open loop bypass mode.|
|R_PCIE_PLL0 <br>(4 KB)|0x00_5820_1018|16|PCIE_PLL0 manufacturing test bits. Bits 9:0 should always <br>be set to 0.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1019|16|PCIE_PLL0 lock monitor. Bits 1:0 are the lock monitor clear <br>and sample strobe bits respectively.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_101A|16|PCIE_PLL0 mute. Bits 3 indicates the oscillator power <br>mode. Buts 2:0 are the trim capacitance. Value depends on <br>the frequency setting.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1020|16|PCIE_PLL0 oscillator configuration. Bits 1:0 are the mute <br>force and mute auto bits respectively.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1021|16|PCIE_PLL0 phase obs. Bits 4:0 indicate the phase obs <br>select and enable.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1023|16|PCIE_PLL0 frequency monitor. Bits 15:0 contain frequency <br>monitor enable, clk divide, clkref divide, and clock select.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1024|16|PCIE_PLL0 frequency monitor clkref count. Bits 15:0 contain <br>frequency monitor clkref count.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1025|16|PCIE_PLL0 frequency monitor clock count 0. Bits 15:0 con- <br>tain frequency monitor clock count.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1026|16|PCIE_PLL0 frequency monitor clock count 1. Bits 15:0 con- <br>tain frequency monitor clock count.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1027|16|PCIE_PLL0 DCO normalization threshold. Bits 9:0 contain <br>frequency threshold and iteration limits.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1028|16|PCIE_PLL0 dynamic normalization threshold. Bits 15:0 con- <br>tain dynamic normalization maximum delta and interval.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1030|16|PCIE_PLL0 lock monitor. Bits 15:0 contain lock monitor <br>information.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1031|16|PCIE_PLL0 code acquired. Bits 15:0 contain PCIE_PLL0 <br>code acquired information.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1032|16|PCIE_PLL0 code loop filter.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1033|16|PCIE_PLL0 differential slow ki normalized.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1034|16|PCIE_PLL0 differential slow kp normalized.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1035|16|PCIE_PLL0 differential fast ki normalized.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1036|16|PCIE_PLL0 differential fast kp normalized.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1038|16|PCIE_PLL0 update strobe. Setting bit 0 set causes register <br>update.|
|R_PCIE_PLL0<br>(Continued)|0x00_5820_1039|16|PCIE_PLL0 lock detect status. Contains lock detect and fre- <br>quency monitor pass/done status.|




**15.2.3.41** **SPIO** **—** **Service** **Processor** **PCIe** **APB** **Subsystem** **Address** **Space** **(R_PCIE_APB_SUBSYS)**


Table 15-72 defines the registers for the 4-KByte R_PCIE_APB_SUBSYS address space shown in Table 15-36 above.


**Table** **15-72** **Description** **of** **PCIe** **APB** **Subsystem** **Memory** **Space**










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE_APB_SUBSYS <br>(2 MB)|**PCIe** **Controller** **0** **Subsystem** **Registers**|**PCIe** **Controller** **0** **Subsystem** **Registers**|**PCIe** **Controller** **0** **Subsystem** **Registers**|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0000 - <br>0x00_5840_04F|32|Reserved.|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0050|32|APB_Slave.subsystem.PE0_GEN_CTRL_1|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0054|32|APB_Slave.subsystem.PE0_GEN_CTRL_2|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0058|32|APB_Slave.subsystem.PE0_GEN_CTRL_3|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_005C|32|APB_Slave.subsystem.PE0_GEN_CTRL_4|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0060|32|APB_Slave.subsystem.PE0_PM_CTRL|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0064|32|APB_Slave.subsystem.PE0_PM_STS|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0070|32|APB_Slave.subsystem.PE0_TX_MSG_HDR_1|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0074|32|APB_Slave.subsystem.PE0_TX_MSG_HDR_2|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0078|32|APB_Slave.subsystem.PE0_TX_MSG_HDR_3|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_007C|32|APB_Slave.subsystem.PE0_TX_MSG_HDR_4|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0080|32|APB_Slave.subsystem.PE0_TX_MSG_REQ|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0088|32|APB_Slave.subsystem.PE0_RX_MSG_DATA_1|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_008C|32|APB_Slave.subsystem.PE0_RX_MSG_DATA_2|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0090|32|APB_Slave.subsystem.PE0_RX_MSG_HDR_1|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0094|32|APB_Slave.subsystem.PE0_RX_MSG_HDR_2|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_0098|32|APB_Slave.subsystem.PE0_RX_MSG_HDR_3|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_009C|32|APB_Slave.subsystem.PE0_RX_MSG_HDR_4|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00A0|32|APB_Slave.subsystem.PE0_RX_MSG_STS|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00A4|32|APB_Slave.subsystem.PE0_RX_MSG_CAP_CTRL|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00A8|32|APB_Slave.subsystem.PE0_RX_MSG_INT_CTRL|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00B0|32|APB_Slave.subsystem.PE0_LINK_DBG_1|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00B4|32|APB_Slave.subsystem.PE0_LINK_DBG_2|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00E0|32|APB_Slave.subsystem.PE0_ERR_STS|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00E4|32|APB_Slave.subsystem.PE0_ERR_INT_CTRL|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00E8|32|APB_Slave.subsystem.PE0_INT_STS|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00EC|32|APB_Slave.subsystem.PE0_MSI_GEN_CTRL|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00F0|32|APB_Slave.subsystem.PE0_FSM_TRACK_1|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00F4|32|APB_Slave.subsystem.PE0_FSM_TRACK_2|
|R_PCIE_APB_SUBSYS <br>(2 MB)|0x00_5840_00F8|32|APB_Slave.subsystem.PE0_FSM_TRACK_3|




**Table** **15-72** **Description** **of** **PCIe** **APB** **Subsystem** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE_APB_SUBSYS<br>(Continued)|**PCIe** **Controller** **1** **Subsystem** **Registers**|**PCIe** **Controller** **1** **Subsystem** **Registers**|**PCIe** **Controller** **1** **Subsystem** **Registers**|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0250|32|APB_Slave.subsystem.PE1_GEN_CTRL_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0254|32|APB_Slave.subsystem.PE1_GEN_CTRL_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0258|32|APB_Slave.subsystem.PE1_GEN_CTRL_3|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_025C|32|APB_Slave.subsystem.PE1_GEN_CTRL_4|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0260|32|APB_Slave.subsystem.PE1_PM_CTRL|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0264|32|APB_Slave.subsystem.PE1_PM_STS|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0270|32|APB_Slave.subsystem.PE1_TX_MSG_HDR_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0274|32|APB_Slave.subsystem.PE1_TX_MSG_HDR_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0278|32|APB_Slave.subsystem.PE1_TX_MSG_HDR_3|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_027C|32|APB_Slave.subsystem.PE1_TX_MSG_HDR_4|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0280|32|APB_Slave.subsystem.PE1_TX_MSG_REQ|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0288|32|APB_Slave.subsystem.PE1_RX_MSG_DATA_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_028C|32|APB_Slave.subsystem.PE1_RX_MSG_DATA_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0290|32|APB_Slave.subsystem.PE1_RX_MSG_HDR_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0294|32|APB_Slave.subsystem.PE1_RX_MSG_HDR_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0298|32|APB_Slave.subsystem.PE1_RX_MSG_HDR_3|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_029C|32|APB_Slave.subsystem.PE1_RX_MSG_HDR_4|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02A0|32|APB_Slave.subsystem.PE1_RX_MSG_STS|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02A4|32|APB_Slave.subsystem.PE1_RX_MSG_CAP_CTRL|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02A8|32|APB_Slave.subsystem.PE1_RX_MSG_INT_CTRL|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02B0|32|APB_Slave.subsystem.PE1_LINK_DBG_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02B4|32|APB_Slave.subsystem.PE1_LINK_DBG_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02E0|32|APB_Slave.subsystem.PE1_ERR_STS|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02E4|32|APB_Slave.subsystem.PE1_ERR_INT_CTRL|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02E8|32|APB_Slave.subsystem.PE1_INT_STS|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02EC|32|APB_Slave.subsystem.PE1_MSI_GEN_CTRL|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02F0|32|APB_Slave.subsystem.PE1_FSM_TRACK_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02F4|32|APB_Slave.subsystem.PE1_FSM_TRACK_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_02F8|32|APB_Slave.subsystem.PE1_FSM_TRACK_3|
|R_PCIE_APB_SUBSYS<br>(Continued)|**PCIe** **Subsystem** **General** **Control** **Registers**|**PCIe** **Subsystem** **General** **Control** **Registers**|**PCIe** **Subsystem** **General** **Control** **Registers**|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0E00|32|APB_Slave.subsystem.PCIE_SUBSYSTEM_VERSION|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0E04|32|APB_Slave.subsystem.APB_CLKFREQ_TIMEOUT|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_0E4C|32|APB_Slave.subsystem.SS_RST_CTRL_1|




**Table** **15-72** **Description** **of** **PCIe** **APB** **Subsystem** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE_APB_SUBSYS<br>(Continued)|**PHY** **Control** **Registers**|**PHY** **Control** **Registers**|**PHY** **Control** **Registers**|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1000|32|APB_Slave.subsystem.PCIE_PHY_COMMON_CTRL|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1010|32|APB_Slave.subsystem.PCIE_PHY0_GEN_CTRL_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1014|32|APB_Slave.subsystem.PCIE_PHY0_GEN_CTRL_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1018|32|APB_Slave.subsystem.PCIE_PHY0_MPLLA_CTRL|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_101C|32|APB_Slave.subsystem.PCIE_PHY0_MPLLB_CTRL|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1020|32|APB_Slave.subsystem.PCIE_PHY1_GEN_CTRL_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1024|32|APB_Slave.subsystem.PCIE_PHY1_GEN_CTRL_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1028|32|APB_Slave.subsystem.PCIE_PHY1_MPLLA_CTRL|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_102C|32|APB_Slave.subsystem.PCIE_PHY1_MPLLB_CTRL|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1090|32|APB_Slave.subsystem.PCIE_PHY_MPLLA_CTRL_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1094|32|APB_Slave.subsystem.PCIE_PHY_MPLLA_CTRL_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1098|32|APB_Slave.subsystem.PCIE_PHY_MPLLA_CTRL_3|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_109C|32|APB_Slave.subsystem.PCIE_PHY_MPLLA_CTRL_4|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10A0|32|APB_Slave.subsystem.PCIE_PHY_MPLLA_CTRL_5|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10A4|32|APB_Slave.subsystem.PCIE_PHY_MPLLA_CTRL_6|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10A8|32|APB_Slave.subsystem.PCIE_PHY_MPLLA_CTRL_7|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10B0|32|APB_Slave.subsystem.PCIE_PHY_MPLLB_CTRL_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10B4|32|APB_Slave.subsystem.PCIE_PHY_MPLLB_CTRL_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10B8|32|APB_Slave.subsystem.PCIE_PHY_MPLLB_CTRL_3|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10BC|32|APB_Slave.subsystem.PCIE_PHY_MPLLB_CTRL_4|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10C0|32|APB_Slave.subsystem.PCIE_PHY_MPLLB_CTRL_5|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10C4|32|APB_Slave.subsystem.PCIE_PHY_MPLLB_CTRL_6|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10C8|32|APB_Slave.subsystem.PCIE_PHY_MPLLB_CTRL_7|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10D0|32|APB_Slave.subsystem.PCIE_PHY_EXT_GEN_CTRL_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10D4|32|APB_Slave.subsystem.PCIE_PHY_EXT_GEN_CTRL_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10D8|32|APB_Slave.subsystem.PCIE_PHY1_MODE1_LANE_CTRL|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10E0|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN1_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10E4|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN1_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10EC|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN1_4|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10F0|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN2_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10F4|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN2_2|




**Table** **15-72** **Description** **of** **PCIe** **APB** **Subsystem** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10F8|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN2_3|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_10FC|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN2_4|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1100|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN3_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1104|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN3_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1108|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN3_3|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_110C|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN3_4|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1110|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN4_1|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1114|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN4_2|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1118|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN4_3|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_111C|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN4_4|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1120|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN1_5|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1124|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN2_5|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_1128|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN3_5|
|R_PCIE_APB_SUBSYS<br>(Continued)|0x00_5840_112C|32|APB_Slave.subsystem.PCIE_PHY_EXT_RX_CTRL_GEN4_5|




**15.2.3.42** **SPIO** **—** **Service** **Processor** **Low-Power** **DDR** **Memory** **Address** **Space** **(R_SHIRE_LPDDR)**


The SHIRE_LPDDR is a 512 MB space that maps to address spaces 0x00_6000_0000 to 0x00_7FFF_FFFF. The SHIRE_LPDDR
is an internal IP controller block that contains configuration registers used to communicate with all 16 DDR controllers, as well
as the PLL registers for all Memshires. As such, this space is comprised of eight 64 MB contiguous blocks. It functions as the
Regbus for the DDR controllers, allowing each controller to communicate with the others.


The registers in this space are set by the boot code at reset and should not need to be accessed by the user. If access to these registers is required, please contact Esperanto for more information on this address space.

