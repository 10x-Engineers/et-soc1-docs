### **1 Esperanto SoC Overview**

The Esperanto ET-SoC-1 is a flexible, fast, and efficient inferencing engine for artificial intelligence machine learning (ML)
applications. The ET-SoC-1 is composed of 1,093 general-purpose RISC-V microprocessor cores connected through a meshbased network and to a set of industry-standard interfaces


The chip contains 1,088 in-order ET-Minion cores for ML computes, four out-of-order ET-Maxion cores that may be used for
management tasks, and one simplified ET-Minion core for device management and security functions.


Esperanto’s ET-Minion and ET-Maxion are full 64-bit cores based on the RISC-V architecture. Each ET-Minion core also
includes a wide, fast vector unit that can perform vector and tensor (matrix-based) operations.


The device contains 140 MB of on-die SRAM distributed across the chip and configurable as cache or scratchpad RAM. Each 1
MB block of this SRAM can be configured to operate as a local L2 cache, part of a chip-wide memory-side L3 cache, or as globally accessible scratchpad memory.


A PCI Express Gen4 interface with eight lanes can implement a x4 or x8 interface to a host system, a x4 or x8 interface to a
peripheral device, or a x4 host interface plus a x4 peripheral interface, delivering peak throughput up to 128 Gbps in both directions simultaneously.

#### **1.1 Features**

The Esperanto SoC is composed of the following elements:


   - 1,088 ET-Minion 64-bit RISC-V dual-threaded scalar in-order CPU cores with custom vector/tensor units


   - Four ET-Maxion 64-bit RISC-V single-threaded superscalar out-of-order CPU cores


   - One ET-Minion-based Service Processor


   - A mesh-based network on chip (NoC) operating as the top-level interconnect


   - Sixteen 16-bit LPDDR4X controllers operating at up to 4,266 megatransfers/sec (133 Gbytes/s)


   - An 8-lane PCI Express 4.0 interface operating at speeds up to 25.78 Gbits/sec per lane that supports Root Complex,
Endpoint, and dual-mode operation


   - A bootable eMMC flash memory interface


   - A USB2 OTG interface that can act as a host or device

   - Several serial interfaces: SMBus/I [2] C (2), I3C (1), SPI (1), UART (2)


   - Two debug interfaces: a second device-only USB 2.0 interface and a dedicated JTAG port



**1.** **Esperanto** **SoC** **Overview** **SoC** **Hierarchy**
#### **1.2 SoC Hierarchy**

The ET-Minion core is the base computing component of the ET-SoC-1 device. Each ET-Minion core contains an eight-lane
vector unit and 4 KB of dedicated data cache.


A _Neighborhood_ consists of eight ET-Minion cores and 32 KB of shared instruction cache.A set of four Neighborhoods is then
grouped into a Shire. Therefore, each shire has 32 ET-Minion cores. Each Shire also contains 4 MB of shared L2 cache.


A _Minion Shire_ consists of four Neighborhoods, a four-bank 4 MB shared L2/L3 cache, a _mesh stop_ interface to the mesh-based
network on chip (NoC), and a crossbar switch that interconnects these elements of the Shire.


The ET-SoC-1 contains 34 Minion Shires for a total of 1,088 ET-Minion cores. Typically, 32 Minion Shires operate in parallel as
the _Compute Array_ with one other Minion Shire operating as a _Management Shire_, but this is just a matter of software convention; all Minion Shires are the same.


The _PCI Shire_ contains two independent PCI Express controllers and an 8-lane PCIe physical interface. The _I/O Shire_ contains
a _Maxion Neighborhood_ consisting of four ET-Maxion cores, another 4 MB shared L2/L3 cache, a _Service Processor_ with its own
ROM and 1 MB scratchpad SRAM, a hardware _Root of Trust_, and a variety of other industry-standard interfaces such as USB,
I2C, SPI, and UARTs.


Figure 1-1 shows a hierarchical block diagram of the ET-SoC-1 processor. The following subsections provide more detail on
each block in the diagram.



**1.** **Esperanto** **SoC** **Overview** **SoC** **Hierarchy**


Minion Core





































**Figure** **1-1** **Esperanto** **SoC** **Hierarchy**

For more information on the hardware architecture of the ET-SoC-1, refer to the _ET-SoC-1 Data Book_ .



