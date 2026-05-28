#### **15.1 I/O Region Layout**

The I/O region of the ET-SoC-1 address space is accessible by the Service Processor, Maxion cores, and also to other agents in
the platform, if they have been granted access permission to this region through the memory protections ( _mprot)_ register. The
first 256 MB of the I/O region are used by the Maxion devices, while the upper 512 MB contain the Mailbox region as shown in
Table 15-2.


**Table** **15-2** **I/O** **Region** **Memory** **Layout**













|Region Name|Region Size Range|Col3|Starting Address|Ending Address|Overall<br>Region Size|
|---|---|---|---|---|---|
|<br>**Region** **Name**|**From**|**To**|**To**|**To**|**To**|
|Maxion Cores|0G|0.25G|0x00_0000_0000|0x00_0FFF_FFFF|0.25G|
|Peripherals|0.25G|0.5G|0x00_1000_0000|0x00_1FFF_FFFF|0.25G|
|Mailbox|0.5G|1G|0x00_2000_0000|0x00_3FFF_FFFF|0.5G|


**15.1.1** **Maxion** **Shire** **Subregion** **Map**


Table 15-3 shows the Maxion internal subregions of the I/O region. It is only accessible from the Maxion cores and the Service
Processor, except the R_MX_CLINT region, which can also be accessed from the Minions and the host through PCIe.


Table 15-5 shows the elements contained within each of these subregions.


**Table** **15-3** **Maxion** **Shire** **Subregion** **Memory** **Layout**














|Subregion Name|Region Description|Starting Address|Ending Address|Overall<br>Region Size|
|---|---|---|---|---|
|R_MX_DBG_CTL|ET-Maxion debug control|0x00_0000_0000|0x00_0000_0FFF|4K|
|R_MX_ERR_DEV|ET-Maxion error|0x00_0000_3000|0x00_0000_3FFF|4K|






















|Subregion Name|Region Description|Starting Address|Ending Address|Overall<br>Region Size|
|---|---|---|---|---|
|R_MX_ROM|ET-Maxion ROM space|0x00_0001_0000|0x00_0001_1FFF|8K|
|R_MX_Feature_CTL0|ET-Maxion Controller 0|0x00_0010_0000|0x00_0010_0FFF|4K|
|R_MX_Feature_CTL1|ET-Maxion Controller 1|0x00_0010_1000|0x00_0010_1FFF|4K|
|R_MX_Feature_CTL2|ET-Maxion Controller 2|0x00_0010_2000|0x00_0010_2FFF|4K|
|R_MX_Feature_CTL3|ET-Maxion Controller 3|0x00_0010_3000|0x00_0010_3FFF|4K|
|R_MX_SRAM_RM|ET-Maxion SRAM|0x00_0010_4000|0x00_0010_7FFF|16K|
|R_MX_BUS_ERR0|ET-Maxion bus error 0|0x00_0020_0000|0x00_0020_0FFF|4K|
|R_MX_BUS_ERR1|ET-Maxion bus error 1|0x00_0020_1000|0x00_0020_1FFF|4K|
|R_MX_BUS_ERR2|ET-Maxion bus error 2|0x00_0020_2000|0x00_0020_2FFF|4K|
|R_MX_BUS_ERR3|ET-Maxion bus error 3|0x00_0020_3000|0x00_0020_3FFF|4K|
|R_MX_GLOBAL_ATOMIC0|ET-Maxion global atomic 0|0x00_0030_0000|0x00_0030_0FFF|4K|
|R_MX_GLOBAL_ATOMIC1|ET-Maxion global atomic 1|0x00_0030_1000|0x00_0030_1FFF|4K|
|R_MX_GLOBAL_ATOMIC2|ET-Maxion global atomic 2|0x00_0030_2000|0x00_0030_2FFF|4K|
|R_MX_GLOBAL_ATOMIC3|ET-Maxion global atomic 3|0x00_0030_3000|0x00_0030_3FFF|4K|
|R_MX_CLINT|ET-Maxion core <br>level interrupt|0x00_0200_0000|0x00_0200_FFFF|64K|



