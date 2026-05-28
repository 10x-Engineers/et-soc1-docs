### **6 Esperanto Packed-Integer (PI) Instructions**

The Esperanto packed integer extension is part of the Esperanto SIMD extension. It adds a set of basic integer operations to the
256 bit floating point registers.

#### **6.1 Definition of Packed Integer Instructions**

Table 6-1 shows a list of Esperanto packed integer instructions.


**Table** **6-1** **Definition** **of** **Packed** **Integer** **Instructions**


|Instruction<br>Mnemonic|Description|
|---|---|
|FADD.PI|Performs an integer ADD between each 32-bit component in src1 and src2.|
|FADDI.PI|Performs an integer ADD between each 32-bit component in src1 and src2 with extended 10-bit imme- <br>diate.|
|FAND.PI|Performs an AND between each 32-bit component in src1 and src2.|
|FANDI.PI|Performs an AND between each 32-bit component in src1 and a sign-extended 10-bit immediate.|
|FBCI.PI|Sign-extends the 20-bit immediate in the instruction to 32 bits and broadcasts this value into each 32- <br>bit element of the selected floating point register.|
|FDIV.PI|Performs a signed integer division between each 32-bit component in src1 and src2.|
|FDIVU.PI|Performs an unsigned integer division between each 32-bit component in src1 and src2.|
|FEQ.PI|Performs an integer compare between each 32-bit component, leaving the boolean result in floating <br>point register fd.|
|FLE.PI|Performs an integer compare between each 32-bit component, leaving the boolean result in floating <br>point register fd.|
|FLT.PI|Performs an integer compare between each 32-bit component, leaving the boolean result in floating <br>point register fd.|
|FLTM.PI|Performs an integer compare between each 32-bit component, leaving the boolean result in mask reg- <br>ister md.|
|FLTU.PI|Performs an unsigned integer compare between each 32-bit component, leaving the boolean result in <br>floating point register fd.|
|FMAX.PI|Performs an integer maximum operation between each 32-bit component in src1 and src2.|
|FMAXU.PI|Performs an unsigned integer maximum operation between each 32-bit component in src1 and src2.|
|FMIN.PI|Performs an integer minimum operation between each 32-bit component in src1 and src2.|
|FMINU.PI|Performs an unsigned integer minimum operation between each 32-bit component in src1 and src2.|
|FMUL.PI|Performs a 32-bit integer multiplication and returns the lower 32-bits of the result between each 32-bit <br>component in src1 and src2. Used for unsigned and signed integer multiplications.|
|FMULH.PI|Performs a 32-bit signed integer multiplication between each 32-bit component in src1 and src2 and <br>returns the upper 32-bits of the result.|
|FMULHU.PI|Performs a 32-bit unsigned integer multiplication between each 32-bit component in src1 and src2 and <br>returns the upper 32-bits of the result.|
|FNOT.PI|Performs a NOT operation on the 32-bit component in src1.|



**Esperanto** **Programmer's** **Reference** **Manual**


**6.** **Esperanto** **Packed-Integer** **(PI)** **Instructions** **Packed** **Integer** **Instruction** **Details**

**Table** **6-1** **Definition** **of** **Packed** **Integer** **Instructions** **(Continued)**

