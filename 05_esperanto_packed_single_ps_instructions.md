### **5 Esperanto Packed-Single (PS) Instructions**

The packed single instructions differ from the RISC-V specification in that they operate on 256-bit wide packed single registers. These registers are made up of either eight 32-bit floating point (FP) elements. The register elements are numbered 7:0
(32-bit). The operation takes place ONLY if the corresponding m0 bit is set.


The packed single instructions are divided into groups which are described below.

#### **5.1 Load/Store Instructions**

The load/store instruction extensions, such as FLW.PS, FLQ2, FSW.PS, and FSQ2 use bits of m0 to determine whether to load
into or store from an element of the 256-bit ps register to corresponding elements of contiguous 256 bits of memory. In these
instruction, the ‘W’ portion of the name indicates a 32-bit value, while the ‘Q2’ portion of the name indicates a 256-bit value.

#### **5.2 Broadcast Instructions**

The broadcast operations are similar to load/store operations, except that they load from either a single 32-bit chunk of memory (FBC) or a 20-bit immediate field (FCBI) into the corresponding elements of the ps reg. For the FBCI instruction, the 20bit immediate field is expanded into a 32b IEEE FP by appending 3 additional replicas of its lowest 4 bits (imm[3:0]), incremented by immediate[3]).

#### **5.3 Gather/Scatter and Restricted Gather/Scatter Instructions**

The Gather and Scatter instructions are also similar to load/store operations, but instead of conditionally loading or storing
into consecutive memory addresses, they use elements of a second vector register as an index into a memory block. The Gather
instruction can load 32 bits (FGW.PS), or 16 bits (FGH.PS), or 8 bits (FGB.PS). The FGH.PS and FGB.PS instructions are signextended to 32 bits on a load. The operation starts with the element indicated by the GSC_PROGRESS CSR. If the execution
traps for some reason, the GSC_PROGRESS CSR is updated with the element index to indicate the first element that was not
transferred, enabling it to restart where it left off. The CSR is cleared upon completion of the operation.


The restricted gather instructions (FG32B.PS, FG32H.PS, and FG32W.PS) and the restricted scatter instructions (FSC32B.PS,
FSC32H.PS, and FSC32W.PS) are similar to the gather/scatter instructions described above, but instead of arbitrary indices,
they restrict memory to be 256-bit aligned. Same as with the gather/scatter instructions above, the B, H, and W portions of the
name indicate Byte, Halfword, and Word operations respectively. The indices used for these operations are 3, 4, or 5 bits for the
W/H/B instruction respectively.

#### **5.4 Computational Instructions**

For computational instructions, each of the elements gets the result of the operation, similar to load/store operations. Computational instructions include:

- Floating Point Add (FADD.PS)

- Floating Point Subtract (FSUB.PS)

- Floating Point Multiply (FMUL.PS)

- Floating Point Multiply Add (FMADD.PS)

- Floating Point Multiply Subtract (FMSUB.PS)

- Floating Point Negate Multiply Add (FNMADD.PS)

- Floating Point Negate Multiply Subtract (FNMSUB.PS)

- Floating Point Divide (FDIV.PS)



**5.** **Esperanto** **Packed-Single** **(PS)** **Instructions** **Convert** **and** **Move** **Instructions**

 - Floating Point Square Root (FSQRT.PS)

 - Floating Point Minimum (FMIN.PS)

 - Floating Point Maximum (FMAX.PS)


All operations specify a rounding mode except for FMIN.PS and FMAX.PS. Note that if nth bit of m0 is 0, element n of the destination register is unchanged.

#### **5.5 Convert and Move Instructions**

The FCMOV.PS instruction select between the elements of two sources depending on whether the corresponding element of a
third source is zero or nonzero, and moves it to an element of the destination.


The FCMOVM.PS instruction is similar, but uses the m0 bit to select one of two sources to store into the corresponding element of the destination.


The FSWIZZ.PS instruction does a permutation, using an 8 bit immediate field made up of four 2-bit selection bits (sel0..3).
The value of selN says which element of the source half (4 elements) is put into element N of the destination half (also 4 elements), for both upper and lower halves. If the mask0 bit N is set, then element N[2], sel[N[1:0]] is stored in element N of the
destination.


The FSGNJ.PS instruction takes the sign of one element and inserts it into the sign bit of another element. Similarly, the FSFNJN.PS instruction negates and inserts into the sign bit of another element, and the FSGNJX.PS instruction XOR’s the element
into the sign bit of another element. In all cases, the result is stored in the destination element under the control of m0.


The FMVZ.X.PS chooses one element of a packed register and moves it, zero extended, into an integer reg. The element is chosen by an immediate field in the instruction. Similarly, the FMVS.X.PS instruction does the same but sign extends instead of
zero extending.


The convert instructions, such as FCVT.PW.PS, FCVT.PWU.PS, FCVT.PS.PW, and FCVT.PS.PWU convert an FP source element to a signed or unsigned integer (with rounding mode) or the reverse, and store the result it into the corresponding element of the destination. In the naming convention, the instructions contains a ‘U’ indicate and unsigned value. Instruction
without the ‘U’ indicate a signed value.


The FCVT.F16.PS converts from a 32-bit FP value to a 16-bit FP value.


The FCVT.PS.F16 converts a 16-bit FP value to 32-bit FP value.


The FFRX computes the modf (fractional portion) of each element and stores it in the destination


The FROUND.PS rounds each element according to the rounding mode in the instruction and stores it in the destination.

#### **5.6 Floating Point Compare Instructions**

The ET-SoC-1 supports the following packed single compare instructions.

 - Floating Point Equal (FEQ.PS)

 - Floating Point Equal Mask (FEQM.PS)

 - Floating Point Less Than or Equal (FLE.PS)

 - Floating Point Less Than or Equal Mask (FLEM.PS)

 - Floating Point Less Than (FLT.PS)

 - Floating Point Less Than Mask (FLTM.PS)

 - Floating Point Classify (FCLASS.PS)


With the exception of FCLASS.PS, each instruction above compares two floating point numbers for equal, less than or equal, or
less than. The ‘M’ variant of each instruction type puts the true/false result into the corresponding bit of the selected destination
mask register, otherwise it stores all 1’s or all 0’s into the destination register.



**5.** **Esperanto** **Packed-Single** **(PS)** **Instructions** **Transcendental** **Instructions**

The FCLASS instruction performs a floating point classify operation and puts the 10-bit class of each element into the corresponding element of the destination.

#### **5.7 Transcendental Instructions**

The FSIN.PS computes the sine of 2pi*each element and stores it into the destination. FFRC should be executed to bring the
source into the -1..1 range. No rounding mode. This traps with mcause = 30 and is emulated in firmware on the ET-SoC1.


The FEXP.PS computes 2^source of each source element.


The FLOG.PS instruction computes log2 of each element.


