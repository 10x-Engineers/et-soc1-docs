### **2 Esperanto Instruction Extensions Overview**

Esperanto defines the following types of instruction extensions:


     - Packed Single


     - Packed Integer


     - Mask


     - Atomic


     - Tensor


The following table describes each of the 32-bit instruction extensions. Each of these instructions is defined in the following
subsections.

#### **2.1 Instruction Naming**

Table 2-1 defines each type of Esperanto instruction extension.


**Table** **2-1** **Instruction** **Extension** **Definitions**


|Acronym|Group|Definition|
|---|---|---|
|**Esperanto** **Packed** **Single** **Instruction** **Extensions**|**Esperanto** **Packed** **Single** **Instruction** **Extensions**|**Esperanto** **Packed** **Single** **Instruction** **Extensions**|
|FLQ2|Packed Single|Floating Point Load Unmasked 256-bits|
|FSQ2|Packed Single|Floating Point Store Unmasked 256-bits|
|FLW.PS|Packed Single|Floating Point Load Word (Packed Single)|
|FSW.PS|Packed Single|Floating Point Store Word (Packed Single)|
|FBC.PS|Packed Single|Floating Point Broadcast (Packed Single)|
|FBCX.PS|Packed Single|Floating Point Broadcast Extend (Packed Single|
|FBCI.PS|Packed Single|Floating Point Broadcast Immediate to FP (Packed Single)|
|FGW.PS|Packed Single|Floating Point Gather Word (Packed Single)|
|FGH.PS|Packed Single|Floating Point Gather Half Word (Packed Single)|
|FGB.PS|Packed Single|Floating Point Gather Byte (Packed Single)|
|FSCW.PS|Packed Single|Floating Point Scatter Word (Packed Single)|
|FSCH.PS|Packed Single|Floating Point Scatter Half Word (Packed Single)|
|FSCB.PS|Packed Single|Floating Point Scatter Byte (Packed Single)|
|FG32W.PS|Packed Single|Gather Word from 32-byte Aligned Block (Packed Single)|
|FG32H.PS|Packed Single|Gather Halfword from 32-byte Aligned Block (Packed Single)|
|FG32B.PS|Packed Single|Gather Byte from 32-byte Aligned Block (Packed Single)|
|FSC32W.PS|Packed Single|Scatter Word on 32-byte Aligned Block (Packed Single)|
|FSC32H.PS|Packed Single|Scatter Halfword on 32-byte Aligned Block (Packed Single)|
|FSC32B.PS|Packed Single|Scatter Byte on 32-byte Aligned Block (Packed Single)|
|FADD.PS|Packed Single|Floating Point Add (Packed Single)|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Naming**

**Table** **2-1** **Instruction** **Extension** **Definitions** **(Continued)**


|Acronym|Group|Definition|
|---|---|---|
|FSUB.PS|Packed Single|Floating Point Subtract (Packed Single)|
|FMUL.PS|Packed Single|Floating Point Multiply (Packed Single)|
|FDIV.PS|Packed Single|Floating Point Divide (Packed Single)|
|FMIN.PS|Packed Single|Floating Point Minimum (Packed Single)|
|FMAX.PS|Packed Single|Floating Point Maximum (Packed Single)|
|FSQRT.PS|Packed Single|Floating Point Square Root (Packed Single)|
|FMADD.PS|Packed Single|Floating Point Multiply Add (Packed Single)|
|FMSUB.PS|Packed Single|Floating Point Multiply Subtract (Packed Single)|
|FNMADD.PS|Packed Single|Floating Point Negated Multiply Add (Packed Single)|
|FNMSUB.PS|Packed Single|Floating Point Negated Multiply Subtract (Packed Single)|
|FCMOV.PS|Packed Single|Floating Point Conditional Move (Packed Single)|
|FCMOVM.PS|Packed Single|Floating Point Conditional Move Mask (Packed Single)|
|FCVT.PW.PS|Packed Single|Floating Point Convert Float32 to Signed Int32 (Packed Single)|
|FCVT.PWU.PS|Packed Single|Floating Point Convert Float32 to Unsigned Int32 (Packed Single)|
|FCVT.PS.PW|Packed Single|Floating Point Convert Signed Int32 to Float32 (Packed Single)|
|FCVT.PS.PWU|Packed Single|Floating Point Convert Unsigned Int32 to Float32 (Packed Single)|
|FCVT.PS.F16|Packed Single|Floating Point Up-convert Float16 to Float32 (Packed Single)|
|FCVT.F16.PS|Packed Single|Floating Point Down-convert Float32 to Float16 (Packed Single)|
|FSGNJ.PS|Packed Single|Floating Point Sign Inject (Packed Single)|
|FSGNJN.PS|Packed Single|Floating Point Sign Inject Negate (Packed Single)|
|FSGNJX.PS|Packed Single|Floating Point Sign Inject XOR (Packed Single)|
|FMVZ.X.PS|Packed Single|Floating Point Move with Zero Extend (Packed Single)|
|FMVS.X.PS|Packed Single|Floating Point Move with Sign Extend (Packed Single)|
|FSWIZZ.PS|Packed Single|Floating Point Element Swizzle (Packed Single)|
|FFRC.PS|Packed Single|Floating Point Fractional Computation (Packed Single)|
|FROUND.PS|Packed Single|Floating Point Rounding (Packed Single)|
|FEQ.PS|Packed Single|Floating Point Compare Equal (Packed Single)|
|FEQM.PS|Packed Single|Floating Point Compare Equal and Mask Write (Packed Single)|
|FLEM.PS|Packed Single|Floating Point Less Than or Equal and Mask Write (Packed Single)|
|FLE.PS|Packed Single|Floating Point Less Than or Equal (Packed Single)|
|FLT.PS|Packed Single|Floating Point Less Than Compare (Packed Single)|
|FLTM.PS|Packed Single|Floating Point Less Than Compare and Mask Write (Packed Single)|
|FCLASS.PS|Packed Single|Floating Point Classify (Packed Single)|
|FSIN.PS|Packed Single|Floating Point Sine (Packed Single)|
|FEXP.PS|Packed Single|Floating Point Exponent on Float32 (Packed Single)|
|FLOG.PS|Packed Single|Floating Point Log2 (Packed Single)|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Naming**

**Table** **2-1** **Instruction** **Extension** **Definitions** **(Continued)**


|Acronym|Group|Definition|
|---|---|---|
|FRCP.PS|Packed Single|Floating Point Reciprocal (Packed Single)|
|FRSQ.PS|Packed Single|Floating Point Reciprocal Square Root (Packed Single)|
|FCVT.PS.F10|Packed Single|Floating Point Up-convert Float10 to Float32 (Packed Single)|
|FCVT.PS.F11|Packed Single|Floating Point Up-convert Float11 to Float32 (Packed Single)|
|FCVT.PS.UN24|Packed Single|Floating Point Up-convert UNorm24 to Float32 (Packed Single)|
|FCVT.PS.UN16|Packed Single|Floating Point Up-convert UNorm16 to Float32 (Packed Single)|
|FCVT.PS.UN10|Packed Single|Floating Point Up-convert UNorm10 to Float32 (Packed Single)|
|FCVT.PS.UN8|Packed Single|Floating Point Up-convert UNorm8 to Float32 (Packed Single)|
|FCVT.PS.UN2|Packed Single|Floating Point Up-convert UNorm2 to Float32 (Packed Single)|
|FCVT.PS.SN16|Packed Single|Floating Point Up-convert SNorm16 to Float32 (Packed Single)|
|FCVT.PS.SN8|Packed Single|Floating Point Up-convert SNorm8 to Float32 (Packed Single)|
|FCVT.F11.PS|Packed Single|Floating Point Down-convert Float32 to Float11 (Packed Single)|
|FCVT.F10.PS|Packed Single|Floating Point Down-convert Float32 to Float10 (Packed Single)|
|FCVT.UN24.PS|Packed Single|Floating Point Down-convert Float32 to Unorm24 (Packed Single)|
|FCVT.UN16.PS|Packed Single|Floating Point Down-convert Float32 to Unorm16 (Packed Single)|
|FCVT.UN10.PS|Packed Single|Floating Point Down-convert Float32 to Unorm10 (Packed Single)|
|FCVT.UN8.PS|Packed Single|Floating Point Down-convert Float32 to Unorm8 (Packed Single)|
|FCVT.UN2.PS|Packed Single|Floating Point Down-convert Float32 to Unorm2 (Packed Single)|
|FCVT.SN16.PS|Packed Single|Floating Point Down-convert Float32 to Snorm16 (Packed Single)|
|FCVT.SN8.PS|Packed Single|Floating Point Down-convert Float32 to Snorm8 (Packed Single)|
|CUBEFACE.PS|Packed Single|Cubemap (Packed Single)|
|CUBEFACEIDX.PS|Packed Single|Cubemap Index (Packed Single)|
|CUBESGNSC.PS|Packed Single|Cubemap Sign S-Coordinate (Packed Single)|
|CUBESGNTC.PS|Packed Single|Cubemap Sign T-Coordinate (Packed Single)|
|BITMIXB|Packed Single|Source Register Bit Mix (Lower 24-bits)|
|**Esperanto** **Packed** **Integer** **Instruction** **Extensions**|**Esperanto** **Packed** **Integer** **Instruction** **Extensions**|**Esperanto** **Packed** **Integer** **Instruction** **Extensions**|
|FBCI.PI|Packed Integer|Floating Point Broadcast 20-bit Immediate (Packed Integer)|
|FADD.PI|Packed Integer|Floating Point Add (Packed Integer)|
|FADDI.PI|Packed Integer|Floating Point Add Immediate (Packed Integer)|
|FSUB.PI|Packed Integer|Floating Point Subtract (Packed Integer)|
|FMUL.PI|Packed Integer|Floating Point Multiplication (Packed Integer)|
|FMULH.PI|Packed Integer|Signed Integer Multiply, Upper 32-bits (Packed Integer)|
|FMULHU.PI|Packed Integer|Unsigned Integer Multiply, Upper 32-bits (Packed Integer)|
|FDIV.PI|Packed Integer|Signed Integer Divide (Packed Integer)|
|FDIVU.PI|Packed Integer|Unsigned Integer Divide (Packed Integer)|
|FREM.PI|Packed Integer|Signed Integer Divide Remainder (Packed Integer)|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Naming**

**Table** **2-1** **Instruction** **Extension** **Definitions** **(Continued)**


|Acronym|Group|Definition|
|---|---|---|
|FREMU.PI|Packed Integer|Unsigned Integer Divide Remainder (Packed Integer)|
|FMIN.PI|Packed Integer|Signed Integer Minimum (Packed Integer)|
|FMAX.PI|Packed Integer|Signed Integer Maximum (Packed Integer)|
|FMINU.PI|Packed Integer|Unsigned Integer Minimum (Packed Integer)|
|FMAXU.PI|Packed Integer|Unsigned Integer Maximum (Packed Integer)|
|FAND.PI|Packed Integer|Floating Point AND (Packed Integer)|
|FANDI.PI|Packed Integer|Floating Point AND Immediate (Packed Integer)|
|FOR.PI|Packed Integer|Floating Point OR (Packed Integer)|
|FNOT.PI|Packed Integer|Floating Point NOT (Packed Integer)|
|FXOR.PI|Packed Integer|Floating Point XOR (Packed Integer)|
|FSAT8.PI|Packed Integer|Floating Point Saturate Int32 to Int8 (Packed Integer)|
|FSATU8.PI|Packed Integer|Floating Point Saturate Int32 to UInt8 (Packed Integer)|
|FSLL.PI|Packed Integer|Floating Point Shift Left (Packed Integer)|
|FSLLI.PI|Packed Integer|Floating Point Shift Left Immediate (Packed Integer)|
|FSRL.PI|Packed Integer|Floating Point Shift Right (Packed Integer)|
|FSRLI.PI|Packed Integer|Floating Point Shift Right Immediate (Packed Integer)|
|FSRA.PI|Packed Integer|Floating Point Shift Right Arithmetic (Packed Integer)|
|FSRAI.PI|Packed Integer|Floating Point Shift Right Arithmetic Immediate (Packed Integer)|
|FEQ.PI|Packed Integer|Floating Point Compare Equal (Packed Integer)|
|FLE.PI|Packed Integer|Floating Point Compare Less Than Equal (Packed Integer)|
|FLT.PI|Packed Integer|Floating Point Compare Less Than (Packed Integer)|
|FLTU.PI|Packed Integer|Floating Point Compare Less Than Unsigned (Packed Integer)|
|FLTM.PI|Packed Integer|Floating Point Less Than, Mask (Packed Integer)|
|FSETM.PI|Packed Integer|Floating Point Set Mask Register (Packed Integer)|
|FPACKREPH.PI|Packed Integer|Pack and Replicate Halfword (Packed Integer)|
|FPACKREPB.PI|Packed Integer|Pack and Replicate Byte (Packed Integer)|
|PACKB|Packed Integer|Pack 32-bits from op1/op2|
|**Esperanto** **Mask** **Instruction** **Extensions**|**Esperanto** **Mask** **Instruction** **Extensions**|**Esperanto** **Mask** **Instruction** **Extensions**|
|MASKAND|Mask|Logical AND of Mask Registers|
|MASKOR|Mask|Logical OR of Mask Registers|
|MASKXOR|Mask|Logical XOR of Mask Registers|
|MASKNOT|Mask|Logical NOT of Mask Registers|
|MOVA.X.M|Mask|Move All Extend Mask|
|MOVA.M.X|Mask|Move All Mask Extend|
|MOV.M.X|Mask|Move Single Mask Extend|
|MASKPOPC|Mask|Mask Population Count True|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Naming**

**Table** **2-1** **Instruction** **Extension** **Definitions** **(Continued)**


|Acronym|Group|Definition|
|---|---|---|
|MASKPOPZ|Mask|Mask Population Count False|
|**Esperanto** **Atomic** **Instruction** **Extensions**|**Esperanto** **Atomic** **Instruction** **Extensions**|**Esperanto** **Atomic** **Instruction** **Extensions**|
|FLWL.PS|Atomic|Floating Point Load Word Local (Packed Single)|
|FSWL.PS|Atomic|Floating Point Store Word Local (Packed Single)|
|FGBL.PS|Atomic|Floating Point Gather Byte Local (Packed Single)|
|FGHL.PS|Atomic|Floating Point Gather Halfword Local (Packed Single)|
|FGWL.PS|Atomic|Floating Point Gather Word Local (Packed Single)|
|FSCBL.PS|Atomic|Floating Point Scatter Byte Local (Packed Single)|
|FSCHL.PS|Atomic|Floating Point Scatter Halfword Local (Packed Single)|
|FSCWL.PS|Atomic|Floating Point Scatter Word Local (Packed Single)|
|FLWG.PS|Atomic|Floating Point Load Word Global (Packed Single)|
|FSWG.PS|Atomic|Floating Point Store Word Global (Packed Single)|
|FGBG.PS|Atomic|Floating Point Gather Byte Global (Packed Single)|
|FGHG.PS|Atomic|Floating Point Gather Halfword Global (Packed Single)|
|FGWG.PS|Atomic|Floating Point Gather Word Global (Packed Single)|
|FSCBG.PS|Atomic|Floating Point Scatter Byte Global (Packed Single)|
|FSCHG.PS|Atomic|Floating Point Scatter Halfword Global (Packed Single)|
|FSCWG.PS|Atomic|Floating Point Scatter Word Global (Packed Single)|
|FAMOADDL.PI|Atomic|Floating Point Atomic Add Local (Packed Integer)|
|FAMOSWAPL.PI|Atomic|Floating Point Atomic Swap Local (Packed Integer)|
|FAMOANDL.PI|Atomic|Floating Point Atomic AND Local (Packed Integer)|
|FAMOORL.PI|Atomic|Floating Point Atomic OR Local (Packed Integer)|
|FAMOXORL.PI|Atomic|Floating Point Atomic XOR Local Packed Integer|
|FAMOMINL.PI|Atomic|Floating Point Atomic Minimum Local (Packed Integer)|
|FAMOMAXL.PI|Atomic|Floating Point Atomic Maximum Local (Packed Integer)|
|FAMOMINUL.PI|Atomic|Floating Point Atomic Minimum Unsigned Local (Packed Integer)|
|FAMOMAXUL.PI|Atomic|Floating Point Atomic Maximum Unsigned Local (Packed Integer)|
|FAMOMINL.PS|Atomic|Floating Point Atomic Minimum Local (Packed Single)|
|FAMOMAXL.PS|Atomic|Floating Point Atomic Maximum Local (Packed Single)|
|FAMOADDG.PI|Atomic|Floating Point Atomic Add Global (Packed Integer)|
|FAMOSWAPG.PI|Atomic|Floating Point Atomic Maximum Global (Packed Integer)|
|FAMOANDG.PI|Atomic|Floating Point Atomic AND Global (Packed Integer)|
|FAMOORG.PI|Atomic|Floating Point Atomic OR Global (Packed Integer)|
|FAMOXORG.PI|Atomic|Floating Point Atomic XOR Global (Packed Integer)|
|FAMOMING.PI|Atomic|Floating Point Atomic Minimum Global (Packed Integer)|
|FAMOMAXG.PI|Atomic|Floating Point Atomic Maximum Global (Packed Integer)|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Naming**

**Table** **2-1** **Instruction** **Extension** **Definitions** **(Continued)**


|Acronym|Group|Definition|
|---|---|---|
|FAMOMINUG.PI|Atomic|Floating Point Atomic Minimum Unsigned Global (Packed Integer)|
|FAMOMAXUG.PI|Atomic|Floating Point Atomic Maximum Unsigned Global (Packed Integer)|
|FAMOMAXG.PS|Atomic|Floating Point Atomic Minimum Global (Packed Single)|
|FAMOMING.PS|Atomic|Floating Point Atomic Maximum Global (Packed Single)|
|AMOSWAPL.W|Atomic|Atomic Swap Local Word|
|AMOADDL.W|Atomic|Atomic ADD Local Word|
|AMOXORL.W|Atomic|Atomic XOR Local Word|
|AMOANDL.W|Atomic|Atomic AND Local Word|
|AMOORL.W|Atomic|Atomic OR Local Word|
|AMOMINL.W|Atomic|Atomic Minimum Local Word|
|AMOMAXL.W|Atomic|Atomic Maximum Local Word|
|AMOMINUL.W|Atomic|Atomic Minimum Unsigned Local Word|
|AMOMAXUL.W|Atomic|Atomic Maximum Unsigned Local Word|
|AMOCMPSWAPL.W|Atomic|Atomic Compare-and-Swap Local Word|
|AMOSWAPG.W|Atomic|Atomic Swap Global Word|
|AMOADDG.W|Atomic|Atomic Add Global Word|
|AMOXORG.W|Atomic|Atomic XOR Global Word|
|AMOANDG.W|Atomic|Atomic AND Global Word|
|AMOORG.W|Atomic|Atomic OR Global Word|
|AMOMING.W|Atomic|Atomic Minimum Global Word|
|AMOMAXG.W|Atomic|Atomic Maximum Global Word|
|AMOMINUG.W|Atomic|Atomic Minimum Unsigned Global Word|
|AMOMAXUG.W|Atomic|Atomic Maximum Unsigned Global Word|
|AMOCMPSWAPG.W|Atomic|Atomic Compare-and-Swap Global Word|
|AMOSWAPL.D|Atomic|Atomic Swap Local Doubleword|
|AMOADDL.D|Atomic|Atomic Add Local Doubleword|
|AMOXORL.D|Atomic|Atomic XOR Local Doubleword|
|AMOANDL.D|Atomic|Atomic AND Local Doubleword|
|AMOORL.D|Atomic|Atomic OR Local Doubleword|
|AMOMINL.D|Atomic|Atomic Integer Minimum Local Doubleword|
|AMOMAXL.D|Atomic|Atomic Integer Maximum Local Doubleword|
|AMOMINUL.D|Atomic|Atomic Minimum Unsigned Local Doubleword|
|AMOMAXUL.D|Atomic|Atomic Maximum Unsigned Local Doubleword|
|AMOCMPSWAPL.D|Atomic|Atomic Compare-and-Swap Local Doubleword|
|AMOSWAPG.D|Atomic|Atomic Swap Global Doubleword|
|AMOADDG.D|Atomic|Atomic Add Global Doubleword|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Naming**

**Table** **2-1** **Instruction** **Extension** **Definitions** **(Continued)**


|Acronym|Group|Definition|
|---|---|---|
|AMOXORG.D|Atomic|Atomic XOR Global Doubleword|
|AMOANDG.D|Atomic|Atomic AND Global Doubleword|
|AMOORG.D|Atomic|Atomic OR Global Doubleword|
|AMOMING.D|Atomic|Atomic Minimum Global Doubleword|
|AMOMAXG.D|Atomic|Atomic Maximum Global Doubleword|
|AMOMINUG.D|Atomic|Atomic Minimum Unsigned Global Doubleword|
|AMOMAXUG.D|Atomic|Atomic Maximum Unsigned Global Doubleword|
|AMOCMPSWAPG.D|Atomic|Atomic Compare-and-Swap Global Doubleword|
|SBL|Atomic|Store Byte Local|
|SHL|Atomic|Store Halfword Local|
|SBG|Atomic|Store Byte Global|
|SHG|Atomic|Store Halfword Global|
|**Esperanto** **Tensor** **Instruction** **Extensions**|**Esperanto** **Tensor** **Instruction** **Extensions**|**Esperanto** **Tensor** **Instruction** **Extensions**|
|TensorLoad|Tensor|Load Memory Data to L1 Scratchpad|
|TensorlLoadSetupB|Tensor|Tensor Load Setup B Matrix|
|TensorLoadInterleave8|Tensor|Tensor Load Data Interleaved 8-bit|
|TensorLoadInterleave16|Tensor|Tensor Load Data Interleaved 16-bit|
|TensorLoadTranspose8|Tensor|Tensor Load Data Transpose 8-bit|
|TensorLoadTranspose16|Tensor|Tensor Load Data Transpose 16-bit|
|TensorLoadTranspose32|Tensor|Tensor Load Data Transpose 32-bit|
|TensorLoadL2Scp|Tensor|Tensor Load L2 Scratchpad|
|TensorFMA16A32|Tensor|Tensor Multiply FP16|
|TensorIMA8A32|Tensor|Tensor Multiple Int8|
|TensorFMA32|Tensor|Tensor Multiply FP32|
|TensorQuant|Tensor|Tensor Matrix A Transformations|
|TensorStore|Tensor|Tensor Store to Memory Matrix A|
|TensorStoreFromScp|Tensor|Tensor Store from L1 Scratchpad|
|TensorSend|Tensor|Tensor Send Value from FP Registers|
|TensorRecv|Tensor|Tensor Perform Function from FP Registers|
|TensorReduce|Tensor|Tensor Reduction Function from FP Registers|
|TensorBroadcast|Tensor|Tensor Broadcast from FP Registers|
|TensorWait|Tensor|Tensor Wait to Complete|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Field** **Nomenclature**
#### **2.2 Instruction Field Nomenclature**

In each instruction extension there are fields that define the source and destination for the operation. For example, “rs1” and
“rs2” stand for “register source 1” and “register source 2” respectively. Similarly, “rd” stands for “register destination”.


However, the instruction descriptions for these fields often use the src1 and src2 nomenclature. While src1 and rs1 refer to the
same register element (the same is true for src2 and rs2), they are not strictly the same. The instruction field “rs1” specifies a
floating-point register identifier, while src1 denotes the value found in the register pointed to by rs1.


To differentiate the usage between these terms, the description of the FADDI.PI instruction would be defined as follows:


"FADD.PI adds the 32-bit integer values (src2) stored in the floating-point register pointed to by rs2, to the 32-bit integer value
(src1) stored in the floating-point register pointed to by rs1. The 32-bit integer results are written to the destination floatingpoint register rd.”

#### **2.3 Base Instruction Formats**

There are four different instruction formats in the RISC-V base architecture, defined as R-type, I-type, S-type, and U-type as
shown in Figure 2-1.


**R-Type**

|Col1|31|Col3|25|Col5|24|20|19|Col9|15|14|12|11|Col14|7|6|Col17|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|||Funct7||||Source2 [rs2]||Source1 [rs1]|||Funct3||Destination [rd]|||Opcode||
|**I-Type**|**I-Type**|||||||||||||||||
||31|||||20|19||15|14|<br>12|11||7|6||0|
||||imm[11:0]|imm[11:0]||||Source1 [rs1]|||Funct3||Destination [rd]|||Opcode||
|**S-Type **|**S-Type **|||||||||||||||||
||31||25||24|20|19||15|14|<br>12|11||7|6||0|
|||imm[11:5]||||Source2 [rs2]||Source1 [rs1]|||Funct3||imm[4:0]|||Opcode||
|**U-Type**|**U-Type**|||||||||||||||||
||31||||||||||12|11||7|6||0|
|||||||imm[31:12]|||||||Destination [rd]|||Opcode||



**Figure** **2-1** **Base** **Instruction** **Formats**

As shown in Figure 2-1, the source (rs1 and rs2) and destination (rd) registers are located at the same position for all four
instructions formats to simplify decoding. The immediate values shown are always sign-extended,



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Extension** **Encoding**
#### **2.4 Instruction Extension Encoding**

Table 2-2 shows the encoding of Esperanto instruction extension for the Packed Single, Packed Integer, Atomic, and Mask
instructions.


**Table** **2-2** **Encoding** **of** **Instruction** **Extensions**




























|3 1 3 0 2 9 2 8 2 7 2 6 2 5 2 4 2 3 2 2 2 1 2 0 Packed-Single Instructions|Col2|Col3|19 18 17 16 15|14 13 12|11 10 9 8 7|6 5 4 3 2 1 0|Name|Group|
|---|---|---|---|---|---|---|---|---|
|imm[11:0]|imm[11:0]|imm[11:0]|rs1|101|rd|0000111|FLQ2|P-S|
|imm[11:5]|imm[11:5]|rs2|rs1|101|imm[4:0]|0100111|FSQ2|P-S|
|imm[11:0]|imm[11:0]|imm[11:0]|rs1|010|rd|0001011|FLW.PS|P-S|
|imm[11:5]|imm[11:5]|rs2|rs1|110|imm[4:0]|0001011|FSW.PS|P-S|
|imm[11:0]|imm[11:0]|imm[11:0]|rs1|000|rd|0001011|FBC.PS|P-S|
|000000000000|000000000000|000000000000|rs1|011|rd|0001011|FBCX.PS|P-S|
|imm[19:0]|imm[19:0]|imm[19:0]|imm[19:0]|imm[19:0]|rd|0011111|FBCI.PS|P-S|
|01100|00|rs2|rs1|001|rd|0001011|FGW.PS|P-S|
|01010|00|rs2|rs1|001|rd|0001011|FGH.PS|P-S|
|01001|00|rs2|rs1|001|rd|0001011|FGB.PS|P-S|
|11100|00|rs2|rs1|001|rs3|0001011|FSCW.PS|P-S|
|11010|00|rs2|rs1|001|rs3|0001011|FSCH.PS|P-S|
|11001|00|rs2|rs1|001|rs3|0001011|FSCB.PS|P-S|
|00000|00|rs2|rs1|rm|rd|1111011|FADD.PS|P-S|
|00001|00|rs2|rs1|rm|rd|1111011|FSUB.PS|P-S|
|00010|00|rs2|rs1|rm|rd|1111011|FMUL.PS|P-S|
|00011|00|rs2|rs1|rm|rd|1111011|FDIV.PS|P-S|
|00101|00|rs2|rs1|000|rd|1111011|FMIN.PS|P-S|
|00101|00|rs2|rs1|001|rd|1111011|FMAX.PS|P-S|
|rs3|00|rs2|rs1|rm|rd|1011011|FMADD.PS|P-S|
|rs3|01|rs2|rs1|rm|rd|1011011|FMSUB.PS|P-S|
|rs3|10|rs2|rs1|rm|rd|1011011|FNMSUB.PS|P-S|
|rs3|11|rs2|rs1|rm|rd|1011011|FNMADD.PS|P-S|
|rs3|10|rs2|rs1|010|rd|0111111|FCMOV.PS|P-S|
|11100|11|imm[7:3]|rs1|imm[2:0]|<br>rd|1111011|FSWIZZ.PS|P-S|
|11000|00|00000|rs1|rm|rd|1111011|FCVT.PW.PS|P-S|
|11000|00|00001|rs1|rm|rd|1111011|FCVT.PWU.PS|P-S|
|11010|00|00000|rs1|rm|rd|1111011|FCVT.PS.PW|P-S|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Extension** **Encoding**

**Table** **2-2** **Encoding** **of** **Instruction** **Extensions** **(Continued)**


|3 3 2 2 2 2 2 2 2 2 2 2<br>19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0<br>1 0 9 8 7 6 5 4 3 2 1 0|Col2|Col3|Col4|Col5|Col6|Col7|Col8|Col9|Name|Group|
|---|---|---|---|---|---|---|---|---|---|---|
|11010|00|00001|00001|rs1|rm|rd|rd|1111011|FCVT.PS.PWU|P-S|
|11100|00|00|idx[2:0]|<br>rs1|000|rd|rd|1111011|FMVZ.X.PS|P-S|
|11100|00|00|idx[2:0]|<br>rs1|010|rd|rd|1111011|FMVS.X.PS|P-S|
|00100|00|rs2|rs2|rs1|001|rd|rd|1111011|FSGNJN.PS|P-S|
|00100|00|rs2|rs2|rs1|000|rd|rd|1111011|FSGNJ.PS|P-S|
|00100|00|rs2|rs2|rs1|010|rd|rd|1111011|FSGNJX.PS|P-S|
|10100|00|rs2|rs2|rs1|000|rd|rd|1111011|FLE.PS|P-S|
|10100|00|rs2|rs2|rs1|001|rd|rd|1111011|FLT.PS|P-S|
|10100|00|rs2|rs2|rs1|010|rd|rd|1111011|FEQ.PS|P-S|
|10100|00|rs2|rs2|rs1|100|00|rd|1111011|FLEM.PS|P-S|
|10100|00|rs2|rs2|rs1|101|00|rd|1111011|FLTM.PS|P-S|
|10100|00|rs2|rs2|rs1|110|00|rd|1111011|FEQM.PS|P-S|
|11100|00|00000|00000|rs1|001|rd|rd|1111011|FCLASS.PS|P-S|
|11010|00|01000|01000|rs1|000|rd|rd|1111011|FCVT.PS.F10|P-S|
|11010|00|01001|01001|rs1|000|rd|rd|1111011|FCVT.PS.F11|P-S|
|11010|00|01010|01010|rs1|000|rd|rd|1111011|FCVT.PS.F16|P-S|
|11010|00|10000|10000|rs1|000|rd|rd|1111011|FCVT.PS.UN24|P-S|
|11010|00|10001|10001|rs1|000|rd|rd|1111011|FCVT.PS.UN16|P-S|
|11010|00|10010|10010|rs1|000|rd|rd|1111011|FCVT.PS.UN10|P-S|
|11010|00|10011|10011|rs1|000|rd|rd|1111011|FCVT.PS.UN8|P-S|
|11010|00|10111|10111|rs1|000|rd|rd|1111011|FCVT.PS.UN2|P-S|
|11010|00|11001|11001|rs1|000|rd|rd|1111011|FCVT.PS.SN16|P-S|
|11010|00|11011|11011|rs1|000|rd|rd|1111011|FCVT.PS.SN8|P-S|
|11011|00|01000|01000|rs1|000|rd|rd|1111011|FCVT.F11.PS|P-S|
|11011|00|01001|01001|rs1|000|rd|rd|1111011|FCVT.F16.PS|P-S|
|11011|00|01011|01011|rs1|000|rd|rd|1111011|FCVT.F10.PS|P-S|
|11011|00|10000|10000|rs1|000|rd|rd|1111011|FCVT.UN24.PS|P-S|
|11011|00|10001|10001|rs1|000|rd|rd|1111011|FCVT.UN16.PS|P-S|
|11011|00|10010|10010|rs1|000|rd|rd|1111011|FCVT.UN10.PS|P-S|
|11011|00|10011|10011|rs1|000|rd|rd|1111011|FCVT.UN8.PS|P-S|
|11011|00|10111|10111|rs1|000|rd|rd|1111011|FCVT.UN2.PS|P-S|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Extension** **Encoding**

**Table** **2-2** **Encoding** **of** **Instruction** **Extensions** **(Continued)**

|3 3 2 2 2 2 2 2 2 2 2 2<br>19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0<br>1 0 9 8 7 6 5 4 3 2 1 0|Col2|Col3|Col4|Col5|Col6|Col7|Name|Group|
|---|---|---|---|---|---|---|---|---|
|11011|00|11001|rs1|000|rd|1111011|FCVT.SN16.PS|P-S|
|11011|00|11011|rs1|000|rd|1111011|FCVT.SN8.PS|P-S|
|01011|00|00110|rs1|000|rd|1111011|FSIN.PS|P-S|
|01011|00|00100|rs1|000|rd|1111011|FEXP.PS|P-S|
|01011|00|00011|rs1|000|rd|1111011|FLOG.PS|P-S|
|01011|00|00010|rs1|000|rd|1111011|FFRC.PS|P-S|
|01011|00|00001|rs1|rm|rd|1111011|FROUND.PS|P-S|
|01011|00|00000|rs1|000|rd|1111011|FSQRT.PS|P-S|
|01011|00|00111|rs1|000|rd|1111011|FRCP.PS|P-S|
|01011|00|01000|rs1|000|rd|1111011|FRSQ.PS|P-S|
|10001|00|rs2|rs1|000|rd|1111011|CUBEFACE.PS|P-S|
|10001|00|rs2|rs1|001|rd|1111011|CUBEFACEIDX.PS|P-S|
|10001|00|rs2|rs1|010|rd|1111011|CUBESGNSC.PS|P-S|
|10001|00|rs2|rs1|011|rd|1111011|CUBESGNTC.PS|P-S|
|1000000|1000000|rs2|rs1|111|rd|0111011|BITMIXB|P-S|
|00100|00|rs2|rs1|001|rd|0001011|FG32W.PS|P-S|
|00010|00|rs2|rs1|001|rd|0001011|FG32H.PS|P-S|
|00001|00|rs2|rs1|001|rd|0001011|FG32B.PS|P-S|
|10100|00|rs2|rs1|001|rs3|0001011|FSC32W.PS|P-S|
|10010|00|rs2|rs1|001|rs3|0001011|FSC32H.PS|P-S|
|10001|00|rs2|rs1|001|rs3|0001011|FSC32B.PS|P-S|
|00000|00|rs2|rs1|000|rd|1110111|FCMOVM.PS|P-S|



Packed-Integer Instructions



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Extension** **Encoding**

**Table** **2-2** **Encoding** **of** **Instruction** **Extensions** **(Continued)**

|3 3 2 2 2 2 2 2 2 2 2 2<br>19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0<br>1 0 9 8 7 6 5 4 3 2 1 0|Col2|Col3|Col4|Col5|Col6|Col7|Col8|Name|Group|
|---|---|---|---|---|---|---|---|---|---|
|00011|11|rs2|rs1|010|rd|rd|1111011|FREM.PI|P-I|
|00011|11|rs2|rs1|011|rd|rd|1111011|FREMU.PI|P-I|
|00101|11|rs2|rs1|000|rd|rd|1111011|FMIN.PI|P-I|
|00101|11|rs2|rs1|001|rd|rd|1111011|FMAX.PI|P-I|
|00101|11|rs2|rs1|010|rd|rd|1111011|FMINU.PI|P-I|
|00101|11|rs2|rs1|011|rd|rd|1111011|FMAXU.PI|P-I|
|00111|11|rs2|rs1|000|00|rd|1111011|FLTM.PI|P-I|
|00000|11|rs2|rs1|111|rd|rd|1111011|FAND.PI|P-I|
|00000|11|rs2|rs1|110|rd|rd|1111011|FOR.PI|P-I|
|00000|11|00000|rs1|010|rd|rd|1111011|FNOT.PI|P-I|
|00000|11|rs2|rs1|100|rd|rd|1111011|FXOR.PI|P-I|
|00000|11|rs2|rs1|001|rd|rd|1111011|FSLL.PI|P-I|
|00000|11|rs2|rs1|101|rd|rd|1111011|FSRL.PI|P-I|
|00001|11|rs2|rs1|101|rd|rd|1111011|FSRA.PI|P-I|
|10100|11|rs2|rs1|000|rd|rd|1111011|FLE.PI|P-I|
|10100|11|rs2|rs1|001|rd|rd|1111011|FLT.PI|P-I|
|10100|11|rs2|rs1|010|rd|rd|1111011|FEQ.PI|P-I|
|10100|11|rs2|rs1|011|rd|rd|1111011|FLTU.PI|P-I|
|10100|11|00000|rs1|100|00|rd|1111011|FSETM.PI|P-I|
|imm[9:5]|10|imm[4:0]|rs1|000|rd|rd|0111111|FADDI.PI|P-I|
|imm[9:5]|10|imm[4:0]|rs1|001|rd|rd|0111111|FANDI.PI|P-I|
|01001|11|imm[4:0]|rs1|001|rd|rd|1111011|FSLLI.PI|P-I|
|01001|11|imm[4:0]|rs1|101|rd|rd|1111011|FSRLI.PI|P-I|
|01001|11|imm[4:0]|rs1|111|rd|rd|1111011|FSRAI.PI|P-I|
|1000000|1000000|rs2|rs1|110|rd|rd|0111011|PACKB|P-I|
|00100|11|00000|rs1|000|rd|rd|1111011|FPACKREPB.PI|P-I|
|00100|11|00000|rs1|001|rd|rd|1111011|FPACKREPH.PI|P-I|
|00000|11|00000|rs1|011|rd|rd|1111011|FSAT8.PI|P-I|
|00000|11|00001|rs1|011|rd|rd|1111011|FSATU8.PI|P-I|



Mask Instructions


01010 11 imm[7:3] rs1 imm[2:0] 00 rd 1111011 MOV.M.X Mask



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Extension** **Encoding**

**Table** **2-2** **Encoding** **of** **Instruction** **Extensions** **(Continued)**


Atomic Instructions


|00010|00|00000|rs1|111|rd|0001011|FLWL.PS|Atomic|
|---|---|---|---|---|---|---|---|---|
|01010|00|00000|rs1|111|rs2|0001011|FSWL.PS|Atomic|
|10000|00|rs2|rs1|111|rd|0001011|FGBL.PS|Atomic|
|10001|00|rs2|rs1|111|rd|0001011|FGHL.PS|Atomic|
|10010|00|rs2|rs1|111|rd|0001011|FGWL.PS|Atomic|
|11000|00|rs2|rs1|111|rd|0001011|FSCBL.PS|Atomic|
|11001|00|rs2|rs1|111|rd|0001011|FSCHL.PS|Atomic|
|11010|00|rs2|rs1|111|rd|0001011|FSCWL.PS|Atomic|
|00010|01|00000|rs1|111|rd|0001011|FLWG.PS|Atomic|
|01010|01|00000|rs1|111|rs2|0001011|FSWG.PS|Atomic|
|10000|01|rs2|rs1|111|rd|0001011|FGBG.PS|Atomic|
|10001|01|rs2|rs1|111|rd|0001011|FGHG.PS|Atomic|
|10010|01|rs2|rs1|111|rd|0001011|FGWG.PS|Atomic|
|11000|01|rs2|rs1|111|rd|0001011|FSCBG.PS|Atomic|
|11001|01|rs2|rs1|111|rd|0001011|FSCHG.PS|Atomic|
|11010|01|rs2|rs1|111|rd|0001011|FSCWG.PS|Atomic|
|00000|11|rs2|rs1|100|rd|0001011|FAMOADDL.PI|Atomic|
|00001|11|rs2|rs1|100|rd|0001011|FAMOSWAPL.PI|Atomic|
|00010|11|rs2|rs1|100|rd|0001011|FAMOANDL.PI|Atomic|
|00011|11|rs2|rs1|100|rd|0001011|FAMOORL.PI|Atomic|
|00100|11|rs2|rs1|100|rd|0001011|FAMOXORL.PI|Atomic|
|00101|11|rs2|rs1|100|rd|0001011|FAMOMINL.PI|Atomic|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Extension** **Encoding**

**Table** **2-2** **Encoding** **of** **Instruction** **Extensions** **(Continued)**


|3 3 2 2 2 2 2 2 2 2 2 2<br>19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0<br>1 0 9 8 7 6 5 4 3 2 1 0|Col2|Col3|Col4|Col5|Col6|Col7|Col8|Name|Group|
|---|---|---|---|---|---|---|---|---|---|
|00110|11|11|rs2|rs1|100|rd|0001011|FAMOMAXL.PI|Atomic|
|00111|11|11|rs2|rs1|100|rd|0001011|FAMOMINUL.PI|Atomic|
|01000|11|11|rs2|rs1|100|rd|0001011|FAMOMAXUL.PI|Atomic|
|00101|00|00|rs2|rs1|100|rd|0001011|FAMOMAXL.PS|Atomic|
|00110|00|00|rs2|rs1|100|rd|0001011|FAMOMINL.PS|Atomic|
|10000|11|11|rs2|rs1|100|rd|0001011|FAMOADDG.PI|Atomic|
|10001|11|11|rs2|rs1|100|rd|0001011|FAMOSWAPG.PI|Atomic|
|10010|11|11|rs2|rs1|100|rd|0001011|FAMOANDG.PI|Atomic|
|10011|11|11|rs2|rs1|100|rd|0001011|FAMOORG.PI|Atomic|
|10100|11|11|rs2|rs1|100|rd|0001011|FAMOXORG.PI|Atomic|
|10101|11|11|rs2|rs1|100|rd|0001011|FAMOMING.PI|Atomic|
|10110|11|11|rs2|rs1|100|rd|0001011|FAMOMAXG.PI|Atomic|
|10111|11|11|rs2|rs1|100|rd|0001011|FAMOMINUG.PI|Atomic|
|11000|11|11|rs2|rs1|100|rd|0001011|FAMOMAXUG.PI|Atomic|
|10101|00|00|rs2|rs1|100|rd|0001011|FAMOMAXG.PS|Atomic|
|10110|00|00|rs2|rs1|100|rd|0001011|FAMOMING.PS|Atomic|
|00001|0|0|<br>rs2|rs1|010|rd|0111011|AMOSWAPL.W|Atomic|
|00000|0|0|<br>rs2|rs1|010|rd|0111011|AMOADDL.W|Atomic|
|00100|0|0|<br>rs2|rs1|010|rd|0111011|AMOXORL.W|Atomic|
|01100|0|0|<br>rs2|rs1|010|rd|0111011|AMOANDL.W|Atomic|
|01000|0|0|<br>rs2|rs1|010|rd|0111011|AMOORL.W|Atomic|
|10000|0|0|<br>rs2|rs1|010|rd|0111011|AMOMINL.W|Atomic|
|10100|0|0|<br>rs2|rs1|010|rd|0111011|AMOMAXL.W|Atomic|
|11000|0|0|<br>rs2|rs1|010|rd|0111011|AMOMINUL.W|Atomic|
|11100|0|0|<br>rs2|rs1|010|rd|0111011|AMOMAXUL.W|Atomic|
|00001|0|1|<br>rs2|rs1|010|rd|0111011|AMOSWAPG.W|Atomic|
|00000|0|1|<br>rs2|rs1|010|rd|0111011|AMOADDG.W|Atomic|
|00100|0|1|<br>rs2|rs1|010|rd|0111011|AMOXORG.W|Atomic|
|01100|0|1|<br>rs2|rs1|010|rd|0111011|AMOANDG.W|Atomic|
|01000|0|1|<br>rs2|rs1|010|rd|0111011|AMOORG.W|Atomic|
|10000|0|1|<br>rs2|rs1|010|rd|0111011|AMOMING.W|Atomic|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Extension** **Encoding**

**Table** **2-2** **Encoding** **of** **Instruction** **Extensions** **(Continued)**


|3 3 2 2 2 2 2 2 2 2 2 2<br>19 18 17 16 15 14 13 12 11 10 9 8 7 6 5 4 3 2 1 0<br>1 0 9 8 7 6 5 4 3 2 1 0|Col2|Col3|Col4|Col5|Col6|Col7|Col8|Name|Group|
|---|---|---|---|---|---|---|---|---|---|
|10100|0|1|<br>rs2|rs1|010|rd|0111011|AMOMAXG.W|Atomic|
|11000|0|1|<br>rs2|rs1|010|rd|0111011|AMOMINUG.W|Atomic|
|11100|0|1|<br>rs2|rs1|010|rd|0111011|AMOMAXUG.W|Atomic|
|00001|0|0|<br>rs2|rs1|011|rd|0111011|AMOSWAPL.D|Atomic|
|00000|0|0|<br>rs2|rs1|011|rd|0111011|AMOADDL.D|Atomic|
|00100|0|0|<br>rs2|rs1|011|rd|0111011|AMOXORL.D|Atomic|
|01100|0|0|<br>rs2|rs1|011|rd|0111011|AMOANDL.D|Atomic|
|01000|0|0|<br>rs2|rs1|011|rd|0111011|AMOORL.D|Atomic|
|10000|0|0|<br>rs2|rs1|011|rd|0111011|AMOMINL.D|Atomic|
|10100|0|0|<br>rs2|rs1|011|rd|0111011|AMOMAXL.D|Atomic|
|11000|0|0|<br>rs2|rs1|011|rd|0111011|AMOMINUL.D|Atomic|
|11100|0|0|<br>rs2|rs1|011|rd|0111011|AMOMAXUL.D|Atomic|
|00001|0|1|<br>rs2|rs1|011|rd|0111011|AMOSWAPG.D|Atomic|
|00000|0|1|<br>rs2|rs1|011|rd|0111011|AMOADDG.D|Atomic|
|00100|0|1|<br>rs2|rs1|011|rd|0111011|AMOXORG.D|Atomic|
|01100|0|1|<br>rs2|rs1|011|rd|0111011|AMOANDG.D|Atomic|
|01000|0|1|<br>rs2|rs1|011|rd|0111011|AMOORG.D|Atomic|
|10000|0|1|<br>rs2|rs1|011|rd|0111011|AMOMING.D|Atomic|
|10100|0|1|<br>rs2|rs1|011|rd|0111011|AMOMAXG.D|Atomic|
|11000|0|1|<br>rs2|rs1|011|rd|0111011|AMOMINUG.D|Atomic|
|11100|0|1|<br>rs2|rs1|011|rd|0111011|AMOMAXUG.D|Atomic|
|00010|0|0|<br>rs2|rs1|011|00000|0111011|SBL|Atomic|
|00011|0|0|<br>rs2|rs1|011|00000|0111011|SHL|Atomic|
|00010|0|1|<br>rs2|rs1|011|00000|0111011|SBG|Atomic|
|00011|0|1|<br>rs2|rs1|011|00000|0111011|SHG|Atomic|



**2.** **Esperanto** **Instruction** **Extensions** **Overview** **Instruction** **Extension** **Encoding**



