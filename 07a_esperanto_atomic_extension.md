### **7 Esperanto Atomic Extension**

The Esperanto ET-SoC-1 requires memory operations, including atomics, that can work both on a “local” level (the L2 cache in
each shire) as well as a global, visible-to-all level, such as the L3, L2 scratchpad, or main memory. Since neither feature can be
encoded with the standard “A” extension defined in the RISC-V spec, the ET-SoC-1 incorporates custom instructions that support the necessary Minion requirements.


The list of atomic operators mimics the RISC-V versions, but are extended to support global and local versions as well as 256bit F-registers.


Some memory regions do not permit atomic operations, or permit only some variant of atomic operations. For more information, refer to Section 15.7 “Physical Memory Attributes”.

#### **7.1 Atomic Instruction Descriptions**

Table 7-1 shows a list of Esperanto atomic instructions.


**Table** **7-1** **Definition** **of** **Atomic** **Instructions**


|Instruction Mnemonic|Description|
|---|---|
|AMOADDG.D|Global atomic 64-bit addition operation between the value in integer register 'rs2' and the value <br>in the memory address pointed by integer register 'rs1'. The original value in memory is returned <br>in integer register 'rd'.|
|AMOADDG.W|Global atomic 32-bit addition operation between the value in integer register 'rs2' and the value <br>in the memory address pointed by integer register 'rs1'. The original value in memory is <br>returned in integer register 'rd'.|
|AMOADDL.D|Local atomic 64-bit addition operation between the value in integer register 'rs2' and the value in <br>the memory address pointed by integer register 'rs1'. The original value in memory is returned in <br>integer register 'rd'.|
|AMOADDL.W|Local atomic 32-bit addition operation between the value in integer register 'rs2' with and value <br>in the memory address pointed by integer register 'rs1'. The original value in memory is <br>returned in integer register 'rd'.|
|AMOANDG.D|Global atomic 64-bit and operation between the value in integer register 'rs2' and the value in <br>the memory address pointed by integer register 'rs1'. The original value in memory is returned <br>in integer register 'rd'.|
|AMOANDG.W|Global atomic 32-bit and operation between the value in integer register 'rs2' and the value in <br>the memory address pointed by integer register 'rs1'. The original value in memory is returned <br>in integer register 'rd'.|
|AMOANDL.D|Local atomic 64-bit logical AND operation between the value in integer register 'rs2' and the <br>value in the memory address pointed by integer register 'rs1'. The original value in memory is <br>returned in integer register 'rd'.|
|AMOANDL.W|Local atomic 32-bit logical AND operation between the value in integer register 'rs2' and the <br>value in the memory address pointed by integer register 'rs1'. The original value in memory is <br>returned in integer register 'rd'.|
|AMOMAXG.D|Global atomic 64-bit maximum operation between the value in integer register 'rs2' and the <br>value in the memory address pointed by integer register 'rs1'. The original value in memory is <br>returned in integer register 'rd'.|






|Instruction Mnemonic|Description|
|---|---|
|AMOMAXG.W|Global atomic 32-bit maximum operation between the value in integer register 'rs2' and the <br>value in the memory address pointed by integer register 'rs1'. The original value in memory is <br>returned in integer register 'rd'.|
|AMOMAXL.D|Local atomic 64-bit maximum operation between the value in integer register 'rs2' and the value <br>in the memory address pointed by integer register 'rs1'. The original value in memory is returned <br>in integer register 'rd'.|
|AMOMAXL.W|Local atomic 32-bit maximum operation between the value in integer register 'rs2' and the value <br>in the memory address pointed by integer register 'rs1'. The original value in memory is <br>returned in integer register 'rd'.|
|AMOMAXUG.D|Global atomic 64-bit unsigned maximum operation between the value in integer register 'rs2' <br>and the value in the memory address pointed by integer register 'rs1'. The original value in <br>memory is returned in integer register 'rd'.|
|AMOMAXUG.W|Global atomic 32-bit unsigned maximum operation between the value in integer register 'rs1' <br>and the value in the memory address pointed by integer register 'rs2'. The original value in <br>memory is returned in integer register 'rd'.|
|AMOMAXUL.D|Local atomic 64-bit unsigned maximum operation between the value in integer register 'rs2' and <br>the value in the memory address pointed by integer register 'rs1'. The original value in memory <br>is returned in integer register 'rd'.|
|AMOMAXUL.W|Local atomic 32-bit unsigned maximum operation between the value in integer register 'rs2' and <br>the value in the memory address pointed by integer register 'rs1'. The original value in memory <br>is returned in integer register 'rd'.|
|AMOMING.D|Global atomic 64-bit minimum operation between the value in integer register 'rs2' and the value <br>in the memory address pointed by integer register 'rs1'. The original value in memory is returned <br>in integer register 'rd'.|
|AMOMING.W|Global atomic 32-bit minimum operation between the value in integer register 'rs2' and the value <br>in the memory address pointed by integer register 'rs1'. The original value in memory is returned <br>in integer register 'rd'.|
|AMOMINL.D|Local atomic 64-bit minimum operation between the value in integer register 'rs2' and the value <br>in the memory address pointed by integer register 'rs1'. The original value in memory is returned <br>in integer register 'rd'.|
|AMOMINL.W|Local atomic 32-bit minimum operation between the value in integer register 'rs2' with and value <br>in the memory address pointed by integer register 'rs1'. The original value in memory is returned <br>in integer register 'rd'.|
|AMOMINUG.D|Local atomic 64-bit unsigned minimum operation between the value in integer register 'rs2' and <br>the value in the memory address pointed by integer register 'rs1'. The original value in memory <br>is returned in integer register 'rd'.|
|AMOMINUG.W|Global atomic 32-bit unsigned minimum operation between the value in integer register 'rs2' and <br>the value in the memory address pointed by integer register 'rs1'. The original value in memory <br>is returned in integer register 'rd'.|
|AMOMINUL.D|Local atomic 64-bit unsigned minimum operation between the value in integer register 'rs2' and <br>the value in the memory address pointed by integer register 'rs1'. The original value in memory <br>is returned in integer register 'rd'.|
|AMOMINUL.W|Local atomic 32-bit unsigned minimum operation between the value in integer register 'rs2' and <br>the value in the memory address pointed by integer register 'rs1'. The original value in memory <br>is returned in integer register 'rd'.|






