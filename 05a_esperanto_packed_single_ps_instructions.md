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