Table 15-4 shows the Maxion subregion access permissions. Note that each of these spaces can only be accessed by the Service
Processor and the Maxion cores.


**Table** **15-4** **Maxion** **Subregion** **Access** **Permissions**














|Region Name|Access Permissions|Col3|Col4|Col5|Col6|
|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|**Service** <br>**Processor**|**Maxion** **Cores**|**Minion** <br>**Cores**|**Peripheral** <br>**Unit**|<br>**PCIe**|
|R_MX_DBG_CTL|Yes|Yes|No|No|No|
|R_MX_RESERVED|Yes|Yes|No|No|No|
|R_MX_RAM|Yes|Yes|No|No|No|
|R_MX_FEATURE_CTL0|Yes|Yes|No|No|No|
|R_MX_FEATURE_CTL1|Yes|Yes|No|No|No|
|R_MX_FEATURE_CTL2|Yes|Yes|No|No|No|
|R_MX_FEATURE_CTL3|Yes|Yes|No|No|No|
|R_MX_SRAM_RM|Yes|Yes|No|No|No|
|R_MX_BUS_ERR0|Yes|Yes|No|No|No|
|R_MX_BUS_ERR1|Yes|Yes|No|No|No|
|R_MX_BUS_ERR2|Yes|Yes|No|No|No|
|R_MX_BUS_ERR3|Yes|Yes|No|No|No|
|R_MX_GLOBAL_ATOMIC0|Yes|Yes|No|No|No|

















|Region Name|Access Permissions|Col3|Col4|Col5|Col6|
|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|**Service** <br>**Processor**|**Maxion** **Cores**|**Minion** <br>**Cores**|**Peripheral** <br>**Unit**|<br>**PCIe**|
|R_MX_GLOBAL_ATOMIC1|Yes|Yes|No|No|No|
|R_MX_GLOBAL_ATOMIC2|Yes|Yes|No|No|No|
|R_MX_GLOBAL_ATOMIC3|Yes|Yes|No|No|No|
|R_MX_CLINT|Yes|Yes|PMA_E1|No|Yes|


1. Conditional access. There is one PMA_E bit per Minion Shire.


Table 15-5 defines the registers in each of the subregions shown in Table 15-3 above.