|Instruction<br>Mnemonic|Description|
|---|---|
|FOR.PI|Performs a logical OR between each 32-bit component in src1 and src2.|
|FPACKREPB.PI|Packs the lower 8-bits of each 32-bit element from the source register and replicates through the 32-bit <br>elements of the destination register.|
|FPACKREPH.PI|Packs the lower 16-bits of each 32-bit element from the source register and replicates into the lower <br>and higher 128 bits of the destination register.|
|FREM.PI|Computes the remainder of the signed integer division between each 32-bit component in src1 and <br>src2.|
|FREMU.PI|Computes the remainder of the unsigned integer division between each 32-bit component in src1 and <br>src2.|
|FSAT8.PI|Performs a saturating down convert from int32 to int8.|
|FSATU8.PI|Performs a saturating down convert from int32 to uint8.|
|FSETM.PI|Sets the corresponding destination mask register bit if the source is non-zero.|
|FSLL.PI|Performs a left shift of each component in src1 by the amount indicated in each component in src2.|
|FSLLI.PI|Performs left shift of each component in src1 by the amount indicated in the 5 bit immediate field.|
|FSRA.PI|Performs an arithmetic right shift of each component of src1 by the amount indicated in src2; the origi- <br>nal sign bit is copied into the vacated upper bits.|
|FSRAI.PI|Performs an arithmetic right shift of each component of src1 by the amount indicated in the immediate <br>field.|
|FSRL.PI|Performs a logical right shift of each component in src1 by the amount indicated in src2, inserting 0’s in <br>the top bits.|
|FSRLI.PI|Performs a logical right shift of each component in src1 by the amount indicated in the 5-bit immediate <br>field.|
|FSUB.PI|Performs an integer subtract between each 32-bit component in src1 and src2.|
|FXOR.PI|Performs an XOR between each 32-bit component in src1 and src2.|
|PACKB.PI|Pack 32-bit values from the first and second operands.|


#### **6.2 Packed Integer Instruction Details**

The following pages provide the detailed information on each packed integer instruction.



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000|||11||fs2|||fs1|||rd|||fd|||11110||1|1|


**Name:** Packed integer add


**Format:** fadd.pi fd, fs1, fs2


**Description:** Adds the 32-bit integer values in vector register fs2 to the 32-bit integer values in vector register fs1,
and writes the 32-bit results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> + fs2.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||imm[9:5]|||10||imm[4:0]|||fs1|||000|||fd|||01111||1|1|


**Name:** Packed integer add immediate


**Format:** faddi.pi fd, fs1, imm10


**Description:** Adds the sign-extended 10-bit immediate operand to the 32-bit integer values in vector register fs1,
and writes the 32-bit results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> + sext(imm10, 32);
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000|||11||fs2|||fs1|||111|||fd|||11110||1|1|


**Name:** Packed integer logical AND operation


**Format:** fand.pi fd, fs1, fs2


**Description:** Performs bit-wise AND of the 32-bit values in vector register fs1 and the 32-bit values in vector register fs2, and writes the result to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> & fs2.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||imm{9:5]|||10||imm[4:0]|||fs1|||001|||fd|||01111||1|1|


**Name:** Packed integer AND immediate operation


**Format:** fandi.pi fd, fs1, imm10


**Description:** Performs bit-wise AND of the 32-bit values in vector register fs1 and the sign-extended 10-bit immediate operand, and writes the result to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> & sext(imm10, 32);
}



|31|Col2|12|11|Col5|7|6|Col8|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|
||imm[19:0]|||fd|||10111||1|1|


**Name:** Packed integer broadcast of 20-bit immediate to floating point register


**Format:** fbci.pi fd, imm20


**Description:** Sign-extends the 20-bit immediate in the instruction to 32 bits and broadcasts this value into each 32bit element in the destination register fd.


**Operation:**
tmp = sext(imm20, 32);
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = tmp;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00011|||11||fs2|||fs1|||000|||fd|||11110||1|1|


**Name:** Packed integer divide


**Format:** fdiv.pi fd, fs1, fs2


**Description:** Performs signed integer division of the 32-bit integer values in vector register fs1 by the 32-bit integer
values in vector register fs2, rounding towards zero, and writes the 32-bit quotients to vector register fd.
The quotient of division by zero has all bits set. Signed division overflow occurs when the most-negative 32-bit integer is divided by -1. The quotient of a signed division with overflow is equal to the dividend.

The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) {

if (fs1.e<i> == 0x80000000 && fs2.e<i> == -1) {

fd.e<i> = fs1.e<i>;

} else if (fs2.e<i> == 0) {

fd.e<i> = 0xFFFFFFFF;
} else {

fd.e<i> = fs1.e<i> / fs2.e<i>;
}
}
}


