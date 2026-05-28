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