The FRCP.PS instruction computes 1/X of each element. This instruction always rounds towards zero.


The FRSQ.PS instruction computes 1/sqrt(X). This traps with mcause = 30 and is emulated in firmware on the ET-SOC1.

#### **5.8 Packed Single Instruction Definitions**

Table 5-1 shows a list of Esperanto packed single instructions. Each encoding and operation of each of these instructions is
described after the table below, The order of instruction follows the order shown in Table 5-1,


Within each instruction group, the instructions are listed in alphabetical order.


**Table** **5-1** **Definition** **of** **Packed** **Single** **Instructions**


|Instruction Mnemonic|Description|
|---|---|
|**Load** **and** **Store** **Instructions**|**Load** **and** **Store** **Instructions**|
|FLQ2|Loads 256 consecutive bits from memory and stores them in the destination fd register.|
|FLW.PS|Loads 256 consecutive bits from memory and stores them in destination an fd register.|
|FSQ2|Stores the contents of a floating point register into 256 consecutive bits in memory.|
|FSW.PS|Stores the contents of a floating point register into 256 consecutive bits in memory.|
|**Broadcast** **Instructions**|**Broadcast** **Instructions**|
|FBC.PS|Broadcasts 32 bits from memory into the eight 32-bit elements of a floating point register.|
|FBCI.PS|Expands the 20-bit immediate field in the instruction to an fp32 value and broadcasts this value into <br>the eight elements of a floating point register.|
|FBCX.PS|Broadcasts the lower 32 bites of an integer register to one or more of the eight components of the <br>ps register, as indicated by the mask.|
|**Gather** **and** **Scatter** **Instructions**|**Gather** **and** **Scatter** **Instructions**|
|FGB.PS|Gathers eight arbitrary 9-bit memory locations and stores them in the destination fd register after <br>sign-extension to 32 bits.|
|FGH.PS|Gathers eight arbitrary 16-bit memory locations and stores them in the destination fd register after <br>sign-extension to 32 bits.|
|FGW.PS|Gathers eight arbitrary 32-bit memory locations and stores them in the destination fd register.|
|FG32B.PS|Restricted gather of bytes from a 32-byte aligned block of data pointed to by the second source <br>operand as defined by the 5-bit index in the first source operand.|
|FG32H.PS|Restricted gather of 16-bit half words from a 32-byte aligned block of data pointed to by the second <br>source operand as defined by the 4-bit index in the first source operand.|
|FG32W.PS|Restricted gather of 32-bit words from a 32-byte aligned block of data pointed to by the second <br>source operand as defined by the 3-bit index in the first source operand.|



**5.** **Esperanto** **Packed-Single** **(PS)** **Instructions** **Packed** **Single** **Instruction** **Definitions**

**Table** **5-1** **Definition** **of** **Packed** **Single** **Instructions** **(Continued)**


|Instruction Mnemonic|Description|
|---|---|
|FSCB.PS|Scatters the 8 low order bits of each of the eight elements of a floating point register into eight arbi- <br>trary 8-bit memory locations.|
|FSCH.PS|Scatters the 16 low order bits of each of the eight elements of a floating point register into eight <br>arbitrary 16-bit memory locations.|
|FSCW.PS|Scatters the eight 32-bit elements of a floating point register into eight arbitrary 32-bit memory loca- <br>tions.|
|FSC32B.PS|Restricted scatter of bytes from the third source operand on a 32-byte aligned block of data pointed <br>to by the second source operand as defined by the 5-bit index in the first source operand.|
|FSC32H.PS|Restricted scatter of 16-bit halfwords from the third source operand on a 32-byte aligned block of <br>data pointed to by the second source operand as defined by the 4-bit index in the first source oper- <br>and.|
|FSC32W.PS|Restricted scatter of 32-bit words from the third source operand on a 32-byte aligned block of data <br>pointed to by the second source operand as defined by the 3-bit index in the first source operand.|
|**Computational** **Instructions**|**Computational** **Instructions**|
|FADD.PS|Performs a floating point add (FADD) on eight float32 components.|
|FDIV.PS|Performs a floating point divide (FDIV) on eight float32 components.|
|FMADD.PS|Performs a floating point multiply add (FMADD) on eight float32 components.|
|FMAX.PS|Performs a floating point maximum (FMAX) on eight float32 components.|
|FMIN.PS|Performs a floating point minimum (FMIN) on eight float32 components.|
|FMUL.PS|Performs a floating point multiple (FMUL) on eight float32 components.|
|FMSUB.PS|Performs a floating point multiply subtract (FMSUB) on eight float32 components.|
|FNMADD.PS|Performs a floating point negative multiply add (FNMADD) on eight float32 components.|
|FNMSUB.PS|Performs a floating point negative multiply subtract (FNMSUB) on eight float32 components.|
|FSQRT.PS|Performs a floating point square root (FSQRT) on eight float32 components.|
|FSUB.PS|Performs a floating point subtract (FSUB) on eight float32 components.|
|**Conversion** **and** **Move** **Instructions**|**Conversion** **and** **Move** **Instructions**|
|FCMOV.PS|For each component, conditionally move from src2 or src3 based on the boolean value located in <br>src1.|
|FCMOVM.PS|For each component, conditionally move from src1 or src2 based on the boolean value located in <br>mask register m0.|
|FCVT.F16.PS|Down-convert each 32-bit sub-element from float32 down to float16 (according to the FCSR round- <br>ing mode).|
|FCVT.PS.F16|Up-convert the upper 16 bits of each 32-bit sub-element from float16 to float32.|
|FCVT.PS.PW|Convert each component from int32 to float32.|
|FCVT.PS.PWU|Convert each component from uint32 to float32.|
|FCVT.PW.PS|Convert each float32 component into a signed 32-bit number and store in the fp destination register <br>using the encoded rounding mode.|
|FCVT.PWU.PS|Convert each float32 component into an unsigned 32-bit number and store in the fp destination reg- <br>ister using the encoded rounding mode.|
|FFRC.PS|Computes the fractional portion of each float32 component.|



**5.** **Esperanto** **Packed-Single** **(PS)** **Instructions** **Packed** **Single** **Instruction** **Definitions**

**Table** **5-1** **Definition** **of** **Packed** **Single** **Instructions** **(Continued)**