**1.** **Esperanto** **SoC** **Overview** **ET-Minion** **Privileged** **Architecture**
#### **1.3 ET-Minion Privileged Architecture**

The ET-Minion core implements a variant of the RISC-V machine and supervisor ISA v1.11. The deviations from the specification are listed below:

 - The ET-Minion cores do not follow the performance counter specification of the RISC-V privileged spec. The ET-SoC-1
implements all counters provided by RISC-V, but they have been moved to a PMU unit shared across 8 ET-Minion cores.
This was done for both power and area (and the belief that riscv was overprescribing in this area). The PMU must be
enabled with an ESR write. This means that when not enabled, all counters will return a value of zero.


The second implication is that the counters are actually shared, and they can be configured in sharing mode. This provides
for the ability to count both the events of a single ET-Minion or the sum-of-events of all eight ET-Minions. The most
visible impact is that the minstret register will always return 0. Instead, a CSR read from the PMU specifically configured
with the RETIRED_INST0/1 event is required to actually obtain the retired instruction counter.

 - The minstret and mcycle CSRs, and by extension the instret and cycle CSRs, always return 0, when accessing them is
permitted in the current execution mode. In their place, software must program the RETIRED_INST0/1 and MCYCLES
events instead.

 - The _satp_ CSR is shared between all harts of a core.


Additionally the ET-Minion core implements some custom privileged extensions as described in the following sections.


The ET-Minion core defines the following behavior that is UNSPECIFIED in the RISC-V spec:

 - The value written into the mtvec and stvec CSRs must be aligned to 4 KB (12 low order bits set to zero).

 - Executing WFI in U-mode causes an illegal instruction exception always.

 - When MSTATUS.TW is 1, then executing WFI in S-mode causes an illegal instruction exception always.


**1.3.1** **Exceptions** **and** **Interrupts**


Following the RISC-V privileged specification, each Minion hart implements the scause and mcause CSRs. When a trap is
taken into M-mode, mcause is written with a code indicating the event that caused the trap. Similarly, when a trap is taken into
S-mode, scause is written with a code indicating the event that caused the trap. The event encodings are the same for mcause
and scause: the most significant bit is set if the trap was caused by an interrupt, and the rest of the register contains a code identifying the last exception. Table 1-1 shows the encoding of interrupts and exceptions in mcause and scause, with the Esperantospecific codes in blue color:


**Table** **1-1** **ET-SoC-1** **Exceptions** **and** **Interrupts**


|Interrupt|Exception Code|Description|
|---|---|---|
|1|0|User software interrupt (USI)|
|1|1|Supervisor software interrupt (SSI)|
|1|3|Machine software interrupt (MSI)|
|1|4|User timer interrupt (UTI)|
|1|5|Supervisor timer interrupt (STI)|
|1|7|Machine timer interrupt (MTI)|
|1|8|User external interrupt (UEI)|
|1|9|Supervisor external interrupt (SEI)|
|1|11|Machine external interrupt (MEI)|
|1|16|Bad IPI redirect interrupt (MBAD_RED). This bit is RW.|



**1.** **Esperanto** **SoC** **Overview** **ET-Minion** **Privileged** **Architecture**

**Table** **1-1** **ET-SoC-1** **Exceptions** **and** **Interrupts** **(Continued)**

|Interrupt|Exception Code|Description|
|---|---|---|
|1|19|Instruction cache ECC counter overflow interrupt (MIECO). This bit is RO. The <br>pending interrupt can be cleared by writing to the I-cache ESRs.|
|1|23|Bus error interrupt (BUS_ERROR). This bit is RW.|
|0|0|Instruction address misaligned|
|0|1|Instruction access fault|
|0|2|Illegal instruction|
|0|3|Breakpoint|
|0|4|Load address misaligned|
|0|5|Load access fault|
|0|6|Store/AMO address misaligned|
|0|7|Store/AMO access fault|
|0|8|Environment call from U-mode|
|0|9|Environment call from S-mode|
|0|11|Environment call from M-mode|
|0|12|Instruction page fault|
|0|13|Load page fault|
|0|15|Store/AMO page fault|
|0|25||
|0|26|Instruction ECC error|
|0|27|Load split-page fault|
|0|28|Store split-page fault|
|0|30|M-code emulation|