|Instruction Mnemonic|Description|
|---|---|
|AMOORG.D|Global atomic 64-bit or operation between the value in integer register 'rs2' and the value in the <br>memory address pointed by integer register 'rs1'. The original value in memory is returned in <br>integer register 'rd'.|
|AMOORG.W|Global atomic 32-bit or operation between the value in integer register 'rs2' and the value in the <br>memory address pointed by integer register 'rs1'. The original value in memory is returned in <br>integer register 'rd'.|
|AMOORL.D|Local atomic 64-bit logical OR operation between the value in integer register 'rs2' and the value <br>in the memory address pointed by integer register 'rs1'. The original value in memory is returned <br>in integer register 'rd'.|
|AMOORL.W|Local atomic 32-bit logical OR operation between the value in integer register 'rs2' and the value <br>in the memory address pointed by integer register 'rs1'. The original value in memory is returned <br>in integer register 'rd'.|
|AMOSWAPG.D|Global atomic 64-bit swap operation between the value in integer register 'rs2' and the value in <br>the memory address pointed by integer register 'rs1'.|
|AMOSWAPG.W|Global atomic 32-bit swap operation between the value in integer register 'rs2' and the value in <br>the memory address pointed by integer register 'rs1'.|
|AMOSWAPL.D|Local atomic 64-bit swap operation between the value in integer register 'rs2' and the value in <br>the memory address pointed by integer register 'rs1'.|
|AMOSWAPL.W|Local atomic 32-bit swap operation between the value in integer register 'rs2' and the value in <br>the memory address pointed by integer register 'rs1'.|
|AMOXORG.D|Global atomic 64-bit XOR operation between the value in integer register 'rs2' and the value in <br>the memory address pointed by integer register 'rs1'. The original value in memory is returned in <br>integer register 'rd'.|
|AMOXORG.W|Global atomic 32-bit XOR operation between the value in integer register 'rs2' and the value in <br>the memory address pointed by integer register 'rs1'. The original value in memory is returned in <br>integer register 'rd'.|
|AMOXORL.D|Local atomic 64-bit logical XOR operation between the value in integer register 'rs2' and the <br>value in the memory address pointed by integer register 'rs1'. The original value in memory is <br>returned in integer register 'rd'.|
|AMOXORL.W|Local atomic 32-bit logical XOR operation between the value in integer register 'rs2' and the <br>value in the memory address pointed by integer register 'rs1'. The original value in memory is <br>returned in integer register 'rd'.|
|FAMOADDG.PI|Global atomic packed 32-bit addition operation between the values in float point register 'fd' and <br>the values in the memory addresses pointed by a base address in the integer register 'rs2' and <br>the indices in the float point register 'fs1'.|
|FAMOADDL.PI|Local atomic packed 32-bit addition operation between the values in float point register 'fd' and <br>the values in the memory addresses pointed by a base address in the integer register 'rs2' and <br>the indices in the float point register 'fs1'.|
|FAMOANDG.PI|Global atomic packed 32-bit and operation between the values in float point register 'fd' and the <br>values in the memory addresses pointed by a base address in the integer register 'rs2' and the <br>indices in the float point register 'fs1'.|
|FAMOANDL.PI|Local atomic packed 32-bit and operation between the values in float point register 'fd' and the <br>values in the memory addresses pointed by a base address in the integer register 'rs2' and the <br>indices in the float point register 'fs1'.|






