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




**15.4.1.1** **Hart** **ESR** **Register** **Address** **Encoding**


This region is available in debug mode only and is not accessible during normal operation. As such, the registers are not
described here.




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


















|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0080|64|M|icache_err_log_info. Instruction cache error log info regis- <br>ter. The format of this register depends on the type of error <br>being captured as defined by bits 2:0 of the <br>icache_err_log_ctl register above. If bits 0 or 1 of this field <br>are set, this register captures single or double bit errors in <br>the format described below. In this case the register for- <br>mat is the same for both types of errors. If bit 2 of this reg- <br>ister is set, ECC saturation counter errors are counted and <br>captured in a different format. This register can only be <br>used in master mode (address bits 31:30 = 11).|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0088|64|M|icache_err_log_address. Instruction cache error log <br>address register.This register contains the physical <br>address (PA) associated with the error if it is available. <br>This register can only be used in master mode (address <br>bits 31:30 = 11).|
|NEIGHx_ESR <br>(4 MB)|0x01_C01x_0090|64|M|icache_sbe_dbe_counts. Icache SBE/DBE count status <br>register. Single bit errors (SBE) are corrected so that, in <br>general, normal processing should occur. Double-bit <br>errors (DBE) cannot be corrected. The SBE/DBEs <br>responses are one per ECC protection, so there is one <br>error bit per dword in the cache line (8-bits). The SBE <br>counter is 8 bits and saturates at 255, whereas the DBE <br>counter is 3 bits and saturates at 7. This register can only <br>be used in master mode (address bits 31:30 = 11).|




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


















|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0090|64|M|ipi_trigger. IPI trigger ESR. This register allows each of the <br>64 harts in a Shire to generate an inter-processor interrupt. <br>This register is encoded as follows:<br>Bit 0: Minion 0 Hart 0 <br>Bit 1: Minion 0 Hart 1 <br>......<br>Bit 62: Minion 31 Hart 0 <br>Bit 63: Minion 31 Hart 1|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_Cxy4_0098|64|M|ipi_trigger_clear. IPI trigger clear ESR. This register allows <br>each of the 64 harts in a Shire to clear an inter-processor <br>interrupt. This register is encoded as follows:<br>Bit 0: Minion 0 Hart 0 <br>Bit 1: Minion 0 Hart 1 <br>......<br>Bit 62: Minion 31 Hart 0 <br>Bit 63: Minion 31 Hart 1|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_00C0|64|U|credinc0. Fcc credit counter 0 ESR. Writing to the lower 32 <br>bits of this register causes the system to atomically incre- <br>ment the credit0 register for all thread 0s indicated by the <br>bits set in this register. This register is encoded as follows. <br>Bits 63:32 are reserved:<br>Bit 0: Minion 0 Hart 0 <br>Bit 1: Minion 1 Hart 0 <br>......<br>Bit 30: Minion 30 Hart 0 <br>Bit 31: Minion 31 Hart 0|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_00C8|64|U|credinc1. Fcc credit counter 1 ESR. Writing to the lower 32 <br>bits of this register causes the system to atomically incre- <br>ment the credit1 register for all thread 0s indicated by the <br>bits set in this register. This register is encoded as follows. <br>Bits 63:32 are reserved:<br>Bit 0: Minion 0 Hart 0 <br>Bit 1: Minion 1 Hart 0 <br>......<br>Bit 30: Minion 30 Hart 0 <br>Bit 31: Minion 31 Hart 0|
|SHIRE_OTHER_ESR<br>(Continued)|0x01_0xy4_00D0|64|U|credinc2. Fcc credit counter 2 ESR. Writing to the lower 32 <br>bits of this register causes the system to atomically incre- <br>ment the credit2 register for all thread 1s indicated by the <br>bits set in this register. This register is encoded as follows. <br>Bits 63:32 are reserved:<br>Bit 0: Minion 0 Hart 1 <br>Bit 1: Minion 1 Hart 1 <br>......<br>Bit 30: Minion 30 Hart 1 <br>Bit 31: Minion 31 Hart 1|


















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


















|Region Name|Starting Address|Width|Privilege<br>Level|Description|
|---|---|---|---|---|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_002A0|64|SP|ddrc_perfmon_p0_qual. Bits 63:0 store the 64-bit perfor- <br>mance counter 0 qualifier.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_02A8|64|SP|ddrc_perfmon_p1_qual. Bits 63:0 store the 64-bit perfor- <br>mance counter 1 qualifier.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_02B0|64|SP|ddrc_perfmon_p0_qual2. Bits 63:0 store the 64-bit perfor- <br>mance counter 0 qualifier 2.|
|MEMSHIRE_ESR<br>(Continued)|0x01_Bxy0_02B8|64|SP|ddrc_perfmon_p1_qual2. Bits 63:0 store the 64-bit perfor- <br>mance counter 1 qualifier 2.|