**Note** : In the ET-SoC-1 this instruction traps to M-mode with cause 30 (“M-code emulation”) and is emulated in firmware.



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00011|||11||fs2|||fs1|||001|||fd|||11110||1|1|


**Name:** Packed integer unsigned divide


**Format:** fdivu.pi fd, fs1, fs2


**Description:** Performs unsigned integer division of the 32-bit integer values in vector register fs1 by the 32-bit integer values in vector register fs2, rounding towards zero, and writes the 32-bit quotients to vector register fd.
The quotient of division by zero has all bits set.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) {

if (fs2.e<i> == 0) {

fd.e<i> = 0xFFFFFFFF;
} else {

fd.e<i> = fs1.e<i> / fs2.e<i>;
}
}
}


**Note** : In the ET-SoC-1 this instruction traps to M-mode with cause 30 (“M-code emulation”) and is emulated in firmware.



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100|||11||fs2|||fs1|||010|||fd|||11110||1|1|


**Name:** Packed integer equal to comparison


**Format:** feq.pi fd, fs1, fs2


**Description:** Writes all 1s to each 32-bit element in register fd if the corresponding 32-bit integer value in vector
register fs1 is equal to the 32-bit integer value in vector register fs2, otherwise writes the value 0.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = (fs1.e<i> == fs2.e<i>) ? 0xFFFFFFFF : 0;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100|||11||fs2|||fs1|||000|||fd|||11110||1|1|


**Name:** Packed integer less than or equal to comparison


**Format:** fle.pi fd, fs1, fs2


**Description:** Writes all 1s to each 32-bit element in register fd if the corresponding 32-bit signed integer value in
vector register fs1 is less than or equal to the 32-bit signed integer value in vector register fs2, otherwise writes the
value 0.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = (fs1.e<i> <= fs2.e<i>) ? 0xFFFFFFFF : 0;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100|||11||fs2|||fs1|||001|||fd|||11110||1|1|


**Name:** Packed integer less than compare


**Format:** flt.pi fd, fs1, fs2


**Description:** Writes all 1s to each 32-bit element in register fd if the corresponding 32-bit signed integer value in
vector register fs1 is less than the 32-bit signed integer value in vector register fs2, otherwise writes the value 0.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = (fs1.e<i> < fs2.e<i>) ? 0xFFFFFFFF: 0;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11 10|9|Col17|7|6|Col20|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00111|||11||fs2|||fs1|||000||00||md|||11110||1|1|


**Name:** Packed integer less than mask


**Format:** fltm.pi md, fs1, fs2


**Description:** Writes the value 1 to each mask register md bit if the corresponding 32-bit signed integer value in
vector register fs1 is less than the 32-bit signed integer value in vector register fs2, otherwise writes the value 0.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) md.bit<i> = (fs1.e<i> < fs2.e<i>) ? 1 : 0;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100|||11||fs2|||fs1|||011|||fd|||11110||1|1|


**Name:** Packed integer less than comparison of unsigned integer


**Format:** fltu.pi fd, fs1, fs2


**Description:** Writes all 1s to each 32-bit element in register fd if the corresponding 32-bit unsigned integer value in
vector register fs1 is less than the 32-bit unsigned integer value in vector register fs2, otherwise writes the value 0.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = (fs1.e<i> < fs2.e<i>) ? 0xFFFFFFFF : 0;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00101|||11||fs2|||fs1|||001|||fd|||11110||1|1|


**Name:** Packed integer maximum


**Format:** fmax.pi fd, fs1, fs2


**Description:** Compares the 32-bit signed integer values in vector register fs1 and the 32-bit signed integer values
in vector register fs2, and writes the larger value to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = (fs1.e<i> < fs2.e<i>) ? fs2.e<i> : fs1.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00101|||11||fs2|||fs1|||011|||fd|||11110||1|1|