|Instruction Mnemonic|Description|
|---|---|
|FMVS.X.PS|Moves one component from the ps register into the lower 32 bits of an integer register. Upper 32 <br>bits are sign extended.|
|FMVZ.X.PS|Moves one of the eight components of the ps register into the lower 32 bits of an integer register. <br>Upper 32 bits are zeroed out.|
|FROUND.PS|Rounds each component according to the rounding mode encoded in the instruction.|
|FSGNJ.PS|Performs a floating point to floating point sign injection (FSGNJ) on each of the eight float32 com- <br>ponents.|
|FSGNJN.PS|Performs a floating point to floating point sign injection negative (FSGNJN) on each of the eight <br>float32 components.|
|FSGNJX.PS|Performs a floating point to floating point sign injection XOR (FSGNJX) on each of the eight float32 <br>components.|
|FSWIZZ.PS|For each of the four elements in the low 128 bits of the destination register, this instruction allows <br>for selecting any of the four elements in src1’s low 128 bits according to the selector located in the <br>immediate field.|
|**Floating** **Point** **Compare** **Instructions**|**Floating** **Point** **Compare** **Instructions**|
|FCLASS.PS|Perform a classify operation on each 32-bit component following the base ISA rules, leaving the 10- <br>bit mask result in floating point register fd.|
|FEQ.PS|Perform an IEEE 754 compare equal between each 32-bit component following the base ISA rules, <br>leaving the boolean result in floating point register fd.|
|FEQM.PS|Perform an IEEE 754 compare equal between each 32-bit component following the base ISA rules, <br>leaving the boolean result in mask register md.|
|FLE.PS|Perform an IEEE 754 compare less than equal between each 32-bit component following the base <br>ISA rules, leaving the boolean result in floating point register fd.|
|FLEM.PS|Perform an IEEE 754 compare less than equal between each 32-bit component following the base <br>ISA rules, leaving the boolean result in mask register md.|
|FLT.PS|Perform an IEEE 754 compare less than between each 32-bit component following the base ISA <br>rules, leaving the boolean result in floating point register fd.|
|FLTM.PS|Perform an IEEE 754 compare less than between each 32-bit component following the base ISA <br>rules, leaving the boolean result in mask register md.|
|**Transcendental** **Instructions**|**Transcendental** **Instructions**|
|FEXP.PS|Performs an exp2() on each float32 component.|
|FLOG.PS|Performs a log2() on eight float32 components.|
|FRCP.PS|Performs the reciprocal on each float32 component.|
|FRSQ.PS|Performs the reciprocal square root of each float32 component.|
|FSIN.PS|Performs a sin(2·pi·x) on each float32 component lower than 1.0 in absolute value.|



**5.** **Esperanto** **Packed-Single** **(PS)** **Instructions** **Packed** **Single** **Instructions** **—** **Encoding** **and** **Operation**
#### **5.9 Packed Single Instructions — Encoding and Operation**

The following pages define each Packed Single instruction. Each individual instruction contains the following elements:

 - Instruction acronym

 - Instruction name

 - Encoding

 - Format

 - Description

 - Operation



|31|Col2|20|19|Col5|15|14|Col8|12|11|Col11|7|6|Col14|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||imm[11:0]|||fs1|||010|||fd|||00010||1|1|


**Name:** Floating point load word packed single


**Format:** flw.ps fd, offset(rs1)


**Description:** Loads 256 consecutive bits from memory and stores them in eight consecutive elements of the
destination (fd) register, e0 through e7. The e0 register stores bits 31:0, and the e7 register stores bits 255:224.
The effective address of the load is calculated by adding a signed immediate offset to the value in register rs1. The
mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.


**Operation** :
addr = rs1 + sext(offset, 64);
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e0 = MEM(addr + 4*i, 32);
}



|31|Col2|25|24|Col5|20|19|Col8|15|14|Col11|12|11|Col14|7|6|Col17|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||imm[11:5]|||fs2|||rs1|||110|||imm[4:0]|||00010||1|1|


**Name:** Floating point store word packed single


**Format:** fsw.ps fs2, offset(rs1)


**Description:** Stores the data in source register fd into 256 consecutive bits in memory.

Stores the contents of eight consecutive elements of the floating point destination (fd) register, e0 through e7, to
256 consecutive bits in memory. The e0 register contains bits 31:0, and the e7 register contains bits 255:224.

The effective address of the store is calculated by adding a signed immediate offset to the value in register rs1. The
mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update memory.


**Operation** :


addr = rs1 + sext(offset, 64);
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) MEM(addr + 4*i, 32) = fs2.e<i>;
}



|31|Col2|20|19|Col5|15|14|Col8|12|11|Col11|7|6|Col14|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||imm[11:0]|||fs1|||101|||fd|||00001||1|1|


**Name:** Floating point load unmasked 256-bits


**Format:** flq2 fd, offset(rs1)


**Description:** Loads 256 consecutive bits from memory and stores them in the destination register fd. The effective
address of the load is calculated by adding a signed immediate offset to the value in register rs1.


**Operation** :


fd = MEM(rs1 + sext(offset, 64), 256)



|31|Col2|25|24|Col5|20|19|Col8|15|14|Col11|12|11|Col14|7|6|Col17|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||imm[11:5]|||fs2|||rs1|||101|||imm[4:0]|||01001||1|1|


**Name:** Floating point store unmasked 256-bits


**Format:** fsq2 fs2, offset(rs1)


**Description** : Stores the data in source register fd into 256 consecutive bits in memory. The effective address of the
store is calculated by adding a signed immediate offset to the value in register rs1.


**Operation** :


MEM(rs1 + sext(offset,64), 256) = fs2[*];



|31|Col2|20|19|Col5|15|14|Col8|12|11|Col11|7|6|Col14|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||imm[11:0]|||rs1|||000|||rd|||00010||1|1|


**Name:** Floating point broadcast packed single


**Format:** fbc.ps fd, offset(rs1)


**Description:** Broadcasts a 32 bit value from memory into eight consecutive 32-bit elements of a floating point register (fd). The effective address of the broadcast is calculated by adding a signed immediate offset to the value in
register rs1.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.


**Operation** :
if (m0 != 0) {

tmp = MEM(rs1 + sext(offset, 64), 32);
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = tmp;
}
}



|31|20|19|15|14|12|11|Col8|7|6|Col11|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||imm[19:0]||||||fd|||00111||1|1|


**Name:** Floating point broadcast of 20-bit immediate to FP register, packed single


**Format:** fbci.ps fd, imm20


**Description:** This instruction expands the 20-bit immediate in the instruction to an fp32 value and broadcasts this
value into the eight elements of a floating point register (fd). The immediate field codifies bits 31:12 of a IEEE754
single precision float point number (i.e. - 1 sign bit, 8 exponent bits, and 11 mantissa bits). To fill the missing lower
12 mantissa bits of a 32-bit floating point value, the 4 lower bits of the 20-bit immediate value are replicated using
the formula shown in the Operation section below.


**Operation** :
low4 = imm20 & 0xf;
low12 = low4 < 8

? ((low4 << 8) | (low4 << 4) | low4)
: ((low4 << 8) | (low4 << 4) | (low4 + 1));
tmp = (imm20 << 12) | low12;
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = tmp;
}



|31|Col2|20|19|Col5|15|14|Col8|12|11|Col11|7|6|Col14|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||000000000000|||rs1|||011|||fd|||00010||1|1|


**Name:** Floating point broadcast packed single