If multiple exceptions and/or interrupts occur at the same time, the decreasing priority order of the following table indicates
which trap is taken and reported in mcause/scause:


**Table** **1-2** **Exception** **Priority** **Order**


|Priority|Exception Code|Description|
|---|---|---|
|1st||Interrupts (see discussion below for detailed priority)|
|2nd|3|Instruction address breakpoint|
|3rd|12|Instruction page fault|
|4th<br> <br>|1 <br>25<br>26|Instruction access fault<br>Instruction bus error<br>Instruction ECC error|
|5th<br> <br> <br> <br>|2 <br>0 <br>8, 9, 11<br>3 <br>3|Illegal instruction (true illegal opcode)<br>Instruction address misaligned<br>Environment call<br>Environment break<br>Load/Store/AMO address breakpoint|



**1.** **Esperanto** **SoC** **Overview** **ET-Minion** **Privileged** **Architecture**

**Table** **1-2** **Exception** **Priority** **Order** **(Continued)**






|Priority|Exception Code|Description|
|---|---|---|
|6th|30|M-code emulation|
|7th|2|Illegal instruction (unknown CSR, permission errors, disabled units, etc.)|
|8th|6 <br>4|Store/AMO address misaligned <br>Load address misaligned|
|9th|28<br>27|Store split-page fault <br>Load split-page fault|
|10th|15<br>13|Store/AMO page fault <br>Load page fault|
|11th|7 <br>5|Store/AMO access fault <br>Load access fault|



Multiple simultaneous interrupts destined for different privilege modes are handled in decreasing order of destined privilege
mode. Multiple simultaneous interrupts destined for the same privilege mode are handled in the following decreasing priority
order: MEI, MSI, MTI, SEI, SSI, STI, UEI, USI, UTI, MBAD_RED, MIECO, BUS_ERROR.


NOTE: Instruction address breakpoints have the same cause value as, but different priority than, data address breakpoints
(a.k.a. watchpoints) and environment break exceptions (which are raised by the EBREAK instruction).


NOTE: Illegal instruction traps can be generated for different reasons with different priority. For example, when accessing a
CSR that does not exist, or when executing an M-mode instruction in U-mode (or accessing an M-mode CSR in S-mode), or
when executing a floating-point instruction with a misconfigured rounding-mode has lower priority than a "true" illegal
instruction (i.e., an opcode that does not exist in the ISA).


Note that AMOs must be naturally aligned, so an AMO that crosses a page boundary raises an access fault instead of a splitpage fault.


**1.3.2** **Hardware** **Performance** **Counters**


The Esperanto SoC includes a hardware performance-monitoring facility that is exposed to the harts via the following M-mode
CSRs: mcycle, minstret, mhpmcounter3-mhpmcounter31, and mhpmevent3-mhpmevent31 (see also the RISC-V privileged
architecture spec for more details on the meaning of these CSRs).


In the current PMU, the neighborhood implements only twelve counters. Six of these counters are shared by all even-numbered
harts in the neighborhood (i.e., the 1st thread of each Minion), and six counters are shared by all odd-numbered harts in the
neighborhood (i.e., the 2nd thread of each Minion). So, each hart can access only six counters, via mhpmcounter3 mhpmcounter8. The mcycle, minstret, and mhpmcounter9 - mhpmcounter31 CSRs are all tied to 0.


The event selector CSRs, mhpmevent3-mhpmevent31, control which event causes the corresponding counter to increment.
Similar to the counters, event selectors mhpmevent3-mhpmevent8 are programmable, and mhpmevent9 - mhpmevent31 are
tied to 0.


The first four counters, mhpmcounter3-mhpmcounter6 can be programmed to count Minion-related events, by writing an
appropriate event identifier in the corresponding event selector register, mhpmevent3 - mhpmevent6. The counters are incremented by any of the configured events of any of the harts that share the counter, i.e., the counter will count the union of all
events among the harts that share it. Up to 32 Minion-related events can be configured in mhpmevent3 - mhpmevent6 as
shown below:



**1.** **Esperanto** **SoC** **Overview** **ET-Minion** **Privileged** **Architecture**


**Table** **1-3** **ET-SoC-1** **Hardware** **Performance** **Counters**