**Name:** Packed integer maximum unsigned


**Format:** fmaxu.pi fd, fs1, fs2


**Description:** Compares the 32-bit unsigned integer values in vector register fs1 and the 32-bit unsigned integer
values in vector register fs2, and writes the larger value to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = (fs1.e<i> < fs2.e<i>) ? fs2.e<i> : fs1.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00101|||11||fs2|||fs1|||000|||fd|||11110||1|1|


**Name:** Packed integer minimum


**Format:** fmin.pi fd, fs1, fs2


**Description:** Compares the 32-bit signed integer values in vector register fs1 and the 32-bit signed integer values
in vector register fs2, and writes the smaller value to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = (fs1.e<i>   - fs2.e<i>) ? fs2.e<i> : fs1.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00101|||11||fs2|||fs1|||010|||fd|||11110||1|1|


**Name:** Packed integer minimum unsigned


**Format:** fminu.pi fd, fs1, fs2


**Description:** Compares the 32-bit unsigned integer values in vector register fs1 and the 32-bit unsigned integer
values in vector register fs2, and writes the smaller value to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = (fs1.e<i>   - fs2.e<i>) ? fs2.e<i> : fs1.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00010|||11||fs2|||fs1|||000|||fd|||11110||1|1|


**Name:** Packed integer multiplication


**Format:** fmul.pi fd, fs1, fs2


**Description:** Multiplies the 32-bit integer values in vector register fs1 by the 32-bit integer values in vector register
fs2, and writes the lower 32-bits of the results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i>   - fs2.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00010|||11||fs2|||fs1|||001|||fd|||11110||1|1|


**Name:** Packed integer multiplication of upper 32-bits


**Format:** fmulh.pi fd, fs1, fs2


**Description:** Multiplies the 32-bit signed integer values in vector register fs1 by the 32-bit signed integer values in
vector register fs2, and writes the upper 32-bits of the results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = (fs1.e<i>   - fs2.e<i>) >> 32;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00010|||11||fs2|||fs1|||010|||fd|||11110||1|1|


**Name:** Packed integer unsigned multiplication upper 32-bits


**Format:** fmulhu.pi fd, fs1, fs2


**Description:** Performs a 32-bit unsigned integer multiplication between each 32b component in src1 and src2 and
returns the higher 32-bits of the result.


**Operation:**
for (i = 0; i < 8; i++ )
{
if ( m0.bit<i> ) fd.e<i> = (fs1.e<i> - fs2.e<i> ) >> 32
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000|||11||00000|||fs1|||010|||fd|||11110||1|1|


**Name:** Packed integer NOT operation


**Format:** fnot.pi fd, fs1


**Description:** Inverts the bits of the 32-bit values in vector register fs1, and writes the result to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = ~fs1.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000|||11||fs2|||fs1|||110|||fd|||11110||1|1|


**Name:** Packed integer OR operation


**Format:** for.pi fd, fs1, fs2


**Description:** Performs bit-wise OR of the 32-bit values in vector register fs1 and the 32-bit values in vector register
fs2, and writes the result to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> | fs2.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00100|||11||00000|||fs1|||000|||fd|||11110||1|1|


**Name:** Pack four bytes and replicate over the 256-bit register packed integer


**Format:** fpackrepb.pi fd, fs1


**Description:** Concatenates the lower 8 bits of each 32-bit element in vector register fs1, replicates the result four
times, and writes it to the vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

k = i % (VLEN/128);
if (m0.bit<i>) fd.e<i> = fs1.h<16*k>

| (fs1.h<16*k+4> << 8)
| (fs1.h<16*k+8> << 16)
| (fs1.h<16*k+12> << 24);
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00100|||11||00000|||fs1|||001|||fd|||11110||1|1|


**Name:** Pack four lower 16-bit halfwords and replicate over the 256-bit register packed integer


**Format:** fpackreph.pi fd, fs1


**Description:** Concatenates the lower 16 bits of each 32-bit element in vector register fs1, replicates the result
twice, and writes it to the vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

k = i % (VLEN/64);
if (m0.bit<i>) fd.e<i> = fs1.h<4*k> | (fs1.h<4*k+2> << 16);
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00011|||11||fs2|||fs1|||010|||fd|||11110||1|1|


**Name:** Packed integer divide remainder


**Format:** frem.pi fd, fs1, fs2


**Description:** Performs signed integer division of the 32-bit integer values in vector register fs1 by the 32-bit integer
values in vector register fs2, rounding towards zero, and writes the 32-bit remainder to vector register fd.
The remainder of division by zero equals the dividend. Signed division overflow occurs when the most-negative 32bit integer is divided by -1. The remainder of a signed division with overflow is zero.

The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) {

if (fs1.e<i> == 0x80000000 && fs2.e<i> == -1) {

fd.e<i> = 0;

} else if (fs2.e<i> == 0) {

fd.e<i> = fs1.e<i>;
} else {

fd.e<i> = fs1.e<i> % fs2.e<i>;
}
}
}