**Table** **15-5** **Description** **of** **Maxion** **Shire** **Subregions**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0010|64|Debug module interface data.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0040|32|Dmi debug control register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0044|32|Dmi debug status register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0048|32|Dmi debug Hart information register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_004C|32|Dmi debug haltsum1 register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0050|32|Dmi debug hawindow select register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0054|32|Dmi debug hawindow register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0058|32|Dmi debug abstractcs register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_005C|32|Dmi debug command register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0060|32|Dmi debug abstract auto register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0080|64|Dmi debug program buffer register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0100|32|Dmi debug haltsum0 register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0104|32|Debug Hart going register. Lower 10 bits define field.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0108|32|Debug Hart resuming register. Lower 10 bits define <br>field.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_010C|32|Debug Hart exception register. Lower 10 bits define <br>field.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0300|32|Debug whereto register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0338|32|Debug abstract 0 register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_033C|32|Debug abstract 1 register.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0340|512|Debug program buffer 0.|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0380|64|Debug data|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0400|1024|0 - 1023 debug flags|
|R_MX_DBG_CTL <br>(4 KB)|0x00_0000_0800|64|Debug ROM 84 bytes. Ends at 0x00_0000_0853.|
|R_MX_RESERVED <br>(4 KB)|0x00_0000_3000|---|This is a reserved space, Any requests sent to this <br>address range return an error on the bus.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_MX_RAM <br>(8 KB)|0x00_0001_0000||The R_MX_RAM region is an 8KB RAM. There are no <br>registers in this space. It can only be accessed by the <br>service processor and the Maxion cores.|
|R_MX_FEATURE_CTL0 <br>(4 KB)|0x00_0010_0000|32|Defeature enable register for Maxion 0. Bit 0 is enable <br>bit.|
|R_MX_FEATURE_CTL0 <br>(4 KB)|0x00_0010_0004|32|Defeature control register for Maxion 0. Bits 4:0 define <br>control bits.|
|R_MX_FEATURE_CTL0 <br>(4 KB)|0x00_0010_0008|32|Defeature BTB control register for Maxion 0. Bits 2:0 <br>defined BTB control bits.|
|R_MX_FEATURE_CTL0 <br>(4 KB)|0x00_0010_000C|32|Defeature tag enable register for Maxion 0. Bit 0 is <br>enable bit.|
|R_MX_FEATURE_CTL0 <br>(4 KB)|0x00_0010_0010|32|LSRC register for Maxion 0. Bits 2:0 define control bits.|
|R_MX_FEATURE_CTL1 <br>(4 KB)|0x00_0010_1000|32|Defeature enable register for Maxion 1. Bit 0 is enable <br>bit.|
|R_MX_FEATURE_CTL1 <br>(4 KB)|0x00_0010_1004|32|Defeature control register for Maxion 1. Bits 4:0 define <br>control bits.|
|R_MX_FEATURE_CTL1 <br>(4 KB)|0x00_0010_1008|32|Defeature BTB control register for Maxion 1. Bits 2:0 <br>defined BTB control bits.|
|R_MX_FEATURE_CTL1 <br>(4 KB)|0x00_0010_100C|32|Defeature tag enable register for Maxion 1. Bit 0 is <br>enable bit.|
|R_MX_FEATURE_CTL1 <br>(4 KB)|0x00_0010_1010|32|LSRC register for Maxion 1. Bits 2:0 define control bits.|
|R_MX_FEATURE_CTL2 <br>(4 KB)|0x00_0010_2000|32|Defeature enable register for Maxion 2. Bit 0 is enable <br>bit.|
|R_MX_FEATURE_CTL2 <br>(4 KB)|0x00_0010_2004|32|Defeature control register for Maxion 2. Bits 4:0 define <br>control bits.|
|R_MX_FEATURE_CTL2 <br>(4 KB)|0x00_0010_2008|32|Defeature BTB control register for Maxion 2. Bits 2:0 <br>defined BTB control bits.|
|R_MX_FEATURE_CTL2 <br>(4 KB)|0x00_0010_200C|32|Defeature tag enable register for Maxion 2. Bit 0 is <br>enable bit.|
|R_MX_FEATURE_CTL2 <br>(4 KB)|0x00_0010_2010|32|LSRC register for Maxion 2. Bits 2:0 define control bits.|
|R_MX_FEATURE_CTL3 <br>(4 KB)|0x00_0010_3000|32|Defeature enable register for Maxion 3. Bit 0 is enable <br>bit.|
|R_MX_FEATURE_CTL3 <br>(4 KB)|0x00_0010_3004|32|Defeature control register for Maxion 3. Bits 4:0 define <br>control bits.|
|R_MX_FEATURE_CTL3 <br>(4 KB)|0x00_0010_3008|32|Defeature BTB control register for Maxion 3. Bits 2:0 <br>defined BTB control bits.|
|R_MX_FEATURE_CTL3 <br>(4 KB)|0x00_0010_300C|32|Defeature tag enable register for Maxion 3. Bit 0 is <br>enable bit.|
|R_MX_FEATURE_CTL3 <br>(4 KB)|0x00_0010_3010|32|LSRC register for Maxion 3. Bits 2:0 define control bits.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_MX_SRAM_RM <br>(16 KB)|0x00_0010_4000|64|sacrls_config. Configuration bits for SACRLS SRAM’s. <br>Bits 17:0 control read and write margins, bias control, <br>etc. This register is accessible only by the Service Pro- <br>cessor and the Maxion cores.|
|R_MX_SRAM_RM <br>(16 KB)|0x00_0010_4008|64|sadcls_config. Configuration bits for SADCLS SRAM’s. <br>Bits 17:0 control read and write margins, bias control, <br>etc. This register is accessible only by the Service Pro- <br>cessor and the Maxion cores.|
|R_MX_SRAM_RM <br>(16 KB)|0x00_0010_4010|64|saduls_config. Configuration bits for SADULS SRAM’s. <br>Bits 17:0 control read and write margins, bias control, <br>etc. This register is accessible only by the Service Pro- <br>cessor and the Maxion cores.|
|R_MX_SRAM_RM <br>(16 KB)|0x00_0010_4018|64|sadrls_config. Configuration bits for SADRLS SRAM’s. <br>Bits 17:0 control read and write margins, bias control, <br>etc. This register is accessible only by the Service Pro- <br>cessor and the Maxion cores.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0000|64|Maxion 0 current value. Value stored in lower 40 bits of <br>register.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0008|8|Maxion 0 error cause. Lower 5 bits of register encode <br>error cause.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0010|32|Maxion 0 accrued error. Bits 3:1, 10:8, and 24:20 map <br>to one of the 24 error causes as an accrued error.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0018|32|Maxion 0 overflow error. Bits 3:1, 10:8, and 24:20 map <br>to one of the 24 error causes as an overflow error.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0020|32|Maxion 0 error enable error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes to enable the error to <br>occur.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0028|32|Maxion 0 PLIC interrupt error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes as a PLIC interrupt.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0030|32|Maxion 0 local interrupt error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes as a local interrupt.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0038|32|Maxion 0 MCE counter 1 mask error. Bits 3:1, 10:8, <br>and 24:20 map to one of the 24 error causes as a <br>counter 1 mask error.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0040|32|Maxion 0 MCE counter 2 mask error. Bits 3:1, 10:8, <br>and 24:20 map to one of the 24 error causes as a <br>counter 2 mask error.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0048|32|Maxion 0 MCE counter 1_0, 1.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0050|32|Maxion 0 MCE counter 2_0, 1.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0058|64|Maxion 0 force value. Lower 40 bits contain value.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0060|64|Maxion 0 force MCE. Lower 5 bits encode force value.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0068|64|Maxion 0 selected value. Lower 40 bits contain value.|
|R_MX_BUS_ERR0 <br>(4 KB)|0x00_0020_0070|64|Maxion 0 selected index. Lower 5 bits encode index <br>value.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1000|64|Maxion 1 current value. Value stored in lower 40 bits of <br>register.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1008|8|Maxion 1 error cause. Lower 5 bits of register encode <br>error cause.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1010|32|Maxion 1 accrued error. Bits 3:1, 10:8, and 24:20 map <br>to one of the 24 error causes as an accrued error.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1018|32|Maxion 1 overflow error. Bits 3:1, 10:8, and 24:20 map <br>to one of the 24 error causes as an overflow error.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1020|32|Maxion 1 error enable error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes to enable the error to <br>occur.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1028|32|Maxion 1 PLIC interrupt error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes as a PLIC interrupt.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1030|32|Maxion 1 local interrupt error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes as a local interrupt.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1038|32|Maxion 1 MCE counter 1 mask error. Bits 3:1, 10:8, <br>and 24:20 map to one of the 24 error causes as a <br>counter 1 mask error.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1040|32|Maxion 1 MCE counter 2 mask error. Bits 3:1, 10:8, <br>and 24:20 map to one of the 24 error causes as a <br>counter 2 mask error.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1048|32|Maxion 1 MCE counter 1_0, 1.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1050|32|Maxion 1 MCE counter 2_0, 1.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1058|64|Maxion 1 force value. Lower 40 bits contain value.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1060|64|Maxion 1 force MCE. Lower 5 bits encode force value.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1068|64|Maxion 1 selected value. Lower 40 bits contain value.|
|R_MX_BUS_ERR1 <br>(4 KB)|0x00_0020_1070|64|Maxion 1 selected index. Lower 5 bits encode index <br>value.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2000|64|Maxion 2 current value. Value stored in lower 40 bits of <br>register.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2008|8|Maxion 2 error cause. Lower 5 bits of register encode <br>error cause.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2010|32|Maxion 2 accrued error. Bits 3:1, 10:8, and 24:20 map <br>to one of the 24 error causes as an accrued error.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2018|32|Maxion 2 overflow error. Bits 3:1, 10:8, and 24:20 map <br>to one of the 24 error causes as an overflow error.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2020|32|Maxion 2 error enable error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes to enable the error to <br>occur.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2028|32|Maxion 2 PLIC interrupt error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes as a PLIC interrupt.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2030|32|Maxion 2 local interrupt error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes as a local interrupt.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2038|32|Maxion 2 MCE counter 1 mask error. Bits 3:1, 10:8, <br>and 24:20 map to one of the 24 error causes as a <br>counter 1 mask error.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2040|32|Maxion 2 MCE counter 2 mask error. Bits 3:1, 10:8, <br>and 24:20 map to one of the 24 error causes as a <br>counter 2 mask error.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2048|32|Maxion 2 MCE counter 1_0, 1.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2050|32|Maxion 2 MCE counter 2_0, 1.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2058|64|Maxion 2 force value. Lower 40 bits contain value.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2060|64|Maxion 2 force MCE. Lower 5 bits encode force value.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2068|64|Maxion 2 selected value. Lower 40 bits contain value.|
|R_MX_BUS_ERR2 <br>(4 KB)|0x00_0020_2070|64|Maxion 2 selected index. Lower 5 bits encode index <br>value.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3000|64|Maxion 3 current value. Value stored in lower 40 bits of <br>register.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3008|8|Maxion 3 error cause. Lower 5 bits of register encode <br>error cause.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3010|32|Maxion 3 accrued error. Bits 3:1, 10:8, and 24:20 map <br>to one of the 24 error causes as an accrued error.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3018|32|Maxion 3 overflow error. Bits 3:1, 10:8, and 24:20 map <br>to one of the 24 error causes as an overflow error.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3020|32|Maxion 3 error enable error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes to enable the error to <br>occur.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3028|32|Maxion 3 PLIC interrupt error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes as a PLIC interrupt.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3030|32|Maxion 3 local interrupt error. Bits 3:1, 10:8, and 24:20 <br>map to one of the 24 error causes as a local interrupt.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3038|32|Maxion 3 MCE counter 1 mask error. Bits 3:1, 10:8, <br>and 24:20 map to one of the 24 error causes as a <br>counter 1 mask error.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3040|32|Maxion 3 MCE counter 2 mask error. Bits 3:1, 10:8, <br>and 24:20 map to one of the 24 error causes as a <br>counter 2 mask error.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3048|32|Maxion 3 MCE counter 1_0, 1.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3050|32|Maxion 3 MCE counter 2_0, 1.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3058|64|Maxion 3 force value. Lower 40 bits contain value.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3060|64|Maxion 3 force MCE. Lower 5 bits encode force value.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3068|64|Maxion 3 selected value. Lower 40 bits contain value.|
|R_MX_BUS_ERR3 <br>(4 KB)|0x00_0020_3070|64|Maxion 3 selected index. Lower 5 bits encode index <br>value.|
|R_MX_GLOBAL_ATOMIC0 <br>(4 KB)|0x00_0030_0000|64|Maxion 0 atomic request address.|
|R_MX_GLOBAL_ATOMIC0 <br>(4 KB)|0x00_0030_0008|64|Maxion 0 atomic request data.|
|R_MX_GLOBAL_ATOMIC0 <br>(4 KB)|0x00_0030_0010|8|Maxion 0 atomic request operation.|
|R_MX_GLOBAL_ATOMIC0 <br>(4 KB)|0x00_0030_0020|64|Maxion 0 atomic response data.|
|R_MX_GLOBAL_ATOMIC1 <br>(4 KB)|0x00_0030_1000|64|Maxion 1 atomic request address.|
|R_MX_GLOBAL_ATOMIC1 <br>(4 KB)|0x00_0030_1008|64|Maxion 1 atomic request data.|
|R_MX_GLOBAL_ATOMIC1 <br>(4 KB)|0x00_0030_1010|8|Maxion 1 atomic request operation.|
|R_MX_GLOBAL_ATOMIC1 <br>(4 KB)|0x00_0030_1020|64|Maxion 1 atomic response data.|
|R_MX_GLOBAL_ATOMIC2 <br>(4 KB)|0x00_0030_2000|64|Maxion 2 atomic request address.|
|R_MX_GLOBAL_ATOMIC2 <br>(4 KB)|0x00_0030_2008|64|Maxion 2 atomic request data.|
|R_MX_GLOBAL_ATOMIC2 <br>(4 KB)|0x00_0030_2010|8|Maxion 2 atomic request operation.|
|R_MX_GLOBAL_ATOMIC2 <br>(4 KB)|0x00_0030_2020|64|Maxion 2 atomic response data.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_MX_GLOBAL_ATOMIC3 <br>(4 KB)|0x00_0030_3000|64|Maxion 3 atomic request address.|
|R_MX_GLOBAL_ATOMIC3 <br>(4 KB)|0x00_0030_3008|64|Maxion 3 atomic request data.|
|R_MX_GLOBAL_ATOMIC3 <br>(4 KB)|0x00_0030_3010|8|Maxion 3 atomic request operation.|
|R_MX_GLOBAL_ATOMIC3 <br>(4 KB)|0x00_0030_3020|64|Maxion 3 atomic response data.|
|R_MX_CLINT <br>(64 KB)|0x00_0200_0000|32|Hart 0 interrupt pending bit. Bit 0 is valid bit. (msip0)|
|R_MX_CLINT <br>(64 KB)|0x00_0200_0004|32|Hart 1 interrupt pending bit. Bit 0 is valid bit. (msip1)|
|R_MX_CLINT <br>(64 KB)|0x00_0200_0008|32|Hart 2 interrupt pending bit. Bit 0 is valid bit. (msip2)|
|R_MX_CLINT <br>(64 KB)|0x00_0200_000C|32|Hart 3 interrupt pending bit. Bit 0 is valid bit. (msip3)|
|R_MX_CLINT <br>(64 KB)|0x00_0200_4000|64|Hart 0 timer compare value (mtimecmp0). Compared to <br>the value in mtime.|
|R_MX_CLINT <br>(64 KB)|0x00_0200_4008|64|Hart 1 timer compare value (mtimecmp1). Compared to <br>the value in mtime.|
|R_MX_CLINT <br>(64 KB)|0x00_0200_4010|64|Hart 2 timer compare value (mtimecmp2). Compared to <br>the value in mtime.|
|R_MX_CLINT <br>(64 KB)|0x00_0200_4018|64|Hart 3 timer compare value (mtimecmp3). Compared to <br>the value in mtime.|
|R_MX_CLINT <br>(64 KB)|0x00_0200_BFF8|64|Timer register. Compared to the values in mtimecmp 0 <br>- 3. When the compare is valid, the corresponding msip <br>bit is set.|