|Value|Name|Meaning|
|---|---|---|
|0|NONE|No event programmed|
|1|CYCLES|Number of clock cycles executed by the core|
|2|RETIRED_INST0|An instruction retired by thread 0 of the core|
|3|RETIRED_INST1|An instruction retired by thread 1 of the core|
|4|BRANCHES0|A branch was taken by thread 0 of the core|
|5|BRANCHES1|A branch was taken by thread 1 of the core|
|6|DCACHE_ACCESS0|A load or store operation by thread 0 of the core accessed the data <br>cache (hit or miss). This does not include tensor operations, cache man- <br>agement operations, etc.|
|7|DCACHE_ACCESS1|A load or store operation by thread 1 of the core hit accessed the data <br>cache (hit or miss). This does not include tensor operations, cache man- <br>agement operations, etc.|
|8|DCACHE_MISSES0|A load or store operation by thread 0 of the core missed in the data <br>cache. This does not include tensor operations, cache management <br>operations, etc.|
|9|DCACHE_MISSES1|A load or store operation by thread 1 of the core missed in the data <br>cache. This does not include tensor operations, cache management <br>operations, etc.|
|10|L2_MISS_REQ|The data cache sent a miss request to the L2 cache|
|11|L2_MISS_REQ_REJ|The L2 cache rejected a miss request by the data cache|
|12|L2_EVICT_REQ|The data cache sent an evict request to the L2 cache|
|13|L2_EVICT_REQ_REJ|The L2 cache rejected an evict request by the data cache|
|14|TL_INST|Started execution of a tensor load instruction|
|15|TL_OPS|A tensor load sent a request to the L2 cache|
|16|TS_INST|Started execution of a tensor store instruction|
|17|TS_OPS|A tensor store sent a request to the L2 cache|
|18|TFMA_WAIT_TENB|Number of cycles a TensorFMA operation that is paired with a Tensor- <br>LoadB is blocked waiting for data from the L2 cache|
|19|TIMA_OPS|Started execution of a micro-operation generated by a TensorIMA8A32 <br>instruction|
|20|TXFMA_3216_OPS|Retired a micro-operations generated by a TensorFMA16A32 instruction|
|21|TXFMA_32_OPS|Retired a floating-point instruction (packed or scalar), or an integer multi- <br>plication instruction, or a micro-operation generated by a TensorFMA32 <br>instruction|
|22|TXFMA_INT_OPS|Retired a packed integer instruction, or an integer to floating-point con- <br>version instruction (scalar or packed), or a micro-operation generated by <br>an integer TensorQuant instruction|
|23|TRANS_OPS|Retired a micro-operation generated by a transcendental instruction|



**1.** **Esperanto** **SoC** **Overview** **ET-Minion** **Privileged** **Architecture**

**Table** **1-3** **ET-SoC-1** **Hardware** **Performance** **Counters** **(Continued)**

|Value|Name|Meaning|
|---|---|---|
|24|SHORT_OPS|Retired a packed integer instruction, or a micro-operation generated by a <br>TensorFMA32 instruction|
|25|MASK_OPS|Retired a mask instruction|
|26|TFMA_INST|Started execution of a TensorFMA instruction|
|27|TREDUCE_INST|Started execution of a tensor reduction instruction|
|28|TQUANT_INST|Started execution of a TensorQuant instruction|
|29 - 31|N/A|Reserved event|



NOTE: For example, if hart 0 and hart 2 both set _mhpmevent3_ to RETIRED_INST0, then _mhpmcounter3_ of both harts will
report the sum of the instructions retired in both harts. Similarly, if hart 1 sets _mhpmevent4_ to RETIRED_INST1 and hart 3 sets
_mhpmevent4_ to CYCLES, then _mhpmcounter4_ will be incremented on every cycle that hart 1 is executing and whenever hart 3
retires an instruction.


Regardless of whether a hart has configured an event or not, all even numbered harts in a neighborhood will read the same
value from mhpmcounters3…6, and all odd numbered harts in a neighborhood will read the same value—though different
from the even numbered harts in a neighborhood—when they read mhpmcounters3…6. It is the responsibility of the programmer to configure appropriate events into _mhpmevent3_ - _mhpmevent6_ across the harts that share _mhpmcounter3_ - _mhpmcounter6_
such that the union of events makes sense.