**Note** : In the ET-SoC-1, this instruction traps to M-mode with cause 30 (“M-code emulation”) and is emulated in
firmware.



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00011|||11||fs2|||fs1|||011|||fd|||11110||1|1|


**Name:** Packed integer divide remainder unsigned


**Format:** fremu.pi fd, fs1, fs2


**Description:** Performs unsigned integer division of the 32-bit integer values in vector register fs1 by the 32-bit integer values in vector register fs2, rounding towards zero, and writes the 32-bit remainder to vector register fd.
The remainder of division by zero equals the dividend.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) {

if (fs2.e<i> == 0) {

fd.e<i> = fs1.e<i>;
} else {

fd.e<i> = fs1.e<i> % fs2.e<i>;
}
}
}


**Note** : In the ET-SoC-1, this instruction traps to M-mode with cause 30 (“M-code emulation”) and is emulated in
firmware.



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000|||11||00000|||fs1|||011|||fd|||11110||1|1|


**Name:** Packed integer saturate 8 bit


**Format:** fsat8.pi fd, fs1


**Description:** Converts the 32-bit signed integer values in vector register fs1, to 8-bit signed integer values, and
writes the zero-extended result to the 32-bit elements in vector register fd.
If the 32-bit input value is not representable in the destination format, it is saturated to the nearest 8-bit value.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) {

if (fs1.e<i>     - 127) {

fd.e<i> = 127;

} else if (fs.e<1> < -128) {

fd.e<i> = -128;
} else {

fd.e<i> = fs1.e<i>;
}
}
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000|||11||00001|||fs1|||011|||fd|||11110||1|1|


**Name:** Packed integer saturate 8 bit unsigned


**Format:** fsatu8.pi fd, fs1


**Description:** Converts the 32-bit signed integer values in vector register fs1, to 8-bit unsigned integer values, and
writes the zero-extended result to the 32-bit elements in vector register fd.
If the 32-bit input value is not representable in the destination format, it is saturated to the nearest 8-bit value.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) {

if (fs1.e<i>     - 255) {

fd.e<i> = 255;

} else if (fs.e<1> < 0) {

fd.e<i> = 0;
} else {

fd.e<i> = fs1.e<i>;
}
}
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11 10|9|Col17|7|6|Col20|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||10100|||11||00000|||fs1|||100||00||md|||11110||1|1|


**Name:** Packed integer set mask register


**Format:** fsetm.pi md, fs1


**Description:** Writes the value 1 to each mask register md bit if the corresponding 32-bit integer value in vector register fs1 is not equal to zero, otherwise writes the value 0.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) md.bit<i> = (fs1.e<i> != 0) ? 1 : 0;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000|||11||fs2|||fs1|||001|||fd|||11110||1|1|


**Name:** Packed integer shift left logical


**Format:** fsll.pi fd, fs1, fs2


