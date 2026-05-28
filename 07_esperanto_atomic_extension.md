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



**7.** **Esperanto** **Atomic** **Extension** **Atomic** **Instruction** **Descriptions**

**Table** **7-1** **Definition** **of** **Atomic** **Instructions** **(Continued)**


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



**7.** **Esperanto** **Atomic** **Extension** **Atomic** **Instruction** **Descriptions**

**Table** **7-1** **Definition** **of** **Atomic** **Instructions** **(Continued)**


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



**7.** **Esperanto** **Atomic** **Extension** **Atomic** **Instruction** **Descriptions**

**Table** **7-1** **Definition** **of** **Atomic** **Instructions** **(Continued)**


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



**7.** **Esperanto** **Atomic** **Extension** **Atomic** **Instruction** **Descriptions**

**Table** **7-1** **Definition** **of** **Atomic** **Instructions** **(Continued)**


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



**7.** **Esperanto** **Atomic** **Extension** **Atomic** **Instruction** **Details**
#### **7.2 Atomic Instruction Details**

The following pages list the details of each atomic instruction.



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000||0|1||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic ADD global doubleword


**Format:** amoaddg.d rd, rs2, (rs1)


**Description:** Global atomic 64-bit ADD operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_global_add(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000||0|1||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic ADD global word


**Format:** amoaddg.w rd, rs2, (rs1)


**Description:** Global atomic 32-bit addition operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_global_add(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000||0|0||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic 64-bit ADD local


**Format:** amoaddl.d rd, rs2, (rs1)


**Description:** Local atomic 64-bit ADD operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_local_add(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000||0|0||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic 32-bit ADD Local


**Format:** amoaddl.w rd, rs2, (rs1)


**Description:** Local atomic 32-bit addition operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_local_add(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01100||0|1||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic AND global doubleword


**Format:** amoandg.d rd, rs2, (rs1)


**Description:** Global atomic 64-bit AND operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_global_and(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01100||0|1||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic AND global word


**Format:** amoandg.w rd, rs2, (rs1)


**Description:** Global atomic 32-bit AND operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_global_and(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01100||0|0||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic 64-bit AND local


**Format:** amoandl.d rd, rs2, (rs1)


**Description:** Local atomic 64-bit AND operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_local_and(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01100||0|0||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic 32-bit AND Local


**Format:** amoandl.w rd, rs2, (rs1)


**Description:** Local atomic 32-bit logical AND operation between the value in integer register ‘rs2’ and the value in
the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register
‘rd’.


**Operation:**
rd = atomic_local_and(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||0|1||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic compare-and-swap global doubleword


**Format:** amocmpswapg.d rd, rs2, (rs1)


**Description:** Global atomic 64-bit compare-and-swap operation. If the value in register x31 and the value in memory address pointed to by integer register ‘rs1’ are the same, then the memory is written with the value in ‘rs2’. The
instruction returns in register ‘rd’ the value originally in memory.


**Operation:**
rd = atomic_global_compare_swap(rs1, x31, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||0|1||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic compare-and-swap global word


**Format:** amomaxug.w rd, rs2, (rs1)


**Description:** Global atomic 32-bit unsigned maximum operation between the value in integer register ‘rs2’ and the
value in the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer
register ‘rd’.


**Operation:**
rd = atomic_global_maxu(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||0|0||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic 64-bit compare-and-swap local doubleword


**Format:** amocmpswapl.d rd, rs2, (rs1)


**Description:** Local atomic 64-bit compare-and-swap operation. If the value in register x31 and the value in memory address pointed to by integer register ‘rs1’ are the same, then the memory is written with the value in ‘rs2’. The
instruction returns in register ‘rd’ the value originally in memory.


**Operation:**
rd = atomic_local_compare_swap(rs1, x31, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||0|0||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic 32-bit compare-and-swap local word


**Format:** amocmpswapl.w rd, rs2, (rs1)


**Description:** Local atomic 32-bit compare-and-swap operation. If the value in register x31 and the value in memory address pointed to by integer register ‘rs1’ are the same, then the memory is written with the value in ‘rs2’. The
instruction returns in register ‘rd’ the value originally in memory.


**Operation:**
rd = atomic_local_compare_swap(rs1, x31, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100||0|1||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic maximum global doubleword


**Format:** amomaxg.d rd, rs2, (rs1)


**Description:** Global atomic 64-bit maximum operation between the value in integer register ‘rs2’ and the value in
the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register
‘rd’.


**Operation:**
rd = atomic_global_max(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100||0|1||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic maximum global word


**Format:** amomaxg.w rd, rs2, (rs1)


**Description:** Global atomic 32-bit maximum operation between the value in integer register ‘rs2’ and the value in
the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register
‘rd’.


**Operation:**
rd = atomic_global_max(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100||0|0||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic 64-bit integer maximum local


**Format:** amomaxl.d rd, rs2, (rs1)


**Description:** Local atomic 64-bit maximum operation between the value in integer register ‘rs2’ and the value in
the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register
‘rd’.


**Operation:**
rd = atomic_local_max(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100||0|0||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic 32-bit integer maximum local


**Format:** amomaxl.w rd, rs2, (rs1)


**Description:** Local atomic 32-bit maximum operation between the value in integer register ‘rs2’ and the value in
the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register
‘rd’.


**Operation:**
rd = atomic_local_max(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||0|1||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic maximum unsigned global doubleword


**Format:** amomaxug.d rd, rs2, (rs1)


**Description:** Atomic 64-bit unsigned maximum operation between the value in integer register ‘rs2’ and the value
in the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register
‘rd’.


**Operation:**
rd = atomic_global_maxu(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||0|1||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic maximum unsigned global word


**Format:** amomaxug.w rd, rs2, (rs1)


**Description:** Global atomic 32-bit unsigned maximum operation between the value in integer register ‘rs2’ and the
value in the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer
register ‘rd’.


**Operation:**
rd = atomic_global_maxu(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||0|0||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic 64-bit unsigned integer maximum local


**Format:** amomaxul.d rd, rs2, (rs1)


**Description:** Local atomic 64-bit unsigned maximum operation between the value in integer register ‘rs2’ and the
value in the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer
register ‘rd’.


**Operation:**
rd = atomic_local_maxu(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||0|0||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic 32-bit unsigned integer maximum local


**Format:** amomaxul.w rd, rs2, (rs1)


**Description:** Local atomic 32-bit unsigned maximum operation between the value in integer register ‘rs2’ and the
value in the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer
register ‘rd’.


**Operation:**
rd = atomic_local_maxu(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10000||0|1||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic minimum global doubleword


**Format:** amoming.d rd, rs2, (rs1)


**Description:** Global atomic 64-bit minimum operation between the value in integer register ‘rs2’ and the value in
the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register
‘rd’.


**Operation:**
rd = atomic_global_min(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10000||0|1||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic minimum global word


**Format:** amoming.w rd, rs2, (rs1)


**Description:** Global atomic 32-bit minimum operation between the value in integer register ‘rs2’ and the value in
the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register
‘rd’.


**Operation:**
rd = atomic_global_min(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10000||0|0||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic 64-bit integer minimum local


**Format:** amominl.d rd, rs2, (rs1)


**Description:** Local atomic 64-bit minimum operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_local_min(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10000||0|0||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic 32-bit integer minimum local


**Format:** amominl.w rd, rs2, (rs1)


**Description:** Local atomic 32-bit minimum operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_local_min(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11000||0|1||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic minimum unsigned global doubleword


**Format:** amominug.d rd, rs2, (rs1)


**Description:** Local atomic 64-bit unsigned minimum operation between the value in integer register ‘rs2’ and the
value in the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer
register ‘rd’.


**Operation:**
rd = atomic_global_minu(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11000||0|1||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic minimum unsigned global word


**Format:** amominug.w rd, rs2, (rs1)


**Description:** Global atomic 32-bit unsigned minimum operation between the value in integer register ‘rs2’ and the
value in the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer
register ‘rd’.


**Operation:**
rd = atomic_global_minu(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11000||0|0||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic 64-bit unsigned integer minimum local


**Format:** amominul.d rd, rs2, (rs1)


**Description:** Local atomic 64-bit unsigned minimum operation between the value in integer register ‘rs2’ and the
value in the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer
register ‘rd’.


**Operation:**
rd = atomic_local_minu(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11000||0|0||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic 32-bit unsigned integer minimum local


**Format:** amominul.w rd, rs2, (rs1)


**Description:** Local atomic 32-bit unsigned minimum operation between the value in integer register ‘rs2’ and the
value in the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer
register ‘rd’.


**Operation:**
rd = atomic_local_minu(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01000||0|1||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic OR global doubleword


**Format:** amoorg.d rd, rs2, (rs1)


**Description:** Global atomic 64-bit OR operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_global_or(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01000||0|1||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic OR global word


**Format:** amoorg.w rd, rs2, (rs1)


**Description:** Global atomic 32-bit OR operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_global_or(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01000||0|0||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic 64-bit OR local


**Format:** amoorl.d rd, rs2, (rs1)


**Description:** Local atomic 64-bit OR operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_local_or(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01000||0|0||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic 32-bit OR Local


**Format:** amoorl.w rd, rs2, (rs1)


**Description:** Local atomic 32-bit logical OR operation between the value in integer register ‘rs2’ and the value in
the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register
‘rd’.


**Operation:**
rd = atomic_local_or(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00001||0|1||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic swap global doubleword


**Format:** amoswapg.d rd, rs2, (rs1)


**Description:** Global atomic 64-bit swap operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’.


**Operation:**
rd = atomic_global_swap(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00001||0|1||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic swap global word


**Format:** amoswapg.w rd, rs2, (rs1)


**Description:** Global atomic 32-bit swap operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’.


**Operation:**
rd = atomic_global_swap(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00001||0|0||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic 64-bit swap local


**Format:** amoswapl.d rd, rs2, (rs1)


**Description:** Local atomic 64-bit swap operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’.


**Operation:**
rd = atomic_local_swap(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00001||0|0||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic 32-bit Swap Local


**Format:** amoswapl.w rd, rs2, (rs1)


**Description:** Local atomic 32-bit swap operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’.


**Operation:**
rd = atomic_local_swap(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00100||0|1||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic XOR global doubleword


**Format:** amoxorg.d rd, rs2, (rs1)


**Description:** Global atomic 64-bit XOR operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_global_xor(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00100||0|1||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic XOR global word


**Format:** amoxorg.w rd, rs2, (rs1)


**Description:** Global atomic 32-bit XOR operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_global_xor(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00100||0|0||rs2|||rs1|||011|||rd|||01110||1|1|


**Name:** Atomic 64-bit XOR local


**Format:** amoxorl.d rd, rs2, (rs1)


**Description:** Local atomic 64-bit XOR operation between the value in integer register ‘rs2’ and the value in the
memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register ‘rd’.


**Operation:**
rd = atomic_local_xor(rs1, rs2, 64)


**Exceptions:** Virtual address (rs1) must be aligned to an 8 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00100||0|0||rs2|||rs1|||010|||rd|||01110||1|1|


**Name:** Atomic 32-bit XOR Local


**Format:** amoxorl.w rd, rs2, (rs1)


**Description:** Local atomic 32-bit logical XOR operation between the value in integer register ‘rs2’ and the value in
the memory address pointed by integer register ‘rs1’. The original value in memory is returned in integer register
‘rd’.


**Operation:**
rd = atomic_local_xor(rs1, rs2, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 4 byte boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10000|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Floating point atomic ADD global packed integer


**Format:** famoaddg.pi fd, fs1(rs2)


**Description:** Global atomic packed 32-bit ADD operation between the values in float point register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in the float
point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_global_add(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Atomic ADD local (packed integer)


**Format:** famoaddl.pi fd, fs1(rs2)


**Description:** Local atomic packed 32-bit **addition** operation between the values in float point register ‘fd’ and the
values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in the float
point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_local_add(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10010|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Floating point atomic AND global packed integer


**Format:** famoandg.pi fd, fs1(rs2)


**Description:** Global atomic packed 32-bit AND operation between the values in float point register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in the float
point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_global_and(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00010|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Atomic AND local (packed integer)


**Format:** famoandl.pi fd, fs1(rs2)


**Description:** Local atomic packed 32-bit AND operation between the values in float point register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in the float
point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_local_and(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10110|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Floating point atomic maximum global packed integer


**Format:** famomaxg.pi fd, fs1(rs2)


**Description:** Global atomic packed 32-bit integer maximum operation between the values in float point register
‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices
in the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_global_max(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10101|||00||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Floating point atomic maximum global packed single


**Format:** famomaxg.ps fd, fs1(rs2)


**Description:** Global atomic packed 32-bit floating point maximum operation between the values in float point register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the
indices in the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.
**Note** : This instruction is compliant with the IEEE 754-2008 spec, except that no arithmetic exception is generated
in the case of an SNaN input.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>
if ( m0.bit<i>) fd.e<i> = atomic_global_maxf(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00110|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Atomic maximum local (packed integer)


**Format:** famomaxl.pi fd, fs1(rs2)


**Description:** Local atomic packed 32-bit **integer** **maximum** operation between the values in float point register
‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices
in the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_local_max(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00101|||00||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Atomic maximum Local (Packed Single)


**Format:** famomaxl.ps fd, fs1(rs2)


**Description:** Local atomic packed 32-bit **floating** **point** **maximum** operation between the values in float point
register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the
indices in the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.
**Note** : This instruction is compliant with the IEEE 754-2008 spec, except that no arithmetic exception is generated
in the case of an SNaN input.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>
if ( m0.bit<i>) fd.e<i> = atomic_local_maxf(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11000|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Floating point atomic maximum unsigned global packed integer


**Format:** famomaxug.pi fd, fs1(rs2)


**Description:** Global atomic packed 32-bit unsigned integer maximum operation between the values in float point
register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the
indices in the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_global_maxu(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01000|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Atomic unsigned maximum local (packed integer)


**Format:** famomaxul.pi fd, fs1(rs2)


**Description:** Local atomic packed 32-bit **unsigned** **integer** **maximum** operation between the values in float point
register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the
indices in the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_local_maxu(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10101|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Floating point atomic minimum global packed integer


**Format:** famoming.pi fd, fs1(rs2)


**Description:** Global atomic packed 32-bit integer minimum operation between the values in float point register ‘fd’
and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in
the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_global_min(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10110|||00||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Floating point atomic minimum global packed single


**Format:** famoming.ps fd, fs1(rs2)


**Description:** Global atomic packed 32-bit floating point minimum operation between the values in float point register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the
indices in the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.
**Note** : This instruction is compliant with the IEEE 754-2008 spec, except that no arithmetic exception is generated
in the case of an SNaN input.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>
if ( m0.bit<i>) fd.e<i> = atomic_global_minf(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00101|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Atomic minimum local (packed integer)


**Format:** famominl.pi fd, fs1(rs2)


**Description:** Local atomic packed 32-bit **integer** **minimum** operation between the values in float point register ‘fd’
and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in
the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_local_min(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00110|||00||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Atomic minimum Local (Packed Single)


**Format:** famominl.ps fd, fs1(rs2)


**Description:** Local atomic packed 32-bit **floating** **point** **minimum** operation between the values in float point register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the
indices in the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.
**Note** : This instruction is compliant with the IEEE 754-2008 spec, except that no arithmetic exception is generated
in the case of an SNaN input.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>
if ( m0.bit<i>) fd.e<i> = atomic_local_minf(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10111|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Floating point atomic minimum unsigned global packed integer


**Format:** famominug.pi fd, fs1(rs2)


**Description:** Global atomic packed 32-bit unsigned integer minimum operation between the values in float point
register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the
indices in the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_global_minu(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00111|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Atomic unsigned minimum local (packed integer)


**Format:** famominul.pi fd, fs1(rs2)


**Description:** Local atomic packed 32-bit **unsigned** **integer** **minimum** operation between the values in float point
register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the
indices in the float point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_local_minu(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10011|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Floating point atomic OR global packed integer


**Format:** famoorg.pi fd, fs1(rs2)


**Description:** Global atomic packed 32-bit OR operation between the values in float point register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in the float
point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_global_or(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00011|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Atomic OR local (packed integer)


**Format:** famoorl.pi fd, fs1(rs2)


**Description:** Local atomic packed 32-bit OR operation between the values in float point register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in the float
point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_local_or(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10001|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Floating point atomic maximum global packed integer


**Format:** famoswapg.pi fd, fs1(rs2)


**Description:** Global atomic packed 32-bit swap operation between the values in float point register ‘fd’ and the
values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in the float
point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_global_swap(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00001|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Atomic swap local (packed integer)


**Format:** famoswapl.pi fd, fs1(rs2)


**Description:** Local atomic packed 32-bit swap operation between the values in float point register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in the float
point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_local_swap(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Floating point atomic XOR global packed integer


**Format:** famoxorg.pi fd, fs1(rs2)


**Description:** Global atomic packed 32-bit XOR operation between the values in float point register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in the float
point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_global_xor(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00100|||11||rs2|||rs1|||100|||rd|||00010||1|1|


**Name:** Atomic XOR local (packed integer)


**Format:** famoxorl.pi fd, fs1(rs2)


**Description:** Local atomic packed 32-bit XOR operation between the values in float point register ‘fd’ and the values in the memory addresses pointed by a base address in the integer register ‘rs2’ and the indices in the float
point register ‘fs1’.
If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
for (i = 0; i < 8; i++ ) {
address = rs2 + fs1.e<i>
value = fd.e<i>

if ( m0.bit<i>) fd.e<i> = atomic_local_xor(address, value, 32)
}


**Exceptions:** Each virtual address generated must be aligned to a 4 byte boundary. Otherwise an access fault
exception is generated. Operations are performed in the order indicated above and in case of exception, the **prog-**
**ress** CSR will be updated to reflect the lowest-numbered operation that has failed, allowing software to determine
what portion of the destination register has been updated by the operation.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10000|||01||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Floating point gather byte global packed single


**Format:** fgbg.ps fd, fs1(rs2)


**Description:** 8-bit vector gather from global memory

If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
if ( m0.bit0 ) GLOBAL_MEM(rs1 + 0, 32) = fs3.e0 if
( m0.bit1 ) GLOBAL_MEM(rs1 + 4, 32) = fs3.e1 if (
m0.bit2 ) GLOBAL_MEM(rs1 + 8, 32) = fs3.e2 if (
m0.bit3 ) GLOBAL_MEM(rs1 + 12, 32) = fs3.e3 if (
m0.bit4 ) GLOBAL_MEM(rs1 + 16, 32) = fs3.e4 if (
m0.bit5 ) GLOBAL_MEM(rs1 + 20, 32) = fs3.e5 if (
m0.bit6 ) GLOBAL_MEM(rs1 + 24, 32) = fs3.e6 if (
m0.bit7 ) GLOBAL_MEM(rs1 + 28, 32) = fs3.e7


**Exceptions:**


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10000|||00||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Gather bytes from local memory


**Format:** fgbl.ps fd, fs1(rs2)


**Description:** 8-bit vector gather from local memory.


**Operation:**
if ( m0.bit0 ) fd.e0 = SEXT(LOCAL_MEM(rs2 + fs1.e0, 8), 32)
if ( m0.bit1 ) fd.e1 = SEXT(LOCAL_MEM(rs2 + fs1.e1, 8), 32)
if ( m0.bit2 ) fd.e2 = SEXT(LOCAL_MEM(rs2 + fs1.e2, 8), 32)
if ( m0.bit3 ) fd.e3 = SEXT(LOCAL_MEM(rs2 + fs1.e3, 8), 32)
if ( m0.bit4 ) fd.e4 = SEXT(LOCAL_MEM(rs2 + fs1.e4, 8), 32)
if ( m0.bit5 ) fd.e5 = SEXT(LOCAL_MEM(rs2 + fs1.e5, 8), 32)
if ( m0.bit6 ) fd.e6 = SEXT(LOCAL_MEM(rs2 + fs1.e6, 8), 32)
if ( m0.bit7 ) fd.e7 = SEXT(LOCAL_MEM(rs2 + fs1.e7, 8), 32)


**Exceptions:**


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10001|||01||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Floating point gather halfword global packed single


**Format:** fghg.ps fd, fs1(rs2)


**Description:** 16-bit vector gather from global memory

If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
if ( m0.bit0 ) fd.e0 = SEXT(GLOBAL_MEM(rs2 + fs1.e0, 16), 32)
if ( m0.bit1 ) fd.e1 = SEXT(GLOBAL_MEM(rs2 + fs1.e1, 16), 32)
if ( m0.bit2 ) fd.e2 = SEXT(GLOBAL_MEM(rs2 + fs1.e2, 16), 32)
if ( m0.bit3 ) fd.e3 = SEXT(GLOBAL_MEM(rs2 + fs1.e3, 16), 32)
if ( m0.bit4 ) fd.e4 = SEXT(GLOBAL_MEM(rs2 + fs1.e4, 16), 32)
if ( m0.bit5 ) fd.e5 = SEXT(GLOBAL_MEM(rs2 + fs1.e5, 16), 32)
if ( m0.bit6 ) fd.e6 = SEXT(GLOBAL_MEM(rs2 + fs1.e6, 16), 32)
if ( m0.bit7 ) fd.e7 = SEXT(GLOBAL_MEM(rs2 + fs1.e7, 16), 32)


**Exceptions:** Each of the gather virtual addresses must be aligned to a 16b boundary. Otherwise an access fault
exception is generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10001|||00||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Gather 16-bit words from local memory


**Format:** fghl.ps fd, fs1(rs2)


**Description:** 16-bit vector gather from local memory.


**Operation:**
if ( m0.bit0 ) fd.e0 = SEXT(LOCAL_MEM(rs2 + fs1.e0, 16), 32)
if ( m0.bit1 ) fd.e1 = SEXT(LOCAL_MEM(rs2 + fs1.e1, 16), 32)
if ( m0.bit2 ) fd.e2 = SEXT(LOCAL_MEM(rs2 + fs1.e2, 16), 32)
if ( m0.bit3 ) fd.e3 = SEXT(LOCAL_MEM(rs2 + fs1.e3, 16), 32)
if ( m0.bit4 ) fd.e4 = SEXT(LOCAL_MEM(rs2 + fs1.e4, 16), 32)
if ( m0.bit5 ) fd.e5 = SEXT(LOCAL_MEM(rs2 + fs1.e5, 16), 32)
if ( m0.bit6 ) fd.e6 = SEXT(LOCAL_MEM(rs2 + fs1.e6, 16), 32)
if ( m0.bit7 ) fd.e7 = SEXT(LOCAL_MEM(rs2 + fs1.e7, 16), 32)


**Exceptions:** Each of the gather virtual addresses must be aligned to a 16b boundary. Otherwise an access fault
exception is generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10010|||01||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Floating point gather word global packed single


**Format:** fgwg.ps fd, fs1(rs2)


**Description:** 32-bit vector gather from global memory

If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
if ( m0.bit0 ) fd.e0 = GLOBAL_MEM(rs2 + fs1.e0, 32)
if ( m0.bit1 ) fd.e1 = GLOBAL_MEM(rs2 + fs1.e1, 32)
if ( m0.bit2 ) fd.e2 = GLOBAL_MEM(rs2 + fs1.e2, 32)
if ( m0.bit3 ) fd.e3 = GLOBAL_MEM(rs2 + fs1.e3, 32)
if ( m0.bit4 ) fd.e4 = GLOBAL_MEM(rs2 + fs1.e4, 32)
if ( m0.bit5 ) fd.e5 = GLOBAL_MEM(rs2 + fs1.e5, 32)
if ( m0.bit6 ) fd.e6 = GLOBAL_MEM(rs2 + fs1.e6, 32)
if ( m0.bit7 ) fd.e7 = GLOBAL_MEM(rs2 + fs1.e7, 32)


**Exceptions:** Each of the gather virtual addresses must be aligned to a 32b boundary. Otherwise an access fault
exception is generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10010|||00||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Gather 32-bit words from local memory


**Format:** fgwl.ps fd, fs1(rs2)


**Description:** 32-bit vector gather from local memory.


**Operation:**
if ( m0.bit0 ) fd.e0 = LOCAL_MEM(rs2 + fs1.e0, 32)
if ( m0.bit1 ) fd.e1 = LOCAL_MEM(rs2 + fs1.e1, 32)
if ( m0.bit2 ) fd.e2 = LOCAL_MEM(rs2 + fs1.e2, 32)
if ( m0.bit3 ) fd.e3 = LOCAL_MEM(rs2 + fs1.e3, 32)
if ( m0.bit4 ) fd.e4 = LOCAL_MEM(rs2 + fs1.e4, 32)
if ( m0.bit5 ) fd.e5 = LOCAL_MEM(rs2 + fs1.e5, 32)
if ( m0.bit6 ) fd.e6 = LOCAL_MEM(rs2 + fs1.e6, 32)
if ( m0.bit7 ) fd.e7 = LOCAL_MEM(rs2 + fs1.e7, 32)


**Exceptions:** Each of the gather virtual addresses must be aligned to a 32b boundary. Otherwise an access fault
exception is generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00010|||01||00000|||rs1|||111|||rd|||00010||1|1|


**Name:** Floating point load word global packed single


**Format:** flwg.ps fd, (rs1)


**Description:** 32-bit vector load from global memory


**Operation:**
if ( m0.bit0 ) fd.e0 = GLOBAL_MEM(rs1 + 0, 32) if
( m0.bit1 ) fd.e1 = GLOBAL_MEM(rs1 + 4, 32) if (
m0.bit2 ) fd.e2 = GLOBAL_MEM(rs1 + 8, 32) if (
m0.bit3 ) fd.e3 = GLOBAL_MEM(rs1 + 12, 32) if (
m0.bit4 ) fd.e4 = GLOBAL_MEM(rs1 + 16, 32) if (
m0.bit5 ) fd.e5 = GLOBAL_MEM(rs1 + 20, 32) if (
m0.bit6 ) fd.e6 = GLOBAL_MEM(rs1 + 24, 32) if (
m0.bit7 ) fd.e7 = GLOBAL_MEM(rs1 + 28, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 256b boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00010|||00||00000|||rs1|||111|||rd|||00010||1|1|


**Name:** Packed load from local memory


**Format:** flwl.ps fd, (rs1)


**Description:** 32-bit vector load from local memory.


**Operation:**
if ( m0.bit0 ) fd.e0 = LOCAL_MEM(rs1 + 0, 32) if
( m0.bit1 ) fd.e1 = LOCAL_MEM(rs1 + 4, 32) if (
m0.bit2 ) fd.e2 = LOCAL_MEM(rs1 + 8, 32) if (
m0.bit3 ) fd.e3 = LOCAL_MEM(rs1 + 12, 32) if (
m0.bit4 ) fd.e4 = LOCAL_MEM(rs1 + 16, 32) if (
m0.bit5 ) fd.e5 = LOCAL_MEM(rs1 + 20, 32) if (
m0.bit6 ) fd.e6 = LOCAL_MEM(rs1 + 24, 32) if (
m0.bit7 ) fd.e7 = LOCAL_MEM(rs1 + 28, 32)


**Exceptions:** Virtual address (rs1) must be aligned to a 256b boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11000|||01||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Floating point scatter byte global packed single


**Format:** fscbg.ps fs3, fs1(rs2)


**Description:** 8-bit vector scatter to global memory

If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
if ( m0.bit0 ) GLOBAL_MEM(rs2 + fs1.e0, 8) = fs3.b0
if ( m0.bit1 ) GLOBAL_MEM(rs2 + fs1.e1, 8) = fs3.b1
if ( m0.bit2 ) GLOBAL_MEM(rs2 + fs1.e2, 8) = fs3.b2
if ( m0.bit3 ) GLOBAL_MEM(rs2 + fs1.e3, 8) = fs3.b3
if ( m0.bit4 ) GLOBAL_MEM(rs2 + fs1.e4, 8) = fs3.b4
if ( m0.bit5 ) GLOBAL_MEM(rs2 + fs1.e5, 8) = fs3.b5
if ( m0.bit6 ) GLOBAL_MEM(rs2 + fs1.e6, 8) = fs3.b6
if ( m0.bit7 ) GLOBAL_MEM(rs2 + fs1.e7, 8) = fs3.b7


**Exceptions:** None


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11000|||00||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Scatter bytes to local memory


**Format:** fscbl.ps fs3, fs1(rs2)


**Description:** 8-bit vector scatter to local memory.


**Operation:**
if ( m0.bit0 ) LOCAL_MEM(rs2 + fs1.e0, 8) = fs3.b0
if ( m0.bit1 ) LOCAL_MEM(rs2 + fs1.e1, 8) = fs3.b1
if ( m0.bit2 ) LOCAL_MEM(rs2 + fs1.e2, 8) = fs3.b2
if ( m0.bit3 ) LOCAL_MEM(rs2 + fs1.e3, 8) = fs3.b3
if ( m0.bit4 ) LOCAL_MEM(rs2 + fs1.e4, 8) = fs3.b4
if ( m0.bit5 ) LOCAL_MEM(rs2 + fs1.e5, 8) = fs3.b5
if ( m0.bit6 ) LOCAL_MEM(rs2 + fs1.e6, 8) = fs3.b6
if ( m0.bit7 ) LOCAL_MEM(rs2 + fs1.e7, 8) = fs3.b7


**Exceptions:** None


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11001|||01||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Floating point scatter halfword global packed single


**Format:** fschg.ps fs3, fs1(rs2)


**Description:** 16-bit vector scatter to global memory

If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed.


**Operation:**
if ( m0.bit0 ) GLOBAL_MEM(rs2 + fs1.e0, 16) = fs3.h0
if ( m0.bit1 ) GLOBAL_MEM(rs2 + fs1.e1, 16) = fs3.h1
if ( m0.bit2 ) GLOBAL_MEM(rs2 + fs1.e2, 16) = fs3.h2
if ( m0.bit3 ) GLOBAL_MEM(rs2 + fs1.e3, 16) = fs3.h3
if ( m0.bit4 ) GLOBAL_MEM(rs2 + fs1.e4, 16) = fs3.h4
if ( m0.bit5 ) GLOBAL_MEM(rs2 + fs1.e5, 16) = fs3.h5
if ( m0.bit6 ) GLOBAL_MEM(rs2 + fs1.e6, 16) = fs3.h6
if ( m0.bit7 ) GLOBAL_MEM(rs2 + fs1.e7, 16) = fs3.h7


**Exceptions:** Each of the gather virtual addresses must be aligned to a 16b boundary. Otherwise an access fault
exception is generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11001|||00||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Scatter 16-bit words to local memory


**Format:** fschl.ps fs3, fs1(rs2)


**Description:** 16-bit vector scatter to local memory.


**Operation:**
if ( m0.bit0 ) LOCAL_MEM(rs2 + fs1.e0, 16) = fs3.h0
if ( m0.bit1 ) LOCAL_MEM(rs2 + fs1.e1, 16) = fs3.h1
if ( m0.bit2 ) LOCAL_MEM(rs2 + fs1.e2, 16) = fs3.h2
if ( m0.bit3 ) LOCAL_MEM(rs2 + fs1.e3, 16) = fs3.h3
if ( m0.bit4 ) LOCAL_MEM(rs2 + fs1.e4, 16) = fs3.h4
if ( m0.bit5 ) LOCAL_MEM(rs2 + fs1.e5, 16) = fs3.h5
if ( m0.bit6 ) LOCAL_MEM(rs2 + fs1.e6, 16) = fs3.h6
if ( m0.bit7 ) LOCAL_MEM(rs2 + fs1.e7, 16) = fs3.h7


**Exceptions:** Each of the gather virtual addresses must be aligned to a 16b boundary. Otherwise an access fault
exception is generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11010|||01||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Floating point scatter word global packed single


**Format:** fscwg.ps fs3, fs1(rs2)


**Description:** 32-bit vector scatter to global memory

If the instruction traps halfway through its execution, the value of GSC_PROGRESS is updated with the next element to be processed


**Operation:**
if ( m0.bit0 ) GLOBAL_MEM(rs2 + fs1.e0, 32) = fs3.e0
if ( m0.bit1 ) GLOBAL_MEM(rs2 + fs1.e1, 32) = fs3.e1
if ( m0.bit2 ) GLOBAL_MEM(rs2 + fs1.e2, 32) = fs3.e2
if ( m0.bit3 ) GLOBAL_MEM(rs2 + fs1.e3, 32) = fs3.e3
if ( m0.bit4 ) GLOBAL_MEM(rs2 + fs1.e4, 32) = fs3.e4
if ( m0.bit5 ) GLOBAL_MEM(rs2 + fs1.e5, 32) = fs3.e5
if ( m0.bit6 ) GLOBAL_MEM(rs2 + fs1.e6, 32) = fs3.e6
if ( m0.bit7 ) GLOBAL_MEM(rs2 + fs1.e7, 32) = fs3.e7


**Exceptions:** Each of the gather virtual addresses must be aligned to a 32b boundary. Otherwise an access fault
exception is generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11010|||00||rs2|||rs1|||111|||rd|||00010||1|1|


**Name:** Scatter 32-bit words to local memory


**Format:** fscwl.ps fs3, fs1(rs2)


**Description:** 32-bit vector scatter to local memory.


**Operation:**
if ( m0.bit0 ) LOCAL_MEM(rs2 + fs1.e0, 32) = fs3.e0
if ( m0.bit1 ) LOCAL_MEM(rs2 + fs1.e1, 32) = fs3.e1
if ( m0.bit2 ) LOCAL_MEM(rs2 + fs1.e2, 32) = fs3.e2
if ( m0.bit3 ) LOCAL_MEM(rs2 + fs1.e3, 32) = fs3.e3
if ( m0.bit4 ) LOCAL_MEM(rs2 + fs1.e4, 32) = fs3.e4
if ( m0.bit5 ) LOCAL_MEM(rs2 + fs1.e5, 32) = fs3.e5
if ( m0.bit6 ) LOCAL_MEM(rs2 + fs1.e6, 32) = fs3.e6
if ( m0.bit7 ) LOCAL_MEM(rs2 + fs1.e7, 32) = fs3.e7


**Exceptions:** Each of the gather virtual addresses must be aligned to a 32b boundary. Otherwise an access fault
exception is generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01010|||01||00000|||rs1|||111|||fs3|||00010||1|1|


**Name:** Floating point store word global packed single


**Format:** fswg.ps fs3, (rs1)


**Description:** 32-bit vector store to global memory


**Operation:**
if ( m0.bit0 ) GLOBAL_MEM(rs1 + 0, 32) = fs3.e0 if
( m0.bit1 ) GLOBAL_MEM(rs1 + 4, 32) = fs3.e1 if (
m0.bit2 ) GLOBAL_MEM(rs1 + 8, 32) = fs3.e2 if (
m0.bit3 ) GLOBAL_MEM(rs1 + 12, 32) = fs3.e3 if (
m0.bit4 ) GLOBAL_MEM(rs1 + 16, 32) = fs3.e4 if (
m0.bit5 ) GLOBAL_MEM(rs1 + 20, 32) = fs3.e5 if (
m0.bit6 ) GLOBAL_MEM(rs1 + 24, 32) = fs3.e6 if (
m0.bit7 ) GLOBAL_MEM(rs1 + 28, 32) = fs3.e7


**Exceptions:** Virtual address (rs1) must be aligned to a 256b boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01010|||00||00000|||rs1|||111|||fs3|||00010||1|1|


**Name:** Packed store to local memory


**Format:** fswl.ps fs3, (rs1)


**Description:** 32-bit vector store to local memory.


**Operation:**
if ( m0.bit0 ) LOCAL_MEM(rs1 + 0, 32) = fs3.e0
if ( m0.bit1 ) LOCAL_MEM(rs1 + 4, 32) = fs3.e1
if ( m0.bit2 ) LOCAL_MEM(rs1 + 8, 32) = fs3.e2
if ( m0.bit3 ) LOCAL_MEM(rs1 + 12, 32) = fs3.e3
if ( m0.bit4 ) LOCAL_MEM(rs1 + 16, 32) = fs3.e4
if ( m0.bit5 ) LOCAL_MEM(rs1 + 20, 32) = fs3.e5
if ( m0.bit6 ) LOCAL_MEM(rs1 + 24, 32) = fs3.e6
if ( m0.bit7 ) LOCAL_MEM(rs1 + 28, 32) = fs3.e7


**Exceptions:** Virtual address (rs1) must be aligned to a 256b boundary. Otherwise an access fault exception is
generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00010||0|1||rs2|||rs1|||011|||00000|||01110||1|1|


**Name:** Store byte global


**Format:** sbg rs2, (rs1)


**Description:** 8-bit store to global memory


**Operation:**
GLOBAL_MEM(rs1, 8) = rs2[7:0]


**Exceptions:** None


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00010||0|0||rs2|||rs1|||011|||00000|||01110||1|1|


**Name:** Store bytes to local memory


**Format:** sbl rs2, (rs1)


**Description:** 8-bit store to local memory.


**Operation:**
LOCAL_MEM(rs1, 8) = rs2[7:0]


**Exceptions:** None


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00011||0|1||rs2|||rs1|||011|||00000|||01110||1|1|


**Name:** Store halfword global


**Format:** shg rs2, (rs1)


**Description:** 16-bit store to global memory


**Operation:**
GLOBAL_MEM(rs1, 16) = rs2[7:0]


**Exceptions:** The virtual addresses defined in rs1 must be aligned to a 16b boundary. Otherwise an access fault
exception is generated.


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00011||0|0||rs2|||rs1|||011|||00000|||01110||1|1|


**Name:** Store 16-bit word to local memory


**Format:** shl rs2, (rs1)


**Description:** 16-bit store to local memory.


**Operation:**
LOCAL_MEM(rs1, 16) = rs2[15:0]


**Exceptions:** The virtual addresses defined in rs1 must be aligned to a 16b boundary. Otherwise an access fault
exception is generated.


**Restrictions:** None