The last two counters, _mhpmcounter7_ - _mhpmcounter8_, can be programmed to count neighborhood-related events, by writing
an appropriate event identifier in the corresponding event selector register, _mhpmevent7_ - _mhpmevent8_ . When multiple harts
program different events for a counter, the counter will count the events programmed by the hart with the lower mhartid. Up to
32 neighborhood-related events can be configured in _mhpmevent7_ - _mhpmevent8_ as shown below:


**Table** **1-4** **Neighborhood-Related** **Events** **on** **mhpmevent7** **and** **mhpmevent8**


|Value|Name|Meaning|
|---|---|---|
|0|NONE|No event programmed|
|1||Any Minion sends an ET Link request|
|2||Any Minion receives an ET Link response|
|3||A cooperative load request is sent|
|4||An inter-neighborhood cooperative load request is sent|
|5||A cooperative load response is received|
|6||A cooperative store request is sent|
|7||A cooperative store response is received|
|8||Any Minion sends a request to the Icache|
|9||Any Minion receives a response from the Icache|
|10||Any Minion sends a request to the PTW|
|11||Any Minion receives a response from the PTW|
|12||A message is sent between Minions through the FLN|
|13||The Icache sends an ET Link request|
|14||The Icache receives an ET Link response|
|15||The Icache sends a request to the L1 data SRAM|



**1.** **Esperanto** **SoC** **Overview** **USB** **and** **DMA** **Peripheral** **Address** **Relocation**

**Table** **1-4** **Neighborhood-Related** **Events** **on** **mhpmevent7** **and** **mhpmevent8** **(Continued)**

|Value|Name|Meaning|
|---|---|---|
|16||The Icache receives a response from the L1 data SRAM|
|17||Any PTW sends an ET Link request|
|18||Any PTW receives an ET Link response|
|19|N/A|Reserved event|
|20|N/A|Reserved event|
|21||An ET Link request is pushed into the intermediate FIFO|
|22||An ET Link request is pushed into any of the BANK/UC FIFOs|
|23||An ET Link response is received from the SC/UC input|
|24-31|N/A|Reserved event|



For example, if hart 0 and hart 2 both set _mhpmevent7_ to event X, then _mhpmcounter7_ of both harts will report the number of
times event X occurs. If hart 1 sets _mhpmevent4_ to event X, and hart 3 sets _mhpmevent4_ to event Y, then _mhpmcounter4_ of both
harts will report the number of times event X occurs. It is the responsibility of the programmer to configure appropriate events
into _mhpmevent7_ - _mhpmevent8_ across the harts that share _mhpmcounter7_ - _mhpmcounter8_ .

#### **1.4 USB and DMA Peripheral Address Relocation**

The address relocation module is a simple look-up table to expand the addressability of the USB0 and USB1 ports, as well as the
DMA controllers (SPIO and PU).


Software can program the look-up table entries to relocate regions in the original address space to different regions in the larger
address space, as shown in Figure 1-2. Note this does not actually increase the size of the original address space. Rather it
expands the addressability of third-party IP that has a fixed 32-bit address to enable addressing the entire ET-SoC-1 40-bit
address space.


In the example below, the 32-bit address space is divided into sixteen segments. The ET-SoC-1 allows up to four independent
instances of the address relocation module to expand the addressability of the two standalone DMAs (SPIO and PU), USB2
OTG, and USB2 Device DMA interfaces. Each of these instances can be mapped anywhere within the 40-bit address space as
shown. The green areas represent the other segments of the 40-bit address space.



**1.** **Esperanto** **SoC** **Overview** **USB** **and** **DMA** **Peripheral** **Address** **Relocation**


40-bit Address Space


**Figure** **1-2** **Remapping** **32-Bit** **Address** **Space** **to** **40-bit** **Address** **Space**

In addition to relocation functionality, the address relocation module also provides registers for reporting and clearing error
interrupts on an AXI bus.


**1.4.1** **Relocation** **Block** **Structure**


The address relocation module consists of a 16 entry look-up table with 12-bit entries. The lookup-table can be indexed by a 4bit input value used to select one of the 16 entries. The structure then outputs the resulting 12-bit entry selected by the index.
These 12 address relocation bits replace the 4-bits in the original address used for the lookup, plus 8-bits that are used to
expand the address from 32-bits to 40-bits.