**Description:** Shifts the 32-bit values in vector register fs1 left (shifting in zeros into the lower bits) by the shift
amount specified in the corresponding 32-bit unsigned integer values of integer register fs2, and writes the 32-bit
results to the vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> << fs2.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01001|||11||imm[4:0]|||fs1|||001|||fd|||11110||1|1|


**Name:** Packed integer shift left logical with immediate


**Format:** fslli.pi fd, fs1, imm5


**Description:** Shifts the 32-bit values in vector register fs1 left (shifting in zeros into the lower bits) by the shift
amount specified in the 5-bit unsigned immediate operand, and writes the 32-bit results to the vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> << imm5;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00001|||11||fs2|||fs1|||101|||fd|||11110||1|1|


**Name:** Packed integer shift right arithmetic


**Format:** fsra.pi fd, fs1, fs2


**Description:** Shifts the 32-bit values in vector register fs1 right (shifting in copies of the sign bit into the upper bits)
by the shift amount specified in the corresponding 32-bit unsigned integer values of integer register fs2, and writes
the 32-bit results to the vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> >> fs2.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01001|||11||imm[4:0]|||fs1|||111|||fd|||11110||1|1|


**Name:** Packed integer shift right arithmetic with immediate


**Format:** fsrai.pi fd, fs1, imm5


**Description:** Shifts the 32-bit values in vector register fs1 right (shifting in copies of the sign bit into the upper bits)
by the shift amount specified in the 5-bit unsigned immediate operand, and writes the 32-bit results to the vector
register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> >> imm5;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000|||11||fs2|||fs1|||101|||fd|||11110||1|1|


**Name:** Packed integer shift right logical


**Format:** fsrl.pi fd, fs1, fs2


**Description:** Shifts the 32-bit values in vector register fs1 right (shifting in zeros into the upper bits) by the shift
amount specified in the corresponding 32-bit unsigned integer values of integer register fs2, and writes the 32-bit
results to the vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> >> fs2.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||01001|||11||imm[4:0]|||fs1|||101|||fd|||11110||1|1|


**Name:** Packed integer shift right logical with immediate


**Format:** fsrli.pi fd, fs1, imm5


**Description:** Shifts the 32-bit values in vector register fs1 right (shifting in zeros into the upper bits) by the shift
amount specified in the 5-bit unsigned immediate operand, and writes the 32-bit results to the vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> >> imm5;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00001|||11||fs2|||fs1|||000|||fd|||11110||1|1|


**Name:** Packed integer subtract


**Format:** fsub.pi fd, fs1, fs2


**Description:** Subtracts the 32-bit integer values in vector register fs2 from the 32-bit integer values in vector register fs1, and writes the 32-bit results to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i>   - fs2.e<i>;
}



|31|Col2|27|26|25|24|Col7|20|19|Col10|15|14|Col13|12|11|Col16|7|6|Col19|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00000|||11||fs2|||fs1|||100|||fd|||11110||1|1|


**Name:** Packed integer XOR operation


**Format:** fxor.pi fd, fs1, fs2


**Description:** Performs bit-wise XOR of the 32-bit values in vector register fs1 and the 32-bit values in vector register fs2, and writes the result to vector register fd.
The mask register m0 is used to control execution. Inactive elements shall not update the destination.


**Operation:**
for (i = 0; i < VLEN/32; i++) {

if (m0.bit<i>) fd.e<i> = fs1.e<i> ^ fs2.e<i>;
}



|31|Col2|25|24|Col5|20|19|Col8|15|14|Col11|12|11|Col14|7|6|Col17|2|1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||1000000|||rs2|||rs1|||110|||rd|||01110||1|1|


**Name:** Pack 32 bit packed integer


**Format:** packb rd, rs1, rs2


**Description:** Pack 32-bit from the first and second operands.


**Operation:**

rd[7:0] = rs1[7:0]
rd[15:8] = rs2[7:0]
rd[63:16] = 0




