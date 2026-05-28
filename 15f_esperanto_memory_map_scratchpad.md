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