|Instruction Mnemonic|Description|
|---|---|
|FAMOMAXG.PI|Global atomic packed 32-bit integer maximum operation between the values in float point regis- <br>ter 'fd' and the values in the memory addresses pointed by a base address in the integer register <br>'rs2' and the indices in the float point register 'fs1'.|
|FAMOMAXG.PS|Global atomic packed 32-bit floating point maximum operation between the values in float point <br>register 'fd' and the values in the memory addresses pointed by a base address in the integer <br>register 'rs2' and the indices in the float point register 'fs1'.|
|FAMOMAXL.PI|Local atomic packed 32-bit integer maximum operation between the values in float point regis- <br>ter 'fd' and the values in the memory addresses pointed by a base address in the integer register <br>'rs2' and the indices in the float point register 'fs1'.|
|FAMOMAXL.PS|Local atomic packed 32-bit floating point maximum operation between the values in float point <br>register 'fd' and the values in the memory addresses pointed by a base address in the integer <br>register 'rs2' and the indices in the float point register 'fs1'.|
|FAMOMAXUG.PI|Global atomic packed 32-bit unsigned integer maximum operation between the values in float <br>point register 'fd' and the values in the memory addresses pointed by a base address in the <br>integer register 'rs2' and the indices in the float point register 'fs1'|
|FAMOMAXUL.PI|Local atomic packed 32-bit unsigned integer maximum operation between the values in float <br>point register 'fd' and the values in the memory addresses pointed by a base address in the <br>integer register 'rs2' and the indices in the float point register 'fs1'.|
|FAMOMING.PI|Global atomic packed 32-bit integer minimum operation between the values in float point regis- <br>ter 'fd' and the values in the memory addresses pointed by a base address in the integer register <br>'rs2' and the indices in the float point register 'fs1'.|
|FAMOMING.PS|Global atomic packed 32-bit floating point minimum operation between the values in float point <br>register 'fd' and the values in the memory addresses pointed by a base address in the integer <br>register 'rs2' and the indices in the float point register 'fs1'.|
|FAMOMINL.PI|Local atomic packed 32-bit integer minimum operation between the values in float point register <br>'fd' and the values in the memory addresses pointed by a base address in the integer register <br>'rs2' and the indices in the float point register 'fs1'.|
|FAMOMINL.PS|Local atomic packed 32-bit floating point minimum operation between the values in float point <br>register 'fd' and the values in the memory addresses pointed by a base address in the integer <br>register 'rs2' and the indices in the float point register 'fs1'.|
|FAMOMINUG.PI|Global atomic packed 32-bit unsigned integer minimum operation between the values in float <br>point register 'fd' and the values in the memory addresses pointed by a base address in the <br>integer register 'rs2' and the indices in the float point register 'fs1'.|
|FAMOMINUL.PI|Local atomic packed 32-bit unsigned integer minimum operation between the values in float <br>point register 'fd' and the values in the memory addresses pointed by a base address in the <br>integer register 'rs2' and the indices in the float point register 'fs1'.|
|FAMOORG.PI|Global atomic packed 32-bit or operation between the values in float point register 'fd' and the <br>values in the memory addresses pointed by a base address in the integer register 'rs2' and the <br>indices in the float point register 'fs1'.|
|FAMOORL.PI|Local atomic packed 32-bit or operation between the values in float point register 'fd' and the <br>values in the memory addresses pointed by a base address in the integer register 'rs2' and the <br>indices in the float point register 'fs1'.|
|FAMOSWAPG.PI|Global atomic packed 32-bit swap operation between the values in float point register 'fd' and <br>the values in the memory addresses pointed by a base address in the integer register 'rs2' and <br>the indices in the float point register 'fs1'.|






|Instruction Mnemonic|Description|
|---|---|
|FAMOSWAPL.PI|Local atomic packed 32-bit SWAP operation between the values in float point register 'fd' and <br>the values in the memory addresses pointed by a base address in the integer register 'rs2' and <br>the indices in the float point register 'fs1'.|
|FAMOXORG.PI|Global atomic packed 32-bit XOR operation between the values in float point register 'fd' and <br>the values in the memory addresses pointed by a base address in the integer register 'rs2' and <br>the indices in the float point register 'fs1'.|
|FAMOXORL.PI|Local atomic packed 32-bit XOR operation between the values in float point register 'fd' and the <br>values in the memory addresses pointed by a base address in the integer register 'rs2' and the <br>indices in the float point register 'fs1'.|
|FGBG.PS|8-bit vector gather from global memory|
|FGBL.PS|8-bit vector gather from local memory.|
|FGHG.PS|16-bit vector gather from global memory|
|FGHL.PS|16-bit vector gather from local memory.|
|FGWG.PS|32-bit vector gather from global memory|
|FGWL.PS|32-bit vector gather from local memory.|
|FLWG.PS|32-bit vector load from global memory|
|FLWL.PS|32-bit vector load from local memory.|
|FSCBG.PS|8-bit vector scatter to global memory|
|FSCBL.PS|8-bit vector scatter to local memory.|
|FSCHG.PS|16-bit vector scatter to global memory|
|FSCHL.PS|16-bit vector scatter to local memory.|
|FSCWG.PS|32-bit vector scatter to global memory|
|FSCWL.PS|32-bit vector scatter to local memory.|
|FSWG.PS|32-bit vector store to global memory|
|FSWL.PS|32-bit vector load to local memory.|
|SBG|8-bit store to global memory|
|SBL|8-bit store to local memory.|
|SHG|16-bit store to global memory|
|SHL|16-bit store to local memory|