**Format:** fbcx.ps fd, rs1


**Description:** Broadcasts the lower 32 bits of the integer register rs1 to one or more of the eight 32-bit elements of
the destination register fd, as indicated by the mask. A mask value of 0 is a legal value and will result in no data
movement.


**Operation** :
tmp = rs1[31:0];
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = tmp;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01001||00||rs2|||fs1|||001|||fd|||00010|1|1|


**Name:** Floating point gather byte packed single


**Format:** fgb.ps fd, fs1(rs2)


**Description:** Gathers eight arbitrary 8-bit memory locations, sign-extends the values to 32 bits, and stores them in
the eight 32-bit elements of the destination register fd. The effective addresses of the memory accesses are calculated by adding the 32-bit elements of register fs1, sign-extended to 64 bits, to the value in register rs2.
If the instruction traps halfway through its execution the value of GSC_PROGRESS is updated with the next element to be processed.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (gsc_progress >= i && m0.bit<i>)

fd.e<i> = sext(MEM(rs2 + sext(fs1.e<i>,64), 8), 32);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01010||00||rs2|||fs1|||001|||fd|||00010|1|1|


**Name:** Floating point gather half word packed single


**Format:** fgh.ps fd, fs1(rs2)


**Description:** Gathers eight arbitrary 16-bit memory locations, sign-extends the values to 32 bits, and stores them
in the eight 32-bit elements of the destination register fd. The effective addresses of the memory accesses are calculated by adding the 32-bit elements of register fs1, sign-extended to 64 bits, to the value in register rs2.
If the instruction traps halfway through its execution the value of GSC_PROGRESS is updated with the next element to be processed.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (gsc_progress >= i && m0.bit<i>)

fd.e<i> = sext(MEM(rs2 + sext(fs1.e<i>,64), 16), 32);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01100||00||rs2|||fs1|||001|||fd|||00010|1|1|


**Name:** Floating point gather word packed single


**Format:** fgw.ps fd, fs1(rs2)


**Description:** Gathers eight arbitrary 32-bit memory locations and stores them in the eight 32-bit elements of the
destination register fd. The effective addresses of the memory accesses are calculated by adding the 32-bit elements of register fs1, sign-extended to 64 bits, to the value in register rs2.
If the instruction traps halfway through its execution the value of GSC_PROGRESS is updated with the next element to be processed.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (gsc_progress >= i && m0.bit<i>)

fd.e<i> = MEM(rs2 + sext(fs1.e<i>,64), 32);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11001||00||rs2|||fs1|||001|||fs3|||00010|1|1|


**Name:** Floating point scatter byte packed single


**Format:** fscb.ps fd, fs1(rs2)


**Description:** Scatters the lower 8 bits of each of the eight 32-bit elements of the source register fd into eight arbitrary 8-bit memory locations. The effective addresses of the memory accesses are calculated by adding the 32-bit
elements of register fs1, sign-extended to 64 bits, to the value in register rs2.
If the instruction traps halfway through its execution the value of GSC_PROGRESS is updated with the next element to be processed.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update memory.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (gsc_progress >= i && m0.bit<i>)

MEM(rs2 + sext(fs1.e<i>,64), 8) = fd.b<4*i>;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11010||00||rs2|||fs1|||001|||fs3|||00010|1|1|


**Name:** Floating point scatter half word packed single


**Format:** fsch.ps fs3, fs1(rs2)


**Description:** Scatters the lower 16 bits of each of the eight 32-bit elements of the source register fd into eight arbitrary 16-bit memory locations. The effective addresses of the memory accesses are calculated by adding the 32-bit
elements of register fs1, sign-extended to 64 bits, to the value in register rs2.
If the instruction traps halfway through its execution the value of GSC_PROGRESS is updated with the next element to be processed.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update memory.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (gsc_progress >= i && m0.bit<i>)

MEM(rs2 + sext(fs1.e<i>,64), 16) = fd.h<2*i>;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||00||rs2|||fs1|||001|||fs3|||00010|1|1|


**Name:** Floating point scatter word packed single


**Format:** fscw.ps fd, fs1(rs2)


**Description:** Scatters the eight 32-bit elements of the source register fd into eight arbitrary 32-bit memory locations. The effective addresses of the memory accesses are calculated by adding the 32-bit elements of register fs1,
sign-extended to 64 bits, to the value in register rs2.
If the instruction traps halfway through its execution the value of GSC_PROGRESS is updated with the next element to be processed.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update memory.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (gsc_progress >= i && m0.bit<i>)

MEM(rs2 + sext(fs1.e<i>,64), 32) = fd.e<i>;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00001||00||rs2|||rs1|||001|||fd|||00010|1|1|


**Name:** Restricted byte gather from 32-byte area packed single


**Format:** fg32b.ps fd, rs1 (rs2)


**Description:** Loads 256 bits from a 32-byte aligned memory location, and writes the n-th 32-bit element of the destination register fd with the m-th 8-bit value of the data as specified by bits 5n+4:5n of rs1, sign-extended to 32 bits.
The effective address of the load is taken by bits 63:5 of rs2.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.


