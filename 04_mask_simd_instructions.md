### **4 Mask SIMD Instructions**

The Esperanto SIMD extension adds 8 mask registers m0-m7 to a hart's state. Each register is 8 bits wide. The m0 register has
some special functionality.


Table 4-1 shows a list of Esperanto SIMD Mask instructions.


**Table** **4-1** **Definition** **of** **SIMD** **Mask** **Instructions**


|Instruction Mnemonic|Description|
|---|---|
|MASKAND|Logically AND mask register ms1 with ms2 and put the result in Mask register ‘md’.|
|MASKNOT|Logically NOT mask register ms1 with ms2 and put the result in Mask register ‘md’.|
|MASKOR|Logically OR mask register ms1 with ms2 and put the result in Mask register ‘md’.|
|MASKPOPC|Performs a population count of the number of ‘true’ values in the Mask and writes the result <br>into a destination x-reg.|
|MASKPOPCZ|Performs a population count of the number of ‘false’ values in the Mask and writes the <br>result into a destination x-reg.|
|MASKXOR|Logically XOR mask register ms1 with ms2 and put the result in Mask register ‘md’.|
|MOV.M.X|Write a single Mask register with the value of an integer reg and an immediate value.|
|MOVA.M.X|Write all Mask registers at once using the contents of the source x-reg.|
|MOVA.X.M|Concatenates the contents of all 8 mask registers and writes the result into integer destina- <br>tion register ‘rd’.|



**4.** **Mask** **SIMD** **Instructions** **SIMD** **Mask** **Instructions** **—** **Assembly** **and** **Semantics**
#### **4.1 SIMD Mask Instructions — Assembly and Semantics**

The following pages show the instruction acronym, name, format, and operation of each Mask instruction extension.



|31|Col2|27|26|25|24|23|22|Col9|20|19|18|17|Col14|15|14|Col17|12|11|10|9|Col22|7|6|Col25|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01100||1|1|0|0||ms2||0|0||ms1|||111||0|0||md|||11110||1|1|


**Name:** Logical AND of two source mask registers.


**Format:** maskand md, ms1, ms2


**Description:** This operation performs a logical AND between mask registers ms1 and ms2 and stores the result
into the destination mask register md.


**Operation:**
md = ms1 & ms2


**Exceptions:** None


**Restrictions:** None



|31|Col2|27|26|25|24|23|22|Col9|20|19|18|17|Col14|15|14|Col17|12|11|10|9|Col22|7|6|Col25|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01100||1|1|0|0||ms2||0|0||ms1|||110||0|0||md|||11110||1|1|


**Name:** Logical OR of two source mask registers.


**Format:** maskor md, ms1, ms2


**Description:** This operation performs a logical OR between mask registers ms1 and ms2 and stores the result into
the destination mask register md.


**Operation:**
md = ms1 | ms2


**Exceptions:** None


**Restrictions:** None



|31|Col2|27|26|25|24|23|22|Col9|20|19|18|17|Col14|15|14|Col17|12|11|10|9|Col22|7|6|Col25|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01100||1|1|0|0||ms2||0|0||ms1|||100||0|0||md|||11110||1|1|


**Name:** Logical XOR of two source mask registers.


**Format:** maskxor md, ms1, ms2


**Description:** This operation performs a logical XOR between mask registers ms1 and ms2 and stores the result
into the destination mask register md.


**Operation** :
md = ms1 ^ ms2


**Exceptions:** None


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|18|17|Col12|15|14|Col15|12|11|10|9|Col20|7|6|Col23|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01100||1|1||00000||0|0||ms1|||010||0|0||md|||11110||1|1|


**Name:** Logical NOT (invert bits) in source mask register.


**Format:** masknot md, ms1


**Description:** This instruction takes the contents of mask register ms1, inverts each bit (changing 0 to 1 or 1 to 0,
and stores the result stores into a destination mask register md.


**Operation:**
md = ! ms1


**Exceptions:** None


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|18|17|Col12|15|14|Col15|12|11|Col18|7|6|Col21|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01010||0|1||00000||0|0||ms1|||000|||md|||11110||1|1|


**Name:** Count the number of 1’s in the source mask register.


**Format:** maskpopc rd, ms1


**Description:** This operation counts the number of 1’s in the source mask register (ms1) and stores this information
to the integer destination register rd. Typically an operation would be performed on these bits that tests each element of a packed register, and the number of 1's would indicate the number of elements that passed the test.


**Operation** :
rd = count_ones(ms1)


**Exceptions** : None


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|18|17|Col12|15|14|Col15|12|11|Col18|7|6|Col21|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01010||1|0||00000||0|0||ms1|||000|||md|||11110||1|1|


**Name:** Count the number of 0’s in the source mask register


**Format:** maskpopcz rd, ms1


**Description:** This operation counts the number of 0’s in the source mask register ms1 and stores this information
to the integer destination mask register rd. Typically an operation would be performed on these bits that tests each
element of a packed register, and the number of 0's would indicate the number of elements that failed the test.


**Operation:**
rd = count_zeroes(ms1)


**Exceptions:** None


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14 12|11|10|9|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01010||1|1||imm[7:3]|||rs1||imm[2:0]|0|0||md|||11110||1|1|


**Name:** Move eight least significant bits from register X to register M


**Format:** mov.m.x md, rs1, imm8


**Description:** MOV.M.X moves data from the bottom 8 bits of a single X register specified by the rs1 field in bits
19:15 of the instruction. This value is logically ORed with an 8-bit immediate in bits 24:20 and 14:12 in the instruction. The result is then written to a single M register specified by mask register md.


**Operation** :n
md = rs1[7:0] | imm8


**Exceptions:** None


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11010||1|1||00000|||rs1|||001|||00000|||11110||1|1|


**Name:** Move register M to eight least significant bits from all X registers.


**Format:** mova.m.x rs1


**Description:** The MOVA.M.X instruction moves data from a single 64-bit X register specified by the rs1 field (bits
19:15) of the instruction into all eight 8-bit M registers (m7:m0). It takes the value in the 64-bit X register, distributes
the doubleword into eight 8-bit bytes, and stores the value to all eight 8-bit M registers, with bits 63:56 being written
to register m7, and bits 7:0 being written to register m0.


**Operation** :
m0 = rs1[7:0]
m1 = rs1[15:8]
m2 = rs1[23:16]
m3 = rs1[31:24]
m4 = rs1[39:32]
m5 = rs1[47:40]
m6 = rs1[55:48]
m7 = rs1[63:56]


**Exceptions:** None


**Restrictions:** None



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11010||1|1||00000|||00000|||000|||rd|||11110||1|1|


**Name:** Move eight least significant bits from all X registers to register M


**Format:** mova.x.m rd


**Description:** The MOVA.X.M instruction simultaneously moves data from all eight 8-bit M registers (m7:m0) into a
single 64-bit X register. It collects all eight 8 bit M registers, concatenates them together into a single 64 bit quantity, and stores the result into the X register specified by the rd field in bits 11:7 of the instruction, with register m7 in
bits 63:56, and m0 in bits 7:0 of the X register.


**Operation** :
rd = (m7 << 56) | (m6 << 48) | (m5 << 40) | (m4 << 32) | (m3 << 24) | (m2 << 16) | (m1 << 8) | m0


**Exceptions:** None


**Restrictions:** None




