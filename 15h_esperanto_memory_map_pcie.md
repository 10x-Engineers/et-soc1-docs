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



**15.5.6** **PCIe** **—** **PCIe** **1** **DBI** **Slave** **Register** **Address** **Space** **(R_PCIE1_DBI_SLV)**


The PCIe 1 DBI slave space is identical to the PCIe 0 DBI slave space described in the previous section. All registers are the
same and reside at all the same offsets relative to the base. The only difference is the starting base address. For PCIe 1 DBI slave
space, the starting address is 0x7F_0000_0000.


This differs from the PCIe 0 DBI address space, which started at 0x7E_8000_0000 as described above. Refer to Section
15.5.5 “PCIe — PCIe 0 DBI Slave Register Address Space (R_PCIE0_DBI_SLV)” for more information.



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