**15.1.2** **Peripheral** **Subregion** **Map**


Table 15-3 shows the various regions used to access the system peripherals. Each of these address spaces is defined in the following subsections.


**Table** **15-6** **Peripheral** **Subregion** **Memory** **Layout**











|Region Name|Starting Address|Ending Address|Overall Region<br>Size|
|---|---|---|---|
|R_PU_PLIC|0x00_1000_0000|0x00_11FF_FFFF|32M|
|R_PU_I2C|0x00_1200_0000|0x00_1200_0FFF|4K|
|R_PU_SPI|0x00_1200_1000|0x00_1200_1FFF|4K|
|R_PU_UART|0x00_1200_2000|0x00_1200_2FFF|4K|
|R_PU_GPIO|0x00_1200_3000|0x00_1200_3FFF|4K|
|R_PU_WDT|0x00_1200_4000|0x00_1200_4FFF|4K|
|R_PU_TIMER|0x00_1200_5000|0x00_1200_5FFF|4K|
|R_PU_I3C|0x00_1200_6000|0x00_1200_6FFF|4K|
|R_PU_UART1|0x00_1200_7000|0x00_1200_7FFF|4K|
|R_PU_USB0_RELOC|0x00_1200_8000|0x00_1200_8FFF|4K|
|R_PU_USB1_RELOC|0x00_1200_9000|0x00_1200_9FFF|4K|
|R_PU_DMA_RELOC|0x00_1200_A000|0x00_1200_AFFF|4K|
|R_PU_STATIC|0x00_1400_0000|0x00_1403_FFFF|256K|
|R_PU_USB0|0x00_1800_0000|0x00_1803_FFFF|256K|
|R_PU_USB1|0x00_1804_0000|0x00_1807_FFFF|256K|
|R_PU_EMMC_CFG|0x00_1808_0000|0x00_1808_1FFF|8K|
|R_PU_DMA_CFG|0x00_1808_2000|0x00_1808_2FFF|4K|