**1.4.2** **Address** **Relocation** **Registers**


This section describes the address relocation registers. As stated above, there are three sets of address relocation registers, one
each for the USB0, USB1, and DMA blocks. As such, the offsets shown for each register below are relative to the base addresses
in Table 1-5.


**Table** **1-5** **Address** **Relocation** **Register** **Base** **Addresses**

|Address Space|Starting Address|Ending Address|Segment Size|
|---|---|---|---|
|R_PU_USB0_RELOC|0x00_1200_8000|0x00_1200_8FFF|4K|
|R_PU_USB1_RELOC|0x00_1200_9000|0x00_1200_9FFF|4K|
|R_PU_DMA_RELOC|0x00_1200_A000|0x00_1200_AFFF|4K|
|R_SP_DMA_RELOC|0x00_5405_8000|0x00_5405_8FFF|4K|



For more information, refer to Section 15.1.2.10 “Peripheral Subregion — USB0 Relocation Address Space
(R_PU_USB0_RELOC)”.



**1.** **Esperanto** **SoC** **Overview** **Memory** **Shire**
**1.4.3** **Register** **Access** **Restrictions**


The relocation registers should not be written while they are in use by the source of the original (non-relocated) address. There
is no hardware to enforce this restriction, so it must be enforced by software. Note that the clock domain of the APB3 bus may
be different from the clock domain of the original or relocated address. Thus, violating this limitation can result in metastability
and undefined behavior.

#### **1.5 Memory Shire**

The ET-SoC-1 contains eight Memory Shires (Memshires), four on one side of the device (west side) and four on the other side
(east side). Each Memshire is connected to two memory controllers that each have a 16-bit LPPDR4X channel. These 16 channels total are connected to four external LPDDR4X memory chips, each of which supports four 16-bit LPPDR4X channels (64b
per LPDDR4X chip).

#### **1.6 Process, Voltage, and Temperature Monitoring**

The ET-SoC-1 contains the following on-die monitors.


     - Process Detector (PD)


     - Temperature Sensor (TS)


     - Voltage Monitor (VM)


These monitors have been place at strategic locations around the die and are used during testing and normal operations. These
sensors interface to one of five PVT controllers.


The on-die monitors have been instantiated as follows:


     - Process Detector: 36 sensors. 1 PD in each minion/IO-Shire to measure process variation (OCV).


     - Temperature Sensor: 36 sensors. 1 TS in each minion/IO Shire to measure temp at same location as PD/VM.


     - Voltage Monitor: 8 sensors. 8x VM blocks contain up to 16 remote sense points each (128 total points).


To manage the number of sensors required, five PVT controllers have been instantiated. Each of these controllers resides in the
I/O Shire block in Figure 1-9 and can monitor up to 8x PD, 8x TS, and 2x VM.


These sensors are distributed throughout the die as shown in Figure 1-9.



**1.** **Esperanto** **SoC** **Overview** **Process,** **Voltage,** **and** **Temperature** **Monitoring**


**Figure** **1-3** **Voltage,** **Temperature,** **and** **Process** **Monitors** **in** **the** **ET-SoC-1**

The PVT controllers are mapped to the SoC address space as shown in Table 1-6.


**Table** **1-6** **PVT** **Controller** **Implementation** **in** **the** **ET-SoC-1**


















|Monitor Type|Col2|Col3|Controller|Starting Address in<br>Memory Map|Region Size|
|---|---|---|---|---|---|
|**Process** <br>**Detectors**|**Temperature** <br>**Sensors**|**Voltage** <br>**Monitors**|**Voltage** <br>**Monitors**|**Voltage** <br>**Monitors**|**Voltage** <br>**Monitors**|
|0 - 7|0 - 7|0 - 1|PVT 0|0x00_5400_0000|64K|
|8 - 15|8 - 15|2 - 3|PVT 1|0x00_5401_0000|64K|
|16 - 23|16 - 23|4 - 5|PVT 2|0x00_5402_0000|64K|
|24 - 31|24 - 31|6 - 7|PVT 3|0x00_5403_0000|64K|
|32 - 35|32 - 35|N/A|PVT 4|0x00_5404_0000|64K|