**Operation** :
if (m0 != 0) {

tmp = MEM(rs2[63:5] << 5, VLEN);
for (i = 0; i < VLEN/32; i++) {

m = (rs2[4:0] + rs1[5*n+4:5*n]) % 32;
if (m0.bit<i>) fd.e<i> = sext(tmp[8*m+7:8*m], 32);
}
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00010||00||rs2|||rs1|||001|||fd|||00010|1|1|


**Name:** Restricted 16-bit gather from 32-byte area packed single


**Format:** fg32h.ps fd, rs1(rs2)


**Description:** Loads 256 bits from a 32-byte aligned memory location, and writes the n-th 32-bit element of the destination register fd with the m-th 16-bit value of the data as specified by bits 4n+3:4n of rs1, sign-extended to 32
bits. The effective address of the load is taken by bits 63:5 of rs2.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.


**Operation** :
if (m0 != 0) {

tmp = MEM(rs2[63:5] << 5, VLEN);
for (i = 0; i < VLEN/32; i++) {

m = (rs2[4:1] + rs1[4*n+3:4*n]) % 16;
if (m0.bit<i>) fd.e<i> = sext(tmp[16*m+15:16*m], 32);
}
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00100||00||rs2|||rs1|||001|||fd|||00010|1|1|


**Name:** Restricted 32-bit scatter from 32-byte area packed single


**Format:** fg32w.ps fd, rs1 (rs2)


**Description:** Loads 256 bits from a 32-byte aligned memory location, and writes the n-th 32-bit element of the destination register fd with the m-th 32-bit value of the data as specified by bits 3n+2:3n of rs1. The effective address
of the load is taken by bits 63:5 of rs2.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.


**Operation** :
if (m0 != 0) {

tmp = MEM(rs2[63:5] << 5, VLEN);
for (i = 0; i < VLEN/32; i++) {

m = (rs2[4:2] + rs1[3*n+2:3*n]) % 8;
if (m0.bit<i>) fd.e<i> = tmp[32*m+31:32*m];
}
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10001||00||rs2|||rs1|||001|||fs3|||00010|1|1|


**Name:** Restricted byte scatter on 32-byte area packed single


**Format:** fsc32b.ps fd, rs1(rs2)


**Description:** Writes the 8 low order bits of each 32-bit element of register fd to a 32-byte aligned, 256-bit wide,
block of memory, where the n-th 8-bit value is written to the m-th location of the block as specified by bits 5n+4:5n
of rs1. The effective address of the store is taken by bits 63:5 of rs2.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update memory.


**Operation** :
addr = rs2[63:5] << 5;
for (i = 0; i < VLEN/32; i++) {

m = (rs2[4:0] + rs1[5*n+4:5*n]) % 32;
if (m0.bit<i>) MEM(addr + m, 8) = fd.e<i>[7:0];
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10010||00||rs2|||rs1|||001|||fs3|||00010|1|1|


**Name:** Restricted 16-bit scatter on 32-byte area packed single


**Format:** fsc32h.ps fd, rs1(rs2)


**Description:** Writes the 16 low order bits of each 32-bit element of register fd to a 32-byte aligned, 256-bit wide,
block of memory, where the n-th 16-bit value is written to the m-th location of the block as specified by bits 4n+3:4n
of rs1. The effective address of the store is taken by bits 63:5 of rs2.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update memory.


**Operation** :
addr = rs2[63:5] << 5;
for (i = 0; i < VLEN/32; i++) {

m = (rs2[4:1] + rs1[4*n+3:4*n]) % 16;
if (m0.bit<i>) MEM(addr + 2*m, 16) = fd.e<i>[15:0];
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100||00||rs2|||rs1|||001|||fs3|||00010|1|1|


**Name:** Restricted 32-bit scatter on 32-byte area packed single


**Format:** fsc32w.ps fd, rs1(rs2)


**Description:** Writes the 32-bit elements of register fd to a 32-byte aligned, 256-bit wide, block of memory, where
the n-th element is written to the m-th location of the block as specified by bits 3n+2:3n of rs1. The effective
address of the store is taken by bits 63:5 of rs2.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update memory.


**Operation** :
addr = rs2[63:5] << 5;
for (i = 0; i < VLEN/32; i++) {

m = (rs2[4:2] + rs1[3*n+2:3*n]) % 8;
if (m0.bit<i>) MEM(addr + 4*m, 32) = fd.e<i>;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000||00||fs2|||fs1|||rm|||fd|||11110|1|1|


**Name:** Floating point add packed single


**Format:** fadd.ps fd, fs1, fs2, rm


**Description:** Adds the single-precision values in vector register fs2 to the single-precision values in vector register
fs1, performs rounding using the rounding mode specified in the rm field, and writes the single-precision results to
vector register fd. Arithmetic overflow is ignored.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_add(fs1.e<i>, fs2.e<i>);
}
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00011||00||fs2|||fs1|||rm|||fd|||11110|1|1|


**Name:** Floating point divide packed single


**Format:** fdiv.ps fd, fs1, fs2, rm


**Description:** Divides the single-precision values in vector register fs1 by the single-precision values in vector register fs2, performs rounding using the rounding mode specified in the rm field, and writes the single-precision
results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_div(fs1.e<i>, fs2.e<i>);
}


**Note** : In the ET-SoC-1 this instruction traps to M-mode with cause 30 (“M-code emulation”) and is emulated in firmware.



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||fs3||00||fs2|||fs1|||rm|||fd|||10110|1|1|


**Name:** Floating point multiply add packed single


**Format:** fmadd.ps fd, fs1, fs2, fs3, rm


**Description:** Multiplies the single-precision values in vector register fs1 by the single-precision values in vector
register fs2, adds the single-precision values in vector register fs3, performs rounding using the rounding mode
specified in the rm field, and writes the single-precision results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
When the multiplicands are infinity and zero, the operation must set the invalid operation exception flag, even when
the addend is a quiet NaN.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_mulAdd(fs1.e<i>, fs2.e<i>, fs3.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00101||00||fs2|||fs1|||001|||fd|||11110|1|1|


**Name:** Floating point maximum packed single


**Format:** fmax.ps fd, fs1, fs2


**Description:** Compares the single-precision values in vector register fs1 and the single-precision values in vector
register fs2, and writes the maximum value to vector register fd.
For the purposes of this instruction, the value -0 is considered to be less than the value +0. If both inputs are NaNs,
the result is the canonical NaN. If only one operand is a NaN, the result is the non-NaN operand. Signaling NaN
inputs set the invalid operation exception flag, even when the result is not NaN.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag.
This operation does not read the rounding mode control in FRM.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_maximumNumber(fs1.e<i>, fs2.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00101||00||fs2|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point minimum packed single


**Format:** fmin.ps fd, fs1, fs2


**Description:** Compares the single-precision values in vector register fs1 and the single-precision values in vector
register fs2, and writes the minimum value to vector register fd.
For the purposes of this instruction, the value -0 is considered to be less than the value +0. If both inputs are NaNs,
the result is the canonical NaN. If only one operand is a NaN, the result is the non-NaN operand. Signaling NaN
inputs set the invalid operation exception flag, even when the result is not NaN.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_minimumNumber(fs1.e<i>, fs2.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00010||00||fs2|||fs1|||rm|||fd|||11110|1|1|


**Name:** Floating point multiply packed single


**Format:** fmul.ps fd, fs1, fs2, rm


**Description:** Multiplies the single-precision values in vector register fs1 by the single-precision values in vector
register fs2, performs rounding using the rounding mode specified in the rm field, and writes the single-precision
results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_mul(fs1.e<i>, fs2.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||rs3||01||fs2|||fs1|||rm|||fd|||10110|1|1|


**Name:** Floating point multiply subtract packed single


**Format:** fmsub.ps fd, fs1, fs2, fs3, rm


**Description:** Multiplies the single-precision values in vector register fs1 by the single-precision values in vector
register fs2, subtracts the single-precision values in vector register fs3, performs rounding using the rounding mode
specified in the rm field, and writes the single-precision results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
When the multiplicands are infinity and zero, the operation must set the invalid operation exception flag, even when
the addend is a quiet NaN.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_mulAdd(fs1.e<i>, fs2.e<i>, -fs3.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||rs3||11||fs2|||fs1|||rm|||fd|||10110|1|1|


**Name:** Floating point negative multiply add packed single


**Format:** fnmadd.ps fd, fs1, fs2, fs3, rm


**Description:** Multiplies the single-precision values in vector register fs1 by the single-precision values in vector
register fs2, negates the product, subtracts the single-precision values in vector register fs3, performs rounding
using the rounding mode specified in the rm field, and writes the single-precision results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
When the multiplicands are infinity and zero, the operation must set the invalid operation exception flag, even when
the addend is a quiet NaN.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_mulAdd(-fs1.e<i>, fs2.e<i>, -fs3.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||fs3||10||fs2|||fs1|||rm|||fd|||10110|1|1|


**Name:** Floating point negated multiply subtract packed single


**Format:** fnmsub.ps fd, fs1, fs2, fs3, rm


**Description:** Multiplies the single-precision values in vector register fs1 by the single-precision values in vector
register fs2, negates the product, adds the single-precision values in vector register fs3, performs rounding using
the rounding mode specified in the rm field, and writes the single-precision results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
When the multiplicands are infinity and zero, the operation must set the invalid operation exception flag, even when
the addend is a quiet NaN.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_mulAdd(-fs1.e<i>, fs2.e<i>, fs3.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01011||00||00000|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point square root packed single


**Format:** fsqrt.ps fd, fs1


**Description:** Computes the square root of the single-precision values in vector register fs1, performs rounding
using RNE, and writes the single-precision results to vector register fd. The result is an approximation within 1-ULP
of the IEEE 754-2008 expected square root result.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_sqrt(fs1.e<i>, fs2.e<i>);
}


**Note** : In the ET-SoC-1 this instruction traps to M-mode with cause 30 (“M-code emulation”) and is emulated in firmware.



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00001||00||fs2|||fs1|||rm|||fd|||11110|1|1|


**Name:** Floating point subtract packed single


**Format:** fsub.ps fd, fs1, fs2, rm


**Description:** Subtracts the single-precision values in vector register fs2 from the single-precision values in vector
register fs1, performs rounding using the rounding mode specified in the rm field, and writes the single-precision
results to vector register fd. Arithmetic overflow is ignored.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_sub(fs1.e<i>, fs2.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||rs3||10||rs2|||rs1|||010|||rd|||01111|1|1|


**Name:** Floating point conditional move packed single


**Format:** fcmov.ps fd, fs1, fs2, fs3


**Description:** For all 32-bit values in vector register fs1, when a value is zero select the corresponding 32-bit value
in vector register fs3 else select the corresponding value in vector register fs2, and write the result to the vector
register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation** :
for (i = 0; i < VLEN/32; i++ )
{
if ( m0.bit<i> ) fd.e<i> = fs1.e<i> != 0 ? fs2.e<i> : fs3.e<i>
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000||00||fs2|||fs1|||000|||fd|||11101|1|1|


**Name:** Floating point conditional move mask packed single


**Format:** fcmovm.ps fd, fs1, fs2


**Description:** For all mask register m0 bits, when a bit is zero select the corresponding 32-bit value in vector register fs2 else select the corresponding value in vector register fs1, and write the result to the vector register fd.


**Operation** :
for (i = 0; i < VLEN/32; i++ ) {

fd.e<i> = m0.bit<i> ? fs1.e<i> : fs2.e<i>
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11011||00||01001|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point packed single down convert to FP 16-bit packed single


**Format:** fcvt.f16.ps fd, fs1


**Description:** Converts the single-precision values in vector register fs1 to half-precision floating-point numbers,
using the rounding mode specified in FRM, zero-extends the values to 32 bits, and writes the results to the 32-bit
elements of vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

fd.h<2*i> = f32_to_f16(fs1.e<i>);
fd.h<2*i+1> = 0;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11010||00||01010|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point 16 value up-convert packed single


**Format:** fcvt.ps.f16 fd, fs1


**Description:** Up-convert the higher 16 bits of each 32b sub-element from float16 to float32. Input de-normals are
converted to 0.0 of the same sign, and set the InputDenorm flag. This instruction does not take a rounding-mode
argument. The result of this instruction is rounded using the rounding-mode specified in FRM.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

fd.e<i> = ui32_to_f32(fs1.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11010||00||00000|||fs1|||rm|||fd|||11110|1|1|


**Name:** Floating point signed packed single packed word packed single


**Format:** fcvt.ps.pw fd, fs1, rm


**Description:** Converts the signed 32-bit values in vector register fs1 to single-precision floating-point numbers,
using the rounding mode specified in the rm field, and writes the results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

fd.e<i> = i32_to_f32(fs1.e<i>);
}



### FCVT.PS.PWU FP Convert Unsigned Packed Single Packed Word Unsigned — Packed Single

|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11010||00||00001|||fs1|||rm|||fd|||11110|1|1|



**Name:** Floating point convert unsigned packed single packed word unsigned packed single


**Format:** fcvt.ps.pwu fd, fs1, rm


**Description:** Converts the unsigned 32-bit values in vector register fs1 to single-precision floating-point numbers,
using the rounding mode specified in the rm field, and writes the results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.


**Operation** :

for (i = 0; i < VLEN/32; i++) {

fd.e<i> = ui32_to_f32(fs1.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11000||00||00000|||fs1|||rm|||fd|||11110|1|1|


**Name:** Floating point convert packed signed word packed single


**Format:** fcvt.pw.ps fd, fs1, rm


**Description:** Converts the single-precision values in vector register fs1 to signed 32-bit integers, using the rounding mode specified in the rm field, and writes the results to vector register fd.
If the rounded result is not representable in the destination format, it is clipped to the nearest value and the invalid
flag is set.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

fd.e<i> = f32_to_i32(fs1.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11000||00||00001|||fs1|||rm|||fd|||11110|1|1|


**Name:** Floating point convert packed word unsigned packed single


**Format:** fcvt.pwu.ps fd, fs1, rm


**Description:** Converts the single-precision values in vector register fs1 to unsigned 32-bit integers, using the
rounding mode specified in the rm field, and writes the results to vector register fd.
If the rounded result is not representable in the destination format, it is clipped to the nearest value and the invalid
flag is set.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

fd.e<i> = f32_to_ui32(fs1.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01011||00||00010|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point fractional computation packed single


**Format:** ffrc.ps fd, fs1


**Description:** Computes the fractional part of the single-precision elements in vector register fs1 and writes the single-precision results to the vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. The table below shows the result
for various classes of input:


**fs1**



fd




|SNaN|QNaN|-¥|-0.0|+0.0|+¥|
|---|---|---|---|---|---|
|*|NaN|-0.0|-0.0|+0.0|+0.0|



Where - means fd is set to default NaN and the Invalid operation floating-point exception flag is set.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_frac(fs1.e<i>);

}



|31|Col2|27|26 25|24 23|22 20|19|Col8|15|14|Col11|12|11|Col14|7|6|Col17|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||00|00|idx[2:0]||fs1|||010|||rd|||11110||1|1|


**Name:** Floating point move floating point register to integer register sign-extend, packed single


**Format:** fmvs.x.ps rd, fs1, index


**Description:** Extracts the single-precision element, indexed by the immediate operand, from vector register fs1,
sign-extends the value to XLEN bits, and writes the result to integer register rd. The bits are not modified in the
transfer, and in particular, the payloads of non-canonical NaNs are preserved.


**Operation** :
rd = sext(fs1.e<index>, 64);



|31|Col2|27|26 25|24 23|22 20|19|Col8|15|14|Col11|12|11|Col14|7|6|Col17|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||00|00|idx[2:0]||fs1|||000|||rd|||11110||1|1|


**Name:** Floating point move floating point register to integer register zero-extend, packed single


**Format:** fmvz.x.ps rd, fs1, index


**Description:** Extracts the single-precision element, indexed by the immediate operand, from vector register fs1,
zero-extends the value to XLEN bits, and writes the result to integer register rd. The bits are not modified in the
transfer, and in particular, the payloads of non-canonical NaNs are preserved.


**Operation** :
rd = zext(fs1.e<index>, 64);



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01011||00||00001|||fs1|||rm|||fd|||11110|1|1|


**Name:** Floating point rounding computation packed single


**Format:** fround.ps fd, fs1, rm


**Description:** Rounds the single-precision values in vector register fs1 to integral values using the rounding mode
specified in the rm field, and writes the single-precision results to the vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. The table below shows the result
for various classes of input:


**fs1**






|Col1|SNaN|QNaN|-¥|-0.0|+0.0|+¥|
|---|---|---|---|---|---|---|
|**fd**|*|NaN|**-**¥|-0.0|+0.0|**+**¥|



Where - means fd is set to default NaN and the Invalid operation floating-point exception flag is set. The Inexact
flag is set when rounding an non-integer finite value.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_roundToInt(fs1.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00100||00||fs2|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point sign inject packed single


**Format:** fsgnj.ps fd, fs1, fs2


**Description:** Produces single-precision values combining bits from the two inputs, and writes the result to vector
register fd. The result’s sign bits are the sign bits of the single-precision values in vector register fs2, while the rest
of the bits are taken from the single-precision values in vector register fs1.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.
This operation does not set any exception flags in FFLAGS.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_copySign(fs1.e<i>, fs2.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00100||00||fs2|||fs1|||001|||fd|||11110|1|1|


**Name:** Floating point sign inject negate packed single


**Format:** fsgnjn.ps fd, fs1, fs2


**Description:** Produces single-precision values combining bits from the two inputs, and writes the result to vector
register fd. The result’s sign bits are the opposite of the sign bits of the single-precision values in vector register fs2,
while the rest of the bits are taken from the single-precision values in vector register fs1.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.
This operation does not set any exception flags in FFLAGS.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_copySignNot(fs1.e<i>, fs2.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00100||00||fs2|||fs1|||010|||fd|||11110|1|1|


**Name:** Floating point sign inject XOR packed single


**Format:** fsgnjx.ps fd, fs1, fs2


**Description:** Produces single-precision values combining bits from the two inputs, and writes the result to vector
register fd. The result’s sign bits are the bit-wise XOR of the sign bits of the single-precision values in vector registers fs1 and fs2, while the rest of the bits are taken from the single-precision values in vector register fs1.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.
This operation does not set any exception flags in FFLAGS.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_copySignXor(fs1.e<i>, fs2.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15 14 12|11|Col12|7|6|Col15|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||11||imm[7:3]|||fs1|imm[2:0]||rd|||11110|1|1|


**Name:** Floating point swizzle operation packed single


**Format:** fswizz.ps rd, fs1, imm


**Description:** For each group of 128 bits, extracts four 32-bit elements from the vector register fs1 and inserts them
in the corresponding group of 128 bits in the vector register fd, at the locations specified in the immediate operand.


**Operation** :
for (i = 0; i < VLEN/128; i++) {

if (m0.bit<4*i+0>) fd.e<4*i+0> = fs1.e<4*i + imm[1:0]>;
if (m0.bit<4*i+1>) fd.e<4*i+1> = fs1.e<4*i + imm[3:2]>;
if (m0.bit<4*i+2>) fd.e<4*i+2> = fs1.e<4*i + imm[5:4]>;
if (m0.bit<4*i+3>) fd.e<4*i+3> = fs1.e<4*i + imm[7:6]>;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||11100||00||00000|||fs1|||001|||fd|||11110|1|1|


**Name:** Floating point classify operation packed single


**Format:** fclass.ps fd, fs1


**Description:** Produces 10-bit masks with exactly one bit set that indicate the class of the single-precision values in
vector register fs1, and writes the 32-bit zero-extended results to vector register fd. The format of the result is as
follows:


**Operation** :

|Bit|Meaning|
|---|---|
|0|Input is -¥|
|1|Input is a negative normal number|
|2|Input is a negative subnormal number|
|3|Input is -0|
|4|Input is +0|
|5|Input is a positive subnormal number|
|6|Input is a positive normal number|
|7|Input is +¥|
|8|Input is a signaling NaN|
|9|Input is a quiet NaN|

for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_classify(fs1.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100||00||fs2|||fs1|||010|||fd|||11110|1|1|


**Name:** Floating point equal to compare packed single


**Format:** feq.ps fd, fs1, fs2


**Description:** Writes all 1s to each 32-bit element in register fd if the corresponding single-precision value in vector
register fs1 is equal to the single-precision value in vector register fs2, otherwise writes the value 0.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
For the purposes of this instruction, the value -0 is considered to be equal to the value +0. Signaling NaN inputs set
the invalid operation exception flag. If any input is a NaN the result is 0.
Subnormal inputs are treated as zeros, and set the input denormal exception flag.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_eq(fs1.e<i>, fs2.e<i>) ? 0xFFFFFFFF : 0;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12 11 10|9|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100||00||fs2|||fs1|||110|<br>00||md|||11110|1|1|


**Name:** Floating point equal to compare and mask write packed single


**Format:** feqm.ps md, fs1, fs2


**Description:** Writes the value 1 to each mask register md bit if the corresponding single-precision value in vector
register fs1 is equal to the single-precision value in vector register fs2, otherwise writes the value 0.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
For the purposes of this instruction, the value -0 is considered to be equal to the value +0. Signaling NaN inputs set
the invalid operation exception flag. If any input is a NaN the result is 0.
Subnormal inputs are treated as zeros, and set the input denormal exception flag.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) md.bit<i> = f32_eq(fs1.e<i>, fs2.e<i>) ? 1 : 0;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100||00||fs2|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point less than or equal to compare packed single


**Format:** fle.ps fd, fs1, fs2


**Description:** Writes all 1s to each 32-bit element in register fd if the corresponding single-precision value in vector
register fs1 is less than or equal to the single-precision value in vector register fs2, otherwise writes the value 0.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
For the purposes of this instruction, the value -0 is considered to be equal to the value +0. Signaling NaN inputs set
the invalid operation exception flag. If any input is a NaN the result is 0.
Subnormal inputs are treated as zeros, and set the input denormal exception flag.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_le(fs1.e<i>, fs2.e<i>) ? 0xFFFFFFFF : 0;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12 11 10|9|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100||00||fs2|||fs1|||100|<br>00||md|||11110|1|1|


**Name:** Floating point less than or equal to compare and mask write packed single


**Format:** flem.ps md, fs1, fs2


**Description:** Writes the value 1 to each mask register md bit if the corresponding single-precision value in vector
register fs1 is less than or equal to the single-precision value in vector register fs2, otherwise writes the value 0.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
For the purposes of this instruction, the value -0 is considered to be equal to the value +0. Signaling NaN inputs set
the invalid operation exception flag. If any input is a NaN the result is 0.
Subnormal inputs are treated as zeros, and set the input denormal exception flag.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) md.bit<i> = f32_le(fs1.e<i>, fs2.e<i>) ? 1 : 0;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100||00||fs2|||fs1|||001|||fd|||11110|1|1|


**Name:** Floating point less than compare packed single


**Format:** flt.ps fd, fs1, fs2


**Description:** Writes all 1s to each 32-bit element in register fd if the corresponding single-precision value in vector
register fs1 is less than the single-precision value in vector register fs2, otherwise writes the value 0.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
For the purposes of this instruction, the value -0 is considered to be equal to the value +0. Signaling NaN inputs set
the invalid operation exception flag. If any input is a NaN the result is 0.
Subnormal inputs are treated as zeros, and set the input denormal exception flag.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_lt(fs1.e<i>, fs2.e<i>) ? 0xFFFFFFFF : 0;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12 11 10|9|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100||00||fs2|||fs1|||101|<br>00||md|||11110|1|1|


**Name:** Floating point less than compare and mask write packed single


**Format:** fltm.ps md, fs1, fs2


**Description:** Writes the value 1 to each mask register md bit if the corresponding single-precision value in vector
register fs1 is less than the single-precision value in vector register fs2, otherwise writes the value 0.
The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
For the purposes of this instruction, the value -0 is considered to be equal to the value +0. Signaling NaN inputs set
the invalid operation exception flag. If any input is a NaN the result is 0.
Subnormal inputs are treated as zeros, and set the input denormal exception flag.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) md.bit<i> = f32_lt(fs1.e<i>, fs2.e<i>) ? 1 : 0;
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01011||00||00100|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point EXPONENTIAL packed single


**Format:** fexp.ps fd, fs1


**Description:** Computes an approximation within 1-ULP of the base-2 exponential function (i.e., 2x) of the singleprecision values in fs1, performs rounding using RTZ, and writes the single-precision results to the vector register
fd. The table below shows the result for various classes of input:


**fs1**






|Col1|SNaN|QNaN|-¥|-0.0|+0.0|+¥|
|---|---|---|---|---|---|---|
|**fd**|*|NaN|+0.0|+1.0|+1.0|**+**¥|



Where - means fd is set to default NaN and the Invalid operation floating-point exception flag is set. Also, any input
value less than -126.0 is considered -8, and any input value greater than or equal to 128.0 is considered +8.

The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_exp2(fs1.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01011||00||00011|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point LOGARITHM packed single


**Format:** flog.ps fd, fs1


**Description:** Computes an approximation within 1-ULP of the base-2 logarithm (i.e., log2x) of the single-precision
values in fs1, performs rounding using RTZ, and writes the single-precision results to the vector register fd. The
table below shows the result for various classes of input:


**fs1**



**fd**




|SNaN|QNaN|-¥|-F|-0.0|+0.0|+1.0|+¥|
|---|---|---|---|---|---|---|---|
|*|NaN|*|*|**-**¥|**-**¥|+0.0|**+**¥|



Where -F means a negative finite floating point number, and - means fd is set to default NaN and the Invalid operation floating-point exception flag is set.

The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_log2(fs1.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01011||00||00111|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point reciprocal packed single


**Format:** frcp.ps fd, fs1


**Description:** Computes an approximation within 1-ULP of the reciprocal of the single-precision values in fs1, performs rounding using RTZ, and writes the single-precision results to the vector register fd. The table below shows
the result for various classes of input:


**fs1**



**fd**




|SNaN|QNaN|-¥|-0.0|+0.0|+¥|
|---|---|---|---|---|---|
|*|NaN|-0.0|**-**¥|**+**¥|+0.0|



Where - means fd is set to default NaN and the Invalid operation floating-point exception flag is set. Also, any input
value less than -2126 is considered -¥, and any value greater than 2126 is considered +¥.

The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_rcp(fs1.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01011||00||01000|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point reciprocal square root packed single


**Format:** frsq.ps fd, fs1


**Description:** Computes an approximation within 1-ULP of the reciprocal square root of the single-precision values
in fs1, performs rounding using RTZ, and writes the single-precision results to the vector register fd. The table
below shows the result for various classes of input:



**fd**




|Col1|Col2|Col3|fs1|Col5|Col6|Col7|
|---|---|---|---|---|---|---|
|**SNaN**|**QNaN**|**-**¥|**-F**|**-0.0**|**+0.0**|**+**¥|
|*|NaN|*|*|**-**¥|**+**¥|+0.0|



Where -F means a negative finite floating point number, and - means fd is set to default NaN and the Invalid operation floating-point exception flag is set.

The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.
Note: In ET-SoCv1 this instruction traps to M-mode with cause 30 (“M-code emulation”) and is emulated in firmware.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_rsqrt(fs1.e<i>);
}



|31|Col2|27|26 25|24|Col6|20|19|Col9|15|14|Col12|12|11|Col15|7|6|Col18|2 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01011||00||00110|||fs1|||000|||fd|||11110|1|1|


**Name:** Floating point SINE packed single


**Format:** fsin.ps fd, fs1


**Description:** Computes an approximation within 1-ULP of the sine of the single-precision values in fs1, performs
rounding using RTZ, and writes the single-precision results to the vector register fd. The angle for the sine is calculated as 2f, where f is the fractional part of the value in fs1. The table below shows the result for various classes of
input:






|fs1|SNaN|QNaN|-¥|-0.0|+0.0|+¥|
|---|---|---|---|---|---|---|
|**fd**|*|NaN|*|-0.0|+0.0|*|



Where - means fd is set to default NaN and the Invalid operation floating-point exception flag is set.

The mask register m0 is used to control execution. Inactive elements shall not generate exceptions and shall not
update the destination.
Subnormal inputs are treated as zeros, and set the input denormal exception flag. Subnormal outputs are flushed
to zero, and set the underflow and inexact exception flags.


**Operation** :
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = f32_sin2pi(fs1.e<i>);
}


**Exceptions:** None


**Restrictions:** None


**Note** : In the ET-SoC-1 this instruction traps to M-mode with cause 30 (“M-code emulation”) and is emulated in firmware.