Table 15-7 shows the peripheral subregion access permissions. Note that each of these spaces can only be accessed by the Service Processor, the Maxion cores, and the Minion.


**Table** **15-7** **Peripheral** **Subregion** **Access** **Permissions**














|Region Name|Access Permissions|Col3|Col4|Col5|Col6|
|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|**Service** <br>**Processor**|**Maxion** **Cores**|**Minion** <br>**Cores**|**Peripheral** <br>**Unit**|<br>**PCIe**|
|R_PU_PLIC|Yes|Yes|PMA_E1|No|No|
|R_PU_I2C|Yes|Yes|PMA_E|No|No|
|R_PU_SPI|Yes|Yes|PMA_E|No|No|
|R_PU_UART|Yes|Yes|PMA_E|No|No|
|R_PU_GPIO|Yes|Yes|PMA_E|No|No|
|R_PU_WDT|Yes|Yes|PMA_E|No|No|
|R_PU_TIMER|Yes|Yes|PMA_E|No|No|
|R_PU_I3C|Yes|Yes|PMA_E|No|No|

















|Region Name|Access Permissions|Col3|Col4|Col5|Col6|
|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|**Service** <br>**Processor**|**Maxion** **Cores**|**Minion** <br>**Cores**|**Peripheral** <br>**Unit**|<br>**PCIe**|
|R_PU_UART1|Yes|Yes|PMA_E|No|No|
|R_PU_USB0_RELOC|Yes|Yes|PMA_E|No|No|
|R_PU_USB1_RELOC|Yes|Yes|PMA_E|No|No|
|R_PU_DMA_RELOC|Yes|Yes|PMA_E|No|No|
|R_PU_STATIC|Yes|Yes|PMA_E|No|No|
|R_PU_USB0|Yes|Yes|PMA_E|No|No|
|R_PU_USB1|Yes|Yes|PMA_E|No|No|
|R_PU_EMMC_CFG|Yes|Yes|PMA_E|No|No|
|R_PU_DMA_CFG|Yes|Yes|PMA_E|No|No|


1. Conditional access. There is one PMA_E bit per Minion Shire.




