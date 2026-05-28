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

