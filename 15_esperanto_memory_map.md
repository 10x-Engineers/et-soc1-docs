### **15 Esperanto Memory Map**

The Esperanto ET-SoC-1 uses 40 bits of physical address which define a 1 TByte addressing space organized in different
regions, as shown in the Table 15-1:


**Table** **15-1** **Esperanto** **ET-SoC-1** **Main** **Memory** **Map**













|Region Name|Region Size Range|Col3|Starting Address|Ending Address|Overall<br>Region Size|
|---|---|---|---|---|---|
|<br>**Region** **Name**|**From**|**To**|**To**|**To**|**To**|
|I/O|0G|1G|0x00_0000_0000|0x00_3FFF_FFFF|1G|
|Service Processor|1G|2G|0x00_4000_0000|0x00_7FFF_FFFF|1G|
|Scratchpad|2G|4G|0x00_8000_0000|0x00_FFFF_FFFF|2G|
|Esperanto System Registers|4G|8G|0x01_0000_0000|0x01_FFFF_FFFF|4G|
|Reserved|8G|256G|0x02_0000_0000|0x3F_FFFF_FFFF|48G|
|PCIe|256G|512G|0x40_0000_0000|0x7F_FFFF_FFFF|256G|
|DRAM|512G|1T|0x80_0000_0000|0xFF_FFFF_FFFF|512G|


Each of these region is further subdivided into smaller regions that are explained in the following subsections. In addition, different agents of the design (ET-Minion cores, ET-Maxion cores, Service Processor (SP) etc. have different access permissions to
each of these memory regions. As defined in the RISC-V specification, if a hart attempts to access a region of memory where it
does not have permissions based on the type of access performed, or attempts to access a reserved region of memory, then an
_Access Fault_ exception is generated.


Each region listed in Table 15-1 is further defined below.

- **I/O region** : The I/O region contains the agents listed below. Note that firmware can disable ET-Minion access to this
region on a per-Shire basis. Therefore, if access is disabled to a given Shire, it is disabled for all 32 ET-Minion cores in that
Shire. For more information, refer to Section 15.1 “I/O Region Layout”.


     - Maxion cores


     - USB, UART, SPI, I2C, I3C


     - Mailbox buffers

- **Service Processor (SP) region** : This area is private to the Service Processor. No other agent in the platform can access it.
This area holds interfaces for multiple peripherals. For more information, refer to Section 15.2 “Service Processor Region”.


     - USB, UART, SPI, I2C, I3C


     - PLLs


     - PVT controllers


     - Mappings to reach the configuration registers for LPDDR4X, PCIe and Debug components.

- **Scratchpad region:** This region maps the union of all shire cache’s L2 scratchpad areas. Any Minion, Maxion or the Service
Processor can read and write to any of the scratchpads in the system. For more information, refer to Section
15.3 “Scratchpad Subregion Layout”.




**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

 - **Esperanto System Registers (ESR) Region** : This region maps all the Esperanto-defined platform system registers, which
control a variety of different functions, from reset to prefetching options. Note that this area contains only the Esperantospecific (ESR) registers. Third-party IP registers (such as LPDDR, PCIe, etc) are NOT included in the ESR region. For
more information, refer to Section 15.4 “Esperanto System Register (ESR) Subregion Layout”.

 - **PCIe Region** : The PCIe region includes the following areas:


     - Window into the host: This region, if properly enabled through the PCIe configuration space, will allow any agent
in the system, with the appropriate access permissions, to read and write to/from the host memory space.


     - PCIe config space: is also located here in an aligned 256MB region.


     - PCIe Endpoint space: When ET-SoC-1 acts as PCIe root, this region allows access to the devices connected to the
ET-SoC-1 root.


For more information, refer to Section 15.5 “PCIe Memory Region”.

 - **DDR Region** : This region is used to map all the available DDR memory in the platform. It is further subdivided into
special usage sub-regions as described later in this document. Note that different products based on ETSoC can have
between 8G and 32G of installed DRAM. For more details regarding the configuration and restrictions see the DRAM
region section.


Each agent in the platform capable of generating a read/write request may have different permissions to the regions defined
above as described in the Physical Memory Attributes and Other Access restrictions section. For more information, refer to
Section 15.6 “DRAM Region”.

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



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-3** **Maxion** **Shire** **Subregion** **Memory** **Layout** **(Continued)**


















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



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-4** **Maxion** **Subregion** **Access** **Permissions** **(Continued)**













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



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-5** **Description** **of** **Maxion** **Shire** **Subregions** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-5** **Description** **of** **Maxion** **Shire** **Subregions** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-5** **Description** **of** **Maxion** **Shire** **Subregions** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-5** **Description** **of** **Maxion** **Shire** **Subregions** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-5** **Description** **of** **Maxion** **Shire** **Subregions** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-5** **Description** **of** **Maxion** **Shire** **Subregions** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**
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



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-7** **Peripheral** **Subregion** **Access** **Permissions** **(Continued)**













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



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.1** **Peripheral** **Subregion** **—** **Platform** **Level** **Interrupt** **Controller** **Address** **Space** **(R_PU_PLIC)**


Table 15-8 defines the registers for the 32-MByte R_PU_PLIC address space shown in Table 15-6 above.


**Table** **15-8** **Description** **of** **PLIC** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0000|32|Priority for PU PLIC interrupt source 0. Because source 0 <br>is the special “never interrupt” source, its priority is hard- <br>wired to 0.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0004|32|Priority for PU PLIC interrupt source 1 — I2C.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0008|32|Priority for PU PLIC interrupt source 2 — SPI.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_000C|32|Priority for PU PLIC interrupt source 3 — UART0.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0010|32|Priority for PU PLIC interrupt source 4 — GPIO flag.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0014|32|Priority for PU PLIC interrupt source 5 — Watchdog timer.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0018|32|Priority for PU PLIC interrupt source 6 — Timer 0.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_001C|32|Priority for PU PLIC interrupt source 7 — Timer 1.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0020|32|Priority for PU PLIC interrupt source 8 — Timer 2.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0024|32|Priority for PU PLIC interrupt source 9 — Timer 3.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0028|32|Priority for PU PLIC interrupt source 10 — Timer 4.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_002C|32|Priority for PU PLIC interrupt source 11 — Timer 5.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0030|32|Priority for PU PLIC interrupt source 12 — Timer 6.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0034|32|Priority for PU PLIC interrupt source 13 — Timer 7.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0038|32|Priority for PU PLIC interrupt source 14 — I3C|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_003C|32|Priority for PU PLIC interrupt source 15 — UART1|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0040|32|Priority for PU PLIC interrupt source 16 — PCIe 0 DMA <br>done 0|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-8** **Description** **of** **PLIC** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0044|32|Priority for PU PLIC interrupt source 17 — PCIe 0 DMA <br>done 1|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0048|32|Priority for PU PLIC interrupt source 18 — PCIe 0 DMA <br>done 2|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_004C|32|Priority for PU PLIC interrupt source 19 — PCIe 0 DMA <br>done 3|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0050|32|Priority for PU PLIC interrupt source 20 — PCIe 0 DMA <br>done 4|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0054|32|Priority for PU PLIC interrupt source 21 — PCIe 0 DMA <br>done 5|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0058|32|Priority for PU PLIC interrupt source 22 — PCIe 0 DMA <br>done 6|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_005C|32|Priority for PU PLIC interrupt source 23 — PCIe 0 DMA <br>done 7|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0060|32|Priority for PU PLIC interrupt source 24 — PCIe MSI con- <br>trol|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0064|32|Priority for PU PLIC interrupt source 25 — USB 0 control|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0068|32|Priority for PU PLIC interrupt source 26 — USB 1 control|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_006C|32|Priority for PU PLIC interrupt source 27 — PU DMA|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0070|32|Priority for PU PLIC interrupt source 28 — eMMC memory|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0074|32|Priority for PU PLIC interrupt source 29 — PCIe interrupt <br>A|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0078|32|Priority for PU PLIC interrupt source 30 — PCIe interrupt <br>B|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_007C|32|Priority for PU PLIC interrupt source 31 — PCIe interrupt <br>C|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0080|32|Priority for PU PLIC interrupt source 32 — PCIe interrupt <br>D|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0084|32|Priority for PU PLIC interrupt source 33 — PCIe message <br>interrupt|



1. For each of the registers in this subregion, bits 2:0 are the valid bits and encode one of eight interrupt priorities, with 0x1

being the lowest priority and 0x7 being the highest priority.



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.2** **Peripheral** **Subregion** **—** **I2C** **Address** **Space** **(R_PU_I2C)**


Table 15-9 defines the registers for the 4-KByte R_PU_I2C address space shown in Table 15-6 above.


**Table** **15-9** **Description** **of** **I2C** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_I2C <br>(4 KB)|0x00_1200_0000|32|I2C control register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0004|32|I2C target address register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0008|32|I2C slave address register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0010|32|I2C Rx/Tx data buffer and command register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0014|32|I2C standard speed clock high count register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0018|32|I2C standard speed clock low count register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_001C|32|I2C fast mode or fast mode plus clock high count register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0020|32|I2C fast mode or fast mode plus clock low count register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_002C|32|I2C interrupt status register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0030|32|I2C interrupt mask register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0034|32|I2C raw interrupt status register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0038|32|I2C receive FIFO threshold register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_003C|32|I2C transmit FIFO threshold register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0040|32|I2C clear combined and individual interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0044|32|I2C clear RX_UNDER interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0048|32|I2C clear RX_OVER interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_004C|32|I2C clear TX_OVER interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0050|32|I2C clear RD_REQ interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0054|32|I2C clear TX_ABRT interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0058|32|I2C clear RX_DONE interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_005C|32|I2C clear ACTIVITY interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0060|32|I2C clear STOP_DET interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0064|32|I2C clear START_DET interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0068|32|I2C clear GEN_CALL interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_006C|32|I2C enable register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0070|32|I2C status register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0074|32|I2C transmit FIFO level register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0078|32|I2C receive FIFO level register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_007C|32|I2C SDA hold time length register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0080|32|I2C transmit abort source register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0094|32|I2C SDA setup register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0098|32|I2C ACK general call register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_009C|32|I2C enable status register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-9** **Description** **of** **I2C** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00A0|32|I2C SS, FS, or FM+ spike suppression register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00AC|32|I2C SCL stuck at low time-out register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00B0|32|I2C SDA stuck at low time-out register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00B4|32|I2C SCL stuck at low detect interrupt register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00BC|32|SMBus slave clock extend time-out register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00C0|32|SMBus master clock extend time-out register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00C4|32|SMBus THIGH max bus idle count register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00C8|32|SMBus interrupt status register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00CC|32|SMBus interrupt mask register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00D0|32|SMBus raw interrupt status register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00D4|32|SMBus clear interrupt register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00F0|32|Time-out reset counter register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00F4|32|Component parameter register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00F8|32|I2C Component version register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00FC|32|I2C Component type register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.3** **Peripheral** **Subregion** **—** **SPI** **Controller** **Address** **Space** **(R_PU_SPI)**


Table 15-10 defines the registers for the 4-KByte R_PU_SPI address space shown in Table 15-6 above.


**Table** **15-10** **Description** **of** **SPI** **Address** **Space**










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_SPI <br>(4 KB)|0x00_1200_1000|32|SPI control register 0. Controls size, polarity, format, and <br>phase of the transfer.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1004|32|SPI control register 1. Number of data frames. Only visible <br>in SPI master mode.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1008|32|SPI enable register. Bit 0 controls enable/disable.|
|R_PU_SPI <br>(4 KB)|0x00_1200_100C|32|SPI Microwire control register.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1010|32|SPI slave enable register. Only visible in SPI master <br>mode.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1014|32|SPI baud rate register. Provides clock divider ratio. Only <br>visible in SPI master mode.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1018|32|SPI transmit FIFO threshold register. Lower 8 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_101C|32|SPI receive FIFO threshold register. Lower 8 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1020|32|SPI transmit FIFO level register. Lower 9 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1024|32|SPI receive FIFO level register. Lower 9 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1028|32|SPI status register.|
|R_PU_SPI <br>(4 KB)|0x00_1200_102C|32|SPI interrupt mask register. Lower 6 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1030|32|SPI interrupt status register. Lower 6 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1034|32|SPI raw interrupt status register. Lower 6 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1038|32|SPI transmit FIFO overflow interrupt clear register. Bit 0 <br>clears overflow interrupt.|
|R_PU_SPI <br>(4 KB)|0x00_1200_103C|32|SPI receive FIFO overflow interrupt clear register. Bit 0 <br>clears overflow interrupt.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1040|32|SPI receive FIFO underflow interrupt clear register. Bit 0 <br>clears underflow interrupt.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1044|32|SPI multi-master interrupt clear register. Bit 0 clears inter- <br>rupt.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1048|32|SPI interrupt clear register. Bit 0 clears interrupt.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1058|32|SPI identification register.|
|R_PU_SPI <br>(4 KB)|0x00_1200_105C|32|SPI version ID register.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1060<br>........<br>0x00_1200_10EC|32|SPI data registers. This block contains thirty-six 32-bit <br>data registers, DR0 - DR35. DR0 is at offset 0x60, DR1 is <br>at offset 0x64, DR2 is at offset 0x68, etc. DR35 is at offset <br>0xEC.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.4** **Peripheral** **Subregion** **—** **UART** **Address** **Space** **(R_PU_UART0)**


Table 15-11 defines the registers for the 4-KByte R_PU_UART0 address space shown in Table 15-6 above.


**Table** **15-11** **Description** **of** **UART0** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2000|32|UART0 receive buffer / divisor latch low / transmit holding <br>register. Functionality depends on configuration. Lower 8 <br>bits contains value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2004|32|UART0 interrupt enable / divisor latch high register. Func- <br>tionality depends on configuration. Lower 8 bits contains <br>value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2008|32|UART0 interrupt identification / FIFO control register. <br>Functionality depends on configuration. Lower 8 bits con- <br>tains value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_200C|32|Line control register. Lower 8 bits contains valid values.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2010|32|Modem control register. Lower 7 bits contains valid values.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2014|32|Line status register. Lower 9 bits contains valid values.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2018|32|Modem status register. Lower 8 bits contains valid values.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_201C|32|Scratchpad register. Lower 8 bits contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2030|32|Shadow receive buffer 0 / shadow transmit holding 0 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2034|32|Shadow receive buffer 1 / shadow transmit holding 1 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2038|32|Shadow receive buffer 2 / shadow transmit holding 2 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_203C|32|Shadow receive buffer 3 / shadow transmit holding 3 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2040|32|Shadow receive buffer 4 / shadow transmit holding 4 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2044|32|Shadow receive buffer 5 / shadow transmit holding 5 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2048|32|Shadow receive buffer 6 / shadow transmit holding 6 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_204C|32|Shadow receive buffer 7 / shadow transmit holding 7 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2050|32|Shadow receive buffer 8 / shadow transmit holding 8 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-11** **Description** **of** **UART0** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2054|32|Shadow receive buffer 9 / shadow transmit holding 9 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2058|32|Shadow receive buffer 10 / shadow transmit holding 10 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_205C|32|Shadow receive buffer 11 / shadow transmit holding 11 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2060|32|Shadow receive buffer 12 / shadow transmit holding 12 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2064|32|Shadow receive buffer 13 / shadow transmit holding 13 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2068|32|Shadow receive buffer 14 / shadow transmit holding 14 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_206C|32|Shadow receive buffer 15 / shadow transmit holding 15 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2070|32|FIFO access register. Bit 0 contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2074|32|Transmit FIFO register. Bits 7:0 contain valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2078|32|Receive FIFO write register. Bits 9:0 contain valid values.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_207C|32|UART0 status register. Bits4:0 contain valid values.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2080|32|Transmit FIFO level register. Bits 6:0 contain valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2084|32|Receive FIFO level register. Bits 6:0 contain valid values.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2088|32|Software reset register. Bits 2:0 contain valid values.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_208C|32|Shadow request to send register. Bit 0 contains valid <br>value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2090|32|Shadow break control register. Bit 0 contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2094|32|Shadow DMA mode register. Bit 0 contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2098|32|Shadow FIFO enable register. Bit 0 contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_209C|32|Shadow RCVR trigger register. Bits 1:0 contain valid <br>value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20A0|32|Shadow transmit empty trigger register. Bits 1:0 contain <br>valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20A4|32|Halt transmit register. Bit 0 contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20A8|32|DMA software acknowledge register. Bit 0 contains valid <br>value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20C0|32|Divisor latch fraction register. Bits 3:0 contain valid value.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-11** **Description** **of** **UART0** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20D4|32|Time-out counter reset value register. Bits 3:0 contain <br>valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20F4|32|Component parameter register. Bits 31:0 contain valid val- <br>ues.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20F8|32|UART0 component version register.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20FC|32|UART0 component type register.|



**15.1.2.5** **Peripheral** **Subregion** **—** **GPIO** **Address** **Space** **(R_PU_GPIO)**


Table 15-12 defines the registers for the 4-KByte R_PU_GPIO address space shown in Table 15-6 above.


**Table** **15-12** **Description** **of** **GPIO** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3000|32|GPIO port A data register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3004|32|GPIO port A data register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3008|32|GPIO port A data direction register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3030|32|GPIO interrupt enable register. Interrupts or normal GPIO.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3034|32|GPIO interrupt mask register. One bit per GPIO pin.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3038|32|GPIO interrupt level register. Level or edge sensitive.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_303C|32|GPIO interrupt polarity register. Rising edge or falling <br>edge when set to edge-sensitive.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3040|32|GPIO interrupt status register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3044|32|GPIO raw interrupt status register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3048|32|GPIO debounce enable register. For glitch control.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_304C|32|GPIO port A clear interrupt register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3050|32|GPIO port A external interrupt register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3060|32|GPIO synchronization level register. Bit 0 contains valid <br>value.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3064|32|GPIO ID code register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_306C|32|GPIO component version register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3070|32|GPIO configuration register 2.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3074|32|GPIO configuration register 1.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.6** **Peripheral** **Subregion** **—** **Watchdog** **Timer** **Address** **Space** **(R_PU_WDT)**


Table 15-13 defines the registers for the 4-KByte R_PU_WDT address space shown in Table 15-6 above.


**Table** **15-13** **Description** **of** **WDT** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_WDT <br>(4 KB)|0x00_1200_4000|32|Watchdog timer control register.|
|R_PU_WDT <br>(4 KB)|0x00_1200_4004|32|Watchdog timer time-out range register.|
|R_PU_WDT <br>(4 KB)|0x00_1200_4008|32|Watchdog timer current counter value register.|
|R_PU_WDT <br>(4 KB)|0x00_1200_400C|32|Watchdog timer counter restart register. Lower 8 bits.|
|R_PU_WDT <br>(4 KB)|0x00_1200_4010|32|Watchdog timer interrupt status register. Bit 0 contains <br>valid value.|
|R_PU_WDT <br>(4 KB)|0x00_1200_4014|32|Watchdog timer interrupt clear register. Bit 0 contains valid <br>value.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40E4|32|Watchdog timer component parameters register 5.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40E8|32|Watchdog timer component parameters register 4.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40EC|32|Watchdog timer component parameters register 3.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40F0|32|Watchdog timer component parameters register 2.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40F4|32|Watchdog timer component parameters register 1.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40F8|32|Watchdog timer component version register.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40FC|32|Watchdog timer component type register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.7** **Peripheral** **Subregion** **—** **Timer** **Address** **Space** **(R_PU_TIMER)**


Table 15-14 defines the registers for the 4-KByte R_PU_TIMER address space shown in Table 15-6 above.


**Table** **15-14** **Description** **of** **TIMER** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5000|32|Timer 1 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5004|32|Timer 1 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5008|32|Timer 1 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_500C|32|Timer 1 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5010|32|Timer 1 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5014|32|Timer 2 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5018|32|Timer 2 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_501C|32|Timer 2 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5020|32|Timer 2 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5024|32|Timer 2 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5028|32|Timer 3 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_502C|32|Timer 3 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5030|32|Timer 3 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5033|32|Timer 3 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5038|32|Timer 3 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_503C|32|Timer 4 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5040|32|Timer 4 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5044|32|Timer 4 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5048|32|Timer 4 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_504C|32|Timer 4 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5050|32|Timer 5 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5054|32|Timer 5 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5058|32|Timer 5 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_505C|32|Timer 5 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5060|32|Timer 5 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5064|32|Timer 6 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5068|32|Timer 6 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_506C|32|Timer 6 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5070|32|Timer 6 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5074|32|Timer 6 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5078|32|Timer 7 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_507C|32|Timer 7 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5080|32|Timer 7 control register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-14** **Description** **of** **TIMER** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_5084|32|Timer 7 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_5088|32|Timer 7 interrupt status register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_508C|32|Timer 8 load count register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_5090|32|Timer 8 current value register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_5094|32|Timer 8 control register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_5098|32|Timer 8 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_509C|32|Timer 8 interrupt status register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50A0|32|Timers interrupt status register. Status of all timers. Bits <br>7:0 contain valid values for timers 1 - 8.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50A4|32|Timers end-of-interrupt register. Clears all timers. Bits 7:0 <br>contain valid values for timers 1 - 8.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50A8|32|Timers raw interrupt status register. Status of unmasked <br>interrupts. Bits 7:0 contain valid values.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50AC|32|Timers component register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50B0|32|Timer 1 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50B4|32|Timer 2 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50B8|32|Timer 3 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50B9|32|Timer 4 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50C0|32|Timer 5 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50C4|32|Timer 6 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50C8|32|Timer 7 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50CC|32|Timer 8 load count 2 register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.8** **Peripheral** **Subregion** **—** **I3C** **Address** **Space** **(R_PU_I3C)**


Table 15-15 defines the registers for the 4-KByte R_PU_I3C address space shown in Table 15-6 above.


**Table** **15-15** **Description** **of** **I3C** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_I3C <br>(4 KB)|0x00_1200_6000|32|I3C device control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6004|32|I3C device address register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6008|32|I3C hardware capability register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_600C|32|I3C command queue port register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6010|32|I3C response queue port register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6014|32|I3C Tx data port / Rx data port register. Contents depends <br>on read or write operation.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6018|32|I3C in-band interrupt queue status / in-band interrupt <br>queue data register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_601C|32|I3C command queue threshold control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6020|32|I3C transmit FIFO data buffer threshold control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6024|32|I3C IBI queue control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6030|32|I3C IBI slave interrupt request rejection control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6034|32|I3C interface reset control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6038|32|I3C slave event control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_603C|32|I3C interrupt status register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6040|32|I3C interrupt status enable register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6044|32|I3C interrupt signal enable register. One signal each on <br>bits 9 and 5:0.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6048|32|I3C interrupt force enable register. Force interrupt on each <br>signal on bits 9 and 5:0.|
|R_PU_I3C <br>(4 KB)|0x00_1200_604C|32|I3C queue status level register. For command, response, <br>IBI, and status buffers,|
|R_PU_I3C <br>(4 KB)|0x00_1200_6050|32|I3C data buffer status level registers. For 8-bit transmit <br>and receive buffers.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6054|32|I3C present state register. Encodes transfer type and <br>transfer state.|
|R_PU_I3C <br>(4 KB)|0x00_1200_605C|32|I3C device address table pointer register. Starting address <br>and table depth.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6060|32|I3C device characteristics table pointer register. Starting <br>address and table depth.|
|R_PU_I3C <br>(4 KB)|0x00_1200_606C|32|I3C vendor specific register pointer. Starting address of <br>vendor registers.|
|R_PU_I3C <br>(4 KB)|0x00_1200_60B0|32|I3C device control extended register. Device operation <br>mode in bits 1:0.|
|R_PU_I3C <br>(4 KB)|0x00_1200_60B4|32|I3C serial clock (SCK) open drain timing register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-15** **Description** **of** **I3C** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60B8|32|I3C serial clock (SCK) push-pull timing register. 16-bit <br>counter in bits 23:16 and 7:0.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60BC|32|I3C serial clock (SCK) fast mode timing register. 32-bit <br>counter.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60C0|32|I3C serial clock (SCK) fast mode plus timing register. 32- <br>bit counter.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60C8|32|I3C serial clock (SCK) extended low count timing register. <br>Four 8-bit counters for SDR1 - SDR4.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60CC|32|I3C serial clock (SCK) termination bit low count timing reg- <br>ister. Bit low count for I3C read transfers.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60D4|32|I3C serial clock (SCK) bus free timing register. Counter in <br>bits 15:0.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60E0|32|I3C version ID register.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60E4|32|I3C version type register.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60E8|32|I3C extended capabilities register. Bits 11:0 contain valid <br>values.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6200|32|I3C device characteristics table, location 1 of device 1. <br>Contains lower 32 bits of provisional ID.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6204|32|I3C device characteristics table, location 2 of device 1. <br>Contains upper 16 bits of provisional ID.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6208|32|I3C device characteristics table, location 3 of device 1. <br>Contains 8-bit device characteristics and 8-bit bus charac- <br>teristics values.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_620C|32|I3C device characteristics table, location 4 of device 1. <br>Contains 8-bit device dynamic address.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6210|32|I3C device characteristics table, location 1 of device 2. <br>Contains lower 32 bits of provisional ID.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6214|32|I3C device characteristics table, location 2 of device 2. <br>Contains upper 16 bits of provisional ID.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6218|32|I3C device characteristics table, location 3 of device 2. <br>Contains 8-bit device characteristics and 8-bit bus charac- <br>teristics values.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_621C|32|I3C device characteristics table, location 4 of device 2. <br>Contains 8-bit device dynamic address.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6220|32|I3C device address table for device 1. Contains static and <br>dynamic device addresses.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6224|32|I3C device address table for device 2. Contains static and <br>dynamic device addresses.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.9** **Peripheral** **Subregion** **—** **UART1** **Address** **Space** **(R_PU_UART1)**


Table 15-16 defines the registers for the 4-KByte R_PU_UART1 address space shown in Table 15-6 above.


**Table** **15-16** **Description** **of** **UART1** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7000|32|UART1 receive buffer / divisor latch low / transmit holding <br>register. Functionality depends on configuration. Lower 8 <br>bits contains value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7004|32|UART1 interrupt enable / divisor latch high register. Func- <br>tionality depends on configuration. Lower 8 bits contains <br>value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7008|32|UART1 interrupt identification / FIFO control register. <br>Functionality depends on configuration. Lower 8 bits con- <br>tains value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_700C|32|Line control register. Lower 8 bits contains valid values.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7010|32|Modem control register. Lower 7 bits contains valid values.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7014|32|Line status register. Lower 9 bits contains valid values.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7018|32|Modem status register. Lower 8 bits contains valid values.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_701C|32|Scratchpad register. Lower 8 bits contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7030|32|Shadow receive buffer 0 / shadow transmit holding 0 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7034|32|Shadow receive buffer 1 / shadow transmit holding 1 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7038|32|Shadow receive buffer 2 / shadow transmit holding 2 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_703C|32|Shadow receive buffer 3 / shadow transmit holding 3 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7040|32|Shadow receive buffer 4 / shadow transmit holding 4 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7044|32|Shadow receive buffer 5 / shadow transmit holding 5 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7048|32|Shadow receive buffer 6 / shadow transmit holding 6 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_704C|32|Shadow receive buffer 7 / shadow transmit holding 7 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7050|32|Shadow receive buffer 8 / shadow transmit holding 8 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-16** **Description** **of** **UART1** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7054|32|Shadow receive buffer 9 / shadow transmit holding 9 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7058|32|Shadow receive buffer 10 / shadow transmit holding 10 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_705C|32|Shadow receive buffer 11 / shadow transmit holding 11 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7060|32|Shadow receive buffer 12 / shadow transmit holding 12 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7064|32|Shadow receive buffer 13 / shadow transmit holding 13 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7068|32|Shadow receive buffer 14 / shadow transmit holding 14 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_706C|32|Shadow receive buffer 15 / shadow transmit holding 15 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7070|32|FIFO access register. Bit 0 contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7074|32|Transmit FIFO register. Bits 7:0 contain valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7078|32|Receive FIFO write register. Bits 9:0 contain valid values.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_707C|32|UART1 status register. Bits4:0 contain valid values.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7080|32|Transmit FIFO level register. Bits 6:0 contain valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7084|32|Receive FIFO level register. Bits 6:0 contain valid values.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7088|32|Software reset register. Bits 2:0 contain valid values.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_708C|32|Shadow request to send register. Bit 0 contains valid <br>value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7090|32|Shadow break control register. Bit 0 contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7094|32|Shadow DMA mode register. Bit 0 contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7098|32|Shadow FIFO enable register. Bit 0 contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_709C|32|Shadow RCVR trigger register. Bits 1:0 contain valid <br>value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70A0|32|Shadow transmit empty trigger register. Bits 1:0 contain <br>valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70A4|32|Halt transmit register. Bit 0 contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70A8|32|DMA software acknowledge register. Bit 0 contains valid <br>value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70C0|32|Divisor latch fraction register. Bits 3:0 contain valid value.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-16** **Description** **of** **UART1** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70D4|32|Time-out counter reset value register. Bits 3:0 contain <br>valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70F4|32|Component parameters register. Bits 31:0 contain valid <br>values.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70F8|32|UART1 component version register.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70FC|32|UART1 component type register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.10** **Peripheral** **Subregion** **—** **USB0** **Relocation** **Address** **Space** **(R_PU_USB0_RELOC)**


Table 15-17 defines the registers for the 4-KByte R_PU_USB0_RELOC address space shown in Table 15-6 above.


**Table** **15-17** **Description** **of** **USB0_RELOC** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8000|32|Relocation address 0. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 0 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8004|32|Relocation address 1. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 1 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8008|32|Relocation address 2. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 2 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_800C|32|Relocation address 3. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 3 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8010|32|Relocation address 4. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 4 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8014|32|Relocation address 5. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 5 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8018|32|Relocation address 6. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 6 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_801C|32|Relocation address 7. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 7 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8020|32|Relocation address 8. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 8 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8024|32|Relocation address 9. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 9 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8028|32|Relocation address 10. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 10 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_802C|32|Relocation address 11. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 11 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8030|32|Relocation address 12. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 12 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8034|32|Relocation address 13. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 13 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8038|32|Relocation address 14. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 14 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_803C|32|Relocation address 15. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 15 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8040|32|AXI error interrupt pending for USB 0. Bits 0 and 1 indicate <br>slave error or decode error.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8044|32|AXI interrupt clear for USB 0. Bit 0 clears all pending inter- <br>rupts.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.11** **Peripheral** **Subregion** **—** **USB1** **Relocation** **Address** **Space** **(R_PU_USB1_RELOC)**


Table 15-18 defines the registers for the 4-KByte R_PU_USB1_RELOC address space shown in Table 15-6 above.


**Table** **15-18** **Description** **of** **USB1_RELOC** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9000|32|Relocation address 0. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 0 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9004|32|Relocation address 1. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 1 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9008|32|Relocation address 2. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 2 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_900C|32|Relocation address 3. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 3 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9010|32|Relocation address 4. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 4 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9014|32|Relocation address 5. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 5 of USB 0.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9018|32|Relocation address 6. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 6 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_901C|32|Relocation address 7. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 7 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9020|32|Relocation address 8. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 8 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9024|32|Relocation address 9. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 9 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9028|32|Relocation address 10. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 10 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_902C|32|Relocation address 11. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 11 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9030|32|Relocation address 12. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 12 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9034|32|Relocation address 13. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 13 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9038|32|Relocation address 14. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 14 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_903C|32|Relocation address 15. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 15 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9040|32|AXI error interrupt pending for USB 1. Bit 0 and 1 indicate <br>slave error or decode error.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9044|32|AXI interrupt clear for USB 1. Bit 0 clears all pending inter- <br>rupts.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.12** **Peripheral** **Subregion** **—** **DMA** **Relocation** **Address** **Space** **(R_PU_DMA_RELOC)**


Table 15-19 defines the registers for the 4-KByte R_PU_DMA_RELOC address space shown in Table 15-6 above.


**Table** **15-19** **Description** **of** **DMA_RELOC** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A000|32|Relocation address 0. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 0 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A004|32|Relocation address 1. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 1 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A008|32|Relocation address 2. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 2 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A00C|32|Relocation address 3. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 3 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A010|32|Relocation address 4. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 4 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A014|32|Relocation address 5. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 5 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A018|32|Relocation address 6. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 6 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A01C|32|Relocation address 7. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 7 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A020|32|Relocation address 8. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 8 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A024|32|Relocation address 9. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 9 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A028|32|Relocation address 10. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 10 of the DMA control- <br>ler.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A02C|32|Relocation address 11. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 11 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A030|32|Relocation address 12. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 12 of the DMA control- <br>ler.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A034|32|Relocation address 13. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 13 of the DMA control- <br>ler.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A038|32|Relocation address 14. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 14 of the DMA control- <br>ler.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A03C|32|Relocation address 15. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 15 of the DMA control- <br>ler.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.13** **Peripheral** **Subregion** **—** **Static** **Address** **Space** **(R_PU_STATIC)**


Table 15-20 defines the registers for the 256-KByte R_PU_STATIC address space shown in Table 15-6 above.


**Table** **15-20** **Description** **of** **STATIC** **Address** **Space**






|Region Name|Starting Address|Ending Address|Description|
|---|---|---|---|
|R_PU_STATIC <br>(256 KB)|0x00_1400_0000|0x00_1403_FFFF|This 256 KB space is used for SRAM storage. This <br>space is available for use only by the Maxion cores <br>and the Service Processor (SP).<br> <br>It is NOT available for use by any of the peripheral <br>devices or the PCIe bus.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.14** **Peripheral** **Subregion** **—** **USB0** **Address** **Space** **(R_PU_USB0)**


Table 15-21 defines the registers for the 256-KByte R_PU_USB0 address space what contains the USB device port. This port
can operate only in slave modes. This is different than the USB1 port, which is called USB On-the-Go (OTG) which can operate in either device or slave mode.


**Table** **15-21** **Description** **of** **USB0** **Device** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0000|32|GOTGCTL. The OTG Control and Status register controls <br>the behavior and reflects the status of the OTG function of <br>the controller.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0004|32|GOTCINT. The application reads this register whenever <br>there is an OTG interrupt and clears the bits in this register <br>to clear the OTG interrupt.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0008|32|GAHBCFG. AHB configuration register. This register can <br>be used to configure the core after power-on or a change <br>in mode. This register mainly contains AHB system- <br>related configuration parameters.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_000C|32|GUSBCFG. USB configuration register. This register can <br>be used to configure the core after power-on or when <br>changing to Host mode or Device mode. It contains USB <br>and USB-PHY related configuration parameters.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0010|32|GRSTCTL. Reset control register. The application uses <br>this register to reset various hardware features inside the <br>controller.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0014|32|GTINSTS. Interrupt status register. This register interrupts <br>the application for system-level events in the current mode <br>(Device mode).|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0018|32|GTINMSK. Interrupt mask register. When a bit in the <br>above register is set, the interrupt associated with that bit <br>is not generated.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_001C|32|GRXSTSR. Receive status debug read register. Returns <br>the contents of the top of the receive FIFO.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0020|32|GRXSTSP. Receive status read/pop register. Returns the <br>contents of the top of the receive FIFO and additionally <br>pops the top data entry out of the RxFIFO.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0024|32|RGXFSIZ. Receive FIFO size register. Programs the <br>SRAM size allocated to the RxFIFO.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0028|32|GNPTXFSIZ. Non-periodic transfer FIFO size register. <br>Used to program the RAM size and the memory start <br>address for the non-periodic TxFIFO.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_002C|32|GNPTXSTS. Non-periodic transfer FIFO queue status <br>register. Stores the free space information for the non- <br>periodic TxFIFO and the non-periodic transmit request <br>queue.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0040|32|GSNPSID. ID register. Contains the release number of the <br>USB core.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0044|32|GHWCFG1. User hardware configuration 1 register. Con- <br>tains the logical endpoint direction(s).|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-21** **Description** **of** **USB0** **Device** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0048|32|GHWCFG2. User hardware configuration 2 register. Con- <br>tains USB configuration options.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_004C|32|GHWCFG3. User hardware configuration 3 register. Con- <br>tains widths or packet and transfer size counters.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0050|32|GHWCFG4. User hardware configuration 4 register. Con- <br>tains widths or packet and transfer size counters.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0800|32|DCFG. Device configuration register. This register config- <br>ures the USB core in Device mode|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0804|32|DCTL. Device control register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0808|32|DSTS. Device status register. Indicates the status of the <br>USB OTC core with respect to USB-related events.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0810|32|DIEPMSK, Device IN endpoint common interrupt mask <br>register. This register works with each of the Device IN <br>Endpoint Interrupt (DIEPINTn) registers for all endpoints <br>to generate an interrupt per IN endpoint.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0814|32|DOEPMSK. Device OUT endpoint common interrupt mask <br>register. This register works with each of the Device OUT <br>Endpoint Interrupt (DOEPINTn) registers for all endpoints <br>to generate an interrupt per OUT endpoint.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0818|32|DAINT. Device ALL endpoint interrupt register. When a <br>significant event occurs on an endpoint, a Device All End- <br>points Interrupt register interrupts the application using the <br>Device OUT Endpoints Interrupt bit or Device IN End- <br>points Interrupt bit of the Core Interrupt register <br>(GINTSTS.OEPInt or GINTSTS.IEPInt, respectively).|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_081C|32|DAINTMSK. Device ALL endpoint interrupt mask register. <br>The Device Endpoint Interrupt Mask register works with <br>the Device Endpoint Interrupt register to interrupt the <br>application when an event occurs on a device endpoint.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0820|32|DTKNQR1. Device IN token sequence learning queue <br>read register 1. Only valid in non-periodic shared FIFO <br>operation.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0824|32|DTKNQR2. Device IN token sequence learning queue <br>read register 2. Only valid in non-periodic shared FIFO <br>operation.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0828|32|DVBUSDIS. Device VBUS discharge time register. Speci- <br>fies the VBUS discharge time.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_082C|32|DVBUSPULSE. Device VBUS pulsing time register. Spec- <br>ifies the VBUS pulsing time.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0830|32|DTKNQR3. Device IN token sequence learning queue <br>read register 3.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0834|32|DTKNQR4. Device IN token sequence learning queue <br>read register 4.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0900|32|DIEPCTL0. Device control IN endpoint 0 control register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-21** **Description** **of** **USB0** **Device** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0908|32|DIEPINT0. Device IN endpoint 0 interrupt register. This <br>register indicates the status of an endpoint with respect to <br>USB- and AHB-related events.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0910|32|DIEPTSIZ0. Device IN endpoint 0 transfer size register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0914|32|DIEPDMA0. Device IN endpoint 0 DMA address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0918|32|DTXFSTS0. Device IN endpoint 0 transmit FIFO status <br>register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0920|32|DIEPCTL1. Device control IN endpoint 1 control register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0928|32|DIEPINT1. Device IN endpoint 1 interrupt register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0930|32|DIEPTSIZ1. Device IN endpoint 1 transfer size register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0934|32|DIEPDMA1. Device IN endpoint 1 DMA address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0938|32|DTXFSTS1. Device IN endpoint 1 transmit FIFO status <br>register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0940|32|DIEPCTL2. Device control IN endpoint 2 control register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0948|32|DIEPINT2. Device IN endpoint 2 interrupt register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0950|32|DIEPTSIZ2. Device IN endpoint 2 transfer size register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0954|32|DIEPDMA2. Device IN endpoint 2 DMA address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0958|32|DTXFSTS2. Device IN endpoint 2 transmit FIFO status <br>register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B00|32|DOEPCTL0. Device control OUT endpoint 0 control regis- <br>ter.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B08|32|DOEPINT0. Device control OUT endpoint 0 interrupt reg- <br>ister.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B10|32|DOEPTSIZ0. Device control OUT endpoint 0 transfer size <br>register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B14|32|DOEPDMA0. Device control OUT endpoint 0 DMA <br>address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B20|32|DOEPCTL1. Device control OUT endpoint 1 control regis- <br>ter.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B28|32|DOEPINT1. Device control OUT endpoint 1 interrupt reg- <br>ister.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B30|32|DOEPTSIZ1. Device control OUT endpoint 1 transfer size <br>register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B34|32|DOEPDMA1. Device control OUT endpoint 1 DMA <br>address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B40|32|DOEPCTL2. Device control OUT endpoint 2 control regis- <br>ter.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B48|32|DOEPINT2. Device control OUT endpoint 2 interrupt reg- <br>ister.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B50|32|DOEPTSIZ2. Device control OUT endpoint 2 transfer size <br>register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-21** **Description** **of** **USB0** **Device** **Address** **Space** **(Continued)**










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B54|32|DOEPDMA2. Device control OUT endpoint 2 DMA <br>address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0E00|32|PCGTCCTL. Power and clock gating control register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)||||
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_1000 - <br>0x00_1800_1FFF|4096|Data FIFO access register map 0 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_2000 - <br>0x00_1800_2FFF|4096|Data FIFO access register map 1 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_3000 - <br>0x00_1800_3FFF|4096|Data FIFO access register map 2 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_4000 - <br>0x00_1800_4FFF|4096|Data FIFO access register map 3 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_5000 - <br>0x00_1800_5FFF|4096|Data FIFO access register map 4 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_6000 - <br>0x00_1800_6FFF|4096|Data FIFO access register map 5 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_7000 - <br>0x00_1800_7FFF|4096|Data FIFO access register map 6 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_8000 - <br>0x00_1800_8FFF|4096|Data FIFO access register map 7 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_9000 - <br>0x00_1800_9FFF|4096|Data FIFO access register map 8 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_A000 - <br>0x00_1800_AFFF|4096|Data FIFO access register map 9 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_B000 - <br>0x00_1800_BFFF|4096|Data FIFO access register map 10 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_C000 - <br>0x00_1800_CFFF|4096|Data FIFO access register map 11 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_D000 - <br>0x00_1800_DFFF|4096|Data FIFO access register map 12 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_E000 - <br>0x00_1800_EFFF|4096|Data FIFO access register map 13 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_F000 - <br>0x00_1800_FFFF|4096|Data FIFO access register map 14 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1805_0000 - <br>0x00_1805_0FFF|4096|Data FIFO access register map 15 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1806_0000 - <br>0x00_1807_FFFF|131072|Data FIFO direct access register map memory space.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.15** **Peripheral** **Subregion** **—** **USB1** **Address** **Space** **(R_PU_USB1)**


Table 15-22 defines the registers for the 256-KByte R_PU_USB1 address space what contains the USB On-the-Go (OTG) port.
This port can operate in both master and slave modes. This is different than the USB0 port, which is called USB Device to indicate it can only operate in device or slave mode.


**Table** **15-22** **Description** **of** **USB1** **OTG** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0000|32|OTG control and status register.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0004|32|OTG interrupt register.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0008|32|AHB configuration register.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_000C|32|USB configuration register.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0010|32|Reset control register. Resets various hardware interfaces <br>inside the USB controller.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0014|32|Interrupt register. Interrupts system-level events in the cur- <br>rent mode.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0018|32|Interrupt mask register. When a bit in the above register is <br>set, the interrupt associated with that bit is not generated.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_001C|32|Receive status debug read register. Returns the contents <br>of the top of the Receive FIFO.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0020|32|Receive status read/pop register. Returns the contents of <br>the top of the receive FIFO and additionally pops the top <br>data entry out of the RxFIFO.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0024|32|Receive FIFO size register. Programs the SRAM size allo- <br>cated to the RxFIFO.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0028|32|Non-periodic transfer FIFO size register. Used to program <br>the RAM size and the memory start address for the non- <br>periodic TxFIFO.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_002C|32|Non-periodic transfer FIFO queue status register. Stores <br>the free space information for the non-periodic TxFIFO <br>and the non-periodic transmit request queue.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0040|32|ID register. Contains the release number of the USB core.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0044|32|User hardware configuration 1 register. Contains the logi- <br>cal endpoint direction(s).|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0048|32|User hardware configuration 2 register. Contains USB <br>configuration options.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_004C|32|User hardware configuration 3 register. Contains widths or <br>packet and transfer size counters.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0050|32|User hardware configuration 4 register. Contains widths or <br>packet and transfer size counters.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0068|32|Interrupt mask register 2. When a bit in the register below <br>is set, the interrupt associated with that bit is not gener- <br>ated.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_006C|32|Interrupt status register 2. Interrupts system-level events <br>in the current mode.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-22** **Description** **of** **USB1** **OTG** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0100|32|Host periodic transmit FIFO size register. This register <br>holds the size and the memory start address of the peri- <br>odic TxFIFO.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0400|32|Host configuration register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0404|32|Host frame interval register. Stores the host frame interval.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0408|32|Host frame number/frame time remaining register. This <br>register indicates the current frame number.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0414|32|Host all channels interrupt register. One interrupt bit per <br>channel, up to a maximum of 16 bits.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0418|32|Host all channels interrupt mask register. Works with the <br>host all channel interrupt register at offset 0x0414 above <br>to interrupt the application when an event occurs on a <br>channel.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0440|32|Host port control and status register. This register is avail- <br>able only in host mode.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0500|32|Host channel 0 characteristics register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0504|32|Host channel 0 split control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0508|32|Host channel 0 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_050C|32|Host channel 0 interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0510|32|Host channel 0 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0514|32|Host channel 0 address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0520|32|Host channel 1 characteristics register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0524|32|Host channel 1 split control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0528|32|Host channel 1 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_052C|32|Host channel 1 interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0530|32|Host channel 1 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0534|32|Host channel 1 address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0540|32|Host channel 2 characteristics register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0544|32|Host channel 2 split control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0548|32|Host channel 2 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_054C|32|Host channel 2 interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0550|32|Host channel 2 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0554|32|Host channel 2 address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0560|32|Host channel 3 characteristics register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0564|32|Host channel 3 split control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0568|32|Host channel 3 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_056C|32|Host channel 3 interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0570|32|Host channel 3 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0574|32|Host channel 3 address register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-22** **Description** **of** **USB1** **OTG** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0800|32|Device configuration register. This register configures the <br>USB core in Device mode|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0804|32|Device control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0808|32|Device status register. Indicates the status of the USB <br>OTC core with respect to USB-related events.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0810|32|Device IN endpoint common interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0814|32|Device OUT endpoint common interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0818|32|Device ALL endpoint interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_081C|32|Device ALL endpoint interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0820|32|Device IN token sequence learning queue read register 1. <br>Only valid in non-periodic shared FIFO operation.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0824|32|Device IN token sequence learning queue read register 2. <br>Only valid in non-periodic shared FIFO operation.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0828|32|Device VBUS discharge time register. Specifies the VBUS <br>discharge time.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_082C|32|Device VBUS pulsing time register. Specifies the VBUS <br>pulsing time.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0830|32|Device IN token sequence learning queue read register 3.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0834|32|Device IN token sequence learning queue read register 4.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0900|32|Device control IN endpoint 0 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0908|32|Device IN endpoint 0 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0910|32|Device IN endpoint 0 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0914|32|Device IN endpoint 0 DMA address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0918|32|Device IN endpoint 0 transmit FIFO status register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0920|32|Device control IN endpoint 1 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0928|32|Device IN endpoint 1 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0930|32|Device IN endpoint 1 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0934|32|Device IN endpoint 1 DMA address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0938|32|Device IN endpoint 1 transmit FIFO status register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0940|32|Device control IN endpoint 2 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0948|32|Device IN endpoint 2 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0950|32|Device IN endpoint 2 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0954|32|Device IN endpoint 2 DMA address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0958|32|Device IN endpoint 2 transmit FIFO status register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B00|32|Device control OUT endpoint 0 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B08|32|Device control OUT endpoint 0 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B10|32|Device control OUT endpoint 0 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B14|32|Device control OUT endpoint 0 DMA address register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-22** **Description** **of** **USB1** **OTG** **Address** **Space** **(Continued)**










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B20|32|Device control OUT endpoint 1 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B28|32|Device control OUT endpoint 1 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B30|32|Device control OUT endpoint 1 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B34|32|Device control OUT endpoint 1 DMA address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B40|32|Device control OUT endpoint 2 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B48|32|Device control OUT endpoint 2 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B50|32|Device control OUT endpoint 2 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B54|32|Device control OUT endpoint 2 DMA address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0E00|32|Power and clock gating control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)||||
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_1000 - <br>0x00_1804_1FFF|4096|Data FIFO access register map 0 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_2000 - <br>0x00_1804_2FFF|4096|Data FIFO access register map 1 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_3000 - <br>0x00_1804_3FFF|4096|Data FIFO access register map 2 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_4000 - <br>0x00_1804_4FFF|4096|Data FIFO access register map 3 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_5000 - <br>0x00_1804_5FFF|4096|Data FIFO access register map 4 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_6000 - <br>0x00_1804_6FFF|4096|Data FIFO access register map 5 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_7000 - <br>0x00_1804_7FFF|4096|Data FIFO access register map 6 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_8000 - <br>0x00_1804_8FFF|4096|Data FIFO access register map 7 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_9000 - <br>0x00_1804_9FFF|4096|Data FIFO access register map 8 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_A000 - <br>0x00_1804_AFFF|4096|Data FIFO access register map 9 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_B000 - <br>0x00_1804_BFFF|4096|Data FIFO access register map 10 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_C000 - <br>0x00_1804_CFFF|4096|Data FIFO access register map 11 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_D000 - <br>0x00_1804_DFFF|4096|Data FIFO access register map 12 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_E000 - <br>0x00_1804_EFFF|4096|Data FIFO access register map 13 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_F000 - <br>0x00_1804_FFFF|4096|Data FIFO access register map 14 memory space.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-22** **Description** **of** **USB1** **OTG** **Address** **Space** **(Continued)**








|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1805_0000 - <br>0x00_1805_0FFF|4096|Data FIFO access register map 15 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1806_0000 - <br>0x00_1807_FFFF|131072|Data FIFO direct access register map memory space.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.16** **Peripheral** **Subregion** **—** **EMMC** **Configuration** **Address** **Space** **(R_PU_EMMC_CFG)**


Table 15-23 defines the registers for the 8-KByte R_PU_EMMC_CFG address space shown in Table 15-6 above.


**Table** **15-23** **Description** **of** **eMMC** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0000|32|SDMA system address register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0004|16|16-bit SDMA block size register. Configures SDMA buffer <br>boundary and number of bytes in a data block.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0006|16|16-bit SDMA block count register. Configures the number <br>of data blocks in the transaction.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0008|32|Command argument register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_000C|16|eMMC transfer mode register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_000E|16|eMMC command register. Provides information about the <br>command.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0010|32|eMMC response 0/1 register. Stores bits 39:8 of the 128- <br>bit response field.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0014|32|eMMC response 2/3 register. Stores bits 71:40 of the 128- <br>bit response field.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0018|32|eMMC response 4/5 register. Stores bits 103:72 of the <br>128-bit response field.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_001C|32|eMMC response 6/7 register. Stores bits 135:104 of the <br>128-bit response field.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0020|32|eMMC buffer data port register. Used to access the packet <br>buffer.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0024|32|eMMC present state register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0028|32|eMMC host control 1 register. Controls operation of host <br>controller 1.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0029|8|eMMC bus power control register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_002A|8|eMMC block gap control register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_002B|8|eMMC wakeup control register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_002C|16|eMMC clock control register. Control frequency of SDCLK.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_002E|8|eMMC data time-out counter value register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_002F|8|eMMC software reset register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0030|16|eMMC normal interrupt status register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0032|16|eMMC error interrupt status register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0034|16|eMMC normal interrupt status enable register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0036|16|eMMC error interrupt status enable register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0038|16|eMMC normal interrupt signal enable register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_003A|16|eMMC error interrupt signal enable register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_003C|16|eMMC auto command status register. Indicates CMD12 or <br>CMD23 interrupt status.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-23** **Description** **of** **eMMC** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_003E|16|eMMC host control 2 register. Controls operation of host <br>controller 2.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0040|32|eMMC host controller capabilities 1 register. Stores bits <br>31:0 of the host capability and provides the host driver <br>with information specific to the implementation.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0044|32|eMMC host controller capabilities 2 register. Stores bits <br>63:32 of the host capability and provides the host driver <br>with information specific to the implementation.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0048|32|eMMC host controller current capabilities 1 register. <br>Stores bits 31:0 of the maximum current capability for <br>VDD1.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_004C|32|eMMC host controller current capabilities 2 register. <br>Stores bits 63:32 of the maximum current capability for <br>VDD2.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0050|16|eMMC force event for auto command error status register. <br>Provides address at which the Auto CMD error status can <br>be written.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0052|16|eMMC force event for error interrupt status register. Pro- <br>vides address at which the interrupt status can be written.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0054|32|eMMC ADMA error status register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0058|32|eMMC system address register low. Contains lower 32 <br>bits of system address for the DMA transfer.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_005C|32|eMMC system address register high. Contains upper 32 <br>bits of system address for the DMA transfer.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0060|32|eMMC initialization register. Contains the preset value for <br>Initialization in eMMC mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0062|16|eMMC default speed register. Contains the preset value <br>for the default speed in eMMC mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0064|16|eMMC high speed register. Contains the preset value for <br>the high speed mode in eMMC mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0066|16|eMMC legacy speed mode register. Contains the preset <br>value for the legacy speed mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0068|16|eMMC high speed SDR mode register. Contains the pre- <br>set value for the high speed SDR mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_006A|16|eMMC SDR50 register. Contains the preset value for the <br>SDR50 mode. Not used by the eMMC.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_006C|16|eMMC HS200 speed mode register. Contains the preset <br>value for the HS200 mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_006E|16|eMMC DDR50 mode register. Contains the preset value <br>for the high speed DDR mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0074|16|eMMC HS400 speed mode register. Contains the preset <br>value for the HS400 speed mode.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-23** **Description** **of** **eMMC** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_00E6|16|eMMC embedded control register. Contains the address <br>offset of the embedded control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_00E8|16|eMMC vendor specific area 1 register. Contains a pointer <br>to vendor specific area 1.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_00EA|16|eMMC vendor specific area 2 register. Contains a pointer <br>to vendor specific area 2.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_00FC|16|eMMC slot interrupt status register. Lower 8 bits contain <br>interrupt signal for each slot.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_00FE|16|eMMC host controller version register. Lower 8 bits con- <br>tain the host controller version number.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0300|32|eMMC PHY configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0304|16|eMMC PHY Command/Response Pad setting configura- <br>tion register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0306|16|eMMC PHY Data Pad setting configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0308|16|eMMC PHY Clock Pad setting configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_030A|16|eMMC PHY Strobe Pad setting configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_030C|16|eMMC PHY Reset Pad setting configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_030E|16|eMMC PHY Pad test setting configuration register. For <br>test path and direction control.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0310|16|eMMC PHY Pad test data out value register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0312|16|eMMC PHY Pad test data in value register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0318|16|eMMC PHY PRBS configuration register. Used as a seed <br>for the random bit sequence engine.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_031A|16|eMMC PHY loopback enable register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_031C|8|eMMC PHY common delay line configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_031D|8|eMMC PHY clock delay line configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_031E|8|eMMC PHY clock delay line delay code value register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0320|8|eMMC PHY cclk_rx delay line configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0321|8|eMMC PHY drift_cclk_rx delay line configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0324|8|eMMC PHY DLL control settings register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0325|8|eMMC PHY DLL configuration register 1.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0326|8|eMMC PHY DLL configuration register 2.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0328|8|eMMC PHY DLL master and slave configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0329|8|eMMC PHY DLL offset register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_032A|8|eMMC PHY DLL master test code setting register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_032C|16|eMMC PHY DLL low bandwidth timer configuration regis- <br>ter.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_032E|8|eMMC PHY DLL status register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-23** **Description** **of** **eMMC** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0330|8|eMMC PHY master lock code debug register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0332|8|eMMC PHY DLL master slave code debug register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0500|32|eMMC MSHC version ID register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0504|32|eMMC MSHC version type register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0508|8|eMMC MSHC control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0510|32|eMMC master bus interface control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_052C|16|eMMC control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_052E|16|eMMC boot operation control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0530|32|eMMC general purpose input register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0534|32|eMMC general purpose output register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0540|32|eMMC tuning and auto-tuning control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0544|32|eMMC tuning and auto-tuning status register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0F6C|32|eMMC embedded control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1004|32|eMMC command queue capabilities register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1008|32|eMMC command queue configuration register. Enable is <br>bit 1. All others reserved.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1070|32|eMMC non-queue parameters register. Index and enable <br>for non-queue data transfers.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1074|32|eMMC non-queue data unit number register. Used for <br>non-command queue transactions.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1078|32|eMMC non-queue interrupt status register. Indicates pend- <br>ing interrupts that require service.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_107C|32|eMMC non-queue interrupt enable register. Bits 0 and 1 <br>are general interrupt enable and invalid error enable.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1100|32|eMMC crypto capability register. Provides capabilities of <br>host controller’s cryptographic software.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1104|32|eMMC crypto capability array 0 register. Provides capabili- <br>ties of host controller’s cryptographic hardware.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1108|32|eMMC crypto capability array 1 register. Provides capabili- <br>ties of host controller’s cryptographic hardware.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_110C|32|eMMC crypto capability array 2 register. Provides capabili- <br>ties of host controller’s cryptographic hardware.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1110|32|eMMC crypto capability array 3 register. Provides capabili- <br>ties of host controller’s cryptographic hardware.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

Table 15-24 shows the addressing of the eMMC crypto configuration registers. There are a total of 16 different configurations,
with each configuration requiring 32 registers. Therefore, each entry in the table below corresponds to 32 registers required to
store the configuration parameters for each of the 16 cryptographic functions.


**Table** **15-24** **Addressing** **of** **eMMC** **Crypto** **Configuration** **Registers**


|Starting Address|Ending Address|Width|Description|
|---|---|---|---|
|0x00_1808_1800|0x00_1808_187F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 0.|
|0x00_1808_1880|0x00_1808_18FF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 1.|
|0x00_1808_1900|0x00_1808_197F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 2.|
|0x00_1808_1980|0x00_1808_19FF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 3.|
|0x00_1808_1A00|0x00_1808_1A7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 4.|
|0x00_1808_1A80|0x00_1808_1AFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 5.|
|0x00_1808_1B00|0x00_1808_1B7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 6.|
|0x00_1808_1B80|0x00_1808_1BFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 7.|
|0x00_1808_1C00|0x00_1808_1C7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 8.|
|0x00_1808_1C80|0x00_1808_1CFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 9.|
|0x00_1808_1D00|0x00_1808_1D7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 10.|
|0x00_1808_1D80|0x00_1808_1DFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 11.|
|0x00_1808_1E00|0x00_1808_1E7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 12.|
|0x00_1808_1E80|0x00_1808_1EFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 13.|
|0x00_1808_1F00|0x00_1808_1F7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 14.|
|0x00_1808_1F80|0x00_1808_1FFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 15.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.2.17** **Peripheral** **Subregion** **—** **DMA** **Configuration** **Address** **Space** **(R_PU_DMA_CFG)**


Table 15-25 defines the registers for the 4-KByte R_PU_DMA_CFG address space shown in Table 15-6 above.


**Table** **15-25** **Description** **of** **DMA** **Address** **Space**






|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2000|64|Channel 0 source address register. The starting source address is <br>programmed by software before the DMA channel is enabled,|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2008|64|Channel 0 destination address register. The starting destination <br>address is programmed by software before the DMA channel is <br>enabled,|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2010|64|Channel 0 linked list pointer register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2018|64|Channel 0 control register. Contains information that controls the <br>DMA transfer. Must be programmed prior to enabling channel 0.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2020|64|Channel 0 source status register. After each block transfer com- <br>pletes, hardware can retrieve the source status information from the <br>address pointed to by the channel 0 Source Status Address register <br>below.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2028|64|Channel 0 destination status register. After each block transfer com- <br>pletes, hardware can retrieve the destination status information from <br>the address pointed to by the channel 0 Destination Status Address <br>register below.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2030|64|Channel 0 source status address register. After each block transfer <br>completes, hardware can retrieve the source status information from <br>the address pointed to by the this register and place it into the chan- <br>nel 0 Source Status register above.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2038|64|Channel 0 destination status register. After each block transfer com- <br>pletes, hardware can retrieve the destination status information from <br>the address pointed to by this register and place it into the channel 0 <br>Destination Status register above.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2040|64|Channel 0 configuration register. Contains fields used to configure <br>the channel 0 DMA transfer.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2048|64|Channel 0 source gather register. Specifies the number of contigu- <br>ous source transfers and whether the address increments or decre- <br>ments.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2050|64|Channel 0 destination scatter register. Specifies the number of con- <br>tiguous destination transfers and whether the address increments or <br>decrements.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2058|64|Channel 1 source address register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2060|64|Channel 1 destination address register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2068|64|Channel 1 linked list pointer register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2070|64|Channel 1 control register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2078|64|Channel 1 source status register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2080|64|Channel 1 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2088|64|Channel 1 source status address register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-25** **Description** **of** **DMA** **Address** **Space** **(Continued)**






|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2090|64|Channel 1 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2098|64|Channel 1 configuration register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20A0|64|Channel 1 source gather register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20A8|64|Channel 1 destination scatter register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20B0|64|Channel 2 source address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20B8|64|Channel 2 destination address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20C0|64|Channel 2 linked list pointer register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20C8|64|Channel 2 control register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20D0|64|Channel 2 source status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20D8|64|Channel 2 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20E0|64|Channel 2 source status address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20E8|64|Channel 2 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20F0|64|Channel 2 configuration register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20F8|64|Channel 2 source gather register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2100|64|Channel 2 destination scatter register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2108|64|Channel 3 source address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2110|64|Channel 3 destination address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2118|64|Channel 3 linked list pointer register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2120|64|Channel 3 control register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2128|64|Channel 3 source status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2130|64|Channel 3 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2138|64|Channel 3 source status address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2140|64|Channel 3 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2148|64|Channel 3 configuration register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2150|64|Channel 3 source gather register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2158|64|Channel 3 destination scatter register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22C0|64|Raw status for interrupt transfer register. Interrupt events are stored <br>in this register before masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22C8|64|Raw status for IntBlock Interrupt register. Interrupt events are stored <br>in this register before masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22D0|64|Raw status for IntSrcTran interrupt source register. Interrupt events <br>are stored in this register before masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22D8|64|Raw status for IntDestTran interrupt destination register. Interrupt <br>events are stored in this register before masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22E0|64|Raw status for IntErr Interrupt. Interrupt events are stored in this reg- <br>ister before masking.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-25** **Description** **of** **DMA** **Address** **Space** **(Continued)**






|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22E8|64|Status for IntTfr interrupt register. Channel DMA transfer complete <br>interrupt event from all channels is stored in this register after mask- <br>ing.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22F0|64|Status for IntBlock Interrupt register. Channel block complete inter- <br>rupt event from all channels is stored in this register after masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22F8|64|Status for IntSrcTran Interrupt. Channel source transaction complete <br>interrupt event from all channels is stored in this register after mask- <br>ing.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2300|64|Status for IntDestTran Interrupt. Channel destination transaction <br>complete interrupt event from all channels is stored in this register <br>after masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2308|64|Status for IntErr Interrupt. Channel error interrupt event from all <br>channels is stored in this register after masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2310|64|Mask for IntTfr Interrupt. The contents of the Raw Status register <br>‘RawTfr’ above is masked with the contents of this mask register <br>(MaskTfr).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2318|64|Mask for IntBlock Interrupt. The contents of the Raw Block register <br>‘RawBlock’ above is masked with the contents of this mask register <br>(MaskBlock).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2320|64|Mask for interrupt source transaction Interrupt. The contents of the <br>Raw Status register ‘RawSrcTran’ above is masked with the con- <br>tents of this Mask register (MaskSrcTran).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2328|64|Mask for interrupt destination transaction Interrupt. The contents of <br>the Raw Status register ‘RawDestTran’ above is masked with the <br>contents of this Mask register (MaskDestTran).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2330|64|Mask for error interrupt IntErr register. The contents of the Raw Sta- <br>tus register ‘RawErr’ above are masked with the contents of this reg- <br>ister (MaskErr).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2338|64|Clear for interrupt transfer (IntTfr) register. Each bit in the Raw <br>Transfer (RawTfr) and Status Transfer (StatusTfr) registers above <br>are cleared on the same cycle by writing a 1 to the corresponding <br>location in this register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2340|64|Clear for interrupt block (IntBlock) register Each bit in the Raw Block <br>(RawBlock) and Status Block (StatusBlock) registers above will be <br>cleared on the same cycle by setting the corresponding bit in this <br>register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2348|64|Clear for interrupt source transaction (IntSrcTran) register. Each bit <br>in the Raw Source Transaction (RawSrcTran) and Status Source <br>Transaction (StatusSrcTran) is cleared on the same cycle by setting <br>the corresponding bit in this register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**Table** **15-25** **Description** **of** **DMA** **Address** **Space** **(Continued)**






|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2350|64|Clear for interrupt destination transaction (IntDestTran) register. <br>Each bit in the Raw DestinationTransaction (RawDestTran) and Sta- <br>tus Destination Transaction (StatusDestTran) is cleared on the same <br>cycle by setting the corresponding bit in this register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2358|64|Clear for interrupt error (IntErr) register. Each bit in the Raw Error <br>(RawErr) and Status Error (StatusErr) is cleared on the same cycle <br>by setting the corresponding bit in this register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2360|64|Status for each Interrupt type. The contents of each of the five Sta- <br>tus registers (StatusTfr, StatusBlock, StatusSrcTran, StatusDstTran, <br>StatusErr) are logically ORed to produce a single bit for each inter- <br>rupt type in this register (StatusInt).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2368|64|Source software transaction request register. One bit per channel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2370|64|Destination software transaction request register. One bit per chan- <br>nel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2370|64|Source single transaction request register. One bit per channel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2378|64|Destination single transaction request register. One bit per channel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2380|64|Source last transaction request register. One bit per channel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2388|64|Destination last transaction request register. One bit per channel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2398|64|DMAC configuration register. Must be programmed before any <br>channel is enabled.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23A0|64|DMAC channel enable register. Software reads this register to <br>determine which channels are currently inactive, then enable the <br>channel by setting the corresponding bit.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23A8|64|DMAC ID register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23B0|64|DMAC test register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23C8|64|DMAC component parameters register 6. Contains encoded infor- <br>mation about the component parameter settings for DMA channel 7.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23D0|64|DMAC component parameters register 5. Contains encoded infor- <br>mation about the component parameter settings for DMA channels <br>5 and 6.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23D8|64|DMAC component parameters register 4. Contains encoded infor- <br>mation about the component parameter settings for DMA channels <br>3 and 4.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23E0|64|DMAC component parameters register 3. Contains encoded infor- <br>mation about the component parameter settings for DMA channels <br>1 and 2.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23E8|64|DMAC component parameters register 2. Contains encoded infor- <br>mation about the component parameter settings.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23F0|64|DMAC component parameters register 1. Contains encoded infor- <br>mation about the component parameter settings.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23F8|64|DMAC component ID register. Contains encoded information about <br>the component version in the upper 32 bits, and component type in <br>the lower 32 bits.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**
**15.1.3** **Mailbox** **and** **Trigger** **Subregion** **Mapping**


The Mailbox subregion memory map contains both mailboxes spaces and trigger spaces. There are a total of six mailboxes that
are used to communicate between the different agents, such as the Master Minion, Maxions, PCIe, and Service Processor (SP).
There are also two dedicated SRAM spaces for use by the various agents.


There are a total of six mailboxes and a total of three triggers.


**15.1.3.1** **Mailbox** **Subregion**


Table 15-26 shows the various regions used to access the mailboxes. Each mailbox is used to communicate between different
elements of the hardware, such as Minion, Maxion, Service Processor, and PCIe. Note that the Mailbox regions (MBOX) can
only be accessed by the specific agents as indicated in the region name.


**Table** **15-26** **Mailbox** **Subregion** **Address** **Space**













|Region Name|Region Type|Starting Address|Ending Address|Overall Region<br>Size|
|---|---|---|---|---|
|R_PU_SRAM_MM_MX|SRAM|0x00_2000_4000|0x00_2000_4FFF|4K|
|R_PU_MBOX_MM_MX|Mailbox|0x00_2000_5000|0x00_2000_5FFF|4K|
|R_PU_MBOX_MM_SP|Mailbox|0x00_2000_6000|0x00_2000_6FFF|4K|
|R_PU_MBOX_PC_MM|Mailbox|0x00_2000_7000|0x00_2000_7FFF|4K|
|R_PU_SRAM|SRAM|0x00_2000_8000|0x00_2003_FFFF|224K|
|R_PU_MBOX_MX_SP|Mailbox|0x00_3000_0000|0x00_3000_0FFF|4K|
|R_PU_MBOX_PC_MX|Mailbox|0x00_3000_1000|0x00_3000_1FFF|4K|
|R_PU_MBOX_SPARE|Mailbox|0x00_3000_2000|0x00_3000_2FFF|4K|
|R_PU_MBOX_PC_SP|Mailbox|0x00_3000_3000|0x00_3000_3FFF|4K|


_**Mailbox**_ _**Subregion**_ _**—**_ _**Master**_ _**Minion**_ _**and**_ _**Maxion**_ _**SRAM**_ _**(R_PU_SRAM_MM_MX)**_


This 4 KB SRAM space is used to provide temporary storage for us by the Master Minion and Maxion cores. Note that this
space is accessible by the Service Processor (SP), the Master Minion, and the Maxion cores. It is not accessible by any other
agent.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Master**_ _**Minion**_ _**to**_ _**Maxion**_ _**Mailbox**_ _**(R_PU_MBOX_MM_MX)**_


This 4 KB SRAM space is used to pass messages between the Master Minion core and the Maxion cores. Note that this space is
accessible by the Service Processor (SP), the Master Minion, and the Maxion cores. It is not accessible by any other agent.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Master**_ _**Minion**_ _**to**_ _**Service**_ _**Processor**_ _**Mailbox**_ _**(R_PU_MBOX_MM_SP)**_


This 4 KB SRAM space is used to pass messages between the Master Minion and the Service Processor (SP). Note that this
space is only accessible by the Service Processor (SP) and the Master Minion. It is not accessible by any other agent.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Master**_ _**Minion**_ _**to**_ _**PCIe**_ _**Mailbox**_ _**(R_PU_MBOX_PC_MM)**_


This 4 KB SRAM space is used to pass messages between the PCIe interface and the Master Minion (MM). Note that this space
is accessible by the Service Processor (SP), the Master Minion core, and the PCIe interface. It is not accessible by any other
agent.



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

_**Mailbox**_ _**Subregion**_ _**—**_ _**SRAM**_ _**(R_PU_SRAM)**_


This 224 KB SRAM space is used the temporary storage of information and is accessible by any of the following agents: Service
Processor (SP), Maxion cores, Master Minion core, and any of the peripherals (USB, UART, SPI, etc.). It is NOT accessible by
the PCIe interface.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Maxion**_ _**to**_ _**Service**_ _**Processor**_ _**Mailbox**_ _**(R_PU_MBOX_MX_SP)**_


This 4 KB space is used to pass messages between the Maxion cores and the Service Processor (SP). Note that this space is only
accessible by the Service Processor (SP) and the Maxion cores. It is not accessible by any other agent.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Maxion**_ _**to**_ _**PCIe**_ _**Mailbox**_ _**(R_PU_MBOX_PC_MX)**_


This 4 KB space is used to pass messages between the PCIe interface and the Maxion cores. Note that this space is accessible
only by the Service Processor (SP), Maxion cores, and the PCIe interface. It is not accessible by any other agent.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Spare**_ _**Mailbox**_ _**(R_PU_SPARE)**_


This 4 KB space is a spare mailbox. This space is only accessible only by the Service Processor (SP).


_**Mailbox**_ _**Subregion**_ _**—**_ _**Service**_ _**Processor**_ _**to**_ _**PCIe**_ _**Mailbox**_ _**(R_PU_MBOX_PC_SP)**_


This 4 KB space is used to pass messages between the PCIe interface and the Service Processor (SP). Note that this space is
accessible only by the Service Processor (SP) and the PCIe interface. It is not accessible by any other agent.



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.3.2** **Trigger** **Subregion**


The ET-SoC-1 provides a trigger subregion implemented as ESR registers that allow an agent to interrupt the SP by writing to
the dedicated space.


Table 15-27 shows the various regions used as triggers to initiate interrupts to the SP. Each trigger is used to communicate
between different elements of the hardware, such as Minion, Maxion, Service Processor, and PCIe. Note that the trigger subregions (TRG) can only be accessed by the dedicated agent(s) as shown.


**Table** **15-27** **Trigger** **Subregion** **Address** **Space**











|Region Name|Register Type|Starting Address|Ending Address|Overall Region<br>Size|
|---|---|---|---|---|
|R_PU_TRG_MMIN|Trigger|0x00_2000_0000|0x00_2000_1FFF|8K|
|R_PU_TRG_MMIN_SP|Trigger|0x00_2000_2000|0x00_2000_3FFF|8K|
|R_PU_TRG_MAX|Trigger|0x00_3000_4000|0x00_3000_5FFF|8K|
|R_PU_TRG_MAX_SP|Trigger|0x00_3000_6000|0x00_3000_7FFF|8K|
|R_PU_TRG_PCIE|Trigger|0x00_3000_8000|0x00_3000_9FFF|8K|
|R_PU_TRG_PCIE_SP|Trigger|0x00_3000_A000|0x00_3000_BFFF|8K|


_**Trigger**_ _**Register**_ _**Read/Write**_ _**Attributes**_


The address spaces above are divided into the following three agents; Master Minion, Maxion, and PCIe. Each agent contains a
‘trigger’ register programmed by the agent at an offset of 0x0, and a ‘clear’ register programmed by the Service Processor (SP) at
an offset of 0x2000. Each of the three ‘trigger’ regions contains a subset of registers described in the following subsections.
These read-write status of these registers is described in Table 15-28.


**Table** **15-28** **Trigger** **Register** **Read/Write** **Attributes**













|Register|Offset|Read/Write Attributes|Col4|Col5|
|---|---|---|---|---|
|<br> <br> <br> <br>**Register**|<br> <br> <br> <br>**Offset**|**Master** **Minion**|**Maxion**|**PCIe**|
|<br> <br> <br> <br>**Register**|<br> <br> <br> <br>**Offset**|**R_PU_TRG_MMIN** <br>**(0x00_2000_0000)**|**R_PU_TRG_MAX** <br>**(0x00_3000_4000)**|**R_PU_TRG_PCIE** <br>**(0x00_3000_8000)**|
|IPI_TRIGGER|0x0|RW1S|RW1S|RW1S|
|MMM_INT_INC|0x4|N/A|N/A|WO|
|PCI_INT_DEC|0x8|WO|WO|N/A|
|PCI_MMM_CNT|0xC|RO|RO|RO|
|IPI_CLEAR|0x2000|RW1C|RW1C|R1WC|


_**Trigger**_ _**Subregion**_ _**—**_ _**Master**_ _**Minion**_ _**Trigger**_ _**Interrupt**_ _**to**_ _**Service**_ _**Processor**_ _**(R_PU_TRG_MMIN)**_


This 8 KB memory space is used to trigger an interrupt by the Master Minion (MM). A write to one or more of the 32 bits at
address 0x00_2000_0000 triggers an interrupt to the Service Processor (SP). Once the bit is set, the SP services the interrupt,
then clears the interrupt by setting the same bit(s) in the R_PU_TRG_MMIN_SP space at 0x00_2000_2000 as described in the
following subsection. Note that this space is only accessible by the Service Processor (SP) and the MM.



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

Table 15-29 defines the registers for the 8-KByte R_PU_TRG_MMIN address space shown in Table 15-27 above.


**Table** **15-29** **Description** **of** **Master** **Minion** **Trigger** **Address** **Space**

|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_MMIN|0x00_2000_0000|32|Master Minion to Service Processor Interrupt Trigger (IPI_TRIGGER). <br>Allows Master Minion to trigger an interrupt to the Service Processor. <br>Setting any bit in this register will trigger an interrupt.|
|R_PU_TRG_MMIN|0x00_2000_0008|32|Master Minion Interrupt Decrement (PCI_INT_DEC). Writing 1 to a bit in <br>this register decrements the Master Minion interrupt counter. Reading <br>this bit always returns 0 and has no side effects.|
|R_PU_TRG_MMIN|0x00_2000_000C|32|Master Minion Interrupt Count (PCI_MMM_CNT).<br>This read-only register contains the current value of the Master Minion <br>interrupt counter.|



_**Trigger**_ _**Subregion**_ _**—**_ _**Service**_ _**Processor**_ _**Clear**_ _**Master**_ _**Minion**_ _**Interrupt**_ _**(R_PU_TRG_MMIN_SP)**_


This 8 KB memory space is used to clear the interrupt generated by the Master Minion (MM) to the SP by writing to the
R_PU_TRG_MMIN space as described above. After servicing the interrupt, the SP clears the interrupt by setting one or more
of the 32 bits at 0x2000_2000. The SP can set the same bits that were set by the MM at 0x2000_0000, or it can set all of the bits
of the register to ensure that all bits are cleared. Clearing a bit that has not been set has no meaning. Note that this space is only
accessible by the Service Processor (SP) and is NOT accessible by the MM.


Table 15-30 defines the registers for the 8-KByte R_PU_TRG_MMIN_SP address space shown in Table 15-27 above.


**Table** **15-30** **Description** **of** **SP** **Clear** **Master** **Minion** **Address** **Space**

|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_MMIN_SP|0x00_2000_2000|32|Service Processor Clear Master Minion Interrupt (IPI_CLEAR). <br>Writing to this register results in an atomic bit-wise AND of the cur- <br>rent state of the register and the bit-wise INVERSE of the value to <br>be written. Reading the register returns the current value.<br> <br>This register is an alias of the IPI_TRIGGER register described in <br>the previous subsection. This register is used to clear the SP PLIC <br>interrupt. The SP can set only those bits that were also set in the <br>IPI_TRIGGER register to clear them, or it can write a value of <br>0xFFFF_FFFF to clear all bits of the IPI_TRIGGER register.|



_**Trigger**_ _**Subregion**_ _**—**_ _**Maxion**_ _**Trigger**_ _**Interrupt**_ _**to**_ _**Service**_ _**Processor**_ _**(R_PU_TRG_MAX)**_


This 8 KB memory space is used to trigger an interrupt by the Maxion cores. A write to one or more of the 32 bits at address
0x00_3000_4000 triggers an interrupt to the Service Processor (SP). Once the bit is set, the SP services the interrupt, then clears
the interrupt by setting the same bit(s) in the R_PU_TRG_MAX_SP space at 0x00_3000_6000 as described below. Note that
this space is only accessible by the Service Processor (SP) and the Maxion cores.



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

Table 15-31 defines the registers for the 8-KByte R_PU_TRG_MAX address space shown in Table 15-27 above.


**Table** **15-31** **Description** **of** **Maxion** **Trigger** **Address** **Space**

|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_MAX|0x00_3000_4000|32|Maxion to Service Processor Interrupt Trigger (IPI_TRIGGER).<br>Allows the Maxions to trigger an interrupt to the Service Processor. Set- <br>ting any bit in this register will trigger an interrupt.|
|R_PU_TRG_MAX|0x00_3000_4008|32|Maxion Interrupt Decrement (PCI_INT_DEC). Writing 1 to a bit in this <br>register decrements the Maxion interrupt counter. Reading this bit always <br>returns 0 and has no side effects.|
|R_PU_TRG_MAX|0x00_3000_400C|32|Maxion Interrupt Count (PCI_MMM_CNT).<br>This read-only register contains the current value of the Maxion interrupt <br>counter.|



_**Trigger**_ _**Subregion**_ _**—**_ _**Service**_ _**Processor**_ _**Clear**_ _**Maxion**_ _**Interrupt**_ _**(R_PU_TRG_MAX_SP)**_


This 8 KB memory space is used to clear the interrupt generated by the Maxion core to the SP by writing to the
R_PU_TRG_MAX space as described above. After servicing the interrupt, the SP clears the interrupt by setting one or more of
the 32 bits at 0x3000_6000. The SP can set the same bits that were set by the MAX at 0x3000_4000, or it can set all of the bits of
the register to ensure that all bits are cleared. Clearing a bit that has not been set has no meaning. Note that this space is only
accessible by the Service Processor (SP) and is NOT accessible by the Maxions.


Table 15-32 defines the registers for the 8-KByte R_PU_TRG_MAX_SP address space shown in Table 15-27 above.


**Table** **15-32** **Description** **of** **SP** **Clear** **Maxion** **Address** **Space**

|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_MAXN_SP|0x00_3000_6000|32|Service Processor Clear Maxion Interrupt (IPI_CLEAR).<br>Writing to this register results in an atomic bit-wise AND of the cur- <br>rent state of the register and the bit-wise INVERSE of the value to <br>be written. Reading the register returns the current value.<br> <br>This register is an alias of the IPI_TRIGGER register described in <br>the previous subsection. This register is used to clear the SP PLIC <br>interrupt. The SP can set only those bits that were also set in the <br>IPI_TRIGGER register to clear them, or it can write a value of <br>0xFFFF_FFFF to clear all bits of the IPI_TRIGGER register.|



_**Trigger**_ _**Subregion**_ _**—**_ _**PCIe**_ _**Interrupt**_ _**to**_ _**Service**_ _**Processor**_ _**(R_PU_TRG_PCIE)**_


This 8 KB memory space is used to trigger an interrupt by the PCIe interface. A write to one or more of the 32 bits at address
0x00_3000_8000 causes the PCIe interface to trigger an interrupt to the Service Processor (SP). Once the bit is set, the SP services the interrupt, then clears the interrupt by setting the same bit(s) in the R_PU_TRG_PCIE_SP space at 0x00_3000_A000
as described below. Note that this space is only accessible by the Service Processor (SP) and the PCIe interface.



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

Table 15-33 defines the registers for the 8-KByte R_PU_TRG_PCIE address space shown in Table 15-27 above.


**Table** **15-33** **Description** **of** **PCIe** **Trigger** **Address** **Space**

|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_PCIE|0x00_3000_8000|32|PCIe to Service Processor Interrupt Trigger (IPI_TRIGGER).<br>Allows PCIe to trigger an interrupt to the Service Processor. Setting any <br>bit in this register will trigger an interrupt.|
|R_PU_TRG_PCIE|0x00_3000_8004|32|PCIe Interrupt Increment (MMM_INT_INC). Writing 1 to a bit in this regis- <br>ter increments the PCIe interrupt counter. Reading this bit always returns <br>0 and has no side effects.|
|R_PU_TRG_PCIE|0x00_3000_800C|32|PCIe Interrupt Count (PCI_MMM_CNT).<br>This read-only register contains the current value of the Maxion interrupt <br>counter.|



_**Trigger**_ _**Subregion**_ _**—**_ _**Service**_ _**Processor**_ _**Clear**_ _**PCIe**_ _**Interrupt**_ _**(R_PU_TRG_PCIE_SP)**_


This 8 KB memory space is used to clear the interrupt generated by the PCIe interface to the SP by writing to the
R_PU_TRG_PCIE space as described above. After servicing the interrupt, the SP clears the interrupt by setting one or more of
the 32 bits at 0x3000_A000. The SP can set the same bits that were set by the PCIE at 0x3000_8000, or it can set all of the bits of
the register to ensure that all bits are cleared. Clearing a bit that has not been set has no meaning. Note that this space is only
accessible by the Service Processor (SP) and is NOT accessible by the PCIe interface.


Table 15-34 defines the registers for the 8-KByte R_PU_TRG_PCIE_SP address space shown in Table 15-27 above.


**Table** **15-34** **Description** **of** **SP** **Clear** **Maxion** **Address** **Space**


|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_PCIE_SP|0x00_3000_A000|32|Service Processor Clear PCIe Interrupt (IPI_CLEAR).<br>Writing to this register results in an atomic bit-wise AND of the cur- <br>rent state of the register and the bit-wise INVERSE of the value to <br>be written. Reading the register returns the current value.<br> <br>This register is an alias of the IPI_TRIGGER register described in <br>the previous subsection. This register is used to clear the SP PLIC <br>interrupt. The SP can set only those bits that were also set in the <br>IPI_TRIGGER register to clear them, or it can write a value of <br>0xFFFF_FFFF to clear all bits of the IPI_TRIGGER register.|



**15.** **Esperanto** **Memory** **Map** **I/O** **Region** **Layout**

**15.1.3.3** **Mailbox** **Subregion** **Access** **Permissions**


Table 15-35 shows the various regions used to access the mailboxes. Each mailbox is used to communicate between different
elements of the hardware, such as Minion, Maxion, Service Processor, Peripheral Unit interfaces, and PCIe. Note that the Mailbox regions (MBOX) and the corresponding trigger subregions (TRG) can only be accessed by the specific masters.


**Table** **15-35** **Mailbox** **Subregion** **Access** **Permissions**















|Region Name|Access Permissions|Col3|Col4|Col5|Col6|
|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|**Service** <br>**Processor**|**Maxion** <br>**Cores**|**Minion** <br>**Cores**|**Peripheral** <br>**Unit**|<br>**PCIe**|
|R_PU_TRG_MMIN|Yes|No|PMA_E1|No|No|
|R_PU_TRG_MMIN_SP|Yes|No|No|No|No|
|R_PU_SRAM_MM_MX|Yes|Yes|PMA_E|No|No|
|R_PU_MBOX_MM_MX|Yes|Yes|PMA_E|No|No|
|R_PU_MBOX_MM_SP|Yes|No|PMA_E|No|No|
|R_PU_MBOX_PC_MM|Yes|No|PMA_E|No|Yes|
|R_PU_SRAM_LO|Yes|Yes|PMA_E|Yes|No|
|R_PU_SRAM_MID|Yes|Yes|PMA_E|Yes|No|
|R_PU_SRAM_HI|Yes|Yes|PMA_E|Yes|No|
|R_PU_MBOX_MX_SP|Yes|Yes|No|No|No|
|R_PU_MBOX_PC_MX|Yes|Yes|No|No|Yes|
|R_PU_MBOX_SPARE|Yes|No|No|No|No|
|R_PU_MBOX_PC_SP|Yes|No|No|No|Yes|
|R_PU_TRG_MAX|Yes|Yes|No|No|No|
|R_PU_TRG_MAX_SP|Yes|No|No|No|No|
|R_PU_TRG_PCIE|Yes|No|No|No|Yes|
|R_PU_TRG_PCIE_SP|Yes|No|No|No|No|


1. This is a conditional access. PMA_E is a configuration bit in each Minion Shire.



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**
#### **15.2 Service Processor Region**

This 1G Service Processor (SP) address space is completely private to the service processor located in the I/O Shire and can not
be accessed from any other agent. As such, all agents in the platform other than the SP will generate an access fault on any type
of access (read, write, execute, atomic) to this region.


**15.2.1** **Service** **Processor** **Address** **Map**


Table 15-36 below documents the sub-regions within the SP region.


**Table** **15-36** **Service** **Processor** **Region** **Address** **Map**






























|Region Name|Description|Starting Address|Ending Address|Region<br>Size|
|---|---|---|---|---|
|R_SP_ROM|Service Processor ROM|0x00_4000_0000|0x00_4001_FFFF|128K|
|R_SP_U0ESR|Service Processor User 0 ESR|0x00_4008_0000|0x00_4008_0FFF|4K|
|R_SP_U1ESR|Service Processor User 1 ESR|0x00_4008_1000|0x00_4008_1FFF|4K|
|R_SP_SPIO_REGBUS|Service Processor I/O Register Bus|0x00_4010_0000|0x00_401F_FFFF|1M|
|R_SP_PU_MAIN_REGBUS|Service Processor Main Register Bus|0x00_4020_0000|0x00_402F_FFFF|1M|
|R_SP_PSHIRE_REGBUS|Service Processor PCIe Shire Register <br>Bus|0x00_4030_0000|0x00_403F_FFFF|1M|
|R_SP_SRAM|Service Processor SRAM|0x00_4040_0000|0x00_404F_FFFF|1M|
|R_SP_MAIN_NOC_REGBUS|Service Processor Main NOC Register <br>Bus|0x00_4200_0000|0x00_43FF_FFFF|32M|
|R_SP_PLIC|Service Processor PLIC|0x00_5000_0000|0x00_51FF_FFFF|32M|
|R_SP_VAULT|Service Processor Vault|0x00_5200_0000|0x00_5201_FFFF|128K|
|R_SP_I2C0|Service Processor I2C 0 port|0x00_5202_0000|0x00_5202_0FFF|4K|
|R_SP_SPI0|Service Processor SPI 0 port|0x00_5202_1000|0x00_5202_1FFF|4K|
|R_SP_UART0|Service Processor UART 0 port|0x00_5202_2000|0x00_5202_2FFF|4K|
|R_SP_GPIO|Service Processor GPIO port|0x00_5202_3000|0x00_5202_3FFF|4K|
|R_SP_WDT|Service Processor Watchdog Timer|0x00_5202_4000|0x00_5202_4FFF|4K|
|R_SP_TIMER|Service Processor Timer|0x00_5202_5000|0x00_5202_5FFF|4K|
|R_SP_EFUSE|Service Processor eFuse bank|0x00_5202_6000|0x00_5202_7FFF|8K|
|R_SP_CRU|Service Processor Clock and Reset|0x00_5202_8000|0x00_5202_8FFF|4K|
|R_SP_MISC|Service Processor Miscellaneous|0x00_5202_9000|0x00_5202_9FFF|4K|
|R_SP_RVTIM|Service Processor RISC-V timer|0x00_5210_0000|0x00_5210_0FFF|4K|
|R_SP_PVT0|Service Processor Process/Voltage/ <br>Temp 0|0x00_5400_0000|0x00_5400_FFFF|64K|
|R_SP_PVT1|Service Processor Process/Voltage/ <br>Temp 1|0x00_5401_0000|0x00_5401_FFFF|64K|
|R_SP_PVT2|Service Processor Process/Voltage/ <br>Temp 2|0x00_5402_0000|0x00_5402_FFFF|64K|
|R_SP_PVT3|Service Processor Process/Voltage/ <br>Temp 3|0x00_5403_0000|0x00_5403_FFFF|64K|



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-36** **Service** **Processor** **Region** **Address** **Map** **(Continued)**























|Region Name|Description|Starting Address|Ending Address|Region<br>Size|
|---|---|---|---|---|
|R_SP_PVT4|Service Processor Process/Voltage/ <br>Temp 4|0x00_5404_0000|0x00_5404_FFFF|64K|
|R_SP_I2C1|Service Processor I2C 1 port|0x00_5405_0000|0x00_5405_0FFF|4K|
|R_SP_SPI1|Service Processor SPI 1 port|0x00_5405_1000|0x00_5405_1FFF|4K|
|R_SP_UART1|Service Processor UART 1 port|0x00_5405_2000|0x00_5405_2FFF|4K|
|R_SP_PLL0|Service Processor PLL0|0x00_5405_3000|0x00_5405_3FFF|4K|
|R_SP_PLL1|Service Processor PLL1|0x00_5405_4000|0x00_5405_4FFF|4K|
|R_SP_PLL2|Service Processor PLL2|0x00_5405_5000|0x00_5405_5FFF|4K|
|R_SP_PLL3|Service Processor PLL3|0x00_5405_6000|0x00_5405_6FFF|4K|
|R_SP_PLL4|Service Processor PLL4|0x00_5405_7000|0x00_5405_7FFF|4K|
|R_SP_DMA_RELOC|Service Processor DMA relocation|0x00_5405_8000|0x00_5405_8FFF|4K|
|R_SP_DMA|Service Processor DMA memory|0x00_5600_7000|0x00_5600_7FFF|4K|
|R_SP_AXI_COMM|Service Processor AXI communicator|0x00_5610_0000|0x00_561F_FFFF|1M|
|R_SP_PLLMX0|Service Processor PLLMX0|0x00_5800_0000|0x00_5800_0FFF|4K|
|R_SP_PLLMX1|Service Processor PLLMX1|0x00_5800_1000|0x00_5800_1FFF|4K|
|R_PCIE_ESR|Service Processor PCIe <br>Esperanto Status Registers|0x00_5820_0000|0x00_5820_0FFF|4K|
|R_PCIE_PLLP0|PCIe PLL 0 for PCie Shire 0|0x00_5820_1000|0x00_5820_1FFF|4K|
|R_PCIE_APB_SUBSYS|PCIe APB subsystem|0x00_5840_0000|0x00_585F_FFFF|2M|
|R_SHIRE_LPDDR|Shire low-power DDR memory|0x00_6000_0000|0x00_7FFF_FFFF|512M|


**15.2.2** **Service** **Processor** **I/O** **Access** **Permissions**


Table 15-37 shows the access permissions for the various SPIO subregions.


**Table** **15-37** **SPIO** **Subregion** **Access** **Permissions**














|Region Name|Access Permissions|Col3|Col4|Col5|Col6|
|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|**Service** <br>**Processor**|**Maxion** **Cores**|**Minion** <br>**Cores**|**Peripheral** <br>**Unit**|<br>**PCIe**|
|R_SP_ROM|Yes|No|No|No|No|
|R_SP_U0ESR|Yes|No|No|No|No|
|R_SP_U1ESR|Yes|No|No|No|No|
|R_SP_SPIO_Regbus|Yes|No|No|No|No|
|R_SP_PU_Main_Regbus|Yes|No|No|No|No|
|R_SP_PShire_RegBus|Yes|No|No|No|No|
|R_SP_SRAM|Yes|No|No|No|No|
|R_SP_Main_NOC_Regbus|Yes|No|No|No|No|



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-37** **SPIO** **Subregion** **Access** **Permissions** **(Continued)**














|Region Name|Access Permissions|Col3|Col4|Col5|Col6|
|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|**Service** <br>**Processor**|**Maxion** **Cores**|**Minion** <br>**Cores**|**Peripheral** <br>**Unit**|<br>**PCIe**|
|R_SP_PLIC|Yes|No|No|No|No|
|R_SP_Vault|Yes|No|No|No|No|
|R_SP_i2c0|Yes|No|No|No|No|
|R_SP_spi0|Yes|No|No|No|No|
|R_SP_uart0|Yes|No|No|No|No|
|R_SP_gpio|Yes|No|No|No|No|
|R_SP_wdt|Yes|No|No|No|No|
|R_SP_timer|Yes|No|No|No|No|
|R_SP_eFuse|Yes|No|No|No|No|
|R_SP_CRU|Yes|No|No|No|No|
|R_SP_MISC|Yes|No|No|No|No|
|R_SP_RVTim|Yes|No|No|No|No|
|R_SP_PVT0|Yes|No|No|No|No|
|R_SP_PVT1|Yes|No|No|No|No|
|R_SP_PVT2|Yes|No|No|No|No|
|R_SP_PVT3|Yes|No|No|No|No|
|R_SP_PVT4|Yes|No|No|No|No|
|R_SP_i2c1|Yes|No|No|No|No|
|R_SP_spi1|Yes|No|No|No|No|
|R_SP_uart1|Yes|No|No|No|No|
|R_SP_PLL0|Yes|No|No|No|No|
|R_SP_PLL1|Yes|No|No|No|No|
|R_SP_PLL2|Yes|No|No|No|No|
|R_SP_PLL3|Yes|No|No|No|No|
|R_SP_PLL4|Yes|No|No|No|No|
|R_SP_DMA_RELOC|Yes|No|No|No|No|
|R_SP_DMA|Yes|No|No|No|No|
|R_SP_AXI_COMM|Yes|No|No|No|No|
|R_SP_PLLMX0|Yes|No|No|No|No|
|R_SP_PLLMX1|Yes|No|No|No|No|
|R_PCIE_ESR|Yes|No|No|No|No|
|R_PCIE_PLLP0|Yes|No|No|No|No|
|R_PCIE_APB_SUBSYS|Yes|No|No|No|No|
|R_SHIRE_lpddr|Yes|No|No|No|No|



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**
**15.2.3** **SPIO** **Region** **Address** **Spaces**


The following subsections describe the various address spaces within the Service Processor address region listed in Table 15-36.



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**15.2.3.1** **SPIO** **—** **Service** **Processor** **ROM** **Address** **Space** **(R_SP_ROM)**


This 128 KB space contains the boot code for the Service Processor (SP). This ROM is for use by the SP only and is not accessible by any other agent.



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-38** **Description** **of** **SPIO** **U0ESR** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_U0ESR<br>(Continued)|0x00_4008_002C|32|User 0 USB2 PHY high speed DC voltage adjustment reg- <br>ister. Bits 1:0 set the TXVREFTUNE strapping pins on the <br>USB2 PHY. The TXVREFTUNE strapping pins set the <br>high-speed DC voltage level adjustment.|
|R_SP_U0ESR<br>(Continued)|0x00_4008_0030|32|User 0 USB2 PHY high speed transmitter rise/fall adjust- <br>ment register. Bits 1:0 set the TXRISETUNE strapping <br>pins on the USB2 PHY. The TXRISETUNE strapping pins <br>set the high-speed transmitter rise/fall time adjustment.|
|R_SP_U0ESR<br>(Continued)|0x00_4008_0034|32|User 0 USB2 PHY source impedance adjustment register. <br>Bits 1:0 set the TXRESTUNE strapping pins on the USB2 <br>PHY. The TXRESTUNE strapping pins set the USB <br>source impedance adjustment.|
|R_SP_U0ESR<br>(Continued)|0x00_4008_0038|32|User 0 USB2 PHY pre-emphasis current control register. <br>Bits 1:0 set the TXPREEMPAMPTUNE strapping pins on <br>the USB2 PHY. The TXPREEMPAMPTUNE strapping <br>pins set the high-speed transmitter pre-emphasis current <br>control.|
|R_SP_U0ESR<br>(Continued)|0x00_4008_003C|32|User 0 USB2 PHY pre-emphasis duration control register. <br>Bits 1:0 set the TXPREEMPPULSETUNE strapping pins <br>on the USB2 PHY. The TXPREEMPPULSETUNE strap- <br>ping pins set the high-speed transmitter pre-emphasis <br>duration control.|



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-39** **Description** **of** **SPIO** **U1ESR** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_U1ESR<br>(Continued)|0x00_4008_102C|32|User 1 USB2 PHY high speed DC voltage adjustment reg- <br>ister. Bits 1:0 set the TXVREFTUNE strapping pins on the <br>USB2 PHY. The TXVREFTUNE strapping pins set the <br>high-speed DC voltage level adjustment.|
|R_SP_U1ESR<br>(Continued)|0x00_4008_1030|32|User 1 USB2 PHY high speed transmitter rise/fall adjust- <br>ment register. Bits 1:0 set the TXRISETUNE strapping <br>pins on the USB2 PHY. The TXRISETUNE strapping pins <br>set the high-speed transmitter rise/fall time adjustment.|
|R_SP_U1ESR<br>(Continued)|0x00_4008_1034|32|User 1 USB2 PHY source impedance adjustment register. <br>Bits 1:0 set the TXRESTUNE strapping pins on the USB2 <br>PHY. The TXRESTUNE strapping pins set the USB <br>source impedance adjustment.|
|R_SP_U1ESR<br>(Continued)|0x00_4008_1038|32|User 1 USB2 PHY pre-emphasis current control register. <br>Bits 1:0 set the TXPREEMPAMPTUNE strapping pins on <br>the USB2 PHY. The TXPREEMPAMPTUNE strapping <br>pins set the high-speed transmitter pre-emphasis current <br>control.|
|R_SP_U1ESR<br>(Continued)|0x00_4008_103C|32|User 1 USB2 PHY pre-emphasis duration control register. <br>Bits 1:0 set the TXPREEMPPULSETUNE strapping pins <br>on the USB2 PHY. The TXPREEMPPULSETUNE strap- <br>ping pins set the high-speed transmitter pre-emphasis <br>duration control.|



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**15.2.3.4** **SPIO** **—** **Service** **Processor** **I/O** **Register** **Bus** **(R_SP_SPIO_REGBUS)**


The SPIO_REGBUS is a 1 MB space that maps to address spaces 0x00_4010_0000 to 0x00_401F_FFFF. The SPIO_REGBUS is
an internal IP block that contains configuration registers used to communicate with the I/O Shire, the Maxion Shire, and the
PCIe register bus.


The registers in this space are set by the boot code at reset and should not need to be accessed by the user. If access to these registers is required, please contact Esperanto for more information on this address space.



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**15.2.3.5** **SPIO** **—** **Service** **Processor** **Main** **Register** **Bus** **Address** **Space** **(R_SP_PU_MAIN_REGBUS)**


The PU_MAIN_REGBUS is a 1 MB space that maps to address spaces 0x00_4020_0000 to 0x00_402F_FFFF. The
PU_MAIN_REGBUS is a proprietary IP block that contains configuration registers used to communicates with the four router
clocks, I/O Shire, and Maxion Shire.


The registers in this space are set by the boot code at reset and should not need to be accessed by the user. If access to these registers is required, please contact Esperanto for more information on this address space.



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**15.2.3.6** **SPIO** **—** **Service** **Processor** **PCIe** **Shire** **Register** **Bus** **Address** **Space** **(R_SP_PSHIRE_REGBUS)**


The SP_PSHIRE_REGBUS is a 1 MB space that maps to address spaces 0x00_4030_0000 to 0x00_403F_FFFF. The
SP_PSHIRE_REGBUS is a proprietary IP block that contains configuration registers used to communicate with all ET-Minion
cores, PCIe Endpoints, and the PCIe Root.


The PCIe is factory-configured for Endpoint operation. If Root operation is desired, the customer should contact Esperanto for
details.


The registers in this space are set by the boot code at reset and should not need to be accessed by the user. If access to these registers is required, please contact Esperanto for more information on this address space.



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**15.2.3.7** **SPIO** **—** **Service** **Processor** **SRAM** **Address** **Space** **(R_SP_SRAM)**


This 1 MB space is used for temporary storage by the SP. This memory is for use by the SP only and is not available to any other
agent.



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**15.2.3.8** **SPIO** **—** **Service** **Processor** **Main** **NOC** **Register** **Bus** **Address** **Space** **(R_SP_MAIN_NOC_REGBUS)**


The SP_MAIN_NOC_REGBUS is a 32 MB space that maps to address spaces 0x00_4200_0000 to 0x00_43FF_FFFF. The
SP_MAIN_NOC_REGBUS is a proprietary IP block that contains configuration registers used to communicate with all ETMinion cores, the I/O Shire, the PCIe Shire, and the eight Memory Shires.


The registers in this space are set by the boot code at reset and should not need to be accessed by the user. If access to these registers is required, please contact Esperanto for more information on this address space.



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-40** **Description** **of** **SPIO** **PLIC** **Memory** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-41** **Description** **of** **SPIO** **VAULT** **Memory** **Space** **(Continued)**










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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-42** **Description** **of** **SPIO** **I2C** **Port** **0** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-44** **Description** **of** **SPIO** **UART0** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-44** **Description** **of** **SPIO** **UART0** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20D4|32|Time-out counter reset value register. Bits 3:0 contain <br>valid value.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20F4|32|Component parameter register. Bits 31:0 contain valid val- <br>ues.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20F8|32|UART0 component version register.|
|R_SP_UART0 <br>(4 KB)<br>(Continued)|0x00_5202_20FC|32|UART0 component type register.|



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-47** **Description** **of** **TIMER** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-48** **Description** **of** **EFUSE** **Address** **Space** **(Continued)**






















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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-48** **Description** **of** **EFUSE** **Address** **Space** **(Continued)**




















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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-49** **Description** **of** **SPIO** **CRU** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-49** **Description** **of** **SPIO** **CRU** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-49** **Description** **of** **SPIO** **CRU** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-49** **Description** **of** **SPIO** **CRU** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-50** **Description** **of** **SPIO** **MISC** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_MISC<br>(Continued)|0x00_5202_9024|32|SP_ICACHE_ECC_INT_CAUSE_HI. Contains informa- <br>tion on instruction cache address error and interrupt over- <br>flow errors. Contents are valid only when the <br>SP_ICACHE_ECC_INT_PEND interrupt pending bit is <br>set.|
|R_SP_MISC<br>(Continued)|0x00_5202_9028|32|MAX_RESET_BOOT_VECTOR_LO. Contains the lower <br>32 bits of 40-bit Maxion reset boot vector. Sets the location <br>Maxion cores vector to after deasserting reset.|
|R_SP_MISC<br>(Continued)|0x00_5202_902C|32|MAX_RESET_BOOT_VECTOR_HI. Contains the upper 8 <br>bits of 40-bit Maxion reset boot vector. Sets the location <br>Maxion cores vector to after deasserting reset.|
|R_SP_MISC<br>(Continued)|0x00_5202_9030|32|MAXSHIRE_L2HPF_CTRL. Bits 4:0 control the Maxion <br>Shire L2 prefetcher. Used to disable or flush hardware <br>prefetcher, clear the count after so many accesses, and <br>enable/disable next line prefetching,|
|R_SP_MISC<br>(Continued)|0x00_5202_9034|32|PU_USB20P_UST_EN. Bit 0 controls the ust_usb2_en_ip <br>pin on the USB communicator hub. If this bit is cleared to <br>0, the USB communicator hub is completely bypassed and <br>the USB PHY is connected directly to the USB controller.<br> <br>If this bit is set to 1, the USB communicator hub is not <br>bypassed and the USB controller can be accessed. All <br>other bits are unused.|
|R_SP_MISC<br>(Continued)|0x00_5202_9038|32|MAXSHIRE_DEFEATURE_PROBES. When bit 0 is set, <br>disable probing in the Maxion shire broadcast hub. This <br>effectively puts the Shire in single core mode and disables <br>cache coherence, which improves L2 access latency. All <br>other bits are unused.|



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**15.2.3.20** **SPIO** **—** **Service** **Processor** **RISC-V** **Timer** **Address** **Space** **(R_SP_RVTIM)**


The RISC-V timer block in the SPIO contains two registers, _mtime_ and _mtimecmp_ . These two registers work together to determine when a RISC-V timer interrupt should be generated.


Table 15-51 defines the registers for the 4-KByte R_SP_RVTIM address space shown in Table 15-36 above.


**Table** **15-51** **Description** **of** **SPIO** **RVTIM** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_RVTIM <br>(4 KB)|0x00_5210_0000|32|_mtime_. 64-bit timer counter. This timer increments in 100 <br>ns intervals. The _mtimecmp_ register is compared to the <br>value in this register. When the two are equal, an RV timer <br>interrupt is generated.|
|R_SP_RVTIM <br>(4 KB)|0x00_5210_0008|32|_mtimecmp_. 64-bit timer counter compare. Software sets <br>the desired timer interval using this register. The value is <br>then compared to the value in the _mtime_ register. When <br>the two are equal, an RV timer interrupt is generated.|



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-52** **Description** **of** **SPIO** **PVT0** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-52** **Description** **of** **SPIO** **PVT0** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-52** **Description** **of** **SPIO** **PVT0** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-52** **Description** **of** **SPIO** **PVT0** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-52** **Description** **of** **SPIO** **PVT0** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-52** **Description** **of** **SPIO** **PVT0** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-53** **Description** **of** **SPIO** **PVT1** **Address** **Space** **(Continued)**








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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-54** **Description** **of** **SPIO** **PVT2** **Address** **Space** **(Continued)**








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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-55** **Description** **of** **SPIO** **PVT3** **Address** **Space** **(Continued)**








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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-57** **Description** **of** **SPIO** **I2C** **Port** **1** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-59** **Description** **of** **SPIO** **UART1** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-59** **Description** **of** **SPIO** **UART1** **Address** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20D4|32|Time-out counter reset value register. Bits 3:0 contain <br>valid value.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20F4|32|Component parameter register. Bits 31:0 contain valid val- <br>ues.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20F8|32|UART1 component version register.|
|R_SP_UART1 <br>(4 KB)<br>(Continued)|0x00_5205_20FC|32|UART1 component type register.|



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-60** **Description** **of** **SPIO** **PLL0** **Memory** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-61** **Description** **of** **SPIO** **PLL1** **Memory** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-62** **Description** **of** **SPIO** **PLL2** **Memory** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-63** **Description** **of** **SPIO** **PLL3** **Memory** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-64** **Description** **of** **SPIO** **PLL4** **Memory** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-66** **Description** **of** **SPIO** **DMA** **Configuration** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-66** **Description** **of** **SPIO** **DMA** **Configuration** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-66** **Description** **of** **SPIO** **DMA** **Configuration** **Address** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-66** **Description** **of** **SPIO** **DMA** **Configuration** **Address** **Space** **(Continued)**






|Region Name|Address|Channel|Width|Description|
|---|---|---|---|---|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73F0||64|DMAC component parameters register 1. Contains encoded <br>information about the component parameter settings.|
|R_SP_DMA <br>(4 KB)<br>(Continued)|0x00_5600_73F8||64|DMAC component ID register. Contains encoded information <br>about the component version in the upper 32 bits, and com- <br>ponent type in the lower 32 bits.|



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-67** **Description** **of** **SPIO** **AXI** **COMM** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_0090|32|ds_buf_sts. Downstream buffer status register. Indicates full/ <br>empty status of buffer, status of the read/write operation, and <br>number of messages contained in the buffer.|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_0094|32|ds_rd_sts. Downstream read status register. Bits 15:0 contain <br>general read status, including message status, number of words <br>in the message, and header information.|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_009C|32|ds_evt. Downstream event register. Bits 7:0 contain the event <br>number of the downstream event. Bit 8 indicates event valid.|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_00A0|32|ds_evt_ctl. Downstream event control register. Bits 1:0 contain <br>the event FIFO enable and flush FIFO signals respectively.|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_00A4|32|ds_evt_sts. Downstream event status register. Bits 7:0 indicate <br>the number of events in the downstream FIFO. Bit 8 indicates <br>FIFO empty, and bit 9 indicates FIFO full.|
|R_SP_AXI_COMM<br>(Continued)|0x00_5610_00A8|32|ds_evt_filter. Downstream event filter register. Bits 7:0 are the <br>filter mask, and bits 15:8 are the filter match.|



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-68** **Description** **of** **SPIO** **Maxion** **PLL0** **Memory** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-69** **Description** **of** **SPIO** **Maxion** **PLLMX1** **Memory** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

**Table** **15-71** **Description** **of** **SPIO** **PCIe** **PLL0** **Memory** **Space** **(Continued)**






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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Service** **Processor** **Region**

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



**15.** **Esperanto** **Memory** **Map** **Scratchpad** **Subregion** **Layout**

**15.2.3.42** **SPIO** **—** **Service** **Processor** **Low-Power** **DDR** **Memory** **Address** **Space** **(R_SHIRE_LPDDR)**


The SHIRE_LPDDR is a 512 MB space that maps to address spaces 0x00_6000_0000 to 0x00_7FFF_FFFF. The SHIRE_LPDDR
is an internal IP controller block that contains configuration registers used to communicate with all 16 DDR controllers, as well
as the PLL registers for all Memshires. As such, this space is comprised of eight 64 MB contiguous blocks. It functions as the
Regbus for the DDR controllers, allowing each controller to communicate with the others.


The registers in this space are set by the boot code at reset and should not need to be accessed by the user. If access to these registers is required, please contact Esperanto for more information on this address space.

#### **15.3 Scratchpad Subregion Layout**

As shown in Table 15-1, the Scratchpad memory occupies a 2 GB space in the range of 0x00_8000_0000 to 0x00_FFFF_FFFF.


The ET-SoC-1 contains 34 ET-Minion Shires, with each Shire having 4 MBytes of SRAM space. In addition, the I/O Shire also
has 4 MBytes of SRAM for use by the ET-Maxion cores. This SRAM space can be split across L2 cache, L3 cache, and Scratchpad space. Hence, in the extreme case that the ET-SoC-1 was operated with maximum Scratchpad capacity, the ET-SoC-1 could
have up to 35 Shires x 4 MBytes of Scratchpad RAM per Shire = 140 MBytes of Scratchpad space.


The Scratchpad region allows any agent in the system to read/write any portion of the available Scratchpad. As with the ESR
address space, the address contains the explicit Shire target where the Scratchpad is found. Note that maximum capacity will
not be a production configuration, as the 34th shire will be designated as a powered down yield recovery spare.


The Minion cores can access the Scratchpad subregion space using one or two formats called Format 0 and Format 1. These
formats are differentiated by the state of address bit 30.


     - Format 0: Bit [30] set to 0: In this form, the virtual Shire ID is placed in bits [29:23] and the address within the
Scratchpad is placed in bits [22:0].


     - Format 1: Bit [30] set to 1: In this arrangement the virtual Shire ID is placed in bits [29:28] and [10:6] such that
consecutive Scratchpad lines addresses are located in different shire caches. The bits indicating the offset within
the Scratchpad are located in address bits [27:11] and [5:0].


The above formats are only available for the ET-Minion cores. For the ET-Maxion cores, Service Processor, and PCIe blocks,
they must use the hardware format. In this case, the format of the Scratchpad addresses always gets converted to format 0, with
bit [30] being a duplicate of bit [29]. To simplify software, any ET-Minion request to the Scratchpad region that has the Shire
ID[6:0] bits set to 7’b1111111 targets the local Shire Scratchpad memory.



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**
#### **15.4 Esperanto System Register (ESR) Subregion Layout**

The ESR region holds all the Esperanto System Registers defined in the ET-SoC-1 device. All ESRs are 64 bits in size and
aligned to a 64-bit boundary. The ESR registers occupy a 2 GB region in the range of 0x00_8000_0000 to 0x00_FFFF_FFFF.


This region is subdivided into four major sub-regions based on bits [31:30] of the address, known as the protection bits, or PP
bits in short, that are used to encode the privilege mode. These protection bits define the minimum privilege mode required to
access an ESR located within that region. The encoding of the PP bits is as follows:


     - 00 for user mode


     - 01 for supervisor mode


     - 11 for machine mode


     - 10 is reserved for debug hardware access and accesses shall always be trapped by agents as an “access fault”, except
when performed by the Service Processor in M-mode


The PP bits encode the minimum privilege required. As a result;


     - M-mode software can access any ESR in the 00, 01, and 11 spaces (but not the 10 space).


     - S-mode software can access any ESR with PP in the 00 or 01 spaces


     - U-mode software can only access ESRs located in the 00 space.


Accesses from privilege modes that do not meet the minimum privileges will trap with an access fault exception. Accesses from
modes with sufficient privileges to non-existent ESRs will trap with a local bus error interrupt.


Within each privilege level, the address is further subdivided by bits 29:22, which encode the ShireID where the ESR is located.
Bits 29:22 provide 256 possible options that are encoded decimally as follows:


     - 0 through 33 indicate Minion Shires 0 through 33


     - 232 through 239 indicate Memory shires 0 through 7


     - 253 indicates the PCIe-Shire


     - 254 indicates the IO shire


     - 255 always indicates “the local minion shire”. Agents located in a Minion shire (only) can refer to local ESRs
located in their own shire by using this encoding.


Any other encoding is effectively a non-existent ESR access. The address spaces decoded above are further described in the following subsections.


**15.4.1** **ET-Minion** **Shire** **ESR** **Registers**


The ET-SoC-1 devices contains 34 ET-Minion Shires. Each Shire contains 32 ET-Minion cores. As mentioned in the previous
section, each specific ET-Minion Shire is accessed using bits 29:22 of the address. If the address contains a decimal value of 33
or less, the access is to one of the ET-Minion Shires. This equates to a hexadecimal value of 0x00 through 0x21.


Bits 21:20 of the address are further used to direct read and write operations to the appropriate subunit. These bits are encoded
as follows:


     - 00: Hart ESR registers, bit 11 = 0.


     - 01: Neighborhood specific ESR register.


     - 11: Shire Cache ESR registers, bits 19:17 = 000.


     - 11: Shire Other ESR registers. bits 19:17 = 010.


Figure 15-1 shows the ET-Minion Shire ESR register map. Each of these spaces is described in the following subsections.



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

Table 15-73 shows the layout of the Neighborhood ESR addressing scheme.


**Table** **15-73** **ET-Minion** **Shire** **ESR** **Addressing**


ESR Type 39 38 37 36 35 34 33 32 31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0





































|Hart|0|0|0|0|0|0|0|1|P|P|Shire<br>0 - 34 = Minion|0|0|M|M|M|M|M|M|M|T|0|R|R|R|R|R|R|R|R|0|0|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|Neighborhood|Neighborhood|Neighborhood|Neighborhood|Neighborhood|Neighborhood|Neighborhood|Neighborhood|Neighborhood|Neighborhood|Neighborhood|Neighborhood|0|1|N|N|N|N|R|R|R|R|R|R|R|R|R|R|R|R|R|R|R|R|
|Shire Cache|Shire Cache|Shire Cache|Shire Cache|Shire Cache|Shire Cache|Shire Cache|Shire Cache|Shire Cache|Shire Cache|Shire Cache|Shire Cache|1|1|0|0|0|B|B|B|B|R|R|R|R|R|R|R|R|R|R|R|R|R|
|Shire Other|Shire Other|Shire Other|Shire Other|Shire Other|Shire Other|Shire Other|Shire Other|Shire Other|Shire Other|Shire Other|Shire Other|1|1|0|1|0|R|R|R|R|R|R|R|R|R|R|R|R|R|R|R|R|R|


Legend:


_P_ = Protection Bits. 00 = User, 01 = Supervisor, 10 = Service Processor, 11 = Machine


_Shire_ = encoding of the Shire being accessed. 0 - 34 = ET-Minion Shires (232 - 239 = Memory Shires)


_M_ = ET-Minion core within the Shire. There are 32 cores in each Shire. Used to access the Hart registers.


_T_ = Thread (hart). Within each ET-Minion core, 0 = hart 0, 1 = hart 1.


_R_ = Register offset.


_N_ = Neighborhood. There are eight ET-Minion cores within a neighborhood and four neighborhoods within each Shire.


_B_ = Bank. Used when accessing the Shire Cache registers as there are 4 banks in the cache.



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**15.4.1.1** **Hart** **ESR** **Register** **Address** **Encoding**


This region is available in debug mode only and is not accessible during normal operation. As such, the registers are not
described here.



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**15.4.1.2** **Neighborhood** **ESR** **Address** **Encoding**


This region is used to host neighborhood-specific ESRs that are shared by all the minions within a neighborhood. Bits [19:16]
indicate the neighborhood where the ESR is located as a binary encoded neighborhood index (‘0011 addresses neighborhood
3). Setting these 4 bits to ‘1111 on a write operation will broadcast the write to ALL neighborhoods within a Shire. This broadcast feature is not available for read operations.


The Neighborhood ESR register layout is as follows:

 - Bits 39:33: These bits are always 0.

 - Bits 32: This bit is always 1.

 - Bits 31:30: Protection bits (defined in Section 15.4 “Esperanto System Register (ESR) Subregion Layout” above).

 - Bits 29:22: Selects one of 34 Shires.

 - Bits 21:20: These bits are always 0 and 1 respectively.

 - Bits 19:16: Selects one of 4 ET-Minion Neighborhoods.

 - Bits 15:3: Selects the Neighborhood ESR register.

 - Bits 2:0: These bits are always 0.


Table 15-74 shows the layout of the Neighborhood ESR addressing scheme.


**Table** **15-74** **ET-Minion** **Neighborhood** **ESR** **Addressing** **[1 ]**


32 31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0


1. P = Protection Bits (2)



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**15.4.1.3** **Neighborhood** **ESR** **Register** **Map**


Each ET-Minion Shire in the ET-SoC-1 processor is divided into four Neighborhoods as described in Chapter 1, with each
Neighborhood containing eight ET-Minion cores. The register set described in this section is instantiated per-Neighborhood,
hence there are four sets of these registers per ET-Minion Shire x 34 Shires.


_**Neighborhood**_ _**Register**_ _**Sets**_ _**per**_ _**ET-Minion**_ _**Shire**_


Table 15-75 below lists the address range for each ET-Minion Shire. In this table, address nibble 31:28 is labeled with an ‘m’,
which stands for ‘mode’. This variable is intended to differentiate the operating mode. In this 4-bit nibble, bits 31:30 are used to
select the operating mode, while bits 29:28 are part of the Shire selection value and are always 0. As such, this nibble can have a
hexadecimal value of 0x0, 0x4, 0x8, or 0xC and is encoded as follows:

- m = 0000 = 0x0 = User mode

- m = 0100 = 0x4 = Supervisor mode

- m = 1000 = 0x8 = Service Processor mode

- m = 1100 = 0xC = Machine mode


In Table 15-83 below, Shire 0 shows the encoding of bits 31:30 and the associated address ranges used for each mode. For Shires
1 - 32, the variable ‘m’ is used to represent these four address ranges.


The ‘N’ in the table below applies to the Neighborhood as shown in Table 15-76. ‘N’ can have a value 0, 1, 2, 3, and 15. Values of
4 - 14 (4 - 0xE) are not used. Note that encoding 15 is only legal for write operations and is a broadcast write to all Neighborhoods. Attempting to read a location with these bits are 0xF results in an error.


**Table** **15-75** **Neighborhood** **Address** **Space** **Mapping** **per** **ET-Minion** **Shire**














|Shire|PP Bits<br>31:30|Mode|Address Bits 29:22|Starting Address|Ending Address|Size|
|---|---|---|---|---|---|---|
|0|2’b00|User|0x00|0x01_001N_0000|0x01_004N_FFFF|4 MB|
|0|2’b01|Supervisor|0x00|0x01_401N_0000|0x01_404N_FFFF|4 MB|
|0|2’b10|SP|0x00|0x01_801N_0000|0x01_804N_FFFF|4 MB|
|0|2’b11|Machine|0x00|0x01_C01N_0000|0x01_C04N_FFFF|4 MB|
|1|Enc1|U/S/SP/M2|0x01|0x01_m050_0000|0x01_m08F_FFFF|16 MB|
|2|Enc|U/S/SP/M|0x02|0x01_m090_0000|0x01_m0CF_FFFF|4 MB|
|3|Enc|U/S/SP/M|0x03|0x01_m0D0_0000|0x01_m10F_FFFF|4 MB|
|4|Enc|U/S/SP/M|0x04|0x01_m110_0000|0x01_m14F_FFFF|4 MB|
|5|Enc|U/S/SP/M|0x05|0x01_m150_0000|0x01_m18F_FFFF|4 MB|
|6|Enc|U/S/SP/M|0x06|0x01_m190_0000|0x01_m1CF_FFFF|4 MB|
|7|Enc|U/S/SP/M|0x07|0x01_m1D0_0000|0x01_m20F_FFFF|4 MB|
|8|Enc|U/S/SP/M|0x08|0x01_m210_0000|0x01_m24F_FFFF|4 MB|
|9|Enc|U/S/SP/M|0x09|0x01_m250_0000|0x01_m28F_FFFF|4 MB|
|10|Enc|U/S/SP/M|0x0A|0x01_m290_0000|0x01_m2CF_FFFF|4 MB|
|11|Enc|U/S/SP/M|0x0B|0x01_m2D0_0000|0x01_m30F_FFFF|4 MB|
|12|Enc|U/S/SP/M|0x0C|0x01_m310_0000|0x01_m34F_FFFF|4 MB|
|13|Enc|U/S/SP/M|0x0D|0x01_m350_0000|0x01_m38F_FFFF|4 MB|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-75** **Neighborhood** **Address** **Space** **Mapping** **per** **ET-Minion** **Shire** **(Continued)**













|Shire|PP Bits<br>31:30|Mode|Address Bits 29:22|Starting Address|Ending Address|Size|
|---|---|---|---|---|---|---|
|14|Enc|U/S/SP/M|0x0E|0x01_m390_0000|0x01_m3CF_FFFF|4 MB|
|15|Enc|U/S/SP/M|0x0F|0x01_m3D0_0000|0x01_m40F_FFFF|4 MB|
|16|Enc|U/S/SP/M|0x10|0x01_m410_0000|0x01_m44F_FFFF|4 MB|
|17|Enc|U/S/SP/M|0x11|0x01_m450_0000|0x01_m48F_FFFF|4 MB|
|18|Enc|U/S/SP/M|0x12|0x01_m490_0000|0x01_m4CF_FFFF|4 MB|
|19|Enc|U/S/SP/M|0x13|0x01_m4D0_0000|0x01_m50F_FFFF|4 MB|
|20|Enc|U/S/SP/M|0x14|0x01_m510_0000|0x01_m54F_FFFF|4 MB|
|21|Enc|U/S/SP/M|0x15|0x01_m550_0000|0x01_m58F_FFFF|4 MB|
|22|Enc|U/S/SP/M|0x16|0x01_m590_0000|0x01_m5CF_FFFF|4 MB|
|23|Enc|U/S/SP/M|0x17|0x01_m5D0_0000|0x01_m60F_FFFF|4 MB|
|24|Enc|U/S/SP/M|0x18|0x01_m610_0000|0x01_m64F_FFFF|4 MB|
|25|Enc|U/S/SP/M|0x19|0x01_m650_0000|0x01_m68F_FFFF|4 MB|
|26|Enc|U/S/SP/M|0x1A|0x01_m690_0000|0x01_m6CF_FFFF|4 MB|
|27|Enc|U/S/SP/M|0x1B|0x01_m6D0_0000|0x01_m70F_FFFF|4 MB|
|28|Enc|U/S/SP/M|0x1C|0x01_m710_0000|0x01_m74F_FFFF|4 MB|
|29|Enc|U/S/SP/M|0x1D|0x01_m750_0000|0x01_m78F_FFFF|4 MB|
|30|Enc|U/S/SP/M|0x1E|0x01_m790_0000|0x01_m7CF_FFFF|4 MB|
|31|Enc|U/S/SP/M|0x1F|0x01_m7D0_0000|0x01_m80F_FFFF|4 MB|
|32|Enc|U/S/SP/M|0x20|0x01_m810_0000|0x01_m84F_FFFF|4 MB|


1. ‘Enc’ means the protection bits in this field are encoded as shown for Shire 0. The modes in the Mode column correspond

to the encodings shown in the PP Bits column.
2. U/S/SP/M = User/Supervisor/Service Processor/Machine


_**Neighborhood**_ _**Address**_ _**Mapping**_ _**per**_ _**ET-Minion**_ _**Shire**_


As shown in Figure 15-1, for the Neighborhood registers, bits 19:16 select between the four Neighborhoods within each ETMinion Shire. This means that each space is 64 KBytes. These four bits increment as shown in Table 15-76 to select on of the
four Neighborhoods in the Shire.


**Table** **15-76** **Neighborhood** **ESR** **Address** **Mapping**


|Neighborhood|Address Bits 19:16|Starting Address|Ending Address|Size|
|---|---|---|---|---|
|0|0x0|0x01_0010_0000|0x01_0010_FFFF|64 KB|
|1|0x1|0x01_0011_0000|0x01_0011_FFFF|64 KB|
|2|0x2|0x01_0012_0000|0x01_0012_FFFF|64 KB|
|3|0x3|0x01_0013_0000|0x01_0013_FFFF|64 KB|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

_**Neighborhood**_ _**Register**_ _**Map**_


Table 15-77 defines the registers for the 64-KByte NEIGH0_ESR - NEIGH3_ESR address spaces. The ‘x’ in bits 19:16 of the
address selects between Neighborhoods 0 and 3 as shown in Table 15-76. A value of ‘0’ in bits 19:16 indicates Neighborhood 0.
Similarly, a value of ‘1’ indicates Neighborhood 1, a value of ‘2’ indicates Neighborhood 2, and a value of ‘3’ indicates Neighborhood 3.


Note that all registers are not visible in all operating modes. The ‘Privilege Level’ column in the table below indicates in which
mode(s) the register is present. Note that the register is always located in the address space with the lowest privilege level. This
level is defined by bits 31:30 of the address.


For example, if a register is visible in User mode, it can also be accessed in Supervisor and Machine modes. However, the register will only be instantiated at the User level address and not at the Supervisor or Machine level address. Of the 40-bit address in
the ‘Starting Address’ column, bits 31:28 indicate the mode and is organized as follows: 0x0 = User mode, 0x4 = Supervisor
mode, 0x8 = Service Processor/Debug mode, and 0xC = Machine mode.


**Table** **15-77** **Description** **of** **Neighborhood** **0** **-** **3** **ESR** **Address** **Space**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|NEIGHx_ESR <br>(4 MB)|0x01_001x_0010|64|N/A|Unused address.|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0018|64|M|minion_boot. Minion boot register. This register holds the <br>48 least significant bits of the reset PC.|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0020|64|M|mprot. Minion memory protection registers. The lower six <br>bits of this register indicate the memory protection param- <br>eters such as the minimum access mode required for <br>access, PCIe and OS disables range, DRAM maximum <br>size, and secure memory mode enable.|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0038|64|M|Vmspagesize. Page size register. Bits 1:0 of this register <br>indicate the VMS page size. 00 = 4 KiB, 10 = 2 MiB, 11 = 1 <br>GiB.|
|NEIGHx_ESR <br>(4 MB)|0x01_001x_0040|64|U|ipi_redirect_pc. Inter-processor interrupt program counter <br>register. In bits 47:0 of this register, user-level software <br>writes the 48 least significant bits of a target virtual PC of a <br>redirect IPI for all the harts in a given neighborhood.|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0068|64|M|pmu_ctrl. PMU control register. Setting bit 0 of this register <br>disables the clock.All other bits are reserved.|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0070|64|M|Neigh_chicken. Neighborhood chicken bits. Bit 6:0 are <br>used during debug to force certain events to occur. This <br>register is only accessible in master mode and is not used <br>during normal operation. All other bits are reserved.|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0078|64|M|icache_err_log_ctl. Instruction cache error log control reg- <br>ister. Bits 2:0 of this register are set individually to enable <br>ECC counter saturation, double-bit ECC, and single-bit <br>ECC errors respectively. Bit 3 = 0/1 indicates the ICache <br>operates in level 1/level 2 mode. All other bits are <br>reserved.|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-77** **Description** **of** **Neighborhood** **0** **-** **3** **ESR** **Address** **Space** **(Continued)**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0080|64|M|icache_err_log_info. Instruction cache error log info regis- <br>ter. The format of this register depends on the type of error <br>being captured as defined by bits 2:0 of the <br>icache_err_log_ctl register above. If bits 0 or 1 of this field <br>are set, this register captures single or double bit errors in <br>the format described below. In this case the register for- <br>mat is the same for both types of errors. If bit 2 of this reg- <br>ister is set, ECC saturation counter errors are counted and <br>captured in a different format. This register can only be <br>used in master mode (address bits 31:30 = 11).|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0088|64|M|icache_err_log_address. Instruction cache error log <br>address register.This register contains the physical <br>address (PA) associated with the error if it is available. <br>This register can only be used in master mode (address <br>bits 31:30 = 11).|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0090|64|M|icache_sbe_dbe_counts. Icache SBE/DBE count status <br>register. Single bit errors (SBE) are corrected so that, in <br>general, normal processing should occur. Double-bit <br>errors (DBE) cannot be corrected. The SBE/DBEs <br>responses are one per ECC protection, so there is one <br>error bit per dword in the cache line (8-bits). The SBE <br>counter is 8 bits and saturates at 255, whereas the DBE <br>counter is 3 bits and saturates at 7. This register can only <br>be used in master mode (address bits 31:30 = 11).|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**15.4.1.4** **Shire** **Cache** **ESR** **Register** **Address** **Encoding**


This region is used to host ESRs that control the behavior of the shire cache. Bits [16:13] indicate the bank where the ESR is
located as a binary encoded bank index (‘0011’ = addresses bank 3). Setting these 4 bits to ‘1111 on a write operation, broadcasts the write to ALL banks within the shire cache. This broadcast feature is not available for read operations.


The Shire Cache ESR register layout is as follows:

- Bits 39:33: These bits are always 0.

- Bits 32: This bit is always 1.

- Bits 31:30: Protection bits (defined in Section 15.4 “Esperanto System Register (ESR) Subregion Layout” above).

- Bits 29:22: Selects one of 34 Shires.

- Bits 21:20: These bits are always 1 and 1 respectively.

- Bits 19:17: These bits are always 0.

- Bits 16:13: Selects the bank in memory where the ERS is located.

- Bit 12:3: Selects the Shire Cache ESR register.

- Bits 2:0: These bits are always 0.


Table 15-78 shows the layout of the Shire cache addressing scheme.


**Table** **15-78** **ET-Minion** **Shire** **Cache** **ESR** **Addressing** **[1 ]**

|32|31|30|29|28|27 26 25 24 23 22 21|20|19|18|17 16 15 14 13 12 11 10 9 8|7 6|5|4|3|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1|P|P|||Shires 0 - 33 <br>(0x00 - 0x21)<br>1|1|0|0|0 <br>Bank<br>Register|offset||||0|0|0|



1. P = Protection Bits (2), H = Hart, p = Port number



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**15.4.1.5** **Shire** **Cache** **ESR** **Register** **Map**


Each Shire in the ET-SoC-1 processor incorporates one L2 cache as described in Chapter 1. There is one set of ET-Minion Shire
Cache ESR registers described in Table 15-81 below for each of the 32 ET-Minion Shires. In addition, each ET-Minion Shire
cache contains four banks. There is also a set of ET-Minion Shire Cache register per bank as described below.


_**Shire**_ _**Cache**_ _**Registers**_ _**per**_ _**ET-Minion**_ _**Shire**_


The ET-SoC-1 incorporates 33 Shires as described in Chapter 1. Each of these Shires contains four sets of Shire Cache registers,
one per bank. Bit 29:22 select between the 33 Shires as described in Table 15-79. Bits 16:13 select between the four Shire Cache
banks as described in Table 15-80.


In Table 15-79 below, address nibble 31:28 is labeled with an ‘m’, which stands for ‘mode’. This variable is intended to differentiate the operating mode. In this 4-bit nibble, bits 31:30 are used to select the operating mode, while bits 29:28 are part of the
Shire selection value and are always 0. As such, this nibble can have a hexadecimal value of 0x0, 0x4, 0x8, or 0xC and is encoded
as follows:

 - m = 0000 = 0x0 = User mode

 - m = 0100 = 0x4 = Supervisor mode

 - m = 1000 = 0x8 = Service Processor/Debug mode

 - m = 1100 = 0xC = Machine mode


In Table 15-83 below, Shire 0 shows the encoding of bits 31:30 and the associated address ranges used for each mode. For Shires
1 - 32, the variable ‘m’ is used to represent these four address ranges.


The ‘x’ and ‘y’ variables in the table below apply to bits 16:13 of the address as shown in Table 15-79. In the table, the variable
labeled ‘x’ indicates the nibble where bit 16 is located. The variable labeled ‘y’ indicates the nibble where bits 15:13 are located.
The ‘y’ variable, which applies to bits 15:13, can have a value 0, 2, 4, 6. and 0xE. All other values are not used. The values of 0, 2,
4, and 6 are used to access each bank in the Shire Cache as described in Table 15-80, while a value of 0xE on bits 15:13 (which
corresponds to a value of 0xF on bits 16:13) indicates a broadcast write to all banks as described below. Therefore, the ‘x’ variable applies to the state of bit 16, which is the high-order bit of the Shire Cache bank selection. Because bit 16 is in a different
nibble in the 40-bit address, two variables are used to describe all legal variations on bits 16:13.


Note that encoding 0xF on bits 16:13 is only legal for write operations and is a broadcast write to all banks of the Shire cache. In
this broadcast case, a value of 0xF on bits 16:13 means that bit 16 will transition from a ‘0’ to a ‘1’. Therefore, the ‘x’ variable
applies to bit 16 only and can be 0 or 1. Attempting to read a location when bits 16:13 have a value of 0xF results in an error.


**Table** **15-79** **Shire** **Cache** **ESR** **Address** **Mapping** **per** **ET-Minion** **Shire**














|Shire|PP Bits<br>31:30|Mode|Address Bits 29:22|Starting Address|Ending Address|Size|
|---|---|---|---|---|---|---|
|0|2’b00|User|0x00|0x01_003x_y000|0x01_006F_FFFF|4 MB|
|0|2’b10|Supervisor|0x00|0x01_403x_y000|0x01_406F_FFFF|4 MB|
|0|2’b10|Debug (SP)|<br>0x00|0x01_803x_y000|0x01_806F_FFFF|4 MB|
|0|2’b11|Machine|0x00|0x01_C03x_y000|0x01_C06F_FFFF|4 MB|
|1|Enc1|U/S/SP/M2|0x01|0x01_m07x_y000|0x01_m0AF_FFFF|4 MB|
|2|Enc|U/S/SP/M|0x02|0x01_m0Bx_y000|0x01_m0EF_FFFF|4 MB|
|3|Enc|U/S/SP/M|0x03|0x01_m0Fx_y000|0x01_m12F_FFFF|4 MB|
|4|Enc|U/S/SP/M|0x04|0x01_m13x_y000|0x01_m16F_FFFF|4 MB|
|5|Enc|U/S/SP/M|0x05|0x01_m17x_y000|0x01_m1AF_FFFF|4 MB|
|6|Enc|U/S/SP/M|0x06|0x01_m1Bx_y000|0x01_m1EF_FFFF|4 MB|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-79** **Shire** **Cache** **ESR** **Address** **Mapping** **per** **ET-Minion** **Shire** **(Continued)**













|Shire|PP Bits<br>31:30|Mode|Address Bits 29:22|Starting Address|Ending Address|Size|
|---|---|---|---|---|---|---|
|7|Enc|U/S/SP/M|0x07|0x01_m1Fx_y000|0x01_m22F_FFFF|4 MB|
|8|Enc|U/S/SP/M|0x08|0x01_m23x_y000|0x01_m26F_FFFF|4 MB|
|9|Enc|U/S/SP/M|0x09|0x01_m27x_y000|0x01_m2AF_FFFF|4 MB|
|10|Enc|U/S/SP/M|0x0A|0x01_m2Bx_y000|0x01_m2EF_FFFF|4 MB|
|11|Enc|U/S/SP/M|0x0B|0x01_m2Fx_y000|0x01_m32F_FFFF|4 MB|
|12|Enc|U/S/SP/M|0x0C|0x01_m33x_y000|0x01_m36F_FFFF|4 MB|
|13|Enc|U/S/SP/M|0x0D|0x01_m37x_y000|0x01_m3AF_FFFF|4 MB|
|14|Enc|U/S/SP/M|0x0E|0x01_m3Bx_y000|0x01_m3EF_FFFF|4 MB|
|15|Enc|U/S/SP/M|0x0F|0x01_m3Fx_y000|0x01_m42F_FFFF|4 MB|
|16|Enc|U/S/SP/M|0x10|0x01_m43x_y000|0x01_m46F_FFFF|4 MB|
|17|Enc|U/S/SP/M|0x11|0x01_m47x_y000|0x01_m4AF_FFFF|4 MB|
|18|Enc|U/S/SP/M|0x12|0x01_m4Bx_y000|0x01_m4EF_FFFF|4 MB|
|19|Enc|U/S/SP/M|0x13|0x01_m4Fx_y000|0x01_m52F_FFFF|4 MB|
|20|Enc|U/S/SP/M|0x14|0x01_m53x_y000|0x01_m56F_FFFF|4 MB|
|21|Enc|U/S/SP/M|0x15|0x01_m57x_y000|0x01_m5AF_FFFF|4 MB|
|22|Enc|U/S/SP/M|0x16|0x01_m5Bx_y000|0x01_m5EF_FFFF|4 MB|
|23|Enc|U/S/SP/M|0x17|0x01_m5Fx_y000|0x01_m62F_FFFF|4 MB|
|24|Enc|U/S/SP/M|0x18|0x01_m63x_y000|0x01_m66F_FFFF|4 MB|
|25|Enc|U/S/SP/M|0x19|0x01_m67x_y000|0x01_m6AF_FFFF|4 MB|
|26|Enc|U/S/SP/M|0x1A|0x01_m6Bx_y000|0x01_m6EF_FFFF|4 MB|
|27|Enc|U/S/SP/M|0x1B|0x01_m6Fx_y000|0x01_m72F_FFFF|4 MB|
|28|Enc|U/S/SP/M|0x1C|0x01_m73x_y000|0x01_m76F_FFFF|4 MB|
|29|Enc|U/S/SP/M|0x1D|0x01_m77x_y000|0x01_m7AF_FFFF|4 MB|
|30|Enc|U/S/SP/M|0x1E|0x01_m7Bx_y000|0x01_m7EF_FFFF|4 MB|
|31|Enc|U/S/SP/M|0x1F|0x01_m7Fx_y000|0x01_m82F_FFFF|4 MB|
|32|Enc|U/S/SP/M|0x20|0x01_m83x_y000|0x01_m86F_FFFF|4 MB|


1. ‘Enc’ means the protection bits in this field are encoded as shown for Shire 0. The modes in the Mode column correspond

to the encodings shown in the PP Bits column.
2. U/S/SP/M = User/Supervisor/Service Processor/Machine



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

_**Shire**_ _**Cache**_ _**Registers**_ _**per**_ _**Bank**_


As shown in Figure 15-1, for the Shire Cache registers, bits 16:13 select between the four banks that make up the cache. Therefore, there are four sets of Shire Cache registers. Each space is 8 KBytes. These four bits increment as shown in Table 15-80 to
select on of the four Neighborhoods in the Shire.


**Table** **15-80** **Shire** **Cache** **ESR** **Address** **Mapping** **per** **Shire** **Cache** **Bank**

|Shire Cache Bank|Address Bits 16:13|Starting Address|Ending Address|Size|
|---|---|---|---|---|
|0|0x0|0x01_0030_0000|0x00_0030_1FFF|8 KB|
|1|0x1|0x01_0030_2000|0x00_0030_3FFF|8 KB|
|2|0x2|0x01_0030_4000|0x00_0030_5FFF|8 KB|
|3|0x3|0x01_0030_6000|0x00_0030_7FFF|8 KB|



Table 15-81 defines the registers for the 8-KByte SHIRE_CACHE0_ESR - SHIRE_CACHE3_ESR address spaces. The ‘x’ in bits
14:13 of the address selects between banks 0 through 3 as shown in Table 15-80, This nibble can have a value of 0 (bank 0), 2
(bank 1), 4 (bank 2), or 6 (bank 3).


Bits 21:20 are always 2’b11. This is why the nibble representing bits 23:20 increments as 3, 7, B, and F in the above table. These
are the valid values for this nibble when bits 21:20 are 2’b11.


Note that not all registers are available in all modes. As described above, many of the registers are available in Machine mode
only. As such, bits 31:28 of the address will contain a value of 0xC. The ‘Privilege Level’ column in Table 15-81 indicates the
mode, where M = Machine, S = Supervisor, D = Debug, and U = User. If the register is available in multiple modes, then it
resides at the address of the lowest-privilege mode.



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

For example, if a register can be accessed in User mode, which is the lowest privilege level, then it can also be accessed in Supervisor and Machine mode. But the physical register resides at the User space address. As such, when in Supervisor or Machine
mode, this register must be accessed in the User mode space.


**Table** **15-81** **Description** **of** **Shire** **Cache** **ESR** **Address** **Space**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|SHIRE_CACHE_ESR <br>(8 KB)|0x01_C030_x000|64|M|sc_l3_shire_swizzle_ctl. Shire cache L3 shire swizzle con- <br>trol. To enable flexibility, the shire_id can be swizzled with <br>the bank and sub_bank bits of the L3 address. This <br>requires the shire_cache to select the bank, sub_bank and <br>shire_id from a programmable location within the L3 <br>address. This operation can only be executed from <br>machine mode.|
|SHIRE_CACHE_ESR <br>(8 KB)|0x01_C030_x008|64|M|sc_reqq_ctl. Shire cache reqq control. Bits 29:0 of this reg- <br>ister perform functions such as L2/L3 bypass, remove <br>SCP/L3 enable, AXI QoS, and clock gate disable.|
|SHIRE_CACHE_ESR <br>(8 KB)|0x01_C030_x010|64|M|sc_pipe_ctl. Shire cache pipe control. Bits 29:0 of this reg- <br>ister perform functions such as coalescing buffer enable, <br>SCP/L2 read buffer enables, RAM delay/sleep/shutdown, <br>and number of requests allowed per bank.|
|SHIRE_CACHE_ESR <br>(8 KB)|0x01_C030_x018|64|M|sc_l2_cache_ctl. Shire cache L2 configuration control. <br>These register fields define the L2 cache configuration for <br>each bank of the Shire cache and performs functions such <br>as L2 tag and set mask, L2 size, L2 base address.|
|SHIRE_CACHE_ESR <br>(8 KB)|0x01_C030_x020|64|M|sc_l3_cache_ctl. Shire cache L3 configuration control. <br>These register fields define the L3 cache configuration for <br>each bank of the Shire cache and performs functions such <br>as L3 tag and set mask, L3 size, L3 base address.|
|SHIRE_CACHE_ESR <br>(8 KB)|0x01_C030_x028|64|M|sc_scp_cache_ctl. Shire cache scratchpad (SCP) configu- <br>ration control. These register fields define the scratchpad <br>configuration for each bank of the Shire cache and per- <br>forms functions such as SCP tag and set mask, SCP size, <br>SCP base address.|
|SHIRE_CACHE_ESR <br>(8 KB)|0x01_C030_x030|64|M|sc_idx_cop_sm_ctl. Index cacheop state machine control. <br>This register controls the index cacheop state machine and <br>performs functions such as start/abort cache operation, <br>opcode of cache operation type, and index cacheop state <br>machine state.|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-81** **Description** **of** **Shire** **Cache** **ESR** **Address** **Space** **(Continued)**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x038|64|M|sc_idx_cop_sm_physical_index. Index CacheOp state <br>machine physical index register. This register defines the <br>physical index into the logical RAM for Dbg_Read/ <br>Dbg_Write operations.<br> <br>It performs functions such as sub-bank select. sub-bank <br>way, physical set, and quadword to be accessed.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x040|64|M|sc_idx_cop_sm_data0. Index cache op state machine <br>data0. This register holds the read data of the Dbg_Read <br>operation or the write data to use for the Dbg_Write opera- <br>tion.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x048|64|M|sc_idx_cop_sm_data1. Index cache op state machine <br>data1. This register holds the read data of the Dbg_Read <br>operation or the write data to use for the Dbg_Write opera- <br>tion.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x050|64|M|sc_idx_cop_sm_ecc. Index cacheop state machine ECC. <br>This register holds the read ECC of the Dbg_Read opera- <br>tion or the write ECC to use for the Dbg_Write operation (if <br>ecc_wr_en = 1).|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x058|64|M|sc_err_log_ctl. Shire cache error log control. Bits 4:0 of this <br>register are used to enable performance counter satura- <br>tion, decode and slave errors, ECC error counter satura- <br>tion, double-bit errors, and single-bit errors respectively.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x060|64|M|sc_err_log_info. Shire cache error log info. The format of <br>this register depends on the type of errors that are logged <br>as defined in the sc_err_log_ctl register above.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x068|64|M|sc_err_log_address. Shire cache error log address. Stores <br>the Shire cache error log address.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x070|64|M|sc_sbe_dbe_counts. Shire cache SBE/DBE count status. <br>Contains the error counts for double bit and single bit tag <br>state, tag RAM, and data RAM.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x078|64|M|sc_reqq_debug_ctl. Shire cache reqq debug control.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x080|64|M|sc_reqq_debug0. This register contains reqq_state[63:0].|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x088|64|M|sc_reqq_debug1. This register contains <br>reqq_state[127:64].|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x090|64|M|sc_reqq_debug2. This register contains <br>reqq_state[191:128].|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x098|64|M|sc_reqq_debug3. This register contains <br>reqq_state[255:192].|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x0A0|64|M|sc_eco_ctl. Shire cache ECO control. This register is R/W <br>and is reserved for future ESR bits.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_0030_x0B8|64|M|sc_perfmon_ctl_status. Shire cache performance monitor <br>control and status register. This register controls the start- <br>ing and stopping for the cycle, p0 and p1 counters.|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-81** **Description** **of** **Shire** **Cache** **ESR** **Address** **Space** **(Continued)**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x0C0|64|M|sc_perfmon_cyc_cntr. Shire cache performance monitor <br>cycle counter. This register counts the number of cycles as <br>specified by the control register above. The cycle counter <br>is 40 bits wide and can be preloaded.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x0C8|64|M|sc_perfmon_p0_cntr. Shire cache performance monitor P0 <br>counter. This register counts the number of P0 cycles as <br>specified by the control register above. The P0 counter is <br>40 bits wide and can be preloaded.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x0D0|64|M|sc_perfmon_p1_cntr. Shire cache performance monitor P1 <br>counter. This register counts the number of P1 cycles as <br>specified by the control register above. The P1 counter is <br>40 bits wide and can be preloaded.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x0D8|64|M|sc_perfmon_p0_qual. Shire cache performance monitor <br>P0 qualifier. This is the qualifier register for the p0 counter. <br>The p0_event bit (8) in the sc_perfmon_ctl_status register <br>above specifies if the qualifier is for an event (1) or <br>resources (0).|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x0E0|64|M|sc_perfmon_p1_qual. Shire cache performance monitor <br>P1 qualifier. This is the qualifier register for the P1 counter. <br>The p1_event bit (21) in the sc_perfmon_ctl_status register <br>above specifies if the qualifier is for an event (1) or <br>resources (0).|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_C030_x100|64|M|sc_idx_cop_sm_ctl_user. User access index cacheop state <br>machine control. Bits 31:0 of this register control the oper- <br>ating parameters of the index CacheOp state machine.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_8030_xF801|64|D|sc_trace_address_enable. Shire cache trace address <br>enable. This register works in conjunction with the Shire <br>Cache Trace Address Value register at offset 0xxF88 to <br>determine the address to be traced.The incoming address <br>is logically ANDed with the value in this register.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_8030_xF881|64|D|sc_trace_address_value. Shire cache trace address value. <br>This register works in conjunction with the Shire Cache <br>Trace Address Enable register at offset 0xxF80 to deter- <br>mine the address to be traced.The incoming address is <br>logically ANDed with the value in the Trace Enable register.|
|SHIRE_CACHE_ESR<br>(Continued)|0x01_8030_xF901|64|D|sc_trace_ctl. Shire cache trace address control. Bits 36:0 <br>of this register configure the parameters of the trace opera- <br>tion.|



1. For these registers, the ‘x’ in the address will be a 1, 3, 5, or 7 depending on the bank. For all other registers in the above

table, the ‘x’ is either 0, 2, 4, or 6 as described at the beginning of this subsection.



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**15.4.1.6** **Shire** **Other** **ESR** **Register** **Address** **Encoding**


This region is used to host a variety of ESRs that are common to the whole Shire. The subregion with PP = 10 is dedicated to
debug ESRs that are common to the whole Shire.


The Shire Other ESR register layout is as follows:

 - Bits 39:33: These bits are always 0.

 - Bits 32: This bit is always 1.

 - Bits 31:30: Protection bits (defined in Section 15.4 “Esperanto System Register (ESR) Subregion Layout” above).

 - Bits 29:22: Selects one of 33 Shires.

 - Bits 21:20: These bits are always 1 and 1 respectively.

 - Bits 19:17: These bits are always 3’b010.

 - Bit 16:3: Selects the Shire Other ESR register.

 - Bits 2:0: These bits are always 0.


Table 15-82 shows the layout of the Shire Other addressing scheme.


**Table** **15-82** **ET-Minion** **Shire** **Cache** **ESR** **Addressing**








|32|31|30|29|28|27 26 25 24 23 22 21|20|19|18|17 16 15 14 13 12 11 10 9 8|7|6|5|4|3|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|1|<br>P1|<br>P1|||Shires 0 - 33 <br>(0x00 - 0x21)<br>1|1|0|1|0 <br>Register offset||||||0|0|0|



1. P = Protection Bits (2): 00 = User mode, 01 = Supervisor mode, 10 = Debug mode, 11 = Machine mode



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**15.4.1.7** **Shire** **Other** **ESR** **Register** **Map**


The ET-SoC-1 incorporates 33 Shires as described in Chapter 1. Each of these Shires contains a Shire Other bank of registers.
Bit 29:22 select between the 33 Shires. Bits 16:3 select between the specific Shire Other register. Each space is 4 MBytes. These
eight bits increment as shown in Table 15-83 to select one of the 34 regions of Shires Other registers in the device.


In the table below, address nibble 31:28 is labeled with an ‘m’, which stands for ‘mode’. This variable is intended to differentiate
the operating mode due to the fact that there is a dedicated Shire Other register set for each operating mode. In this 4-bit nibble, bits 31:30 are used to select the operating mode, while bits 29:28 are part of the Shire selection value and are always 0. As
such, this nibble can have a hexadecimal value of 0x0, 0x4, 0x8, or 0xC and is encoded as follows:

- m = 0000 = 0x0 = User mode

- m = 0100 = 0x4 = Supervisor mode

- m = 1000 = 0x8 = Debug mode

- m = 1100 = 0xC = Machine mode


In Table 15-83 below, Shire 0 shows the encoding of bits 31:30 and the associated address ranges used for each mode. For Shires
1 - 32, the variable ‘m’ is used to represent these four address ranges. Therefore, m can represent 0x0, 0x4, 0x8, or 0xC.


**Table** **15-83** **Shire** **Other** **ESR** **Address** **Mapping**














|Shire|PP Bits<br>31:30|Mode|Address Bits 29:22|Starting Address|Ending Address|Size|
|---|---|---|---|---|---|---|
|0|2’b00|User|0x00|0x01_0034_0000|0x01_0073_FFFF|4 MB|
|0|2’b10|Supervisor|0x00|0x01_4034_0000|0x01_4073_FFFF|4 MB|
|0|2’b10|Debug|0x00|0x01_8034_0000|0x01_8073_FFFF|4 MB|
|0|2’b11|Machine|0x00|0x01_C034_0000|0x01_C073_FFFF|4 MB|
|1|Enc1|U/S/SP/M2|0x01|0x01_m074_0000|0x01_m0B3_FFFF|4 MB|
|2|Enc|U/S/SP/M|0x02|0x01_m0B4_0000|0x01_m0F3_FFFF|4 MB|
|3|Enc|U/S/SP/M|0x03|0x01_m0F4_0000|0x01_m133_FFFF|4 MB|
|4|Enc|U/S/SP/M|0x04|0x01_m134_0000|0x01_m173_FFFF|4 MB|
|5|Enc|U/S/SP/M|0x05|0x01_m174_0000|0x01_m1B3_FFFF|4 MB|
|6|Enc|U/S/SP/M|0x06|0x01_m1B4_0000|0x01_m1F3_FFFF|4 MB|
|7|Enc|U/S/SP/M|0x07|0x01_m1F4_0000|0x01_m233_FFFF|4 MB|
|8|Enc|U/S/SP/M|0x08|0x01_m234_0000|0x01_m273_FFFF|4 MB|
|9|Enc|U/S/SP/M|0x09|0x01_m274_0000|0x01_m2B3_FFFF|4 MB|
|10|Enc|U/S/SP/M|0x0A|0x01_m2B4_0000|0x01_m2F3_FFFF|4 MB|
|11|Enc|U/S/SP/M|0x0B|0x01_m2F4_0000|0x01_m333_FFFF|4 MB|
|12|Enc|U/S/SP/M|0x0C|0x01_m334_0000|0x01_m373_FFFF|4 MB|
|13|Enc|U/S/SP/M|0x0D|0x01_m374_0000|0x01_m3B3_FFFF|4 MB|
|14|Enc|U/S/SP/M|0x0E|0x01_m3B4_0000|0x01_m3F3_FFFF|4 MB|
|15|Enc|U/S/SP/M|0x0F|0x01_m3F4_0000|0x01_m433_FFFF|4 MB|
|16|Enc|U/S/SP/M|0x10|0x01_m434_0000|0x01_m473_FFFF|4 MB|
|17|Enc|U/S/SP/M|0x11|0x01_m474_0000|0x01_m4B3_FFFF|4 MB|
|18|Enc|U/S/SP/M|0x12|0x01_m4B4_0000|0x01_m4F3_FFFF|4 MB|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-83** **Shire** **Other** **ESR** **Address** **Mapping** **(Continued)**













|Shire|PP Bits<br>31:30|Mode|Address Bits 29:22|Starting Address|Ending Address|Size|
|---|---|---|---|---|---|---|
|19|Enc|U/S/SP/M|0x13|0x01_m4F4_0000|0x01_m533_FFFF|4 MB|
|20|Enc|U/S/SP/M|0x14|0x01_m534_0000|0x01_m573_FFFF|4 MB|
|21|Enc|U/S/SP/M|0x15|0x01_m574_0000|0x01_m5B3_FFFF|4 MB|
|22|Enc|U/S/SP/M|0x16|0x01_m5B4_0000|0x01_m5F3_FFFF|4 MB|
|23|Enc|U/S/SP/M|0x17|0x01_m5F4_0000|0x01_m633_FFFF|4 MB|
|24|Enc|U/S/SP/M|0x18|0x01_m634_0000|0x01_m673_FFFF|4 MB|
|25|Enc|U/S/SP/M|0x19|0x01_m674_0000|0x01_m6B3_FFFF|4 MB|
|26|Enc|U/S/SP/M|0x1A|0x01_m6B4_0000|0x01_m6F3_FFFF|4 MB|
|27|Enc|U/S/SP/M|0x1B|0x01_m6F4_0000|0x01_m733_FFFF|4 MB|
|28|Enc|U/S/SP/M|0x1C|0x01_m734_0000|0x01_m773_FFFF|4 MB|
|29|Enc|U/S/SP/M|0x1D|0x01_m774_0000|0x01_m7B3_FFFF|4 MB|
|30|Enc|U/S/SP/M|0x1E|0x01_m7B4_0000|0x01_m7F3_FFFF|4 MB|
|31|Enc|U/S/SP/M|0x1F|0x01_m7F4_0000|0x01_m833_FFFF|4 MB|
|32|Enc|U/S/SP/M|0x20|0x01_m834_0000|0x01_m873_FFFF|4 MB|


1. ‘Enc’ means the protection bits in this field are encoded as shown for Shire 0. The modes in the Mode column correspond

to the encodings shown in the PP Bits column.
2. U/S/SP/M = User/Supervisor/Service Processor/Machine


Table 15-84 defines the registers for the thirty-three 4-MByte SHIRE_OTHER_ESR address spaces. As described above, there
are four privilege levels; User, Supervisor, Debug, and Machine. In this table, the U = User, S = Supervisor, SP = Service Processor, and M = Machine. Note that not all registers are accessible in all modes. As such, the Privilege column indicates which registers are visible in which operating modes. If the register is visible in multiple modes, the associated addresses are listed in the
Starting Address column.


The ‘x’ in bits 27:24 and ‘y’ in bits 23:22 of the address in the table below selects between the 33 Shires as shown in Table 15-83.
Bits 21:20 are always 2’b11. This is why the nibble representing bits 23:20 increments as 3, 7, B, and F in the above table. These
are the valid values for this nibble when bits 21:20 are 2’b11.


As shown by these variables, there are 33 sets of Shire Other registers in the ET-SOC-1 device, one set per Minion Shire.



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**


**Table** **15-84** **Description** **of** **Shire** **Other** **ESR** **Address** **Space**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|SHIRE_OTHER_ESR <br>(4 MB)|0x01_Cxy4_0000|64|M|minion_feature. Minion feature ESR. The service proces- <br>sor can determine the features supported in a minion by <br>writing configuration bits to the Feature ESR register. Bits <br>6:0 of this register control trap conditions and can disable <br>multithreading and the lock-unlock feature.|
|SHIRE_OTHER_ESR <br>(4 MB)|0x01_Cxy4_0008|64|M|shire_config. Shire configuration ESR. Bits 7:0 sets the <br>virtual_shire_id for each Minion Shire. Bit 8 is the Shire <br>channel enable. Channel 9 is the Neighborhood enable. <br>Bits 25:13 are defined but not used in the ET-SoC-1.|
|SHIRE_OTHER_ESR <br>(4 MB)|0x01_Cxy4_0010|64|M|thread1_disable. Shire thread1 disable per Minion. When <br>set, each bit of this register disables thread 1 of the corre- <br>sponding Minion. Bit 0 = Minion 0, and bit 31 = Minion 31.|
|SHIRE_OTHER_ESR <br>(4 MB)|0x01_Cxy4_0018|64|M|shire_cache_build_config. Shire cache build configuration <br>ESR. This read-only register is used to determine the static <br>build configuration. Parameters include number of banks, <br>sub-banks, sets, ways, L3 Shires, and Shire cache size in <br>megabytes.|
|SHIRE_OTHER_ESR <br>(4 MB)|0x01_Cxy4_0020|64|M|shire_cache_revision_id. Shire cache revision ID ESR. Bits <br>31:0 of this register contains the Shire cache revision for <br>each bank {REVISION_ID_B3, REVISION_ID_B2, <br>REVISION_ID_B1, REVISION_ID_B0} respectively. Each <br>field is 8 bits. Bits 47:40 of this register contains the virtual <br>Shire ID (SHIRE_ID), and bits 39:32 the physical Shire ID <br>(SHIRE_PHY_ID)|
|SHIRE_OTHER_ESR <br>(4 MB)|0x01_0xy4_0080|64|U/S/SP/M|ipi_redirect_trigger. IPI redirect trigger ESR. User-level <br>software writes a bitmask into this register to cause an IPI <br>redirect to all the harts indicated. This register is encoded <br>as follows:<br>Bit 0: Minion 0 Hart 0 <br>Bit 1: Minion 0 Hart 1 <br>......<br>Bit 62: Minion 31 Hart 0 <br>Bit 63: Minion 31 Hart 1|
|SHIRE_OTHER_ESR <br>(4 MB)|0x01_Cxy4_0088|64|M|ipi_redirect_filter. IPI redirect filter ESR. Writing a 64-bit <br>value sets the hartid filter mask to be used by subsequent <br>writes to the IPI_REDIRECT_TRIGGER register. This reg- <br>ister is encoded as follows:<br>Bit 0: Minion 0 Hart 0 <br>Bit 1: Minion 0 Hart 1 <br>......<br>Bit 62: Minion 31 Hart 0 <br>Bit 63: Minion 31 Hart 1|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-84** **Description** **of** **Shire** **Other** **ESR** **Address** **Space** **(Continued)**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0090|64|M|ipi_trigger. IPI trigger ESR. This register allows each of the <br>64 harts in a Shire to generate an inter-processor interrupt. <br>This register is encoded as follows:<br>Bit 0: Minion 0 Hart 0 <br>Bit 1: Minion 0 Hart 1 <br>......<br>Bit 62: Minion 31 Hart 0 <br>Bit 63: Minion 31 Hart 1|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0098|64|M|ipi_trigger_clear. IPI trigger clear ESR. This register allows <br>each of the 64 harts in a Shire to clear an inter-processor <br>interrupt. This register is encoded as follows:<br>Bit 0: Minion 0 Hart 0 <br>Bit 1: Minion 0 Hart 1 <br>......<br>Bit 62: Minion 31 Hart 0 <br>Bit 63: Minion 31 Hart 1|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_00C0|64|U|credinc0. Fcc credit counter 0 ESR. Writing to the lower 32 <br>bits of this register causes the system to atomically incre- <br>ment the credit0 register for all thread 0s indicated by the <br>bits set in this register. This register is encoded as follows. <br>Bits 63:32 are reserved:<br>Bit 0: Minion 0 Hart 0 <br>Bit 1: Minion 1 Hart 0 <br>......<br>Bit 30: Minion 30 Hart 0 <br>Bit 31: Minion 31 Hart 0|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_00C8|64|U|credinc1. Fcc credit counter 1 ESR. Writing to the lower 32 <br>bits of this register causes the system to atomically incre- <br>ment the credit1 register for all thread 0s indicated by the <br>bits set in this register. This register is encoded as follows. <br>Bits 63:32 are reserved:<br>Bit 0: Minion 0 Hart 0 <br>Bit 1: Minion 1 Hart 0 <br>......<br>Bit 30: Minion 30 Hart 0 <br>Bit 31: Minion 31 Hart 0|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_00D0|64|U|credinc2. Fcc credit counter 2 ESR. Writing to the lower 32 <br>bits of this register causes the system to atomically incre- <br>ment the credit2 register for all thread 1s indicated by the <br>bits set in this register. This register is encoded as follows. <br>Bits 63:32 are reserved:<br>Bit 0: Minion 0 Hart 1 <br>Bit 1: Minion 1 Hart 1 <br>......<br>Bit 30: Minion 30 Hart 1 <br>Bit 31: Minion 31 Hart 1|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-84** **Description** **of** **Shire** **Other** **ESR** **Address** **Space** **(Continued)**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_00D8|64|U|credinc3. Fcc credit counter 3 ESR. Writing to the lower 32 <br>bits of this register causes the system to atomically incre- <br>ment the credit3 register for all thread 1s indicated by the <br>bits set in this register. This register is encoded as follows. <br>Bits 63:32 are reserved:<br>Bit 0: Minion 0 Hart 1 <br>Bit 1: Minion 1 Hart 1 <br>......<br>Bit 30: Minion 30 Hart 1 <br>Bit 31: Minion 31 Hart 1|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0100|64|U|fast_local_barrier0. Bits 7:0 store fast local barrier 0.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0108|64|U|fast_local_barrier1. Bits 7:0 store fast local barrier 1.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0110|64|U|fast_local_barrier2. Bits 7:0 store fast local barrier 2.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0118|64|U|fast_local_barrier3. Bits 7:0 store fast local barrier 3.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0120|64|U|fast_local_barrier4. Bits 7:0 store fast local barrier 4.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0128|64|U|fast_local_barrier5. Bits 7:0 store fast local barrier 5.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0130|64|U|fast_local_barrier6. Bits 7:0 store fast local barrier 6.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0138|64|U|fast_local_barrier7. Bits 7:0 store fast local barrier 7.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0140|64|U|fast_local_barrier8. Bits 7:0 store fast local barrier 8.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0148|64|U|fast_local_barrier9. Bits 7:0 store fast local barrier 9.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0150|64|U|fast_local_barrier10. Bits 7:0 store fast local barrier 10.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0158|64|U|fast_local_barrier11. Bits 7:0 store fast local barrier 11.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0160|64|U|fast_local_barrier12. Bits 7:0 store fast local barrier 12.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0168|64|U|fast_local_barrier13. Bits 7:0 store fast local barrier 13.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0170|64|U|fast_local_barrier14. Bits 7:0 store fast local barrier 14.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0178|64|U|fast_local_barrier15. Bits 7:0 store fast local barrier 15.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0180|64|U|fast_local_barrier16. Bits 7:0 store fast local barrier 16.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0180|64|U|fast_local_barrier17. Bits 7:0 store fast local barrier 17.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0190|64|U|fast_local_barrier18. Bits 7:0 store fast local barrier 18.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_0198|64|U|fast_local_barrier19. Bits 7:0 store fast local barrier 19.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01A0|64|U|fast_local_barrier20. Bits 7:0 store fast local barrier 20.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01A8|64|U|fast_local_barrier21. Bits 7:0 store fast local barrier 21.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01B0|64|U|fast_local_barrier22. Bits 7:0 store fast local barrier 22.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01B8|64|U|fast_local_barrier23. Bits 7:0 store fast local barrier 23.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01C0|64|U|fast_local_barrier24. Bits 7:0 store fast local barrier 24.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01C8|64|U|fast_local_barrier25. Bits 7:0 store fast local barrier 25.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01D0|64|U|fast_local_barrier26. Bits 7:0 store fast local barrier 26.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01D8|64|U|fast_local_barrier27. Bits 7:0 store fast local barrier 27.|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-84** **Description** **of** **Shire** **Other** **ESR** **Address** **Space** **(Continued)**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01E0|64|U|fast_local_barrier28. Bits 7:0 store fast local barrier 28.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01E8|64|U|fast_local_barrier29. Bits 7:0 store fast local barrier 29.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01F0|64|U|fast_local_barrier30. Bits 7:0 store fast local barrier 30.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_01F8|64|U|fast_local_barrier31. Bits 7:0 store fast local barrier 31.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0218|64|M|mtime_local_target. mtime local target. This register is a fil- <br>ter for timer interrupts. Bits 31:0 contains 1 bit per Minion of <br>the Shire. Bit 0 corresponds to Minion 0 and bit 31 corre- <br>sponds to Minion 31.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0220|64|M|shire_power_ctrl. Shire global power control. Bits 11:0 <br>Each Shire has four neighborhoods. This register allows <br>each neighborhood to be individually powered up or down. <br>Bits 3:0 turn on/off neighborhoods 3:0 respectively. Bits 7:4 <br>turn on/off neighborhoods 3:0 respectively. Bits 11:8 are <br>the nsleep signals for neighborhoods 3:0 respectively.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0228|64|M|power_ctrl_neigh_nsleepin. Shire neighborhood power <br>control sleepin. Bits 31:0 of this register allow software to <br>turn off and on Minions 31:0 of a given Shire.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0230|64|M|power_ctrl_neigh_isolation. Shire neighborhood power <br>control isolation. Bits 31:0 of this register allow software to <br>isolate Minions 31:0 of a given Shire.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0238|64|M|power_ctrl_neigh_nsleepout. Shire neighborhood power <br>control sleepout. Bits 31:0 of this register allow software to <br>power down Minions 31:0 of a given Shire.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0240|64|M|thread0_disable. Shire thread0 disable per Minion. Bits <br>31:0 correspond to thread 0 of each Minion core in the <br>Shire. Bit 0 corresponds to Minion 0 thread 0, and bit 31<br>corresponds to Minion 31 thread 0.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0248|64|M|shire_error_log. Shire error log. Bits 15:0 are used to log <br>Shire errors. Bits 3:0 log errors detected in Shire cache <br>banks 3:0 respectively. Bits 7:4 log error in neighborhoods <br>3:0 respectively. Bits 11:8 log errors logged for Shire cache <br>banks 3:0 respectively. Bits 15:12 log errors logged for <br>neighborhoods 3:0 respectively.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0250|64|M|shire_pll_auto_config. Shire PLL control. Bits 16:0 of this <br>register controls the reset, enable, run functions of the PLL, <br>as well as the divide frequency.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0258|64|M|shire_pll_config_data_0. Data to configure Shire PLL regis- <br>ters. This register is divided into four 16-bit fields that con- <br>tains config data 0 through config data 3.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0260|64|M|shire_pll_config_data_1. Data to configure Shire PLL regis- <br>ters. This register is divided into four 16-bit fields that con- <br>tains config data 4 through config data 7.|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-84** **Description** **of** **Shire** **Other** **ESR** **Address** **Space** **(Continued)**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0268|64|M|shire_pll_config_data_2. Data to configure Shire PLL regis- <br>ters. This register is divided into four 16-bit fields that con- <br>tains config data 8 through config data 11.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0270|64|M|shire_pll_config_data_3. Data to configure Shire PLL regis- <br>ters. This register is divided into four 16-bit fields that con- <br>tains config data 12 through config data 15.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0288|64|M|shire_pll_read_data. Data and control status from PLL reg- <br>isters. Bits 15:0 report the read data, bit 16 is the busy bit, <br>and bit 17 of the locked bit. All other bits are reserved.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_4xy4_0290|64|S|shire_coop_mode. Shire cooperative mode enable. Setting <br>bit 0 allows for cooperative prefetches, loads, and stores. <br>All other bits are reserved.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0298|64|M|shire_ctrl_clockmux. Control for pll/dll clock mux. Bits 2:0 <br>are the PLL mux select, bit 3 is the DLL mux select. All <br>other bits are reserved.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_02A0|64|M|shire_cache_ram_cfg1. Shire cache RAM configuration 1. <br>Bits 35:0 of this register are used to drive the tag state <br>RAM and tag RAM signals. All other bits are reserved.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_02A8|64|M|shire_cache_ram_cfg2. Shire cache RAM configuration 1. <br>Bits 17:0 of this register are used to drive the Data RAM <br>signals. All other bits are reserved.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_02B0|64|M|shire_cache_ram_cfg3. Unused register.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_02B8|64|M|shire_cache_ram_cfg4. Bits 53:0 are used to drive the <br>associated 1-port RAM (bits 53:36), 2-port RAM (bits <br>35:18), and instruction cache RAM (bits 17:0) signals.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_02C0|64|M|shire_noc_interrupt_status. Bits 20:0 are used to store the <br>NoC and DebugNoC interrupt sources status.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_02C8|64|M|shire_dll_auto_config. Similar bit assignments to the <br>shire_pll_auto_config register at offset 0x0250 above, but <br>for the DLL.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_02D0|64|M|shire_dll_config_data_0. Data to configure Shire DLL reg- <br>isters. This register is divided into four 16-bit values that <br>store config data 0 through 3.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_02D8|64|M|shire_dll_config_data_1. Data to configure Shire DLL reg- <br>isters. This register is divided into four 16-bit values that <br>store config data 4 through 7.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_02E0|64|M|shire_dll_read_data. Data and control status from DLL reg- <br>isters. Bits 15:0 contain the read data, but 16 is the busy <br>bit, and bit 17 of the locked bit for the DLL.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_4xy4_02E8|64|S|uc_config. Configuration related to the UC. Bit 0 bit man- <br>ages the QoS for the DRAM. All other bits are reserved.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_02F8|64|U|icache_uprefetch. Configure and trigger user-level icache <br>prefetch service. Bits 5:0 indicate number of lines, bits 47:6 <br>the starting address, and bits 51:48 the mask enable,|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-84** **Description** **of** **Shire** **Other** **ESR** **Address** **Space** **(Continued)**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_4xy4_0300|64|S|icache_sprefetch. Configure and trigger supervisor-level <br>icache prefetch service. Bits 5:0 indicate number of lines, <br>bits 47:6 the starting address, and bits 51:48 the mask <br>enable.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0308|64|M|icache_mprefetch. Configure and trigger machine-level <br>icache prefetch service. Bits 5:0 indicate number of lines, <br>bits 47:6 the starting address, and bits 51:48 the mask <br>enable.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0310|64|M|clk_gate_ctrl. Clock gate enable control. Bits 10:0 contain <br>clock gate enables for the integer pipeline (bit 0), VPU (bits <br>3:1), data cache (bit 4), and neighborhood (bits 10:7).|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0340|64|M|shire_channel_eco_ctl. Shire channel ECO control. Bits <br>7:0 provide ECO control for the eight Shire channels.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0348|64|M|esr_clk_dly_ctl. DLL delay control register. Bits 35:0 are <br>divided into six 6-bit fields. Bits 23:0 are the tap select for <br>neighborhoods 3:0 respectively. Bits 29:24 are the neigh- <br>borhood tap feedback, and bits 35: 30 are the Shire tap <br>feedback.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0350|64|M|esr_dll_dly_est_ctl. DLL delay estimation control register. <br>Bits 7:0 indicate the number of transmitted words. Only <br>encodings 0x00 through 0x03 are valid. Bit 10 is the mod- <br>ule enable.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0358|64|M|esr_dll_dly_est_sts. DLL delay estimation status register. <br>Bits 35:0 of this register provide status of the neighbor- <br>hood, including the number of neighborhood 3:0 errors <br>detected, and when the neighborhood 3:0 estimation pro- <br>cess has ended.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_8xy5_FF80|64|D (SP)|and_or_treeL1. The AndOrTreeL1 register implements an <br>OR/AND tree across the SoC. There is one register per <br>Shire (group of 4 Neighborhoods, or 32 ET-Minion cores). <br>Bits 10:0 provide status of various halted, running, resume <br>acknowledge, and reset conditions.|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_8xy5_FFA0|64|D (SP)|debug_clk_gate_ctrl. Debug clock gate enable control reg- <br>ister.|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**
**15.4.2** **ESR** **Broadcast**


This section describes the ESR Broadcast feature. It can send ESR writes to multiple Shires through a single request by writing
the data to be broadcast to the Data ESR, followed by writing the address and control information to one of 3 different address
ESRs (one per protection level). The Broadcast address spaces are shown in Table 15-85.


**Table** **15-85** **Broadcast** **Addressing** **Scheme** **per** **Operating** **Mode**

|Mode|39 38 37 36 35 34 33|32|31|30|29 28 27 26 25 24 23 22 21 20|19|18|17|16 15 14 13 12 11 10 9 8 7 6 5 4|3|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|User|0|1|0|0|<br>11111111|0|1|0|<br>1111111111111|1|0|0|0|
|Supervisor|0|1|0|1|<br>11111111|0|1|0|<br>1111111111111|1|0|0|0|
|Machine|0|1|1|1|<br>11111111|0|1|0|<br>1111111111111|1|0|0|0|
|Uarch/SP|0|1|1|0|<br>11111111|0|1|0|<br>1111111111111|1|0|0|0|
|Data|0|1|0|0|<br>11111111|0|1|0|<br>1111111111111|0|0|0|0|



For each of the first four operating modes listed above (User, Supervisor, Machine, Uarch/SP), the register layouts are identical
as shown in Figure 15-1 and Table 15-86.

|58|Col2|40|39|Col5|32|31|Col8|0|
|---|---|---|---|---|---|---|---|---|
||Target ESR [21:3]|||MemShire Mask|||Minion Shire Mask||



**Figure** **15-1** **Broadcast** **Control** **Register** **Bit** **Assignments**


**Table** **15-86** **Broadcast** **Control** **Register** **Bit** **Descriptions**






|Bit Name|Bit Number|Description|Read/Write|Reset Value|
|---|---|---|---|---|
|Target ESR|58:40|Target ESR address bits [21:3].<br>Note that target address[39:32] is always 0x01 and <br>the address offset bits 2 to 0 are always 3’b000.|R/W|0|
|Memshire Mask|39:32|MemShire bit mask. One bit per memory Shire. Bit <br>32 corresponds to MemShire 0.|R/W|0|
|Minion Shire Mask|31:30|ET-Minion Shire mask. One bit per memory ET-Min- <br>ion Shire. Bit 0 corresponds to ET-Minion Shire 0. <br>Bit 31 corresponds to ET-Minion Shire 31.|R/W|0|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**
**15.4.3** **Memory** **Shire** **ESR** **Registers**


The following subsections describe how to address the eight Memshire register blocks.


**15.4.3.1** **Memory** **Shire** **ESR** **Register** **Address** **Encoding**


The Memshire and DDRC ESRs are located in Service Processor address space and can be accessed only by the Service Processor. There are eight sets of Memshire/DDRC ESR registers, one set per memory Shire.


Bits 29:22 indicate the location of the Shire within the ET-SoC-1 processor. The Memshires are located at Shires 232 - 239, or
0xE8 through 0xEF. Therefore, bits 29:22 have a value of 0xE8 for Memshire 0, and 0xEF for Memshire 7.


The Memshire and DDRC ESRs are addressed in a similar way as all ESRs, in the address range of 4GB to 8GB. Memshire ESRs
have address bit 9 set to 0, whereas DDRC ESRs have address bit 9 set to 1. All ESR accesses must be aligned on a 64 bit boundary.


The Memshire ESR register layout is as follows:

 - Bits 39:33: These bits are always 0.

 - Bits 32: This bit is always 1.

 - Bits 31:30: Protection bits (defined in Section 15.4 “Esperanto System Register (ESR) Subregion Layout” above). These bits
are always 2’b10 to indicate they are accessible by the Service Processor.

 - Bits 29:22: Selects one of 8 Memshires.

 - Bits 21:10: These bits are always 0.

 - Bit 9: This bit is 0 for the Memshire registers, and 1 for the DDRC registers.

 - Bit 8:3: Selects one of the nine Memshire ESR registers in the set.

 - Bits 2:0: These bits are always 0.


Table 15-87 shows the layout of the Memshire register addressing scheme.


**Table** **15-87** **Memshire** **ESR** **Register** **Addressing**


32 31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0









1. These bits are always 2’b10 to indicate access by the SP.


Table 15-88 shows the layout of the DDRC register addressing scheme.


**Table** **15-88** **DDRC** **ESR** **Register** **Addressing** **[1 ]**


32 31 30 29 28 27 26 25 24 23 22 21 20 19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0









1. The only difference between the Memshire ESR addressing and DDRC ESR addressing is the state of address bit 9.
2. These bits are always 2’b10 to indicate access by the SP.



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**15.4.3.2** **Memshire** **Address** **Map**


Table 15-89 below shows the address ranges for the eight Memshires,


**Table** **15-89** **Memshire** **ESR** **Address** **Mapping**















|Memshire|PP Bits<br>31:301|Address Bits 29:222|Starting Address|Ending Address|Size|
|---|---|---|---|---|---|
|0|2’b10|0xE8|0x01_BA00_0000|0x01_BA3F_FFFF|4 MB|
|1|2’b10|0xE9|0x01_BA40_0000|0x01_BA7F_FFFF|4 MB|
|2|2’b10|0xEA|0x01_BA80_0000|0x01_BABF_FFFF|4 MB|
|3|2’b10|0xEB|0x01_BAC0_0000|0x01_BAFF_FFFF|4 MB|
|4|2’b10|0xEC|0x01_BB00_0000|0x01_BB3F_FFFF|4 MB|
|5|2’b10|0xED|0x01_BB40_0000|0x01_BB7F_FFFF|4 MB|
|6|2’b10|0xEE|0x01_BB80_0000|0x01_BBBF_FFFF|4 MB|
|7|2’b10|0xEF|0x01_BBC0_0000|0x01_BBFF_FFFF|4 MB|


1. PP = 2’b10 to indicate access by the Service Processor.
2. 0xE8 through 0xEF corresponds to decimal values 232 - 239.



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**15.4.3.3** **Memshire** **Register** **Address** **Map**


Table 15-90 shows a listing of Memshire and DDRC memory registers. The variables ‘x’ and ‘y’ are used to represent the eight
memory shires as described below.


For the ‘x’ variable in bits 27:24, a value of 0xA is used for Memshires 0 - 3, and a value of 0xB is used for Memshires 4 - 7.


For the ‘y’ variable in bits 23:20, a value of 0x0 is used for Memshires 0 and 4, a value of 0x4 is used for Memshires 1 and 5, a
value of 0x8 is used for Memshires 2 and 6, and a value of 0xC is used for Memshires 3 and 7. This corresponds to the progression of the Starting Address column in Table 15-89 above.


**Table** **15-90** **Memshire** **ESR** **Register** **Address** **Map**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|MEMSHIRE_ESR <br>(4 MB)|0x01_Bxy0_0000|64|SP|ms_mem_control. Memshire control register|
|MEMSHIRE_ESR <br>(4 MB)|0x01_Bxy0_0008|64|SP|ms_atomic_sm_ctl. Bits 7:4 indicates which entries of the <br>Memshire atomic cache have valid (dirty) data.Bit 0 is used <br>to start the eviction. All other bits are reserved.|
|MEMSHIRE_ESR <br>(4 MB)|0x01_Bxy0_0010|64|SP|ms_mem_revision_id. Bits 31:0 are divided into four 8-bit <br>fields taht indicate the Memshire B3 through B0 revision <br>number respectively. Bits 47:40 indicate the ID for the tar- <br>geted Memshire.|
|MEMSHIRE_ESR <br>(4 MB)|0x01_Bxy0_0018|64|SP|ms_clk_gate_ctl. Set bit 0 to 1 to disable the clock related <br>to the debug logic. Set to 0 to enable the clock related to <br>the debug logic. All other bits are reserved.|
|MEMSHIRE_ESR <br>(4 MB)|0x01_Bxy0_0020|64|SP|ms_mem_status. Bit 0 set indicates the PLL has been <br>locked. Bit 1 set indicates the PLL lock has been lost. All <br>other bits are reserved. This register is read only.|
|MEMSHIRE_ESR <br>(4 MB)|0x01_Bxy0_0200|64|SP|ddrc_reset_ctl. Bit 0 = DDRC subsystem reset, bit 1 = <br>DDRC APB reset, bit 2 = DDRC PUB reset, bit 3 = DDRC <br>PowerOK. Bit 8 is the PLL clock select. 0 indicates PLL <br>derived from refclk. 1 indicates PLL derived from Memshire <br>PLL. All other bits reserved.|
|MEMSHIRE_ESR <br>(4 MB)|0x01_Bxy0_0208|64|SP|ddrc_clock_ctl. Bits 17:0 provide clock control information <br>for request, acknowledge, and active conditions.|
|MEMSHIRE_ESR <br>(4 MB)|0x01_Bxy0_0210|64|SP|ddrc_main_ctl. Bits 3:0 select read precharge high priority, <br>read precharge low priority, write precharge high priority, <br>and write precharge low priority, respectively. All other bits <br>are reserved.|
|MEMSHIRE_ESR <br>(4 MB)|0x01_Bxy0_0218|64|SP|ddrc_scrub1. Bits 35:0 store the scrubber address start <br>mask. This field sets the starting address the ECC scrub- <br>ber generates. All other bits reserved.|
|MEMSHIRE_ESR <br>(4 MB)|0x01_Bxy0_0220|64|SP|ddrc_scrub2. Bits 35:0 store the scrubber address range <br>mask. If set, limits the address range that the ECC scrub- <br>ber can generate. All other bits reserved.|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-90** **Memshire** **ESR** **Register** **Address** **Map** **(Continued)**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0228|64|SP|ddrc_u0_mrr_data. Bits 15:0 contain data returned from <br>LPDDR4X RAM connected to the memory controller 0 after <br>a Mode Register Read (MRR) command. All other bits <br>reserved.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0230|64|SP|ddrc_u1_mrr_data. Bits 15:0 contain data returned from <br>LPDDR4X RAM connected to the memory controller 1 after <br>a Mode Register Read (MRR) command. All other bits <br>reserved.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0238|64|SP|ddrc_u1_mrr_status. Bits 0 is set when data in the u0_mrr <br>register at offset 0x50 is valid. Bits 0 is set when data in the <br>u0_mrr register at offset 0x50 is valid. All other bits <br>reserved.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0240|64|SP|ddrc_int_status. Bits 15:0 indicate the interrupt status for a <br>variety of interrupt conditions (overflow, corrected error, <br>done status, etc.). All other bits reserved.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0248|64|SP|ddrc_critical_int_en. Bits 15:0 indicate the critical interrupt <br>enables for a variety of interrupt conditions (overflow, cor- <br>rected error, done status, etc.). All other bits reserved.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0250|64|SP|ddrc_normal_int_en. Bits 15:0 indicate the normal interrupt <br>enables for a variety of interrupt conditions (overflow, cor- <br>rected error, done status, etc.). All other bits reserved.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0258|64|SP|ddrc_err_int_log. Bits 15:0 indicate the status for a variety <br>of DFI error conditions (info, set, clear, etc.). All other bits <br>reserved.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0260|64|SP|ddrc_debug_sigs_mask0. Mask for signals going into the <br>Memshire status monitor to be traced. This register stores <br>bits 63:0 of the mask.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0268|64|SP|ddrc_debug_sigs_mask1. Mask for signals going into the <br>Memshire status monitor to be traced. This register stores <br>bits 127:64 of the mask.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0270|64|SP|ddrc_debug_sigs_mask2. Mask for signals going into the <br>Memshire status monitor to be traced. This register stores <br>bits 191:128 of the mask.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0278|64|SP|ddrc_trace_ctl. Bits 31:8 indicate the mask for the memory <br>controller signals. Setting bit 0 enables the Memshire trace <br>signal pipeline registers. All other bits reserved.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0280|64|SP|ddrc_perfmon_ctl_status. Provides control and status for <br>counters 0 and 1, including reset, start, stop, overflow, etc.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0288|64|SP|ddrc_perfmon_cyc_cntr. Bits 39:0 store the 40-bit cycle <br>counter value.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0290|64|SP|ddrc_perfmon_p0_cntr. Bits 39:0 store the 40-bit P0 perfor- <br>mance counter value.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_0298|64|SP|ddrc_perfmon_p1_cntr. Bits 39:0 store the 40-bit P1 perfor- <br>mance counter value.|



**15.** **Esperanto** **Memory** **Map** **Esperanto** **System** **Register** **(ESR)** **Subregion** **Layout**

**Table** **15-90** **Memshire** **ESR** **Register** **Address** **Map** **(Continued)**














|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_002A0|64|SP|ddrc_perfmon_p0_qual. Bits 63:0 store the 64-bit perfor- <br>mance counter 0 qualifier.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_02A8|64|SP|ddrc_perfmon_p1_qual. Bits 63:0 store the 64-bit perfor- <br>mance counter 1 qualifier.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_02B0|64|SP|ddrc_perfmon_p0_qual2. Bits 63:0 store the 64-bit perfor- <br>mance counter 0 qualifier 2.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_02B8|64|SP|ddrc_perfmon_p1_qual2. Bits 63:0 store the 64-bit perfor- <br>mance counter 1 qualifier 2.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**
#### **15.5 PCIe Memory Region**

The PCIe memory region occupies the a 256G portion of the Esperanto global address map, from address 0x40_0000_0000
through 0x7F_FFFF_FFFF.


The various elements of the PCIe memory region are shown in Table 15-91.


**Table** **15-91** **PCIe** **Address** **Map**

|Region Name|Description|From|To|Size|
|---|---|---|---|---|
|R_PCIE0_SLV|PCIe 0 Slave memory|0x4000000000|0x5FFFFFFFFF|128G|
|R_PCIE1_SLV|PCIe 1 Slave memory|0x6000000000|0x7E7FFFFFFF|122G|
|R_PCIE0_DBI_SLV|PCIE0 internal control|0x7E80000000|0x7EFFFFFFFF|2G|
|R_PCIE1_DBI_SLV|PCIE1 internal control|0x7F00000000|0x7F7FFFFFFF|2G|
|R_PCIE_USRESR|PCIe endpoint accessible|0x7F80000000|0x7800000FFF|4K|
|R_PCIE_NOPCIESR|SoC access only|0x7F80001000|0x7F80001FFF|4K|



The above regions can be grouped in 3 blocks:


1. PCIe controller 0 regions:


  - **R_PCIE0_SLV** . This region remaps the address space of the destination of the outgoing transactions. Note that the SoC

PCIe controller can act as root or endpoint. Consequently, when in root mode this region represents a part of the
endpoint address space and when in endpoint mode this region represents a part of the root address space.


  - **R_PCIE0_DBI_SLV** . This region is used to program the controller internal registers. Note that the controller can act as

an endpoint or as a root, so both modes are included.


2. PCIe controller 1 regions ( **R_PCIE1_SLV** and **R_PCIE1_DBI_SLV** . These are equivalent to the above. However, they are
available only when the SoC acts as Endpoint and Root simultaneously and they take the root mode role.


3. PCIe ESRs regions. These regions contain all the ESRs in the PShire.


  - The ESRs in subregion **R_PCIE_USRESR** are accessible by the host when the endpoint mode is enabled in the SoC.


  - The ESRs in subregion **R_PCIE_NOPCIESR** are accessible from within the SoC only.


**15.5.1** **PCIe** **Channel** **Operating** **Modes**


The PCIe interface operates in one of three modes; Endpoint, Root, and Mixed. PCIe channels 0 and 1 work together to support
these modes as shown in Table 15-92.


**Table** **15-92** **PCIe** **Channel** **Functions** **per** **Operating** **Mode**


|PCIe Channel|Mode|Channel Function|
|---|---|---|
|0|Endpoint|Host memory|
|0|Root|Downstream memory|
|0|Mixed|Host memory|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-92** **PCIe** **Channel** **Functions** **per** **Operating** **Mode**

|PCIe Channel|Mode|Channel Function|
|---|---|---|
|1|Endpoint|Not used <br>(PCIe channel 0 only)|
|1|Root|Not used <br>(PCIe channel 0 only)|
|1|Mixed|Downstream memory|



As shown in the table, Endpoint mode is used by PCIe channel 0 as a aperture to host memory and PCIe channel 1 is not used.
In Root mode, PCIe channel 1 as a aperture to downstream memory and PCIe channel 1 is not used. In Mixed mode, PCIe
channel 0 is used as an aperture to host memory, and PCIe channel 1 is used as an aperture to downstream memory.


**15.5.2** **PCIe** **0/1** **Host** **Memory** **and** **Downstream** **Devices**


The PCIe interfaces are configured as endpoints by default in the ET-SoC-1 device. They communicate with the host by using
DMA buffers back and forth. The host writes a message into a mailbox that contains the source and destination addresses. This
provides the ET-SoC-1 with a window into the host memory.


In root or mixed mode the data transfer mechanism is basically the same, just in the opposite direction. In endpoint mode, the
host is the controller. In root mode, the ET-SoC-1 is the controller


The host memory can be mixed or endpoint. Host memory is the window into memory.


**15.5.3** **PCIe** **—** **PCIe** **0** **Slave** **Register** **Address** **Space** **(R_PCIE0_SLV)**


The PCIe controller in the ET-SoC-1 is a proprietary IP block.


**15.5.4** **PCIe** **—** **PCIe** **1** **Slave** **Register** **Address** **Space** **(R_PCIE1_SLV)**


The PCIe controller in the ET-SoC-1 is a proprietary IP block.



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**
**15.5.5** **PCIe** **—** **PCIe** **0** **DBI** **Slave** **Register** **Address** **Space** **(R_PCIE0_DBI_SLV)**


Table 15-93 defines the registers for the 2-GByte R_PCIE0_DBI_SLV address space shown in Table 15-36 above. All addresses
not shown are reserved.


**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_0000|32|DEVICE_ID_VENDOR_ID_REG. Bits 31:16 of this register <br>contain the PCI type 0 device ID, and bits 15:0 contain the <br>vendor ID.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_0004|32|STATUS_COMMAND_REG. Status and Command Register. <br>Contains enable, status, abort, and error information. All 32 <br>bits of this register are valid.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_0008|32|CLASS_CODE_REVISION_ID. Bits 31:0 of this register is <br>divided into four 8-bit fields that store the base class code, <br>subclass code, program interface, and revision ID fields <br>respectively.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_000C|32|BIST_HEADER_TYPE_LATENCY_CACHE_LINE_SIZE_R<br>EG. Bits 31:0 of this register is divided into four 8-bit fields <br>that store BIST control, header type, latency master timer, <br>and cache line size fields respectively.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_0010|32|BAR0_REG. Bits 31:0 of this register provide information on <br>the BAR0 base address, BAR0 prefetch enable, BAR0 type, <br>and the BAR0 memory space indicator.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_0014|32|BAR1_REG. Same information as BAR0 only for BAR1.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_0018|32|BAR2_REG. Same information as BAR0 only for BAR2.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_001C|32|BAR3_REG. Same information as BAR0 only for BAR3.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_0020|32|BAR4_REG. Same information as BAR0 only for BAR4.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_0024|32|BAR5_REG. Same information as BAR0 only for BAR5.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_0028|32|CARDBUS_CIS_PTR_REG. Bits 31:0 of this register store <br>the CardBus CIS pointer.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_002C|32|SUBSYSTEM_ID_SUBSYSTEM_VENDOR_ID_REG. Bits<br>31:16 store the subsystem device ID, and bits 15:0 store the <br>subsystem vendor ID.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_0030|32|EXP_ROM_BASE_ADDR_REG. Expansion ROM BAR reg- <br>ister. This register handles the base address and size infor- <br>mation for this expansion ROM. Bits 31:11 contain the ROM <br>base address, and bit 0 is the expansion ROM enable.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_0034|32|PCI_CAP_PTR_REG.Capabilities pointer register. This reg- <br>ister is used to point to a linked list of capabilities imple- <br>mented by a Function. Bits 7:0 contain the capability pointer.|
|R_PCIE0_DBI_SLV <br>(2 GB)|0x7E_8000_003C|32|MAX_LATENCY_MIN_GRANT_INTERRUPT_PIN_INTERR<br>UPT_LINE_REG. Bits 15:8 of this register identifies the leg- <br>acy interrupt message(s) the function uses. However, only <br>encodings 0x1 through 0x4 of this field are used to indicate <br>legacy interrupts INTA through INTD respectively. Bits 7:0 <br>indicate the interrupt line that was asserted.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0040|32|CAP_ID_NXT_PTR_REG. This register stores information <br>such as the power management capability ID and next <br>pointer, specification version, support for the D1 and D2 PM <br>states, and PME support.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0044|32|CON_STATUS_REG. Power management control and sta- <br>tus register. This register is used to manage the PCI func- <br>tion's power management state as well as to enable/monitor <br>PMEs.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0050|32|PCI_MSI_CAP_ID_NEXT_CTRL_REG. MSI capability <br>header and message control register|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0054|32|MSI_CAP_OFF_04H_REG Message address register for <br>MSI (offset 04h). Bits 31:2 of this register store the system <br>specified message address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0058|32|MSI_CAP_OFF_08H_REG. For a function that supports a <br>32-bit message address, bits[31:16] of this register repre- <br>sent the Extended Message Data, and bits[15:0] of this reg- <br>ister represent the Message Data.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_005C|32|MSI_CAP_OFF_0CH_REG. For a function that supports a <br>32-bit message address, this register contains the Mask Bits <br>when the Per-Vector Masking Capable bit (bit 24 of <br>PCI_MSI_CAP_ID_NEXT_CTRL_REG) is set. For a func- <br>tion that supports a 64-bit message address, this register <br>contains Message Data.Bits 15:0 correspond to 0x0C, and <br>bits 31:16 correspond to 0x0E.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0060|32|MSI_CAP_OFF_10H_REG. For a function that supports a <br>32-bit message address, this register contains the Pending <br>Bits when the Per-Vector Masking Capable bit (bit 24 of <br>PCI_MSI_CAP_ID_NEXT_CTRL_REG) is set.<br> <br>For a function that supports a 64-bit message address, this <br>register contains the Mask Bits when the Per-Vector Mask- <br>ing Capable bit (bit 24 of <br>PCI_MSI_CAP_ID_NEXT_CTRL_REG) is set.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0064|32|MSI_CAP_OFF_14H_REG. Pending bits register for MSI. <br>This register is used for a function that supports a 64-bit <br>message address when the per-vector masking capable bit <br>(bit 24 of PCI_MSI_CAP_ID_NEXT_CTRL_REG) is set.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0070|32|PCIE_CAP_ID_PCIE_NEXT_CAP_PTR_PCIE_CAP_REG.<br>PCI Express capabilities, ID, next pointer register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0074|32|DEVICE_CAPABILITIES_REG. Device Capabilities Regis- <br>ter. The Device Capabilities register identifies PCI Express <br>device function specific capabilities.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0078|32|DEVICE_CONTROL_DEVICE_STATUS. Device control and <br>device status register. This register controls PCI Express <br>device specific parameters and provides information about <br>PCI Express device (function) specific parameters.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_007C|32|LINK_CAPABILITIES_REG. Link Capabilities Register. The <br>Link Capabilities register identifies PCI Express link specific <br>capabilities.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0080|32|LINK_CONTROL_LINK_STATUS_REG. Link control and <br>link status register. This register controls and provides infor- <br>mation about PCI Express Link specific parameters.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0094|32|DEVICE_CAPABILITIES2_REG. Device capabilities 2 regis- <br>ter.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0098|32|DEVICE_CONTROL2_DEVICE_STATUS2_REG. Device<br>control 2 and status 2 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_009C|32|LINK_CAPABILITIES2_REG. Link capabilities 2 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_00A0|32|LINK_CONTROL2_LINK_STATUS2_REG. Link control 2 <br>and status 2 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_00B0|32|PCI_MSIX_CAP_ID_NEXT_CTRL_REG. MSI-X capability <br>ID, next pointer, control register. For a description of this <br>standard PCIe register, see the PCI Express Base Specifica- <br>tion.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_00B4|32|MSIX_TABLE_OFFSET_REG. MSI-X table offset and BIR <br>register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_00B8|32|MSIX_PBA_OFFSET_REG. MSI-X PBA offset and BIR reg- <br>ister.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0100|32|AER_EXT_CAP_HDR_OFF. Advanced error reporting <br>extended capability header.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0104|32|UNCORR_ERR_STATUS_OFF. Uncorrectable error status <br>register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0108|32|UNCORR_ERR_MASK_OFF. Uncorrectable error mask <br>register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_010C|32|UNCORR_ERR_SEV_OFF. Uncorrectable error severity <br>register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0110|32|CORR_ERR_STATUS_OFF. Correctable error status regis- <br>ter.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0114|32|CORR_ERR_MASK_OFF. Correctable error mask register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0118|32|ADV_ERR_CAP_CTRL_OFF. Advanced error capabilities <br>and control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_011C|32|HDR_LOG_0_OFF. Header Log Register 0, first word, bytes <br>3:0.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0120|32|HDR_LOG_1_OFF. Header Log Register 1, second word, <br>bytes 3:0.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0124|32|HDR_LOG_2_OFF. Header Log Register 2, third word, <br>bytes 3:0.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0128|32|HDR_LOG_3_OFF. Header Log Register 3, fourth word, <br>bytes 3:0.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0138|32|TLP_PREFIX_LOG_1_OFF. TLP Prefix Log Register 1.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_013C|32|TLP_PREFIX_LOG_2_OFF. TLP Prefix Log Register 2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0140|32|TLP_PREFIX_LOG_3_OFF. TLP Prefix Log Register 3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0144|32|TLP_PREFIX_LOG_4_OFF. TLP Prefix Log Register 4.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0148|32|VC_BASE. VC Extended Capability Header.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_014C|32|VC_CAPABILITIES_REG_1. Port VC capability register 1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0150|32|VC_CAPABILITIES_REG_2. Port VC capability register 2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0154|32|VC_STATUS_CONTROL_REG. Port VC control and status <br>register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0158|32|RESOURCE_CAP_REG_VC0. VC resource capability reg- <br>ister (0).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_015C|32|RESOURCE_CON_REG_VC0. VC resource control register <br>(0).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0160|32|RESOURCE_STATUS_REG_VC0. VC resource status reg- <br>ister (0).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0164|32|RESOURCE_CAP_REG_VC1. VC resource capability reg- <br>ister (1).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0168|32|RESOURCE_CON_REG_VC1. VC resource control register <br>(1).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_016C|32|RESOURCE_STATUS_REG_VC1. VC resource status reg- <br>ister (1).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0170|32|RESOURCE_CAP_REG_VC2. VC resource capability reg- <br>ister (2).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0174|32|RESOURCE_CON_REG_VC2. VC resource control register <br>(2).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0178|32|RESOURCE_STATUS_REG_VC2. VC resource status reg- <br>ister (2).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_017C|32|RESOURCE_CAP_REG_VC3. VC resource capability reg- <br>ister (3).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0180|32|RESOURCE_CON_REG_VC3. VC resource control register <br>(3).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0184|32|RESOURCE_STATUS_REG_VC3. VC resource status reg- <br>ister (3).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0198|32|SPCIE_CAP_HEADER_REG. SPCIE capability header.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_019C|32|LINK_CONTROL3_REG. Link control 3 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01A0|32|LANE_ERR_STATUS_REG. Lane error status register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01A4|32|SPCIE_CAP_OFF_0CH_REG. Lane equalization control <br>register for lanes 1 and 0.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01A8|32|SPCIE_CAP_OFF_10H_REG.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01AC|32|SPCIE_CAP_OFF_14H_REG.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01B0|32|SPCIE_CAP_OFF_18H_REG.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01B8|32|PF0_PL16G_CAP. Physical Layer 16.0 GT/s extended <br>capability header.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01BC|32|PL16G_CAPABILITY_REG. 16.0 GT/s capabilities register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01C0|32|PL16G_CONTROL_REG. 16.0 GT/s control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01C4|32|PL16G_STATUS_REG. 16.0 GT/s status register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01C8|32|PL16G_LC_DPAR_STATUS_REG. Bits 7:0 of this register <br>indicate the 16.0 GT/s local data parity mismatch status.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01CC|32|PL16G_FIRST_RETIMER_DPAR_STATUS_REG. Bits 7:0<br>indicate 16.0 GT/s first retimer data parity mismatch status.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01D0|32|PL16G_SECOND_RETIMER_DPAR_STATUS_REG. Bits<br>7:0 indicate 16.0 GT/s second retimer data parity mismatch <br>status.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01D8|32|PL16G_CAP_OFF_20H_REG. 16.0 GT/s Lane Equalization <br>Control Register for Lane 0-3. Bits 0:31 are divided into eight <br>4-bit fields that contain UPS/DPS presets for lanes 0 - 3 <br>respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01DC|32|PL16G_CAP_OFF_24H_REG. 16.0 GT/s Lane Equalization <br>Control Register for Lane 4-7. Bits 0:31 are divided into eight <br>4-bit fields that contain UPS/DPS presets for lanes 4 - 7 <br>respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01E0|32|MARGIN_EXT_CAP_HDR_REG. Margining extended capa- <br>bility header.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01E4|32|MARGIN_PORT_CAPABILITIES_STATUS_REG. Bits 7:0<br>contain the margining port capabilities and status.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01E8|32|MARGIN_LANE_CNTRL_STATUS0_REG. Margining lane <br>control and status register for lane 0.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01EC|32|MARGIN_LANE_CNTRL_STATUS1_REG. Margining lane <br>control and status register for lane 1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01F0|32|MARGIN_LANE_CNTRL_STATUS2_REG. Margining lane <br>control and status register for lane 2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01F4|32|MARGIN_LANE_CNTRL_STATUS3_REG. Margining lane <br>control and status register for lane 3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01F8|32|MARGIN_LANE_CNTRL_STATUS4_REG. Margining lane <br>control and status register for lane 4.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_01FC|32|MARGIN_LANE_CNTRL_STATUS5_REG. Margining lane <br>control and status register for lane 5.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0200|32|MARGIN_LANE_CNTRL_STATUS6_REG. Margining lane <br>control and status register for lane 6.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0204|32|MARGIN_LANE_CNTRL_STATUS7_REG. Margining lane <br>control and status register for lane 7.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0208|32|TPH_EXT_CAP_HDR_REG. TPH extended capability <br>header.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_020C|32|TPH_REQ_CAP_REG_REG. TPH requestor capability reg- <br>ister.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0210|32|TPH_REQ_CAP_CONTROL_REG. TPH requestor control <br>register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0214|32|TPH_ST_TABLE_REG_0. TPH ST table register 0.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0294|32|LTR_CAP_HDR_REG. This register provides capability ID, <br>capability version and next offset value for Latency Toler- <br>ance Reporting (LTR).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0298|32|LTR_LATENCY_REG. This register indicates latency scale <br>and value for max snoop and no-snoop.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_029C|32|L1SUB_CAP_HEADER_REG. L1 Substrates extended <br>capability header provides capability ID, capability version <br>and next offset value for L1 substrates.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02A0|32|L1SUB_CAPABILITY_REG. This register provides extended <br>capability of L1 substrates.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02A4|32|L1SUB_CONTROL1_REG. This register provides controls <br>to the extended capability.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02A8|32|L1SUB_CONTROL2_REG. This register provides controls <br>to the extended capability.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02BC|32|LNR_EXT_CAP_HDR_OFF. LNR extended capability <br>header.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02C0|32|LNR_CAP_CONTROL_OFF. LNR control and capability reg- <br>ister.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02C4|32|RAS_DES_CAP_HEADER_REG. Vendor-specific extended <br>capability header.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02C8|32|VENDOR_SPECIFIC_HEADER_REG. Vendor-specific <br>header.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02CC|32|EVENT_COUNTER_CONTROL_REG. Event counter con- <br>trol register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02D0|32|EVENT_COUNTER_DATA_REG. Event counter data regis- <br>ter.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02D4|32|TIME_BASED_ANALYSIS_CONTROL_REG. Used for con- <br>trolling the measurement of RX/TX data throughput and time <br>spent in each low-power LTSSM state.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02D8|32|TIME_BASED_ANALYSIS_DATA_REG. Contains the mea- <br>surement results of RX/TX data throughput and time spent in <br>each low-power LTSSM state.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02DC|32|TIME_BASED_ANALYSIS_DATA_63_32_REG. Upper 32<br>bits of time-based analysis data.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02F4|32|EINJ_ENABLE_REG. Error injection enable. Each type of <br>error insertion is enabled by the corresponding bit in this reg- <br>ister.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02F8|32|EINJ0_CRC_REG. Error injection control 0 (CRC error). <br>Controls the insertion of errors into the CRC, and parity of <br>ordered sets for the selected type of the packets|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_02FC|32|EINJ1_SEQNUM_REG. Error injection control 1 (sequence <br>number error). Controls the sequence number of the specific <br>TLPs and ACK/NAK DLLPs.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0300|32|EINJ2_DLLP_REG. Error injection control 2 (DLLP error). <br>Controls the transmission of DLLPs and inserts errors.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0304|32|EINJ3_SYMBOL_REG. Error Injection Control 3 (Symbol <br>Error). When 8b/10b encoding is used, this register controls <br>error insertion into the special (K code) symbols.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0308|32|EINJ4_FC_REG. Error injection control 4 (FC credit error). <br>Controls error insertion into the credit value in the update- <br>FCs.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_030C|32|EINJ5_SP_TLP_REG. Error injection control 5 (specific TLP <br>error). Controls the generation of specified TLPs. Correct- <br>able errors will be fixed by the PCIe protocol.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0310|32|EINJ6_COMPARE_POINT_H0_REG. Error injection control <br>6 (compare point header DWORD #0). Program this register <br>for the 1st DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0314|32|EINJ6_COMPARE_POINT_H1_REG. Error injection control <br>6 (compare point header DWORD #1). Program this register <br>for the 2nd DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0318|32|EINJ6_COMPARE_POINT_H2_REG. Error injection control <br>6 (compare point header DWORD #2). Program this register <br>for the 3rd DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_031C|32|EINJ6_COMPARE_POINT_H3_REG. Error injection control <br>6 (compare point header DWORD #3). Program this register <br>for the 4th DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0320|32|EINJ6_COMPARE_VALUE_H0_REG. Error injection control <br>6 (compare value header DWORD #0). Program this register <br>for the 1st DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0324|32|EINJ6_COMPARE_VALUE_H1_REG. Error injection control <br>6 (compare value header DWORD #1). Program this register <br>for the 2nd DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0328|32|EINJ6_COMPARE_VALUE_H2_REG. Error injection control <br>6 (compare value header DWORD #2). Program this register <br>for the 3rd DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_032C|32|EINJ6_COMPARE_VALUE_H3_REG. Error injection control <br>6 (compare value header DWORD #3). Program this register <br>for the 4th DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0330|32|EINJ6_CHANGE_POINT_H0_REG. Error injection control 6 <br>(change point header DWORD #0). Program this register for <br>the 1st DWORD of TLP header/prefix.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0334|32|EINJ6_CHANGE_POINT_H1_REG. Error injection control 6 <br>(change point header DWORD #1). Program this register for <br>the 2nd DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0338|32|EINJ6_CHANGE_POINT_H2_REG. Error injection control 6 <br>(change point header DWORD #2). Program this register for <br>the 3rd DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_033C|32|EINJ6_CHANGE_POINT_H3_REG. Error injection control 6 <br>(change point header DWORD #3). Program this register for <br>the 4th DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0340|32|EINJ6_CHANGE_VALUE_H0_REG. Error Injection Control <br>6 (Change Value Header DWORD #0). Program this register <br>for the 1st DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0344|32|EINJ6_CHANGE_VALUE_H1_REG. Error Injection Control <br>6 (Change Value Header DWORD #1). Program this register <br>for the 2nd DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0348|32|EINJ6_CHANGE_VALUE_H2_REG. Error Injection Control <br>6 (Change Value Header DWORD #2). Program this register <br>for the 3rd DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_034C|32|EINJ6_CHANGE_VALUE_H3_REG. Error Injection Control <br>6 (Change Value Header DWORD #3). Program this register <br>for the 4th DWORD of TLP header/prefix.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0350|32|EINJ6_TLP_REG. Error injection control 6 (packet error). <br>The Packet Compare Point registers <br>(EINJ6_COMPARE_POINT*) specify which Tx TLP header <br>bits to compare with the corresponding bits in the Packet <br>Compare Value registers|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0364|32|SD_CONTROL1_REG. Silicon debug control 1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0368|32|SD_CONTROL2_REG. Silicon debug control 2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0374|32|SD_STATUS_L1_LANE_REG. Silicon debug status (layer1 <br>per-lane).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0378|32|SD_STATUS_L1LTSSM_REG. Silicon debug status (layer1 <br>LTSSM).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_037C|32|SD_STATUS_PM_REG. Silicon Debug Status (PM).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0380|32|SD_STATUS_L2_REG. Silicon debug status (layer2).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0384|32|SD_STATUS_L3FC_REG. Silicon debug status (layer3 FC).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0388|32|SD_STATUS_L3_REG. Silicon debug status (layer3).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0394|32|SD_EQ_CONTROL1_REG. Silicon debug EQ control 1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0398|32|SD_EQ_CONTROL2_REG. Silicon debug EQ control 2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_039C|32|SD_EQ_CONTROL3_REG. Silicon debug EQ control 3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03A4|32|SD_EQ_STATUS1_REG. Silicon debug EQ status 1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03A8|32|SD_EQ_STATUS2_REG. Silicon debug EQ status 2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03AC|32|SD_EQ_STATUS3_REG. Silicon debug EQ status 3.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03C4|32|RASDP_EXT_CAP_HDR_OFF. Contains PCIe Extended <br>capability ID, Capability version, and Next capability offset.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03C8|32|RASDP_VENDOR_SPECIFIC_HDR_OFF. Contains Ven- <br>dor Specific Header information such as vendor specific ID <br>(15:0), revision (19:16) and length (31:20).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03CC|32|RASDP_ERROR_PROT_CTRL_OFF. Contains ECC error <br>correction control. Allows you to disable ECC error correc- <br>tion for RAMs and data path.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03D0|32|RASDP_CORR_COUNTER_CTRL_OFF. Corrected error <br>(1-bit ECC) counter selection and control. This is a viewport <br>control register. Setting the <br>CORR_COUNTER_SELECTION_REGION and<br>CORR_COUNTER_SELECTION fields in this register deter- <br>mine the counter data returned by the <br>RASDP_CORR_COUNT_REPORT_OFF viewport data reg- <br>ister.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03D4|32|RASDP_CORR_COUNT_REPORT_OFF. Corrected error <br>(1-bit ECC) counter data.<br> <br>This viewport register returns the counter data selected by <br>the CORR_COUNTER_SELECTION_REGION and<br>CORR_COUNTER_SELECTION fields in the <br>RASDP_CORR_COUNTER_CTRL_OFF register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03D8|32|RASDP_UNCORR_COUNTER_CTRL_OFF. Uncorrected <br>error (2-bit ECC and parity) counter selection and control. <br>This is a viewport control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03DC|32|RASDP_UNCORR_COUNT_REPORT_OFF. Uncorrected <br>error (2-bit ECC and parity) counter data.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03DC|32|RASDP_ERROR_INJ_CTRL_OFF. Error injection control for <br>the following features:<br>- 1-bit or 2-bit injection<br>- Continuous or fixed-number (n) injection modes<br>- Global enable/disable<br>- Selectable location where injection occurs|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03E0|32|RASDP_CORR_ERROR_LOCATION_OFF. Corrected <br>errors locations. Bits 7:4 indicate encode the location of the <br>first corrected error, and bits 23:20 encode the location of <br>the last corrected error.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03E4|32|RASDP_UNCORR_ERROR_LOCATION_OFF. Uncor-<br>rected errors locations. Bits 7:4 indicate encode the location <br>of the first uncorrected error, and bits 23:20 encode the loca- <br>tion of the last uncorrected error.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03E8|32|RASDP_UNCORR_ERROR_LOCATION_OFF. Uncor-<br>rected errors locations. Bits 7:4 indicate encode the location <br>of the first uncorrected error, and bits 23:20 encode the loca- <br>tion of the last uncorrected error.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03EC|32|RASDP_ERROR_MODE_EN_OFF. Set bit 0 to enable <br>RASDP error mode. The controller enters RASDP error <br>mode (if ERROR_MODE_EN = 1) upon detection of the first <br>uncorrected error.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03F0|32|RASDP_ERROR_MODE_CLEAR_OFF. Set bit 0 to exit <br>RASDP error mode.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03F4|32|RASDP_RAM_ADDR_CORR_ERROR_OFF. Bits 26:0 store <br>the RAM Address where a corrected error (1-bit ECC) has <br>been detected. Bits 31:27 store the RAM index.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03F8|32|RASDP_RAM_ADDR_UNCORR_ERROR_OFF. Bits 26:0<br>store the RAM Address where an uncorrected error (1-bit <br>ECC) has been detected. Bits 31:27 store the RAM index.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_03FC|32|DATA_LINK_FEATURE_EXT_HDR_OFF. This register pro- <br>vides the capability ID, capability version and next offset <br>value in bits 15:0, 19:16, and 31:20 respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0400|32|DATA_LINK_FEATURE_CAP_OFF. This register provides <br>description about extended features.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0404|32|DATA_LINK_FEATURE_STATUS_OFF. This Register pro- <br>vides status of the capability of data link features.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0408|32|RESBAR_CAP_HDR_REG. Resizable BAR capability <br>header. Bits 15:0 provide the extended capability ID, bits <br>19:16 are the capability version, and bits 31:20 are the capa- <br>bility next offset.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_040C|32|RESBAR_CAP_REG_0_REG. Resizable BAR0 capability <br>register. Bits 4 - 31 of this register indicate the size of the <br>BAR supported, from 1 MB to 128 TB in powers of 2. Bit 4 <br>indicates 1 MB, bit 5 indicates 2 MB, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0410|32|RESBAR_CTRL_REG_0_REG. Resizable BAR0 control <br>register. Indicates number of BAR’s, BAR size, BAR index, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0448|32|VF_RESBAR_CAP_HDR_REG, Resizable BAR capability <br>header. Bits 15:0, 19:16, and 31:20 contain the capability ID, <br>the capability version, and the capability next offset respec- <br>tively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_044C|32|VF_RESBAR_CAP_REG_0_REG. Resizable BAR0 capabil- <br>ity register. Bits 4 - 31 of this register indicate the size of the <br>BAR supported, from 1 MB to 128 TB in powers of 2. Bit 4 <br>indicates 1 MB, bit 5 indicates 2 MB, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0450|32|VF_RESBAR_CTRL_REG_0_REG. Resizable BAR0 control <br>register. Indicates number of BAR’s, BAR size, BAR index, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0454|32|VF_RESBAR_CAP_REG_1_REG. Resizable BAR1 capabil- <br>ity register. Bits 4 - 31 of this register indicate the size of the <br>BAR supported, from 1 MB to 128 TB in powers of 2. Bit 4 <br>indicates 1 MB, bit 5 indicates 2 MB, etc.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0458|32|VF_RESBAR_CTRL_REG_1_REG. Resizable BAR1 control <br>register. Indicates number of BAR’s, BAR size, BAR index, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_045C|32|VF_RESBAR_CAP_REG_2_REG. Resizable BAR2 capabil- <br>ity register. Bits 4 - 31 of this register indicate the size of the <br>BAR supported, from 1 MB to 128 TB in powers of 2. Bit 4 <br>indicates 1 MB, bit 5 indicates 2 MB, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0460|32|VF_RESBAR_CTRL_REG_2_REG. Resizable BAR2 control <br>register. Indicates number of BAR’s, BAR size, BAR index, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0700|32|ACK_LATENCY_TIMER_OFF. Ack latency timer and replay <br>timer register. Bits 15:0 = round trip latency time limit. Bits <br>31:16 = replay time limit.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0704|32|VENDOR_SPEC_DLLP_OFF. Vendor specific DLLP regis- <br>ter. Bits 7:0 = type, bits 31:8 = payload. Default is <br>0xFFFF_FFFF.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0708|32|PORT_FORCE_OFF. Port force link register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_070C|32|ACK_F_ASPM_CTRL_OFF. Ack frequency and L0 - L1 <br>ASPM control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0710|32|PORT_LINK_CTRL_OFF. Port link control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0714|32|LANE_SKEW_OFF. Lane skew register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0718|32|TIMER_CTRL_MAX_FUNC_NUM_OFF. Timer control and <br>max function number register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_071C|32|SYMBOL_TIMER_FILTER_1_OFF. Symbol timer register <br>and filter mask 1 register. This register modifies the RADM <br>filtering and error handling rules.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0720|32|FILTER_MASK_2_OFF. Filter mask 2 register. This register <br>modifies the RADM filtering and error handling rules.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0724|32|AMBA_MUL_OB_DECOMP_NP_SUB_REQ_CTRL_OFF.<br>AMBA multiple outbound decomposed HP sub-requests <br>control register. Setting bit 0 enables AMBA multiple out- <br>bound decomposed NP sub-requests. All other bits <br>reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0728|32|PL_DEBUG0_OFF. Debug Register 0. This register contain <br>the signal on _cxpl_debug_info[31:0]._|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_072C|32|PL_DEBUG1_OFF. Debug Register 1. This register contain <br>the signal on _cxpl_debug_info[63:32]._|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0730|32|TX_P_FC_CREDIT_STATUS_OFF. Transmit posted FC <br>credit status. Bits 15:0 = posted data FC credits, bits 27:16 = <br>posted header FC credits.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0734|32|TX_NP_FC_CREDIT_STATUS_OFF. Transmit non-posted <br>FC credit status. Bits 15:0 = non-posted data FC credits, bits <br>27:16 = non-posted header FC credits.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0738|32|TX_CMP_FC_CREDIT_STATUS_OFF. Transmit comple- <br>tion FC credit status. Bits 15:0 = completion data FC credits, <br>bits 27:16 = completion header FC credits.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_073C|32|QUEUE_STATUS_OFF. Queue status register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0740|32|VC_TX_ARBI_1_OFF. VC transmit arbitration register 1. <br>Divided into four 8-bit fields where bits 31:0 contain WRR <br>weights 3 - 0 respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0744|32|VC_TX_ARBI_2_OFF. VC transmit arbitration register 2. <br>Divided into four 8-bit fields where bits 31:0 contain WRR <br>weights 7 - 4 respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0748|32|VC0_P_RX_Q_CTRL_OFF. Segmented-buffer VC0 posted <br>receive queue control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_074C|32|VC0_NP_RX_Q_CTRL_OFF. Segmented-buffer VC0 non- <br>posted receive queue control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0750|32|VC0_CPL_RX_Q_CTRL_OFF. Segmented-buffer VC0 com- <br>pletion receive queue control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0754|32|VC1_P_RX_Q_CTRL_OFF. Segmented-buffer VC1 posted <br>receive queue control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0758|32|VC1_NP_RX_Q_CTRL_OFF. Segmented-buffer VC1 non- <br>posted receive queue control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_075C|32|VC1_CPL_RX_Q_CTRL_OFF. Segmented-buffer VC1 com- <br>pletion receive queue control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0760|32|VC2_P_RX_Q_CTRL_OFF. Segmented-buffer VC2 posted <br>receive queue control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0764|32|VC2_NP_RX_Q_CTRL_OFF. Segmented-buffer VC2 non- <br>posted receive queue control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0768|32|VC2_CPL_RX_Q_CTRL_OFF. Segmented-buffer VC2 com- <br>pletion receive queue control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_076C|32|VC3_P_RX_Q_CTRL_OFF. Segmented-buffer VC3 posted <br>receive queue control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0770|32|VC3_NP_RX_Q_CTRL_OFF. Segmented-buffer VC3 non- <br>posted receive queue control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_080C|32|GEN2_CTRL_OFF. Link width and speed change control <br>register. This register is used to control various functions of <br>the controller related to link training, lane reversal, and <br>equalization.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0810|32|PHY_STATUS_OFF. PHY status register. Memory mapped <br>register from _phy_cfg_status_ GPIO input pins.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0814|32|PHY_CONTROL_OFF. PHY control register. Memory <br>mapped register to the _cfg_phy_control_ GPIO output pins.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0818|32|Reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_081C|32|TRGT_MAP_CTRL_OFF. Programmable target map control <br>register. Contains the target BAR value and ROM page on <br>the PF function selected by the index number.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0820|32|MSI_CTRL_ADDR_OFF. Integrated MSI reception module <br>(iMRM) address register. Bits 31:0 contain the system speci- <br>fied address for MSI memory write transaction termination.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0824|32|MSI_CTRL_UPPER_ADDR_OFF. Integrated MSI reception <br>module upper address register. Allows support for 64-bit <br>addressing.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0828|32|MSI_CTRL_INT_0_EN_OFF. Integrated MSI reception nod- <br>ule interrupt#i enable register. Bits 31:0 specify which inter- <br>rupts are enabled.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_082C|32|MSI_CTRL_INT_0_MASK_OFF. Integrated MSI reception <br>module interrupt#i mask register. Allows enabled interrupts <br>in MSI_CTRL_INT_0_EN_OFF to be masked.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0830|32|MSI_CTRL_INT_0_STATUS_OFF. Integrated MSI recep- <br>tion module interrupt#i status register. When an MSI is <br>detected for EP#i, one bit in this register is set.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0834|32|MSI_CTRL_INT_1_EN_OFF. Integrated MSI reception nod- <br>ule interrupt#i enable register. Bits 31:0 specify which inter- <br>rupts are enabled.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0838|32|MSI_CTRL_INT_1_MASK_OFF. Integrated MSI reception <br>module interrupt#i mask register. Allows enabled interrupts <br>in MSI_CTRL_INT_1_EN_OFF to be masked.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_083C|32|MSI_CTRL_INT_1_STATUS_OFF. Integrated MSI recep- <br>tion module interrupt#i status register. When an MSI is <br>detected for EP#i, one bit in this register is set.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0840|32|MSI_CTRL_INT_2_EN_OFF. Integrated MSI reception nod- <br>ule interrupt#i enable register. Bits 31:0 specify which inter- <br>rupts are enabled.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0844|32|MSI_CTRL_INT_2_MASK_OFF. Integrated MSI reception <br>module interrupt#i mask register. Allows enabled interrupts <br>in MSI_CTRL_INT_2_EN_OFF to be masked.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0848|32|MSI_CTRL_INT_2_STATUS_OFF. Integrated MSI recep- <br>tion module interrupt#i status register. When an MSI is <br>detected for EP#i, one bit in this register is set.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_084C|32|MSI_CTRL_INT_3_EN_OFF. Integrated MSI reception nod- <br>ule interrupt#i enable register. Bits 31:0 specify which inter- <br>rupts are enabled.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0850|32|MSI_CTRL_INT_3_MASK_OFF. Integrated MSI reception <br>module interrupt#i mask register. Allows enabled interrupts <br>in MSI_CTRL_INT_3_EN_OFF to be masked.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0854|32|MSI_CTRL_INT_3_STATUS_OFF. Integrated MSI recep- <br>tion module interrupt#i status register. When an MSI is <br>detected for EP#i, one bit in this register is set.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0858|32|MSI_CTRL_INT_4_EN_OFF. Integrated MSI reception nod- <br>ule interrupt#i enable register. Bits 31:0 specify which inter- <br>rupts are enabled.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_085C|32|MSI_CTRL_INT_4_MASK_OFF. Integrated MSI reception <br>module interrupt#i mask register. Allows enabled interrupts <br>in MSI_CTRL_INT_4_EN_OFF to be masked.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0860|32|MSI_CTRL_INT_4_STATUS_OFF. Integrated MSI recep- <br>tion module interrupt#i status register. When an MSI is <br>detected for EP#i, one bit in this register is set.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0864|32|MSI_CTRL_INT_5_EN_OFF. Integrated MSI reception nod- <br>ule interrupt#i enable register. Bits 31:0 specify which inter- <br>rupts are enabled.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0868|32|MSI_CTRL_INT_5_MASK_OFF. Integrated MSI reception <br>module interrupt#i mask register. Allows enabled interrupts <br>in MSI_CTRL_INT_5_EN_OFF to be masked.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_086C|32|MSI_CTRL_INT_5_STATUS_OFF. Integrated MSI recep- <br>tion module interrupt#i status register. When an MSI is <br>detected for EP#i, one bit in this register is set.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0870|32|MSI_CTRL_INT_6_EN_OFF. Integrated MSI reception nod- <br>ule interrupt#i enable register. Bits 31:0 specify which inter- <br>rupts are enabled.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0874|32|MSI_CTRL_INT_6_MASK_OFF. Integrated MSI reception <br>module interrupt#i mask register. Allows enabled interrupts <br>in MSI_CTRL_INT_6_EN_OFF to be masked.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0878|32|MSI_CTRL_INT_6_STATUS_OFF. Integrated MSI recep- <br>tion module interrupt#i status register. When an MSI is <br>detected for EP#i, one bit in this register is set.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_087C|32|MSI_CTRL_INT_7_EN_OFF. Integrated MSI reception nod- <br>ule interrupt#i enable register. Bits 31:0 specify which inter- <br>rupts are enabled.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0880|32|MSI_CTRL_INT_7_MASK_OFF. Integrated MSI reception <br>module interrupt#i mask register. Allows enabled interrupts <br>in MSI_CTRL_INT_7_EN_OFF to be masked.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0884|32|MSI_CTRL_INT_7_STATUS_OFF. Integrated MSI recep- <br>tion module interrupt#i status register. When an MSI is <br>detected for EP#i, one bit in this register is set.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0888|32|MSI_GPIO_IO_OFF. Integrated MSI reception module gen- <br>eral purpose I/O register. Bits 31:0 contain the top-level <br>GPIO _msi_ctrl_io[31:0]_.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_088C|32|CLOCK_GATING_CTRL_OFF. Bit 0 enables RADM clock <br>gating. Bit 1 enables AXI clock gating. All other bits <br>reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0890|32|GEN3_RELATED_OFF. Gen3 control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08A8|32|GEN3_EQ_CONTROL_OFF. Gen3 EQ control register. This <br>register controls equalization for Phase2 in an upstream port <br>(USP), or Phase3 in a downstream port (DSP).|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08AC|32|GEN3_EQ_FB_MODE_DIR_CHANGE_OFF. Gen3 EQ<br>direction change feedback mode control register.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08B4|32|ORDER_RULE_CTRL_OFF. Order rule control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08B8|32|PIPE_LOOPBACK_CONTROL_OFF. PIPE loopback control <br>register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08BC|32|MISC_CONTROL_1_OFF. DBI read-only write enable regis- <br>ter.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08C0|32|MULTI_LANE_CONTROL_OFF. UpConfigure Multi-lane <br>control register. Used when upsizing or downsizing the link <br>width through configuration state without bringing the link <br>down. For bits 5:0, each bit indicates a target width of x1 <br>through x32.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08C4|32|PHY_INTEROP_CTRL_OFF. PHY interoperability control <br>register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08C8|32|TRGT_CPL_LUT_DELETE_ENTRY_OFF.<br>TRGT_CPL_LUT Delete Entry Control register. Using this <br>register you can delete one entry in the target completion <br>LUT. Bits 30:0 indicate the lookup ID.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08CC|32|LINK_FLUSH_CONTROL_OFF. Link reset request flush <br>control register. Setting bit 0 enables automatic flushing of <br>pending requests before sending the reset request to the <br>application logic to reset the PCIe controller and the AXI <br>Bridge. All other bits reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08D0|32|AMBA_ERROR_RESPONSE_DEFAULT_OFF. AXI bridge<br>slave error response register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08D4|32|AMBA_LINK_TIMEOUT_OFF. Link down AXI bridge slave <br>time-out register. Bit 7:0 indicate the link time-out period in 4 <br>ms increments.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08D8|32|AMBA_ORDERING_CTRL_OFF. AMBA ordering control <br>register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08E0|32|COHERENCY_CONTROL_1_OFF. ACE cache coherency <br>control register 1. Bits 31:2 contain the boundary lower <br>address for memory type for bits [31:0] of dword-aligned <br>address. The two lower address LSBs are "00".|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08E4|32|COHERENCY_CONTROL_2_OFF. ACE cache coherency <br>control register 2. Bits 31:0 contain the boundary lower <br>address [63:32] of dword-aligned address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08E8|32|COHERENCY_CONTROL_3_OFF. ACE cache coherency <br>control register 3. Contains master read and write signal <br>behavior and value.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08EC|32|Reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08F0|32|AXI_MSTR_MSG_ADDR_LOW_OFF. Bits 31:12 contain the <br>lower 20 bits of the programmable AXI address where mes- <br>sages coming from wire are mapped to. Bits [11:0] of the <br>register are tied to zero for the address to be 4k-aligned.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08F4|32|AXI_MSTR_MSG_ADDR_HIGH_OFF. Bits 31:0 contain the <br>upper 32 bits of the programmable AXI address where mes- <br>sages coming from wire are mapped to.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**


















|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08F8|32|PCIE_VERSION_NUMBER_OFF. PCIe controller IIP <br>release version number. The version number is given in hex <br>format. Default is 0x3533_302A.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_08FC|32|PCIE_VERSION_TYPE_OFF. PCIe controller IIP release <br>version type. The type is given in hex format. Default is <br>0x6C70_3038.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0940|32|MSIX_ADDRESS_MATCH_LOW_OFF. MSI-X address<br>match low register. Bits 31:2 indicate the MSI-X address <br>match, low address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0944|32|MSIX_ADDRESS_MATCH_HIGH_OFF. MSI-X address<br>match high register. Bits 31:0 indicate the MSI-X address <br>match, high address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0948|32|MSIX_DOORBELL_OFF. MSI-X doorbell register. Bits 10:0 <br>contain the MSI-X doorbell vector that determines which <br>vector to generate the MSI-X transaction for.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_094C|32|MSIX_RAM_CTRL_OFF. MSI-X RAM power mode and <br>debug control register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_00950 - <br>0x7E_8000_0B2C|32|Reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0B30|32|PL_LTR_LATENCY_OFF. LTR latency register. Contains <br>snoop latency value, scale, and requirement for snoop and <br>no-snoop parameters.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0B40|32|AUX_CLK_FREQ_OFF. Auxiliary clock frequency control <br>register. Bits 9:0 contain the aux_clk frequency in MHz. This <br>value is used to provide a 1 us reference for counting time <br>during low-power states with aux_clk when the PHY has <br>removed the pipe_clk.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0B44|32|L1_SUBSTATES_OFF. L1 substrates timing register. Bits <br>8:0 indicate provide the power off, duration, and delay for the <br>L1 substrate.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0B48|32|POWERDOWN_CTRL_STATUS_OFF. Power-down control <br>and status register. Bits 11:8 and 7:4 provide a power-down <br>value driven to the PHY and MAC respectively. Setting bit 0 <br>forces the controller to power down.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0B80|32|GEN4_LANE_MARGINING_1_OFF. Gen4 lane margining 1 <br>register. Contains the margining number of timing and volt- <br>age steps, and the maximum timing and voltage offset.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0B84|32|GEN4_LANE_MARGINING_2_OFF. Gen4 lane margining 2 <br>register. Bits 13:8 and 5:0 provide margining sampling rate <br>for timing and voltage respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0B88 - <br>0x7E_8000_0B8C|32|Reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8000_0B90|32|PIPE_RELATED_OFF. PIPE related register. This register <br>controls the pipe's capability, control, and status parameters.|
|||||



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8010_0010|32|BAR0_MASK_REG. BAR0 mask register. This register is the <br>mask for BAR0_REG. If implemented, it exists as a shadow <br>register at the BAR0_REG address. Bits 31:1 are the mask <br>and bit 0 is the enable.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8010_0014|32|BAR1_MASK_REG. BAR1 mask register. This register is the <br>mask for BAR1_REG. If implemented, it exists as a shadow <br>register at the BAR1_REG address. Bits 31:1 are the mask <br>and bit 0 is the enable.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8010_0018|32|BAR2_MASK_REG. BAR2 mask register. This register is the <br>mask for BAR2_REG. If implemented, it exists as a shadow <br>register at the BAR2_REG address. Bits 31:1 are the mask <br>and bit 0 is the enable.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8010_001C|32|BAR3_MASK_REG. BAR3 mask register. This register is the <br>mask for BAR3_REG. If implemented, it exists as a shadow <br>register at the BAR3_REG address. Bits 31:1 are the mask <br>and bit 0 is the enable.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8010_0020|32|BAR4_MASK_REG. BAR4 mask register. This register is the <br>mask for BAR4_REG. If implemented, it exists as a shadow <br>register at the BAR4_REG address. Bits 31:1 are the mask <br>and bit 0 is the enable.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8010_0024|32|BAR5_MASK_REG. BAR5 mask register. This register is the <br>mask for BAR5_REG. If implemented, it exists as a shadow <br>register at the BAR5_REG address. Bits 31:1 are the mask <br>and bit 0 is the enable.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8010_0030|32|EXP_ROM_BAR_MASK_REG. Expansion ROM BAR mask <br>register. This register is the mask for <br>EXP_ROM_BASE_ADDR_REG register. If implemented, it <br>exists as a shadow register at <br>EXP_ROM_BAR_MASK_REG address. Bits 31:0 indicate <br>the ROM mask, bit 0 is the ROM mask enable.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8010_00B0|32|SHADOW_PCI_MSIX_CAP_ID_NEXT_CTRL_REG. MSI-X<br>capability ID, next pointer control register. Bits 26:16 indicate <br>the MSI-X table size in the shadow register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8010_00B4|32|SHADOW_MSIX_TABLE_OFFSET_REG. MSI-X table off-<br>set and BIR register. Bits 31:3 indicate the MSI-X table off- <br>set. Bits 2:0 are the MSI-X table BAR indicator.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8010_00B8|32|SHADOW_MSIX_PBA_OFFSET_REG. MSI-X PBA offset<br>and BIR register. Bits 31:3 indicate the MSI-X PBA offset. <br>Bits 2:0 are the MSI-X PBA BIR.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8010_020C|32|SHADOW_TPH_REQ_CAP_REG_REG. Shadow register <br>TPH requestor capability register.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **0** **Registers**|**Outbound** **0** **Registers**|**Outbound** **0** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0000|32|IATU_REGION_CTRL_1_OFF_OUTBOUND_0. iATU region<br>control 1 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0004|32|IATU_REGION_CTRL_2_OFF_OUTBOUND_0. iATU region<br>control 2 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0008|32|IATU_LWR_BASE_ADDR_OFF_OUTBOUND_0. iATU<br>lower base address register. Bits 31:12 form the starting <br>address of the region to be translated. Bits 11:0 are the off- <br>set.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_000C|32|IATU_UPPER_BASE_ADDR_OFF_OUTBOUND_0. iATU<br>upper base address register. Bits 31:0 form bits [63:32] of <br>the start (and end) address of the address region to be <br>translated.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0010|32|IATU_LIMIT_ADDR_OFF_OUTBOUND_0. iATU limit<br>address register. Bits 31:12 form the ending address of the <br>region to be translated. Bits 11:0 are the offset.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0014|32|IATU_LWR_TARGET_ADDR_OFF_OUTBOUND_0. iATU<br>lower target address register. Value stored in bits 31:0.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0018|32|IATU_UPPER_TARGET_ADDR_OFF_OUTBOUND_0.<br>iATU upper target address register. Bits 31:0 form bits <br>[63:32] of the start address (upper target part) of the new <br>address of the translated region.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0020|32|IATU_UPPR_LIMIT_ADDR_OFF_OUTBOUND_0. iATU<br>upper limit address register. Bits 31:8 indicate bits 31:8 of <br>the upper limit address. Bits 7:0 indicate the 8 least signifi- <br>cant bits of the limit address.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **0** **Registers**|**Inbound** **0** **Registers**|**Inbound** **0** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0100|32|IATU_REGION_CTRL_1_OFF_INBOUND_0. iATU region <br>control 1 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0104|32|IATU_REGION_CTRL_2_OFF_INBOUND_0. iATU region <br>control 2 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0108|32|IATU_LWR_BASE_ADDR_OFF_INBOUND_0. iATU lower<br>base address register. Bits 31:12 form bits [31:12] of the <br>start address of the inbound address region to be translated. <br>Bits 11:0 are the offset.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_010C|32|IATU_UPPER_BASE_ADDR_OFF_INBOUND_0. iATU<br>upper base address register. Bits 31:0 form bits [63:32] of <br>the start address of the inbound address region to be trans- <br>lated.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0110|32|IATU_LIMIT_ADDR_OFF_INBOUND_0. iATU limit inbound <br>address register. Bits 31:12 form bits [31:12] of the ending <br>address of the inbound address region to be translated. Bits <br>11:0 are the ending address offset.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0114|32|IATU_LWR_TARGET_ADDR_OFF_INBOUND_0. iATU<br>lower target address register. Bits 31:12 form bits [31:12] of <br>the lower target part of the inbound address region to be <br>translated. Bits 11:0 are the lower target address offset.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8030_0120|32|IATU_UPPR_LIMIT_ADDR_OFF_INBOUND_0. iATU upper<br>limit address register. Bits 31:8 form bits [31:8] of the upper <br>limit part of the region "end address" to be translated.. Bits <br>7:0 are the MSB bits.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **1** **Registers**|**Outbound** **1** **Registers**|**Outbound** **1** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 1 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0200. For <br>example, the CTRL 1 register is 0x7E_8030_0200, the CTRL2 register is at 0x7E_8030_0204, <br>etc.|The addressing and register organization for the eight outbound 1 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0200. For <br>example, the CTRL 1 register is 0x7E_8030_0200, the CTRL2 register is at 0x7E_8030_0204, <br>etc.|The addressing and register organization for the eight outbound 1 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0200. For <br>example, the CTRL 1 register is 0x7E_8030_0200, the CTRL2 register is at 0x7E_8030_0204, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **1** **Registers**|**Inbound** **1** **Registers**|**Inbound** **1** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 1 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0300. For <br>example, the CTRL 1 register is 0x7E_8030_0300, the CTRL2 register is at 0x7E_8030_0304, <br>etc.|The addressing and register organization for the eight inbound 1 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0300. For <br>example, the CTRL 1 register is 0x7E_8030_0300, the CTRL2 register is at 0x7E_8030_0304, <br>etc.|The addressing and register organization for the eight inbound 1 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0300. For <br>example, the CTRL 1 register is 0x7E_8030_0300, the CTRL2 register is at 0x7E_8030_0304, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **2** **Registers**|**Outbound** **2** **Registers**|**Outbound** **2** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 2 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0400. For <br>example, the CTRL 1 register is 0x7E_8030_0400, the CTRL2 register is at 0x7E_8030_0404, <br>etc.|The addressing and register organization for the eight outbound 2 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0400. For <br>example, the CTRL 1 register is 0x7E_8030_0400, the CTRL2 register is at 0x7E_8030_0404, <br>etc.|The addressing and register organization for the eight outbound 2 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0400. For <br>example, the CTRL 1 register is 0x7E_8030_0400, the CTRL2 register is at 0x7E_8030_0404, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **2** **Registers**|**Inbound** **2** **Registers**|**Inbound** **2** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 2 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0500. For <br>example, the CTRL 1 register is 0x7E_8030_0500, the CTRL2 register is at 0x7E_8030_0504, <br>etc.|The addressing and register organization for the eight inbound 2 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0500. For <br>example, the CTRL 1 register is 0x7E_8030_0500, the CTRL2 register is at 0x7E_8030_0504, <br>etc.|The addressing and register organization for the eight inbound 2 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0500. For <br>example, the CTRL 1 register is 0x7E_8030_0500, the CTRL2 register is at 0x7E_8030_0504, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **3** **Registers**|**Outbound** **3** **Registers**|**Outbound** **3** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 3 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0600. For <br>example, the CTRL 1 register is 0x7E_8030_0600, the CTRL2 register is at 0x7E_8030_0604, <br>etc.|The addressing and register organization for the eight outbound 3 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0600. For <br>example, the CTRL 1 register is 0x7E_8030_0600, the CTRL2 register is at 0x7E_8030_0604, <br>etc.|The addressing and register organization for the eight outbound 3 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0600. For <br>example, the CTRL 1 register is 0x7E_8030_0600, the CTRL2 register is at 0x7E_8030_0604, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **3** **Registers**|**Inbound** **3** **Registers**|**Inbound** **3** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 3 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0700. For <br>example, the CTRL 1 register is 0x7E_8030_0700, the CTRL2 register is at 0x7E_8030_0704, <br>etc.|The addressing and register organization for the eight inbound 3 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0700. For <br>example, the CTRL 1 register is 0x7E_8030_0700, the CTRL2 register is at 0x7E_8030_0704, <br>etc.|The addressing and register organization for the eight inbound 3 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0700. For <br>example, the CTRL 1 register is 0x7E_8030_0700, the CTRL2 register is at 0x7E_8030_0704, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **4** **Registers**|**Outbound** **4** **Registers**|**Outbound** **4** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 4 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0800. For <br>example, the CTRL 1 register is 0x7E_8030_0800, the CTRL2 register is at 0x7E_8030_0804, <br>etc.|The addressing and register organization for the eight outbound 4 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0800. For <br>example, the CTRL 1 register is 0x7E_8030_0800, the CTRL2 register is at 0x7E_8030_0804, <br>etc.|The addressing and register organization for the eight outbound 4 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0800. For <br>example, the CTRL 1 register is 0x7E_8030_0800, the CTRL2 register is at 0x7E_8030_0804, <br>etc.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **4** **Registers**|**Inbound** **4** **Registers**|**Inbound** **4** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 4 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0900. For <br>example, the CTRL 1 register is 0x7E_8030_0900, the CTRL2 register is at 0x7E_8030_0904, <br>etc.|The addressing and register organization for the eight inbound 4 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0900. For <br>example, the CTRL 1 register is 0x7E_8030_0900, the CTRL2 register is at 0x7E_8030_0904, <br>etc.|The addressing and register organization for the eight inbound 4 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0900. For <br>example, the CTRL 1 register is 0x7E_8030_0900, the CTRL2 register is at 0x7E_8030_0904, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **5** **Registers**|**Outbound** **5** **Registers**|**Outbound** **5** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 5 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0A00. For <br>example, the CTRL 1 register is 0x7E_8030_0A00, the CTRL2 register is at <br>0x7E_8030_0A04, etc.|The addressing and register organization for the eight outbound 5 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0A00. For <br>example, the CTRL 1 register is 0x7E_8030_0A00, the CTRL2 register is at <br>0x7E_8030_0A04, etc.|The addressing and register organization for the eight outbound 5 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0A00. For <br>example, the CTRL 1 register is 0x7E_8030_0A00, the CTRL2 register is at <br>0x7E_8030_0A04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **5** **Registers**|**Inbound** **5** **Registers**|**Inbound** **5** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 5 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0B00. For <br>example, the CTRL 1 register is 0x7E_8030_0B00, the CTRL2 register is at <br>0x7E_8030_0B04, etc.|The addressing and register organization for the eight inbound 5 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0B00. For <br>example, the CTRL 1 register is 0x7E_8030_0B00, the CTRL2 register is at <br>0x7E_8030_0B04, etc.|The addressing and register organization for the eight inbound 5 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0B00. For <br>example, the CTRL 1 register is 0x7E_8030_0B00, the CTRL2 register is at <br>0x7E_8030_0B04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **6** **Registers**|**Outbound** **6** **Registers**|**Outbound** **6** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 6 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0C00. For <br>example, the CTRL 1 register is 0x7E_8030_0C00, the CTRL2 register is at <br>0x7E_8030_0C04, etc.|The addressing and register organization for the eight outbound 6 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0C00. For <br>example, the CTRL 1 register is 0x7E_8030_0C00, the CTRL2 register is at <br>0x7E_8030_0C04, etc.|The addressing and register organization for the eight outbound 6 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0C00. For <br>example, the CTRL 1 register is 0x7E_8030_0C00, the CTRL2 register is at <br>0x7E_8030_0C04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **6** **Registers**|**Inbound** **6** **Registers**|**Inbound** **6** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 6 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0D00. For <br>example, the CTRL 1 register is 0x7E_8030_0D00, the CTRL2 register is at <br>0x7E_8030_0D04, etc.|The addressing and register organization for the eight inbound 6 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0D00. For <br>example, the CTRL 1 register is 0x7E_8030_0D00, the CTRL2 register is at <br>0x7E_8030_0D04, etc.|The addressing and register organization for the eight inbound 6 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0D00. For <br>example, the CTRL 1 register is 0x7E_8030_0D00, the CTRL2 register is at <br>0x7E_8030_0D04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **7** **Registers**|**Outbound** **7** **Registers**|**Outbound** **7** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 7 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0E00. For <br>example, the CTRL 1 register is 0x7E_8030_0E00, the CTRL2 register is at <br>0x7E_8030_0E04, etc.|The addressing and register organization for the eight outbound 7 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0E00. For <br>example, the CTRL 1 register is 0x7E_8030_0E00, the CTRL2 register is at <br>0x7E_8030_0E04, etc.|The addressing and register organization for the eight outbound 7 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_0E00. For <br>example, the CTRL 1 register is 0x7E_8030_0E00, the CTRL2 register is at <br>0x7E_8030_0E04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **7** **Registers**|**Inbound** **7** **Registers**|**Inbound** **7** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 7 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0F00. For <br>example, the CTRL 1 register is 0x7E_8030_0F00, the CTRL2 register is at <br>0x7E_8030_0F04, etc.|The addressing and register organization for the eight inbound 7 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0F00. For <br>example, the CTRL 1 register is 0x7E_8030_0F00, the CTRL2 register is at <br>0x7E_8030_0F04, etc.|The addressing and register organization for the eight inbound 7 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_0F00. For <br>example, the CTRL 1 register is 0x7E_8030_0F00, the CTRL2 register is at <br>0x7E_8030_0F04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **8** **Registers**|**Outbound** **8** **Registers**|**Outbound** **8** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 8 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1000. For <br>example, the CTRL 1 register is 0x7E_8030_1000, the CTRL2 register is at 0x7E_8030_1004, <br>etc.|The addressing and register organization for the eight outbound 8 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1000. For <br>example, the CTRL 1 register is 0x7E_8030_1000, the CTRL2 register is at 0x7E_8030_1004, <br>etc.|The addressing and register organization for the eight outbound 8 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1000. For <br>example, the CTRL 1 register is 0x7E_8030_1000, the CTRL2 register is at 0x7E_8030_1004, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **8** **Registers**|**Inbound** **8** **Registers**|**Inbound** **8** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 8 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1100. For <br>example, the CTRL 1 register is 0x7E_8030_1100, the CTRL2 register is at 0x7E_8030_1104, <br>etc.|The addressing and register organization for the eight inbound 8 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1100. For <br>example, the CTRL 1 register is 0x7E_8030_1100, the CTRL2 register is at 0x7E_8030_1104, <br>etc.|The addressing and register organization for the eight inbound 8 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1100. For <br>example, the CTRL 1 register is 0x7E_8030_1100, the CTRL2 register is at 0x7E_8030_1104, <br>etc.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **9** **Registers**|**Outbound** **9** **Registers**|**Outbound** **9** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 9 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1200. For <br>example, the CTRL 1 register is 0x7E_8030_1200, the CTRL2 register is at 0x7E_8030_1204, <br>etc.|The addressing and register organization for the eight outbound 9 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1200. For <br>example, the CTRL 1 register is 0x7E_8030_1200, the CTRL2 register is at 0x7E_8030_1204, <br>etc.|The addressing and register organization for the eight outbound 9 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1200. For <br>example, the CTRL 1 register is 0x7E_8030_1200, the CTRL2 register is at 0x7E_8030_1204, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **9** **Registers**|**Inbound** **9** **Registers**|**Inbound** **9** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 9 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1300. For <br>example, the CTRL 1 register is 0x7E_8030_1300, the CTRL2 register is at 0x7E_8030_1304, <br>etc.|The addressing and register organization for the eight inbound 9 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1300. For <br>example, the CTRL 1 register is 0x7E_8030_1300, the CTRL2 register is at 0x7E_8030_1304, <br>etc.|The addressing and register organization for the eight inbound 9 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1300. For <br>example, the CTRL 1 register is 0x7E_8030_1300, the CTRL2 register is at 0x7E_8030_1304, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **10** **Registers**|**Outbound** **10** **Registers**|**Outbound** **10** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 10 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1400. For <br>example, the CTRL 1 register is 0x7E_8030_1400, the CTRL2 register is at 0x7E_8030_1404, <br>etc.|The addressing and register organization for the eight outbound 10 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1400. For <br>example, the CTRL 1 register is 0x7E_8030_1400, the CTRL2 register is at 0x7E_8030_1404, <br>etc.|The addressing and register organization for the eight outbound 10 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1400. For <br>example, the CTRL 1 register is 0x7E_8030_1400, the CTRL2 register is at 0x7E_8030_1404, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **10** **Registers**|**Inbound** **10** **Registers**|**Inbound** **10** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 10 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1500. For <br>example, the CTRL 1 register is 0x7E_8030_1500, the CTRL2 register is at 0x7E_8030_1504, <br>etc.|The addressing and register organization for the eight inbound 10 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1500. For <br>example, the CTRL 1 register is 0x7E_8030_1500, the CTRL2 register is at 0x7E_8030_1504, <br>etc.|The addressing and register organization for the eight inbound 10 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1500. For <br>example, the CTRL 1 register is 0x7E_8030_1500, the CTRL2 register is at 0x7E_8030_1504, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **11** **Registers**|**Outbound** **11** **Registers**|**Outbound** **11** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 11 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1600. For <br>example, the CTRL 1 register is 0x7E_8030_1600, the CTRL2 register is at 0x7E_8030_1604, <br>etc.|The addressing and register organization for the eight outbound 11 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1600. For <br>example, the CTRL 1 register is 0x7E_8030_1600, the CTRL2 register is at 0x7E_8030_1604, <br>etc.|The addressing and register organization for the eight outbound 11 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1600. For <br>example, the CTRL 1 register is 0x7E_8030_1600, the CTRL2 register is at 0x7E_8030_1604, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **11** **Registers**|**Inbound** **11** **Registers**|**Inbound** **11** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 11 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1700. For <br>example, the CTRL 1 register is 0x7E_8030_1700, the CTRL2 register is at 0x7E_8030_1704, <br>etc.|The addressing and register organization for the eight inbound 11 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1700. For <br>example, the CTRL 1 register is 0x7E_8030_1700, the CTRL2 register is at 0x7E_8030_1704, <br>etc.|The addressing and register organization for the eight inbound 11 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1700. For <br>example, the CTRL 1 register is 0x7E_8030_1700, the CTRL2 register is at 0x7E_8030_1704, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **12** **Registers**|**Outbound** **12** **Registers**|**Outbound** **12** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 12 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1800. For <br>example, the CTRL 1 register is 0x7E_8030_1800, the CTRL2 register is at 0x7E_8030_1804, <br>etc.|The addressing and register organization for the eight outbound 12 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1800. For <br>example, the CTRL 1 register is 0x7E_8030_1800, the CTRL2 register is at 0x7E_8030_1804, <br>etc.|The addressing and register organization for the eight outbound 12 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1800. For <br>example, the CTRL 1 register is 0x7E_8030_1800, the CTRL2 register is at 0x7E_8030_1804, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **12** **Registers**|**Inbound** **12** **Registers**|**Inbound** **12** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 12 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1900. For <br>example, the CTRL 1 register is 0x7E_8030_1900, the CTRL2 register is at 0x7E_8030_1904, <br>etc.|The addressing and register organization for the eight inbound 12 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1900. For <br>example, the CTRL 1 register is 0x7E_8030_1900, the CTRL2 register is at 0x7E_8030_1904, <br>etc.|The addressing and register organization for the eight inbound 12 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1900. For <br>example, the CTRL 1 register is 0x7E_8030_1900, the CTRL2 register is at 0x7E_8030_1904, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **13** **Registers**|**Outbound** **13** **Registers**|**Outbound** **13** **Registers**|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 13 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1A00. For <br>example, the CTRL 1 register is 0x7E_8030_1A00, the CTRL2 register is at <br>0x7E_8030_1A04, etc.|The addressing and register organization for the eight outbound 13 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1A00. For <br>example, the CTRL 1 register is 0x7E_8030_1A00, the CTRL2 register is at <br>0x7E_8030_1A04, etc.|The addressing and register organization for the eight outbound 13 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1A00. For <br>example, the CTRL 1 register is 0x7E_8030_1A00, the CTRL2 register is at <br>0x7E_8030_1A04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **13** **Registers**|**Inbound** **13** **Registers**|**Inbound** **13** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 13 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1B00. For <br>example, the CTRL 1 register is 0x7E_8030_1B00, the CTRL2 register is at <br>0x7E_8030_1B04, etc.|The addressing and register organization for the eight inbound 13 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1B00. For <br>example, the CTRL 1 register is 0x7E_8030_1B00, the CTRL2 register is at <br>0x7E_8030_1B04, etc.|The addressing and register organization for the eight inbound 13 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1B00. For <br>example, the CTRL 1 register is 0x7E_8030_1B00, the CTRL2 register is at <br>0x7E_8030_1B04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **14** **Registers**|**Outbound** **14** **Registers**|**Outbound** **14** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 14 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1C00. For <br>example, the CTRL 1 register is 0x7E_8030_1C00, the CTRL2 register is at <br>0x7E_8030_1C04, etc.|The addressing and register organization for the eight outbound 14 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1C00. For <br>example, the CTRL 1 register is 0x7E_8030_1C00, the CTRL2 register is at <br>0x7E_8030_1C04, etc.|The addressing and register organization for the eight outbound 14 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1C00. For <br>example, the CTRL 1 register is 0x7E_8030_1C00, the CTRL2 register is at <br>0x7E_8030_1C04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **14** **Registers**|**Inbound** **14** **Registers**|**Inbound** **14** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 14 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1D00. For <br>example, the CTRL 1 register is 0x7E_8030_1D00, the CTRL2 register is at <br>0x7E_8030_1D04, etc.|The addressing and register organization for the eight inbound 14 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1D00. For <br>example, the CTRL 1 register is 0x7E_8030_1D00, the CTRL2 register is at <br>0x7E_8030_1D04, etc.|The addressing and register organization for the eight inbound 14 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1D00. For <br>example, the CTRL 1 register is 0x7E_8030_1D00, the CTRL2 register is at <br>0x7E_8030_1D04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Outbound** **15** **Registers**|**Outbound** **15** **Registers**|**Outbound** **15** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight outbound 15 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1E00. For <br>example, the CTRL 1 register is 0x7E_8030_1E00, the CTRL2 register is at <br>0x7E_8030_1E04, etc.|The addressing and register organization for the eight outbound 15 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1E00. For <br>example, the CTRL 1 register is 0x7E_8030_1E00, the CTRL2 register is at <br>0x7E_8030_1E04, etc.|The addressing and register organization for the eight outbound 15 registers is identical to the <br>outbound 0 register set listed above, except that the starting address is 0x7E_8030_1E00. For <br>example, the CTRL 1 register is 0x7E_8030_1E00, the CTRL2 register is at <br>0x7E_8030_1E04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **15** **Registers**|**Inbound** **15** **Registers**|**Inbound** **15** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 15 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1F00. For <br>example, the CTRL 1 register is 0x7E_8030_1F00, the CTRL2 register is at <br>0x7E_8030_1F04, etc.|The addressing and register organization for the eight inbound 15 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1F00. For <br>example, the CTRL 1 register is 0x7E_8030_1F00, the CTRL2 register is at <br>0x7E_8030_1F04, etc.|The addressing and register organization for the eight inbound 15 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_1F00. For <br>example, the CTRL 1 register is 0x7E_8030_1F00, the CTRL2 register is at <br>0x7E_8030_1F04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|_Regions_ _16_ _-_ _31_ _contain_ _inbound_ _registers_ _only_ _as_ _shown_ _below._|_Regions_ _16_ _-_ _31_ _contain_ _inbound_ _registers_ _only_ _as_ _shown_ _below._|_Regions_ _16_ _-_ _31_ _contain_ _inbound_ _registers_ _only_ _as_ _shown_ _below._|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **16** **Registers**|**Inbound** **16** **Registers**|**Inbound** **16** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 16 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2100. For <br>example, the CTRL 1 register is 0x7E_8030_2100, the CTRL2 register is at 0x7E_8030_2104, <br>etc.|The addressing and register organization for the eight inbound 16 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2100. For <br>example, the CTRL 1 register is 0x7E_8030_2100, the CTRL2 register is at 0x7E_8030_2104, <br>etc.|The addressing and register organization for the eight inbound 16 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2100. For <br>example, the CTRL 1 register is 0x7E_8030_2100, the CTRL2 register is at 0x7E_8030_2104, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **17** **Registers**|**Inbound** **17** **Registers**|**Inbound** **17** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 17 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2300. For <br>example, the CTRL 1 register is 0x7E_8030_2300, the CTRL2 register is at 0x7E_8030_2304, <br>etc.|The addressing and register organization for the eight inbound 17 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2300. For <br>example, the CTRL 1 register is 0x7E_8030_2300, the CTRL2 register is at 0x7E_8030_2304, <br>etc.|The addressing and register organization for the eight inbound 17 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2300. For <br>example, the CTRL 1 register is 0x7E_8030_2300, the CTRL2 register is at 0x7E_8030_2304, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **18** **Registers**|**Inbound** **18** **Registers**|**Inbound** **18** **Registers**|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 18 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2500. For <br>example, the CTRL 1 register is 0x7E_8030_2500, the CTRL2 register is at 0x7E_8030_2504, <br>etc.|The addressing and register organization for the eight inbound 18 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2500. For <br>example, the CTRL 1 register is 0x7E_8030_2500, the CTRL2 register is at 0x7E_8030_2504, <br>etc.|The addressing and register organization for the eight inbound 18 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2500. For <br>example, the CTRL 1 register is 0x7E_8030_2500, the CTRL2 register is at 0x7E_8030_2504, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **19** **Registers**|**Inbound** **19** **Registers**|**Inbound** **19** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 19 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2700. For <br>example, the CTRL 1 register is 0x7E_8030_2700, the CTRL2 register is at 0x7E_8030_2704, <br>etc.|The addressing and register organization for the eight inbound 19 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2700. For <br>example, the CTRL 1 register is 0x7E_8030_2700, the CTRL2 register is at 0x7E_8030_2704, <br>etc.|The addressing and register organization for the eight inbound 19 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2700. For <br>example, the CTRL 1 register is 0x7E_8030_2700, the CTRL2 register is at 0x7E_8030_2704, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **20** **Registers**|**Inbound** **20** **Registers**|**Inbound** **20** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 20 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2900. For <br>example, the CTRL 1 register is 0x7E_8030_2900, the CTRL2 register is at 0x7E_8030_2904, <br>etc.|The addressing and register organization for the eight inbound 20 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2900. For <br>example, the CTRL 1 register is 0x7E_8030_2900, the CTRL2 register is at 0x7E_8030_2904, <br>etc.|The addressing and register organization for the eight inbound 20 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2900. For <br>example, the CTRL 1 register is 0x7E_8030_2900, the CTRL2 register is at 0x7E_8030_2904, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **21** **Registers**|**Inbound** **21** **Registers**|**Inbound** **21** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 21 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2B00. For <br>example, the CTRL 1 register is 0x7E_8030_2B00, the CTRL2 register is at <br>0x7E_8030_2B04, etc.|The addressing and register organization for the eight inbound 21 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2B00. For <br>example, the CTRL 1 register is 0x7E_8030_2B00, the CTRL2 register is at <br>0x7E_8030_2B04, etc.|The addressing and register organization for the eight inbound 21 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2B00. For <br>example, the CTRL 1 register is 0x7E_8030_2B00, the CTRL2 register is at <br>0x7E_8030_2B04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **22** **Registers**|**Inbound** **22** **Registers**|**Inbound** **22** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 22 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2D00. For <br>example, the CTRL 1 register is 0x7E_8030_2D00, the CTRL2 register is at <br>0x7E_8030_2D04, etc.|The addressing and register organization for the eight inbound 22 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2D00. For <br>example, the CTRL 1 register is 0x7E_8030_2D00, the CTRL2 register is at <br>0x7E_8030_2D04, etc.|The addressing and register organization for the eight inbound 22 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2D00. For <br>example, the CTRL 1 register is 0x7E_8030_2D00, the CTRL2 register is at <br>0x7E_8030_2D04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **23** **Registers**|**Inbound** **23** **Registers**|**Inbound** **23** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 23 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2F00. For <br>example, the CTRL 1 register is 0x7E_8030_2F00, the CTRL2 register is at <br>0x7E_8030_2F04, etc.|The addressing and register organization for the eight inbound 23 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2F00. For <br>example, the CTRL 1 register is 0x7E_8030_2F00, the CTRL2 register is at <br>0x7E_8030_2F04, etc.|The addressing and register organization for the eight inbound 23 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_2F00. For <br>example, the CTRL 1 register is 0x7E_8030_2F00, the CTRL2 register is at <br>0x7E_8030_2F04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **24** **Registers**|**Inbound** **24** **Registers**|**Inbound** **24** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 24 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3100. For <br>example, the CTRL 1 register is 0x7E_8030_3100, the CTRL2 register is at 0x7E_8030_3104, <br>etc.|The addressing and register organization for the eight inbound 24 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3100. For <br>example, the CTRL 1 register is 0x7E_8030_3100, the CTRL2 register is at 0x7E_8030_3104, <br>etc.|The addressing and register organization for the eight inbound 24 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3100. For <br>example, the CTRL 1 register is 0x7E_8030_3100, the CTRL2 register is at 0x7E_8030_3104, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **25** **Registers**|**Inbound** **25** **Registers**|**Inbound** **25** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 25 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3300. For <br>example, the CTRL 1 register is 0x7E_8030_3300, the CTRL2 register is at 0x7E_8030_3304, <br>etc.|The addressing and register organization for the eight inbound 25 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3300. For <br>example, the CTRL 1 register is 0x7E_8030_3300, the CTRL2 register is at 0x7E_8030_3304, <br>etc.|The addressing and register organization for the eight inbound 25 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3300. For <br>example, the CTRL 1 register is 0x7E_8030_3300, the CTRL2 register is at 0x7E_8030_3304, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **26** **Registers**|**Inbound** **26** **Registers**|**Inbound** **26** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 26 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3500. For <br>example, the CTRL 1 register is 0x7E_8030_3500, the CTRL2 register is at 0x7E_8030_3504, <br>etc.|The addressing and register organization for the eight inbound 26 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3500. For <br>example, the CTRL 1 register is 0x7E_8030_3500, the CTRL2 register is at 0x7E_8030_3504, <br>etc.|The addressing and register organization for the eight inbound 26 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3500. For <br>example, the CTRL 1 register is 0x7E_8030_3500, the CTRL2 register is at 0x7E_8030_3504, <br>etc.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **27** **Registers**|**Inbound** **27** **Registers**|**Inbound** **27** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 27 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3700. For <br>example, the CTRL 1 register is 0x7E_8030_3700, the CTRL2 register is at 0x7E_8030_3704, <br>etc.|The addressing and register organization for the eight inbound 27 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3700. For <br>example, the CTRL 1 register is 0x7E_8030_3700, the CTRL2 register is at 0x7E_8030_3704, <br>etc.|The addressing and register organization for the eight inbound 27 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3700. For <br>example, the CTRL 1 register is 0x7E_8030_3700, the CTRL2 register is at 0x7E_8030_3704, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **28** **Registers**|**Inbound** **28** **Registers**|**Inbound** **28** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 28 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3900. For <br>example, the CTRL 1 register is 0x7E_8030_3900, the CTRL2 register is at 0x7E_8030_3904, <br>etc.|The addressing and register organization for the eight inbound 28 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3900. For <br>example, the CTRL 1 register is 0x7E_8030_3900, the CTRL2 register is at 0x7E_8030_3904, <br>etc.|The addressing and register organization for the eight inbound 28 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3900. For <br>example, the CTRL 1 register is 0x7E_8030_3900, the CTRL2 register is at 0x7E_8030_3904, <br>etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **29** **Registers**|**Inbound** **29** **Registers**|**Inbound** **29** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 29 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3B00. For <br>example, the CTRL 1 register is 0x7E_8030_3B00, the CTRL2 register is at <br>0x7E_8030_3B04, etc.|The addressing and register organization for the eight inbound 29 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3B00. For <br>example, the CTRL 1 register is 0x7E_8030_3B00, the CTRL2 register is at <br>0x7E_8030_3B04, etc.|The addressing and register organization for the eight inbound 29 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3B00. For <br>example, the CTRL 1 register is 0x7E_8030_3B00, the CTRL2 register is at <br>0x7E_8030_3B04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **30** **Registers**|**Inbound** **30** **Registers**|**Inbound** **30** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 30 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3D00. For <br>example, the CTRL 1 register is 0x7E_8030_3D00, the CTRL2 register is at <br>0x7E_8030_3D04, etc.|The addressing and register organization for the eight inbound 30 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3D00. For <br>example, the CTRL 1 register is 0x7E_8030_3D00, the CTRL2 register is at <br>0x7E_8030_3D04, etc.|The addressing and register organization for the eight inbound 30 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3D00. For <br>example, the CTRL 1 register is 0x7E_8030_3D00, the CTRL2 register is at <br>0x7E_8030_3D04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Inbound** **31** **Registers**|**Inbound** **31** **Registers**|**Inbound** **31** **Registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|The addressing and register organization for the eight inbound 31 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3E00. For <br>example, the CTRL 1 register is 0x7E_8030_3E00, the CTRL2 register is at <br>0x7E_8030_3E04, etc.|The addressing and register organization for the eight inbound 31 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3E00. For <br>example, the CTRL 1 register is 0x7E_8030_3E00, the CTRL2 register is at <br>0x7E_8030_3E04, etc.|The addressing and register organization for the eight inbound 31 registers is identical to the <br>inbound 0 register set listed above, except that the starting address is 0x7E_8030_3E00. For <br>example, the CTRL 1 register is 0x7E_8030_3E00, the CTRL2 register is at <br>0x7E_8030_3E04, etc.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0000|32|DMA_CTRL_DATA_ARB_PRIOR_OFF. DMA arbitration <br>scheme for TRGT1 Interface. This register is used to control <br>traffic priorities among various sources that are delivered to <br>your application through TRGT1, where 0x0 represents the <br>highest priority.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0008|32|DMA_CTRL_OFF. DMA number of channels register. Bits <br>3:0 and 19:16 contain the number of write and read chan- <br>nels, respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_000C|32|DMA_WRITE_ENGINE_EN_OFF. DMA write engine enable <br>register. Bit 0 is DMA write engine enable, bits 16 - 23 are <br>the handshakes for DMA write channels 0 - 7, respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0010|32|DMA_WRITE_DOORBELL_OFF. DMA write doorbell regis- <br>ter. Bits 2:0 contain the write doorbell number, where 0x0 = <br>channel 0, and 0x7 = channel 7.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0018|32|DMA_WRITE_CHANNEL_ARB_WEIGHT_LOW_OFF. DMA<br>write engine channel arbitration weight low register. Bits 19:0 <br>are divided into four 5-bit fields that contain the weight for <br>channels 3:0 respectively.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_001C|32|DMA_WRITE_CHANNEL_ARB_WEIGHT_HIGH_OFF.<br>DMA write engine channel arbitration weight high register. <br>Bits 19:0 are divided into four 5-bit fields that contain the <br>weight for channels 7:4 respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_002C|32|DMA_READ_ENGINE_EN_OFF. DMA read engine enable <br>register. DMA read engine enable register. Bit 0 is DMA read <br>engine enable, bits 16 - 23 are the handshakes for DMA <br>read channels 0 - 7, respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0030|32|DMA_READ_DOORBELL_OFF. DMA read doorbell register. <br>Bits 2:0 contain the read doorbell number, where 0x0 = <br>channel 0, and 0x7 = channel 7.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0038|32|DMA_READ_CHANNEL_ARB_WEIGHT_LOW_OFF. DMA<br>read engine channel arbitration weight low register. Bits 19:0 <br>are divided into four 5-bit fields that contain the weight for <br>channels 3:0 respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_003C|32|DMA_READ_CHANNEL_ARB_WEIGHT_HIGH_OFF. DMA<br>read engine channel arbitration weight high register. Bits <br>19:0 are divided into four 5-bit fields that contain the weight <br>for channels 7:4 respectively.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_004C|32|DMA_WRITE_INT_STATUS_OFF. DMA write interrupt sta- <br>tus register. Bits 7:0 provide write done interrupt status. Bits <br>23:16 provide write abort interrupt status.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0054|32|DMA_WRITE_INT_MASK_OFF. DMA write interrupt mask <br>register. Bits 3:0 contain the write done interrupt mask. Bits <br>18:16 contain the write abort interrupt mask.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0058|32|DMA_WRITE_INT_CLEAR_OFF. DMA write interrupt clear <br>register. Bits 3:0 contain the write done interrupt clear. Bits <br>18:16 contain the write abort interrupt clear.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_005C|32|DMA_WRITE_ERR_STATUS_OFF. DMA write error status <br>register. Bits 7:0 contain the application read error detect. <br>Bits 23:16 contain the linked list element fetch error <br>detected.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0060|32|DMA_WRITE_DONE_IMWR_LOW_OFF. DMA write done <br>iMWr address low register. The DMA uses this field to gener- <br>ate bits [31:0] of the address field for the Done IMWr TLP|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0064|32|DMA_WRITE_DONE_IMWR_HIGH_OFF. DMA write done <br>iMWr interrupt address high register. The DMA uses this <br>field to generate bits [63:32] of the address field for the Done <br>IMWr TLP.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0068|32|DMA_WRITE_ABORT_IMWR_LOW_OFF. DMA write abort <br>iMWr address low register. The DMA uses this field to gener- <br>ate bits [31:0] of the address field for the Abort IMWr TLP it <br>generates.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_006C|32|DMA_WRITE_ABORT_IMWR_HIGH_OFF. DMA write abort <br>iMWr address high register. The DMA uses this field to gen- <br>erate bits [63:32] of the address field for the Abort IMWr TLP.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0070|32|DMA_WRITE_CH01_IMWR_DATA_OFF. DMA write chan- <br>nel 1 and 0 iMWr data register. Bits 15:0 contain write chan- <br>nel 0 data. Bits 31:16 contain write channel 1 data.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0074|32|DMA_WRITE_CH23_IMWR_DATA_OFF. DMA write chan- <br>nel 3 and 2 iMWr data register. Bits 15:0 contain write chan- <br>nel 2 data. Bits 31:16 contain write channel 3 data.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0078|32|DMA_WRITE_CH45_IMWR_DATA_OFF. DMA write chan- <br>nel 5 and 4 iMWr data register. Bits 15:0 contain write chan- <br>nel 4 data. Bits 31:16 contain write channel 5 data.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_007C|32|DMA_WRITE_CH67_IMWR_DATA_OFF. DMA write chan- <br>nel 7 and 6 iMWr data register. Bits 15:0 contain write chan- <br>nel 6 data. Bits 31:16 contain write channel 7 data.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0090|32|DMA_WRITE_LINKED_LIST_ERR_EN_OFF. DMA write<br>linked list error enable register. Bits 3:0 contain the write <br>channel LL remote abort interrupt enable, and bits 19:16 <br>contain the write channel LL local abort interrupt enable.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00A0|32|DMA_READ_INT_STATUS_OFF. DMA read interrupt status <br>register. Bits 7:0 contain read done interrupt status. Bits <br>23:16 contain read abort interrupt status. Other bits <br>reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00A8|32|DMA_READ_INT_MASK_OFF. DMA read interrupt mask <br>register. Bits 3:0 contain the read done interrupt mask, and <br>bits 19:16 contain the read abort interrupt mask. Other bits <br>reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00AC|32|DMA_READ_INT_CLEAR_OFF. DMA read interrupt clear <br>register. Bits 7:0 contain read done interrupt clear. Bits 23:16 <br>contain read abort interrupt clear. Other bits reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00B4|32|DMA_READ_ERR_STATUS_LOW_OFF. DMA read error <br>status low register. Bits 7:0 contain the application write error <br>detected. Bits 23:16 contain the linked list element fetch <br>error detected. Other bits reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00B8|32|DMA_READ_ERR_STATUS_LOW_OFF. DMA read error <br>status low register. Bits 7:0 contain the unsupported <br>requests per channel. Bits 23:16 contain the completion <br>time-out per channel. Other bits reserved.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00C4|32|DMA_READ_LINKED_LIST_ERR_EN_OFF. DMA read<br>linked list error enable register. Bits 3:0 contain the read <br>channel LL remote abort interrupt enable, and bits 19:16 <br>contain the read channel LL local abort interrupt enable.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00CC|32|DMA_READ_DONE_IMWR_LOW_OFF. DMA read done <br>iMWr address low register. Contains bits 31:0 of the address <br>field for the Done IMWr TLP.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00D0|32|DMA_READ_DONE_IMWR_HIGH_OFF. DMA read done <br>iMWr address low register. Contains bits 63:32 of the <br>address field for the Done IMWr TLP.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00D4|32|DMA_READ_ABORT_IMWR_LOW_OFF. DMA read abort <br>iMWr address low register. Contains bits 31:0 of the address <br>field for the abort IMWr TLP.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00D8|32|DMA_READ_ABORT_IMWR_HIGH_OFF. DMA abort done <br>iMWr address low register. Contains bits 63:32 of the <br>address field for the abort IMWr TLP.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00DC|32|DMA_READ_CH01_IMWR_DATA_OFF. DMA read channel <br>1 and 0 iMWr data register. Bits 15:0 contain read channel 0 <br>data. Bits 31:16 contain read channel 1 data.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00E0|32|DMA_READ_CH23_IMWR_DATA_OFF. DMA read channel <br>3 and 2 iMWr data register. Bits 15:0 contain read channel 2 <br>data. Bits 31:16 contain read channel 3 data.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00E4|32|DMA_READ_CH45_IMWR_DATA_OFF. DMA read channel <br>5 and 4 iMWr data register. Bits 15:0 contain read channel 4 <br>data. Bits 31:16 contain read channel 5 data.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_00E8|32|DMA_READ_CH67_IMWR_DATA_OFF. DMA read channel <br>7 and 6 iMWr data register. Bits 15:0 contain read channel 6 <br>data. Bits 31:16 contain read channel 7 data.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0108|32|DMA_WRITE_ENGINE_HSHAKE_CNT_LOW_OFF. DMA<br>write engine handshake counter channel 0/1/2/3 register. <br>This register is divided into four 8-bit fields. The lower 5 bits <br>of each field indicate the write handshake counters. Bits 4:0 <br>are for channel 0, and bits 28:24 are for channel 3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_010C|32|DMA_WRITE_ENGINE_HSHAKE_CNT_HIGH_OFF. DMA<br>write engine handshake counter channel 0/1/2/3 register. <br>This register is divided into four 8-bit fields. The lower 5 bits <br>of each field indicate the write handshake counters. Bits 4:0 <br>are for channel 4, and bits 28:24 are for channel 7.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0118|32|DMA_READ_ENGINE_HSHAKE_CNT_LOW_OFF. DMA<br>read engine handshake counter channel 0/1/2/3 register. <br>This register is divided into four 8-bit fields. The lower 5 bits <br>of each field indicate the read handshake counters. Bits 4:0 <br>are for channel 0, and bits 28:24 are for channel 3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_011C|32|DMA_READ_ENGINE_HSHAKE_CNT_HIGH_OFF. DMA<br>read engine handshake counter channel 0/1/2/3 register. <br>This register is divided into four 8-bit fields. The lower 5 bits <br>of each field indicate the read handshake counters. Bits 4:0 <br>are for channel 4, and bits 28:24 are for channel 7.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Write** **Channel** **0** **registers**|**Write** **Channel** **0** **registers**|**Write** **Channel** **0** **registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0200|32|DMA_CH_CONTROL1_OFF_WRCH_0. DMA write chan- <br>nel control 1 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0204|32|DMA_CH_CONTROL2_OFF_WRCH_0. DMA write chan- <br>nel control 2 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0208|32|DMA_TRANSFER_SIZE_OFF_WRCH_0. DMA write trans- <br>fer size register. Bits 31:0 of this register are programmed <br>with the size of the DMA transfer.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_020C|32|DMA_SAR_LOW_OFF_WRCH_0. DMA write SAR low reg- <br>ister. Bits 31:0 contains the lower 32 bits of the source <br>address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0210|32|DMA_SAR_HIGH_OFF_WRCH_0. DMA write SAR high <br>register. Bits 31:0 contains the upper 32 bits of the source <br>address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0214|32|DMA_DAR_LOW_OFF_WRCH_0. DMA write DAR low reg- <br>ister. Bits 31:0 contains the lower 32 bits of the destination <br>address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0218|32|DMA_DAR_HIGH_OFF_WRCH_0. DMA write DAR high <br>register. Bits 31:0 contains the upper 32 bits of the destina- <br>tion address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_021C|32|DMA_LLP_LOW_OFF_WRCH_0. DMA write linked list <br>pointer low register. Contains lower 32 bits of address of the <br>linked list transfer list in local memory.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0220|32|DMA_LLP_HIGH_OFF_WRCH_0. DMA write linked list <br>pointer high register. Contains upper 32 bits of address of <br>the linked list transfer list in local memory.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Read** **Channel** **0** **registers**|**Read** **Channel** **0** **registers**|**Read** **Channel** **0** **registers**|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0300|32|DMA_CH_CONTROL1_OFF_RDCH_0. DMA read channel <br>control 1 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0304|32|DMA_CH_CONTROL2_OFF_RDCH_0. DMA read channel <br>control 2 register.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0308|32|DMA_TRANSFER_SIZE_OFF_RDCH_0. DMA read trans- <br>fer size register. Bits 31:0 of this register are programmed <br>with the size of the DMA read transfer.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_030C|32|DMA_SAR_LOW_OFF_RDCH_0. DMA read SAR low regis- <br>ter. Bits 31:0 contains the lower 32 bits of the read source <br>address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0310|32|DMA_SAR_HIGH_OFF_RDCH_0. DMA read SAR high reg- <br>ister. Bits 31:0 contains the upper 32 bits of the read source <br>address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0314|32|DMA_DAR_LOW_OFF_RDCH_0. DMA read DAR low reg- <br>ister. Bits 31:0 contains the lower 32 bits of the destination <br>address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0318|32|DMA_DAR_HIGH_OFF_RDCH_0. DMA read DAR high reg- <br>ister. Bits 31:0 contains the upper 32 bits of the destination <br>address.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_031C|32|DMA_LLP_LOW_OFF_RDCH_0. DMA read linked list <br>pointer low register. Contains lower 32 bits of address of the <br>linked list transfer list in local memory.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0320|32|DMA_LLP_HIGH_OFF_RDCH_0. DMA read linked list <br>pointer high register. Contains upper 32 bits of address of <br>the linked list transfer list in local memory.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|**Write** **Channel** **1** **registers**<br>The write channel 1 register set is identical to the write channel 0 register set above.<br>Refer to the write channel 0 register above for details. <br>Only the addresses and register names are shown below|**Write** **Channel** **1** **registers**<br>The write channel 1 register set is identical to the write channel 0 register set above.<br>Refer to the write channel 0 register above for details. <br>Only the addresses and register names are shown below|**Write** **Channel** **1** **registers**<br>The write channel 1 register set is identical to the write channel 0 register set above.<br>Refer to the write channel 0 register above for details. <br>Only the addresses and register names are shown below|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0400|32|DMA_CH_CONTROL1_OFF_WRCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0404|32|DMA_CH_CONTROL2_OFF_WRCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0408|32|DMA_TRANSFER_SIZE_OFF_WRCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_040C|32|DMA_SAR_LOW_OFF_WRCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0410|32|DMA_SAR_HIGH_OFF_WRCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0414|32|DMA_DAR_LOW_OFF_WRCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0418|32|DMA_DAR_HIGH_OFF_WRCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_041C|32|DMA_LLP_LOW_OFF_WRCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0420|32|DMA_LLP_HIGH_OFF_WRCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Read** **Channel** **1** **registers**<br>The read channel 1 register set is identical to the read channel 0 register set above.<br>Refer to the read channel 0 register above for details. <br>Only the addresses and register names are shown below|**Read** **Channel** **1** **registers**<br>The read channel 1 register set is identical to the read channel 0 register set above.<br>Refer to the read channel 0 register above for details. <br>Only the addresses and register names are shown below|**Read** **Channel** **1** **registers**<br>The read channel 1 register set is identical to the read channel 0 register set above.<br>Refer to the read channel 0 register above for details. <br>Only the addresses and register names are shown below|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0500|32|DMA_CH_CONTROL1_OFF_RDCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0504|32|DMA_CH_CONTROL2_OFF_RDCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0508|32|DMA_TRANSFER_SIZE_OFF_RDCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_050C|32|DMA_SAR_LOW_OFF_RDCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0510|32|DMA_SAR_HIGH_OFF_RDCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0514|32|DMA_DAR_LOW_OFF_RDCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0518|32|DMA_DAR_HIGH_OFF_RDCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_051C|32|DMA_LLP_LOW_OFF_RDCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0520|32|DMA_LLP_HIGH_OFF_RDCH_1.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Write** **Channel** **2** **registers**<br>The write channel 2 register set is identical to the write channel 0 register set above.<br>Refer to the write channel 0 register above for details. <br>Only the addresses and register names are shown below|**Write** **Channel** **2** **registers**<br>The write channel 2 register set is identical to the write channel 0 register set above.<br>Refer to the write channel 0 register above for details. <br>Only the addresses and register names are shown below|**Write** **Channel** **2** **registers**<br>The write channel 2 register set is identical to the write channel 0 register set above.<br>Refer to the write channel 0 register above for details. <br>Only the addresses and register names are shown below|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0600|32|DMA_CH_CONTROL1_OFF_WRCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0604|32|DMA_CH_CONTROL2_OFF_WRCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0608|32|DMA_TRANSFER_SIZE_OFF_WRCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_060C|32|DMA_SAR_LOW_OFF_WRCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0610|32|DMA_SAR_HIGH_OFF_WRCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0614|32|DMA_DAR_LOW_OFF_WRCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0618|32|DMA_DAR_HIGH_OFF_WRCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_061C|32|DMA_LLP_LOW_OFF_WRCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0620|32|DMA_LLP_HIGH_OFF_WRCH_2.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**

**Table** **15-93** **Description** **of** **PCIE0** **DBI** **Slave** **Memory** **Space** **(Continued)**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE0_DBI_SLV<br>(Continued)|**Read** **Channel** **2** **registers**<br>The read channel 2 register set is identical to the read channel 0 register set above.<br>Refer to the read channel 0 register above for details. <br>Only the addresses and register names are shown below|**Read** **Channel** **2** **registers**<br>The read channel 2 register set is identical to the read channel 0 register set above.<br>Refer to the read channel 0 register above for details. <br>Only the addresses and register names are shown below|**Read** **Channel** **2** **registers**<br>The read channel 2 register set is identical to the read channel 0 register set above.<br>Refer to the read channel 0 register above for details. <br>Only the addresses and register names are shown below|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0700|32|DMA_CH_CONTROL1_OFF_RDCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0704|32|DMA_CH_CONTROL2_OFF_RDCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0708|32|DMA_TRANSFER_SIZE_OFF_RDCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_070C|32|DMA_SAR_LOW_OFF_RDCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0710|32|DMA_SAR_HIGH_OFF_RDCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0714|32|DMA_DAR_LOW_OFF_RDCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0718|32|DMA_DAR_HIGH_OFF_RDCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_071C|32|DMA_LLP_LOW_OFF_RDCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0720|32|DMA_LLP_HIGH_OFF_RDCH_2.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Write** **Channel** **3** **registers**<br>The write channel 3 register set is identical to the write channel 0 register set above.<br>Refer to the write channel 0 register above for details. <br>Only the addresses and register names are shown below.|**Write** **Channel** **3** **registers**<br>The write channel 3 register set is identical to the write channel 0 register set above.<br>Refer to the write channel 0 register above for details. <br>Only the addresses and register names are shown below.|**Write** **Channel** **3** **registers**<br>The write channel 3 register set is identical to the write channel 0 register set above.<br>Refer to the write channel 0 register above for details. <br>Only the addresses and register names are shown below.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0800|32|DMA_CH_CONTROL1_OFF_WRCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0804|32|DMA_CH_CONTROL2_OFF_WRCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0808|32|DMA_TRANSFER_SIZE_OFF_WRCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_080C|32|DMA_SAR_LOW_OFF_WRCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0810|32|DMA_SAR_HIGH_OFF_WRCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0814|32|DMA_DAR_LOW_OFF_WRCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0818|32|DMA_DAR_HIGH_OFF_WRCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_081C|32|DMA_LLP_LOW_OFF_WRCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0820|32|DMA_LLP_HIGH_OFF_WRCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|**Read** **Channel** **3** **registers**<br>The read channel 3 register set is identical to the read channel 0 register set above.<br>Refer to the read channel 0 register above for details. <br>Only the addresses and register names are shown below.|**Read** **Channel** **3** **registers**<br>The read channel 3 register set is identical to the read channel 0 register set above.<br>Refer to the read channel 0 register above for details. <br>Only the addresses and register names are shown below.|**Read** **Channel** **3** **registers**<br>The read channel 3 register set is identical to the read channel 0 register set above.<br>Refer to the read channel 0 register above for details. <br>Only the addresses and register names are shown below.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0900|32|DMA_CH_CONTROL1_OFF_RDCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0904|32|DMA_CH_CONTROL2_OFF_RDCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0908|32|DMA_TRANSFER_SIZE_OFF_RDCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_090C|32|DMA_SAR_LOW_OFF_RDCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0910|32|DMA_SAR_HIGH_OFF_RDCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0914|32|DMA_DAR_LOW_OFF_RDCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0918|32|DMA_DAR_HIGH_OFF_RDCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_091C|32|DMA_LLP_LOW_OFF_RDCH_3.|
|R_PCIE0_DBI_SLV<br>(Continued)|0x7E_8038_0920|32|DMA_LLP_HIGH_OFF_RDCH_3.|



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**
**15.5.6** **PCIe** **—** **PCIe** **1** **DBI** **Slave** **Register** **Address** **Space** **(R_PCIE1_DBI_SLV)**


The PCIe 1 DBI slave space is identical to the PCIe 0 DBI slave space described in the previous section. All registers are the
same and reside at all the same offsets relative to the base. The only difference is the starting base address. For PCIe 1 DBI slave
space, the starting address is 0x7F_0000_0000.


This differs from the PCIe 0 DBI address space, which started at 0x7E_8000_0000 as described above. Refer to Section
15.5.5 “PCIe — PCIe 0 DBI Slave Register Address Space (R_PCIE0_DBI_SLV)” for more information.



**15.** **Esperanto** **Memory** **Map** **PCIe** **Memory** **Region**
**15.5.7** **PCIe** **—** **User** **ESR** **Register** **Address** **Space** **(R_PCIE_USRESR)**


Table 15-94 defines the registers for the 4-KByte R_PCIE_USRESR address space shown in Table 15-91 above. All addresses
not shown are reserved.


**Table** **15-94** **Description** **of** **PCIE** **USRESR** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE_USRESR <br>(4 KB)|0x7F_8000_0000|32|DMA_RDXFER_GO. Bits 3:0 correspond to each channel. <br>Setting each bit toggles the associated channel’s <br>app_rdxfer_go_togg, which initiates a read DMA transfer in <br>LL mode with handshake. A single write of 1 to the corre- <br>sponding bit causes the toggle. For each bit,<br>0 = Inactive<br>1 = Generate toggle to app_rdxfer_go_togg. <br>All other bits are reserved.|
|R_PCIE_USRESR <br>(4 KB)|0x7F_8000_0004|32|DMA_WRXFER_GO. Bits 3:0 correspond to each channel. <br>Setting each bit toggles the associated channel’s <br>app_wdxfer_go_togg, which initiates a write DMA transfer in <br>LL mode with handshake. A single write of 1 to the corre- <br>sponding bit causes the toggle. For each bit,<br>0 = Inactive<br>1 = Generate toggle to app_wdxfer_go_togg. <br>All other bits are reserved.|
|R_PCIE_USRESR <br>(4 KB)|0x7F_8000_0008|32|DMA_RDXFER_DONE0. Bits 4:0 of this register store the <br>count that correspond to channel 0 dma_rdxfer_done_togg. <br>All other bits are reserved.|
|R_PCIE_USRESR <br>(4 KB)|0x7F_8000_000C|32|DMA_RDXFER_DONE1. Bits 4:0 of this register store the <br>count that correspond to channel 1 dma_rdxfer_done_togg. <br>All other bits are reserved.|
|R_PCIE_USRESR <br>(4 KB)|0x7F_8000_0010|32|DMA_RDXFER_DONE2. Bits 4:0 of this register store the <br>count that correspond to channel 2 dma_rdxfer_done_togg. <br>All other bits are reserved.|
|R_PCIE_USRESR <br>(4 KB)|0x7F_8000_0014|32|DMA_RDXFER_DONE3. Bits 4:0 of this register store the <br>count that correspond to channel 3 dma_rdxfer_done_togg. <br>All other bits are reserved.|
|R_PCIE_USRESR <br>(4 KB)|0x7F_8000_0018|32|DMA_WRXFER_DONE0. Bits 4:0 of this register store the <br>count that correspond to channel 0 dma_wdxfer_done_togg. <br>All other bits are reserved.|
|R_PCIE_USRESR <br>(4 KB)|0x7F_8000_001C|32|DMA_WRXFER_DONE1. Bits 4:0 of this register store the <br>count that correspond to channel 1 dma_wdxfer_done_togg. <br>All other bits are reserved.|
|R_PCIE_USRESR <br>(4 KB)|0x7F_8000_0020|32|DMA_WRXFER_DONE2. Bits 4:0 of this register store the <br>count that correspond to channel 2 dma_wdxfer_done_togg. <br>All other bits are reserved.|
|R_PCIE_USRESR <br>(4 KB)|0x7F_8000_0024|32|DMA_WRXFER_DONE3. Bits 4:0 of this register store the <br>count that correspond to channel 3 dma_wdxfer_done_togg. <br>All other bits are reserved.|



**15.** **Esperanto** **Memory** **Map** **DRAM** **Region**
**15.5.8** **PCIe** **—** **No** **PCIe** **ESR** **Register** **Address** **Space** **(R_PCIE_NOPCIESR)**


Table 15-95 defines the registers for the 4-KByte R_PCIE_NOPCIESR address space shown in Table 15-91 above. All addresses
not shown are reserved.


**Table** **15-95** **Description** **of** **PCIE** **NOPCIESR** **Memory** **Space**



|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PCIE_NOPCIESR <br>(4 KB)|0x7F_8000_1000|32|PSLV_R_MISC_INFO0. Sideband channel for PCIe 0 AXI <br>slave reads.|
|R_PCIE_NOPCIESR <br>(4 KB)|0x7F_8000_1004|32|PSLV_R_MISC_INFO1. Sideband channel for PCIe 1 AXI <br>slave reads.|
|R_PCIE_NOPCIESR <br>(4 KB)|0x7F_8000_1008|32|PSLV_W_MISC_INFO0. Sideband channel for PCIe 0 AXI <br>slave writes.|
|R_PCIE_NOPCIESR <br>(4 KB)|0x7F_8000_100C|32|PSLV_W_MISC_INFO1. Sideband channel for PCIe 1 AXI <br>slave writes.|
|R_PCIE_NOPCIESR <br>(4 KB)|0x7F_8000_1010|32|MSTR_MISC_INFO. Sideband channel for PCIe 0/1 master <br>interfaces.|
|R_PCIE_NOPCIESR <br>(4 KB)|0x7F_8000_1014|32|INTX_EN. Setting bits 0 emulates INTx for PCIe 0. All other <br>bits are reserved.|
|R_PCIE_NOPCIESR <br>(4 KB)|0x7F_8000_1018|32|MSI_TX_VEC. Tx MSI interrupt lines to PCIe SS. Bits 31:0 <br>of this register correspond to pcie0_msi_int to SS.|
|R_PCIE_NOPCIESR <br>(4 KB)|0x7F_8000_101C|32|APP_XFER_PENDING. Drive PCIE0/1 app_xfer_pending <br>lines to the controllers. Bit 0 corresponds to PCIE0, and bit 1 <br>to PCIE1. All other bits are reserved.|

#### **15.6 DRAM Region**





The DRAM region comprises half of the total address space and contains several subregions. The DRAM region can be configured in “Standard mode” or in “Secure mode”, based on the value of mprot[6]. When mprot[6] = 0 the DRAM region is viewed
in “Standard mode” and is subdivided as shown in Table 15-96 below:


**Table** **15-96** **DRAM** **Region** **—** **mprot[6]** **=** **0**


|Region Name|Description|From|To|Size|
|---|---|---|---|---|
|M-Mode Low|Low Machine Mode subregion|0x80_0000_0000|0x80_007F_FFFF|8M|
|OS Low|Low OS subregion|0x80_0080_0000|0x80_FFFF_FFFF|4088M|
|Memory Low|Low memory subregion|0x81_0000_0000|0x87_FFFF_FFFF|28G|
|Reserved||0x88_0000_0000|0xBF_FFFF_FFFF|224G|
|M-Mode High|High Machine Mode subregion|0xC0_0000_0000|0xC0_007F_FFFF|8M|
|OS High|High OS subregion|0xC0_0080_0000|0xC0_FFFF_FFFF|4088M|
|Memory High|High memory subregion|0xC1_0000_0000|0xC7_FFFF_FFFF|28G|
|Reserved||0xC8_0000_0000|0xFF_FFFF_FFFF|224G|



**15.** **Esperanto** **Memory** **Map** **DRAM** **Region**

When mprot[6] = 1 the DRAM region is viewed in “Secure mode” and is subdivided as shown in Table 15-97 below:


**Table** **15-97** **DRAM** **Region** **—** **mprot[6]** **=** **1**

|Region Name|Description|From|To|Size|
|---|---|---|---|---|
|M-Code Low|Machine code low subregion|0x80_0000_0000|0x80_001F_FFFF|2M|
|M-Data Low|Machine data low subregion|0x80_0020_0000|0x80_007F_FFFF|6M|
|S-Code Low|Supervisor code low subregion|0x80_0080_0000|0x80_00FF_FFFF|8M|
|S-Data Low|Supervisor data low subregion|0x80_0100_0000|0x80_03FF_FFFF|48G|
|Maxion Low|Maxion subsystem low subregion|0x80_0400_0000|0x80_FFFF_FFFF|4032M|
|Memory Low|Memory low subregion|0x81_0000_0000|0x87_FFFF_FFFF|28G|
|Reserved||0x88_0000_0000|0xBF_FFFF_FFFF|224G|
|M-Code High|Machine code high subregion|0xC0_0000_0000|0xC0_001F_FFFF|2M|
|M-Data High|Machine data high subregion|0xC0_0020_0000|0xC0_007F_FFFF|6M|
|S-Code High|Supervisor code high subregion|0xC0_0080_0000|0xC0_00FF_FFFF|8M|
|S-Data High|Supervisor data high subregion|0xC0_0100_0000|0xC0_03FF_FFFF|48G|
|Maxion High|Maxion subsystem high subregion|0xC0_0400_0000|0xC0_FFFF_FFFF|4032M|
|Memory High|Memory high subregion|0xC1_0000_0000|0xC7_FFFF_FFFF|28G|
|Reserved||0xC8_0000_0000|0xFF_FFFF_FFFF|224G|



The meaning of the sub-regions is as follows:

 - **Low/High M-code subregion** : This region is reserved for M-code instructions and data. When extended isolation mode
(mprot bit 6) is enabled, this region is reserved only for M-code instructions.

 - **Low/High M-data subregion** : This region is only enabled with the extended isolation mode (mprot bit 6) and it is reserved
for M-code data.

 - **Low/High S-code subregion** : This region is only enabled with the extended isolation mode (mprot bit 6) and it is reserved
for S-code instructions.

 - **Low/High S-data subregion** : This region is only enabled with the extended isolation mode (mprot bit 6) and it is reserved
for S-code data.

 - **Low/High Maxion subregion** : This region is reserved for running an OS (e.g. Linux) on the Maxion cores. Firmware can
protect this area so that no Minion core can reach it by setting the appropriate bit in mprot. If this functionality is not
needed, then this area can be reclaimed and used as normal memory by Minions.

 - **Low/High Memory subregion** : This is regular memory, accessible by all agents.


Note that the maximum size of addressable DRAM is programmable from 8 GB to 32 GB using the dram_size field in bits 5:4 of
the mprot Esperanto Status Register (ESR). However, if mprot[5:4] encodes a limit higher than the amount of installed DRAM,
then accesses above the actual DRAM limit and below the mprot[5:4] encoded limit will generate a bus error. For example, if
this bit is programmed to a value of 32 GB by programming the mprot[5:4] bits with a value of 2’b10, and the access is to an
address above 16 GB on an SoC with only 16 GB of DRAM installed, a bus error will be generated.



**15.** **Esperanto** **Memory** **Map** **Physical** **Memory** **Attributes**
#### **15.7 Physical Memory Attributes**

In RISC-V systems, the properties and capabilities of each region of the machine's physical address space are termed Physical
Memory Attributes (PMA).


In the Esperanto platform, PMA checks are implemented at the "source agents". In other words, the hardware agents capable of
making read/write requests and/or inject read/write requests into the Esperanto Network-on-Chip (NoC). Some of these PMA
checks are hard-coded and some can be programmed. The following list indicates the various agents and where their PMA
checks are performed.


     - Minion cores: each Minion core has a local PMA checker that validates all transactions. This PMA checker is controlled by the neighborhood 'mprot' register, hence all minions in the same neighborhood will see the same access
checks.


     - Service processor: the SvcProc located in the IOshire has a local PMA checker that validates all transactions.


     - Maxion processor: the maxion processor located in the ioshire has a local PMA checker that enforces proper
accesses to each region.


The two tables below show the cacheability and the accesses permitted by the Service Processor, the Minion core, and the Maxion core attributes. In the tables below a region marked as non-cached means that accesses by the harts are cached in the L3
cache but not in lower level caches.


When mprot[6] == 0 then the harts operate in "Standard Memory mode". The memory attributes in standard mode are
described in Table 15-98,


**Table** **15-98** **Physical** **Memory** **Attributes** **—** **mprot[6]** **=** **0**









|Region Name|Cached|SvcProc|Col4|Minion|Col6|Col7|Maxion|Col9|PCIe|
|---|---|---|---|---|---|---|---|---|---|
|**Region** **Name**|<br>**Cached**|**R/W**|**Exec**|**Rd**|**Wr**|**Exec**|**R/W**|**Exec**|**R/W**|
|IO Region|N|Y1|N|mprot[1:0]1,2|mprot[1:0]1,2|N|Y3|Y3|N|
|SP Region|N4|Y5|Y6|N|N|N|N|N|N|
|SCP Region|Y7|Y8|N|Y8|Y8|N|Y3|Y3|Y|
|ESR Region|N|Y9|N|Y9|Y9|N|Y3|Y3|Y|
|PCIE Region|N|Y1|N|~mprot[2]1|~mprot[2]1|N|Y3|Y3|N10|
|Low M-mode subregion|Y|Y|N|Y11|Y11|Y11|Y3|Y3|N|
|Low OS subregion|Y|Y|N|~mprot[3]|~mprot[3]|~mprot[3]|Y3|Y3|N12|
|Low memory subregion|Y|Y13|N|mprot[5:4]14|mprot[5:4]14|mprot[5:4]14|Y3|Y3|Y|
|High M-mode subregion|Y15|Y|N|N|N|N|Y3|Y3|N|
|High OS subregion|Y15|Y|N|N|N|N|Y3|Y3|N12|
|High memory subregion|Y15|Y13|N|N|N|N|Y3|Y3|Y|


1. AMOs, TensorOps, and CacheOps not permitted.
2. mprot[1:0] indicates the minimum required access mode.
3. Any further restrictions must be implemented using the Maxion PMP. The Service Processor programs PMP entries #0

and 1 for both M-code DRAM regions.
4. Except the R_SP_ROM and R_SP_RAM subregions.
5. AMOs, TensorOps not permitted. CacheOps not permitted to the uncacheable parts of the region. Some CacheOps per
mitted to the cacheable parts of the region (see PRM-0, "The IOShire"). Stores are not permitted to lower half of SRAM
subregion in S-mode, and no accesses are allowed from U-mode.



**15.** **Esperanto** **Memory** **Map** **Physical** **Memory** **Attributes**

6. Only the R_SP_ROM and R_SP_RAM in M- Mode, or lower half in S-mode subregions.
7. Cacheable in L1, but not L2. SCP fills target L3.
8. Local AMOs and local coherent memory operations not permitted.
9. The access is permitted only when all of the following conditions are met:

   - The hart's execution mode is equal or higher to the ESR privilege mode.

   - The address maps to an existing ESR register (this implies it is 64-bit aligned).

   - The read or write access is from a 64-wide load or store.

   - The instruction generating the access is not an AMO, or a TensorOp, or a CacheOp.

    - If the ESR privilege mode is 2, the access is only permitted if issued by the SvcProc executing in M-mode.
10. Except R_PCIE_USRESR subregion.
11. The access is generated from M-mode.
12. Not accessible unless access is granted by the Service Processor.
13. If the amount of installed DRAM is less than 32 GiB, then accesses above the actual DRAM limit and below 32GiB will

generate a bus error interrupt.
14. mprot[5:4] encodes the upper limit of the subregion. If mprot[5:4] encodes a limit higher than the amount of installed

DRAM then accesses above the actual DRAM limit and below the mprot[5:4] encoded limit will generate a bus error
interrupt. If the access is above the limit indicated by mprot[5:4] an access fault is generated by the PMA.
15. Cacheable only in L1 and L2. This is only for Maxion as Service Processor and PCIe do not have L1 or L2.


When mprot[6] = 1, the Harts operate in "Secure Memory mode" as shown in Table 15-99. The memory attributes in secure
mode are described in Table 15-99,


**Table** **15-99** **Physical** **Memory** **Attributes** **—** **mprot[6]** **=** **1**










|Region Name|Cached|SvcProc|Col4|Minion|Col6|Col7|Maxion|Col9|PCIe|
|---|---|---|---|---|---|---|---|---|---|
|<br>**Region** **Name**|<br>**Cached**|**R/W**|**Exec**|**Rd**|**Wr**|**Exec**|**R/W**|**Exec**|**R/W**|
|IO Region|N|Y1|N|mprot[1:0]1,2|mprot[1:0]1,2|N|Y3|Y3|N|
|SP Region|N4|Y5|Y6|N|N|N|N|N|N|
|SCP Region|Y|Y7|N|Y7|Y7|N|Y3|Y3|Y|
|ESR Region|N|Y8|N|Y8|Y8|N|Y3|Y3|Y|
|PCIE Region|N|Y1|N|~mprot[2]1|~mprot[2]1|N|Y3|Y3|N9|
|Low M-code subregion|Y|Y|N|Y10|N|Y10|Y3|Y3|N|
|Low M-data subregion|Y|Y|N|Y10|Y10|N|Y3|Y3|N|
|Low S-code subregion|Y|Y|N|Y10, 11|Y10|Y11|Y3|Y3|N|
|Low S-data subregion|Y|Y|N|Y10, 11|Y10, 11|N|Y3|Y3|N|
|Low Maxion subregion|Y|Y|N|mprot[3]|mprot[3]|mprot[3]15|Y3|Y3|N12|
|Low memory subregion|Y|Y13|N|mprot[5:4]14|mprot[5:4]14|mprot[5:4]15,14|Y3|Y3|Y|
|High M-code subregion|Y16|Y|N|N|N|N|Y3|Y3|N|
|High M-data subregion|Y16|Y|N|N|N|N|Y3|Y3|N|
|High S-code subregion|Y16|Y|N|N|N|N|Y3|Y3|N|
|High S-data subregion|Y16|Y|N|N|N|N|Y3|Y3|N|
|High Maxion subregion|Y16|Y|N|N|N|N|Y3|Y3|N12|
|High memory subregion|Y16|Y13|N|N|N|N|Y3|Y3|Y|



**15.** **Esperanto** **Memory** **Map** **Physical** **Memory** **Attributes**


1. AMOs, TensorOps, and CacheOps not permitted.
2. mprot[1:0] indicates the minimum required access mode.
3. Any further restrictions must be implemented using the Maxion PMP. The Service Processor programs PMP entries #0

and 1 for both M-code DRAM regions.
4. Except the R_SP_ROM and R_SP_RAM subregions.
5. AMOs, TensorOps not permitted. CacheOps not permitted to the uncacheable parts of the region. Some CacheOps per
mitted to the cacheable parts of the region (see PRM-0, "The IOShire"). Stores are not permitted to lower half of SRAM
subregion in S-mode, and no accesses are allowed from U-mode.
6. Only the R_SP_ROM and R_SP_RAM in M-mode, or lower half in S-mode subregions.
7. Local AMOs and local coherent memory operations not permitted.
8. The access is permitted only when all of the following conditions are met:

  - The hart's execution mode is equal or higher to the ESR privilege mode.

  - The address maps to an existing ESR register (this implies it is 64-bit aligned).

  - The read or write access is from a 64-wide load or store.

  - The instruction generating the access is not an AMO, or a TensorOp, or a CacheOp.

   - If the ESR privilege mode is 2, the access is only permitted if issued by the SvcProc executing in M-mode.
9. Except R_PCIE_USRESR subregion.
10. The access is generated from M-mode.
11. The access is generated from S-mode.
12. Not accessible unless access is granted by the Service Processor.
13. If the amount of installed DRAM is less than 32 GiB, then accesses above the actual DRAM limit and below 32GiB will

generate a bus error interrupt.
14. mprot[5:4] encodes the upper limit of the subregion. If mprot[5:4] encodes a limit higher than the amount of installed

DRAM then accesses above the actual DRAM limit and below the mprot[5:4] encoded limit will generate a Bus error interrupt. If the access is above the limit indicated by mprot[5:4] an access fault is generated by the PMA.
15. The access is generated from U-mode.
16. Cacheable only in L1 and L2. This is only for Maxion as Service Processor and PCIe do not have L1 or L2.


In addition to the rules stated in the numbered lists associated with Table 15-98 and Table 15-99, the following general rules
also apply:

- As a consequence from the rules in the above tables, the Minions and the Service Processor can never fetch from an
uncacheable region.

- In addition to the access restrictions shown in the above table, accesses to Non-cacheable memory must be naturally
aligned.

- If an access is attempted by a hart that is not permitted by the PMA the access is not performed and an Access Fault trap is
generated.

- The PMAs perform only the coarse-grain checks described in the above tables, so under certain circumstances some illegal
accesses are permitted by the PMA. A memory read or write by a load or store instruction to an address that does not map
a device or a memory, or maps to a device, but the device rejects the access (because e.g., has incorrect alignment, size, or
type), and is permitted by the PMA generates a bus error interrupt.


An example of such an access is attempting to write to a non-existent ESR. If the execution mode of the hart matches the
privilege mode of the non-existent ESR address, and the access is of the proper size and alignment, then the access is
permitted by the PMA. When the request reaches the receiving agent (the ESR unit in the Shire) an error response is
generated that results in bus error interrupt on the hart that performed the access.


**15.7.1** **ET-Minion** **Core** **Attributes**


Each ET-Minion cores has a local PMA checker that validates all read/write transactions. This PMA checker is controlled by
the Neighborhood 'mprot' register, hence all minions in the same Neighborhood will see the same access checks. This allows



**15.** **Esperanto** **Memory** **Map** **Physical** **Memory** **Attributes**

the boot firmware to give different access permissions to different Neighborhoods. In particular, some Neighborhoods could
have access to the PCIe window into the host, while others might not.


The eight ET-Minion cores within a neighborhood use the _mprot_ ESR to determine their access permissions as shown in Table
15-100.


**Table** **15-100** **ET-Minion** **Core** **Physical** **Memory** **Attributes**













|Size|Region Name|Access Permissions (1 = Allowed)|Col4|Col5|Col6|Valid<br>Sizes|Alignment|Col9|
|---|---|---|---|---|---|---|---|---|
|<br>**Size**|<br>**Region** **Name**|**Read**|**Write**|**Execute**|**Atomic**|**Atomic**|**RWX**|**Atomic**|
|1G|SP|0|0|0|0|none|---|---|
|1G|I/O|See I/O Memory Map for Protections|See I/O Memory Map for Protections|See I/O Memory Map for Protections|See I/O Memory Map for Protections|£64 bits|8 bits||
|2G|SCP|1|1|0|Global|All|8 bits|Natural|
|4G|ESR|1|1|0|0|64 bits|64 bits|---|
|8G|PCIe|mprot[0]|mprot[0]|0|0|£64 bits|8 bits|---|
|496G|Reserved|0|0|0|0|---|---|---|
|2M|MCode|m-only|m-only|m-only|m-only|All|8 bits|Natural|
|3.998G|OS|mprot[1]|mprot[1]|mprot[1]|mprot[1]|All|8 bits|Natural|
|544G|DRAM|1|1|1|1|All|8 bits|Natural|


**15.7.2** **I/O** **Region** **PMA**


The I/O region access permissions for the ET-Minion cores are shown in Table 15-101.


**Table** **15-101** **ET-Minion** **I/O** **Region** **Physical** **Memory** **Attributes**




























|Memory Region|Col2|Size|Region<br>Name|Access Permissions (1 = Allowed)|Col6|Col7|Col8|Valid<br>Sizes|Alignment|Col11|
|---|---|---|---|---|---|---|---|---|---|---|
|**From** **1G+**|**To** **1G+**|**To** **1G+**|**To** **1G+**|**Read**|**Write**|**Execute**|**Atomic**|**Atomic**|**RWX**|**Atomic**|
|0K|1K|1K|SPI|mprot[2]|mprot[2]|mprot[2]|0|£64|Natural|---|
|1K|2K|1K|I2C|mprot[2]|mprot[2]|mprot[2]|0|£64|Natural|---|
|2K|3K|1K|Timer|mprot[2]|mprot[2]|mprot[2]|0|£64|Natural|---|
|3K|4K|1K|Watchdog <br>Timer|mprot[2]|mprot[2]|mprot[2]|0|£64|Natural|---|
|4K|5K|1K|UART1|mprot[2]|mprot[2]|mprot[2]|0|£64|Natural|---|
|5K|6K|1K|UART2|mprot[2]|mprot[2]|mprot[2]|0|£64|Natural|---|
|6K|7K|1K|USB2|mprot[2]|mprot[2]|mprot[2]|0|£64|Natural|---|
|7K|8K|1K|PLIC|mprot[2]|mprot[2]|mprot[2]|0|£64|Natural|---|
|8K|9K|1K|eMMC|mprot[2]|mprot[2]|mprot[2]|0|£64|Natural|---|
|9K|10K|1K|I3C|mprot[2]|mprot[2]|mprot[2]|0|£64|Natural|---|
|10K|64K|54K|Reserved|0|0|0|0|None|None|---|
|64K|128K|64K|SNPS PCIe<br>Registers|mprot[2]|mprot[2]|mprot[2]|0|£64|Natural|---|
|128K|256M|255872K|Reserved|0|0|0|0|None|None|---|



**15.** **Esperanto** **Memory** **Map** **Other** **Access** **Restrictions**

**Table** **15-101** **ET-Minion** **I/O** **Region** **Physical** **Memory** **Attributes**



















|Memory Region|Col2|Size|Region<br>Name|Access Permissions (1 = Allowed)|Col6|Col7|Col8|Valid<br>Sizes|Alignment|Col11|
|---|---|---|---|---|---|---|---|---|---|---|
|**From** **1G+**|**To** **1G+**|**To** **1G+**|**To** **1G+**|**Read**|**Write**|**Execute**|**Atomic**|**Atomic**|**RWX**|**Atomic**|
|256M|512M|256M|PCIe Config <br>Registers|mprot[2]|mprot[2]|mprot[2]|0|All|Natural|---|
|512M|1024M|512M|Reserved|0|0|0|0|None|None|---|

#### **15.8 Other Access Restrictions**

In addition to the access restrictions specified by the PMA, within certain regions there are more fine-grain restrictions.


An access by a Hart that is not permitted by the receiving agent, according to the rules presented in the following subsections,
generates a bus error interrupt. Furthermore, in the case of a read, the destination register of the instruction is not written with
the result of the read.


**15.8.1** **Other** **Agents**


There are other requesters in the system besides processors and the PCIE host. Specifically DMA agents including DMA blocks,
USB and eMMC are allowed to access SRAM, Scratchpad, and both high and low non-M-mode DRAM only if configured by
the SP. There are no other alignment restrictions beyond those enforced by the target regions (e.g. uncacheable must be naturally aligned).


Note that if any of the mentioned requesters attempts an access to an address above the installed DRAM, it will receive a bus
error. Table 15-102 shows the access permissions by requesting agent per memory region.


**Table** **15-102** **Access** **Permissions** **per** **Requesting** **Agent**

















|Region Name|Vault|DMA|Col4|USB|Col6|eMMC|
|---|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|<br> <br>**Vault**|<br>**SPIO**|<br>**PU**|**0 **<br>**(Device)**|**1** <br>**(OTG)**|<br>**R/W**|
|IO Region|Y|Y|N1|N1|N1|N1|
|SP Region|Y|Y|N|N|N|N|
|SCP Region|Y|Y|Y|Y|Y|Y|
|ESR Region|Y|Y|N|N|N|N|
|PCIE Region|Y|Y|N|N|N|N|
|Low M-mode subregion|Y|Y|N|N|N|N|
|Low OS subregion|Y|Y|N2|N2|N2|N2|
|Low memory subregion|Y|Y|Y|Y|Y|Y|
|High M-mode subregion|Y|Y|N|N|N|N|
|High OS subregion|Y|Y|N2|N2|N2|N2|
|High memory subregion|Y|Y|N2|N2|N2|N2|


1. Except the R_PU_SRAM_LO, R_PU_SRAM_MID, R_PU_SRAM_HI subregions.
2. Not accessible unless access is granted by the Service Processor.



**15.** **Esperanto** **Memory** **Map** **Other** **Access** **Restrictions**
**15.8.2** **Mailbox** **Access** **Restrictions**


The system mailbox and associated triggers that can be found in the IO Region have their access limited to the corresponding
owners. The mailboxes allow the various requesting agents to communicate with one another.


Table 15-103 shows each mailbox region and its associated access permissions per requesting agent. The region names are
defined as follows:


MM = master Minion
MX = Maxion
PC = PCIe
SP = Service Processor


**Table** **15-103** **Mailbox** **Access** **Restrictions**







|Region name|SvcProc|Col3|Minion|Col5|Maxion|Col7|PCIe host|Col9|
|---|---|---|---|---|---|---|---|---|
|<br>**Region** **name**|**Rd**|**Wr**|**Rd**|**Wr**|**Rd**|**Wr**|**Rd**|**Wr**|
|R_PU_MBOX_MM_MX|Y|Y|~mprot[1:0]|~mprot[1:0]|Y|Y|N|N|
|R_PU_MBOX_MM_SP|Y|Y|~mprot[1:0]|~mprot[1:0]|N|N|N|N|
|R_PU_MBOX_PC_MM|Y|Y|~mprot[1:0]|~mprot[1:0]|N|N|Y|Y|
|R_PU_MBOX_MX_SP|Y|Y|N|N|Y|Y|N|N|
|R_PU_MBOX_PC_MX|Y|Y|N|N|Y|Y|Y|Y|
|R_PU_MBOX_SPARE|Y|Y|N|N|N|N|N|N|
|R_PU_MBOX_PC_SP|Y|Y|N|N|N|N|Y|Y|


In addition to the mailbox regions, there are also trigger regions as described in Section 15.1.3.2 “Trigger Subregion”. The following four agents can be used to trigger a mailbox transaction: SP, Maxion, Master Minion, PCIe.


For reference, these trigger regions are defined as follows:


**Table** **15-104** **Trigger** **Regions**

|Region|Access|
|---|---|
|R_PU_TRG_MMIN|Master Minion|
|R_PU_TRG_MMIN_SP|Service Processor|
|R_PU_TRG_MAX|Maxion|
|R_PU_TRG_MAX_SP|Service Processor|
|R_PU_TRG_PCIE|PCIe Host|
|R_PU_TRG_PCIE_SP|Service Processor|



**15.8.3** **ESR** **Accesses**


Accesses to addresses in the ESR region that do not correspond to an existing ESR are considered illegal.



**15.** **Esperanto** **Memory** **Map** **Other** **Access** **Restrictions**
**15.8.4** **DRAM** **Accesses**


Accesses to offsets higher than the total amount of DRAM installed in the system are considered illegal. This could result in
either an access fault exception (in Minions) or bus errors (PU DMA agents, Maxion, PCIE, Service Processor). Any access over
32G done by the Service Processor will generate an access fault exception.



**15.** **Esperanto** **Memory** **Map** **Other** **Access** **Restrictions**



## **Appendix A Glossary of Terms**

Table A.1 defines terms that are commonly used throughout this document.


**Table** **A.1** **Glossary** **of** **Terms**






|Mnemonic|Name|Col3|Mnemonic|Name|
|---|---|---|---|---|
|CPU|Central Processing Unit||PC|Program counter|
|CSR|Control and status registers||PCIe|Peripheral Component Interconnect <br>express|
|D-cache|Data cache||PHY|Physical layer interface|
|DDR|Dual data rate||PI|Packed integer|
|eMMC|Embedded multi-media card||PMU|Performance monitoring unit|
|ESR|Esperanto system registers||PPN|Physical page number|
|ETLink|Proprietary Esperanto internal intercon- <br>nect||PS|Packed single|
|FE|Front end||PTE|Page table entry|
|FIFO|First in first out||PTW|Page table walker|
|FLB|Fast local barrier||USB|Universal Serial Bus|
|FLEN|Floating point register length||RISC-V|Reduced Instruction Set Computer, <br>release 5.|
|FMA|Floating point multiply add||SIMD|Single instruction multiple data|
|I2C|Inter-integrated circuit bus||SMBus|System management bus|
|I3C|Inter-integrated circuit bus||SoC|System-on-Chip|
|I-cache|Instruction cache||SPI|Serial peripheral interface|
|IMA|Integer multiply-accumulate||TLB|Translation lookaside buffer|
|IPI|Inter-processor interrupt||UART|Universal asynchronous receiver-trans- <br>mitter|
|JTAG|Joint test action group||||
|L2|Level 2 cache||||
|L3|Level 3 cache||||
|LPDDR|Low power dual data rate||||
|NOC|Network on chip||||





