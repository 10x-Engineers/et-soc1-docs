#### **9.4 Tensor Instruction Descriptions**

This section includes the detailed operation of each tensor instruction described in Table 9-1.



MSK COOP 000 START 0 0000 ADDR 00 ROWS


**Name:** Tensor load from memory


**Format:** CSRRW xd, tensor_load, xs


**Description:** The TensorLoad instruction loads a tensor from memory, bypassing the L1 data cache, into the L1
scratchpad. For the purposes of this instruction the tensor has ROWS+1 rows, and each row is 64 consecutive
bytes in memory.
The address of the first tensor row is calculated by sign-extending the ADDR field shifted left by 6 positions. Consecutive tensor rows are located at a fixed distance, calculated by zero-extending the STRIDE field in x31 shifted
by 6 positions. This means that all memory accesses by TensorLoad are 64-byte aligned.
The tensor is written to ROWS+1 consecutive lines of the L1 scratchpad, starting at line START.

When MSK is 1, if the n-th bit in the tensor_mask register is 0 then the n-th row of the tensor will generate no memory accesses and no data will be written to the L1 scratchpad.

When COOP is 1, the tensor load is performed in cooperation with other harts, as described in tensor_coop.
The CSR bit assignments are described in the following table.


**Return** **Value:** Always returns 0 in xd.


**Operation:**

```
usemsk = (MSK == 1);
dst = START;
VA = sext(ADDR << 6, 64);
count = ROWS + 1;
stride = zext(STRIDE << 6, 64);

for (i = 0; i < count; i++) {
  if (!usemsk || tensor_mask[i] == 1) {

```


```
     L1Scp[(dst + i) % 48][*] = MEM(VA + i*stride, 512);
  }
}
```

**Exceptions:**

- If the L1 Scratchpad is disabled, no operation is performed and tensor_error[4] is set.


- If loading an element generates an exception, the instruction terminates execution without trapping, and
tensor_error[7] is set.


**Restrictions:** None



0 COOP 000000000 1 0000 ADDR 00 ROWS


**Name:** Tensor load B matrix


**Format:** CSRRW xd, tensor_load, xs


**Description:** The TensorLoadB instruction loads a tensor from memory, bypassing the L1 data cache, into the
TenB register file. For the purposes of this instruction the tensor has ROWS+1 rows, and each row is 64 consecutive bytes in memory.
The address of the first tensor row is calculated by sign-extending the ADDR field shifted left by 6 positions. Consecutive tensor rows are located at a fixed distance, calculated by zero-extending the STRIDE field in x31 shifted
by 6 positions. This means that all memory accesses by TensorLoadB are 64-byte aligned.
When COOP is 1, the tensor load is performed in cooperation with other harts, as described in tensor_coop.

The TensorLoadB instruction is forward-paired with the first TensorFMA that follows the TensorLoadB, even if the
said TensorFMA instruction specifies that B is located in the L1 scratchpad.

A TensorFMA instruction that specifies that B is located in memory, is backward-paired with the last TensorLoadB
that executed. When a TensorLoadB is forward-paired with a TensorFMA that is in turn backward-paired with the
TensorLoadB then it is said that these two instructions are paired.
A TensorLoadB instruction terminates execution when any of the following occurs:

- A forward-paired TensorFMA instruction finishes execution, even if it fails with tensor_error


- A paired TensorFMA instruction finishes execution.


- A younger TensorLoadB instruction is executed, and the current one is not paired.

- The L1 scratchpad becomes disabled.


- A memory access by the instruction generates an exception.


**Note** : The above rules mean that it is permitted to execute multiple unpaired TensorLoadB instructions, but only the
last one is paired; the previous ones terminate execution early.
**Note** : The above rules mean that a TensorLoadB must be properly paired otherwise its execution cannot complete
and the behavior of the tensor co-processor becomes undefined. A cooperative TensorLoadB must be properly
paired otherwise the behavior of the system becomes undefined.
Writing an illegal value to the tensor_fma CSR register may generate an illegal instruction trap. These writes are
not considered TensorFMA instructions, and no TensorLoadB forward-pairing occurs.
The CSR bit assignments shown above are further described in the following table.



|xs bit|Description|
|---|---|
|5:4|Reserved, WARL (0).|
|3:0|Indicates the number of lines to be fetched from memory.|


**Return** **Value:** Always returns 0 in xd.


**Operation:**


VA = sext(ADDR << 6, 64);
count = ROWS + 1;
stride = zext(STRIDE << 6, 64);


for (i = 0; i < count; i++) {

if (!TenB.full()) {

TenB.next[*] = MEM(VA + i*stride, 512);
}
}


**Restrictions:** None



MSK COOP 001 START 0 0000 ADDR ROWS


**Name:** Tensor load from memory, interleaved for TensorIMA8A32.


**Format:** CSRRW xd, tensor_load, xs


**Description:** The TensorLoadInterleave8 instruction loads a tensor of 8-bit elements from memory, bypassing the
L1 data cache, into the L1 scratchpad. For the purposes of this instruction the tensor has 4*ROWS+4 rows, and
each row is 16 consecutive bytes in memory.
The address of the first tensor row is calculated by sign-extending the ADDR field shifted left by 4 positions. Consecutive tensor rows are located at a fixed distance, calculated by zero-extending the STRIDE field in x31 shifted
by 6 positions. This means that all memory accesses by TensorLoadInterleave8 are 16-byte aligned.
The tensor is interleaved as it is being loaded, such that the layout of the data in the destination matches the layout
of the B matrix of a TensorIMA8A32 instruction. The interleaved data is written to ROWS+1 consecutive lines of the
L1 scratchpad, starting at line START, with each row occupying the entire L1 scratchpad line (64 bytes).
When MSK is 1, if the n-th bit in the tensor_mask register is 0 then the n-th row of the interleaved tensor will generate no memory accesses and no data will be written to the L1 scratchpad.
When COOP is 1, the tensor load is performed in cooperation with other harts, as described in tensor_coop.
The CSR bit assignments are described in the following table.


**Return** **Value:** Always returns 0 in xd.


**Operation:**


usemsk = (MSK == 1);
dst = START;
VA = sext(ADDR << 4, 64);
count = ROWS + 1;

stride = zext(STRIDE << 6, 64);


for (i = 0; i < count; i++) {



if (!usemsk || tensor_mask[i] == 1) {

// Load and interleave 4x16B
for (r = 0; r < 4; r++) {

temp = MEM(VA + (i    - 4 + r)    - stride, 128);
for (c = 0; c < 16; c++) {

L1Scp[(dst + i) % 48].b[c*4 + r] = temp.b[c];
}
}
}
}


**Restrictions:** None



MSK COOP 010 START 0 0000 ADDR 0 ROWS


**Name:** Tensor load from memory, interleaved for TensorFMA16A32.


**Format:** CSRRW xd, tensor_load, xs


**Description:** The TensorLoadInterleave16 instruction loads a tensor of 16-bit elements from memory, bypassing
the L1 data cache, into the L1 scratchpad. For the purposes of this instruction the tensor has 2*ROWS+2 rows, and
each row is 32 consecutive bytes in memory.
The address of the first tensor row is calculated by sign-extending the ADDR field shifted left by 5 positions. Consecutive tensor rows are located at a fixed distance, calculated by zero-extending the STRIDE field in x31 shifted
by 6 positions. This means that all memory accesses by TensorLoadInterleave16 are 32-byte aligned.
The tensor is interleaved as it is being loaded, such that the layout of the data in the destination matches the layout
of the B matrix of a TensorFMA16A32 instruction. The interleaved data is written to ROWS+1 consecutive lines of
the L1 scratchpad, starting at line START, with each row occupying the entire L1 scratchpad line (64 bytes).
When MSK is 1, if the n-th bit in the tensor_mask register is 0 then the n-th row of the interleaved tensor will generate no memory accesses and no data will be written to the L1 scratchpad.
When COOP is 1, the tensor load is performed in cooperation with other harts, as described in tensor_coop.
The CSR bit assignments are described in the following table.


**Return** **Value:** Always returns 0 in xd.


**Operation:**


usemsk = (MSK == 1);
dst = START;
VA = sext(ADDR << 5, 64);
count = ROWS + 1;
stride = zext(STRIDE << 6, 64);



for (i = 0; i < count; i++) {

if (!usemsk || tensor_mask[i] == 1) {

// Load and interleave 2x32B
for (r = 0; r < 2; r++) {

temp = MEM(VA + (i    - 2 + r)    - stride, 256);
for (c = 0; c < 16; c++) {

L1Scp[(dst + i) % 48].h[c*2 + r] = temp.h[c];
}
}
}
}


**Exceptions:**


- If the L1 scratchpad is disabled, no operation is performed and tensor_error[4] is set.

- If loading an element generates an exception, the instruction terminates execution without trapping, and
tensor_error[7] is set.


**Restrictions:** None



MSK COOP 101 START 0 0000 ADDR ROWS


**Name:** Tensor load from memory and transpose.


**Format:** CSRRW xd, tensor_load, xs


**Description:** The TensorLoadTranspose8 instruction loads a tensor of 8-bit elements from memory, bypassing the
L1 data cache, into the L1 scratchpad. For the purposes of this instruction the tensor has 64 rows, and each row is
ROWS+1 consecutive bytes in memory.
The address of the first tensor row is calculated by sign-extending the ADDR field shifted left by 4 positions. Consecutive tensor rows are located at a fixed distance, calculated by zero-extending the STRIDE field in x31 shifted
by 6 positions. This means that all memory accesses by TensorLoadTranspose8 are 16-byte aligned.
The tensor is transposed as it is being loaded. The transposed data is written to ROWS+1 consecutive lines of the
L1 scratchpad, starting at line START, with each row occupying the entire L1 scratchpad line (64 bytes).
When MSK is 1, if the n-th bit in the tensor_mask register is 0 then the n-th row of the transposed tensor will not be
written to the L1 scratchpad.


The CSR bit assignments are described in the following table.


**Return** **Value:** Always returns 0 in xd.


**Operation:**


usemsk = (MSK == 1);
dst = START;
VA = sext(ADDR << 4, 64);
count = ROWS + 1;
stride = zext(STRIDE << 6, 64);


if (!usemsk || tensor_mask != 0) {

// Load 64 x count bytes
for (i = 0; i < 64; i++) {



for (c = 0; c < 64; c++) {

L1Scp[(dst + r) % 48].b[c] = temp[c].b[r];
}
}
}


**Exceptions:**

- If the L1 scratchpad is disabled, no operation is performed and tensor_error[4] is set.


- If loading an element generates an exception, the instruction terminates execution without trapping, and
tensor_error[7] is set.


**Restrictions:** None



MSK COOP 110 START 0 0000 ADDR 0 numlines


**Name:** Tensor load from memory and transpose.


**Format:** CSRRW xd, tensor_load, xs


**Description:** The TensorLoadTranspose16 instruction loads a tensor of 16-bit elements from memory, bypassing
the L1 data cache, into the L1 scratchpad. For the purposes of this instruction the tensor has 32 rows, and each
row is 2*ROWS+2 consecutive bytes in memory.
The address of the first tensor row is calculated by sign-extending the ADDR field shifted left by 5 positions. Consecutive tensor rows are located at a fixed distance, calculated by zero-extending the STRIDE field in x31 shifted
by 6 positions. This means that all memory accesses by TensorLoadTranspose16 are 32-byte aligned.
The tensor is transposed as it is being loaded. The transposed data is written to ROWS+1 consecutive lines of the
L1 scratchpad, starting at line START, with each row occupying the entire L1 scratchpad line (64 bytes).
When MSK is 1, if the n-th bit in the tensor_mask register is 0 then the n-th row of the transposed tensor will not be
written to the L1 scratchpad.
The CSR bit assignments are described in the following table.


**Return** **Value:** Always returns 0 in xd.


**Operation:**


usemsk = (MSK == 1);
dst = START;
VA = sext(ADDR << 5, 64);
count = ROWS + 1;
stride = zext(STRIDE << 6, 64);


if (!usemsk || tensor_mask != 0) {

// Load 32 x 2*count bytes
for (i = 0; i < 32; i++) {



for (c = 0; c < 32; c++) {

L1Scp[(dst + r) % 48].h[c] = temp[c].h[r];
}
}
}


**Exceptions:**

- If the L1 scratchpad is disabled, no operation is performed and tensor_error[4] is set.


- If loading an element generates an exception, the instruction terminates execution without trapping, and
tensor_error[7] is set.


**Restrictions:** None



MSK COOP 111 START 0 0000 ADDR 00 ROWS


**Name:** Tensor load from memory and transpose.


**Format:** CSRRW xd, tensor_load, xs


**Description:** The TensorLoadTranspose32 instruction loads a tensor of 32-bit elements from memory, bypassing
the L1 data cache, into the L1 scratchpad. For the purposes of this instruction the tensor has 16 rows, and each
row is 4*ROWS+4 consecutive bytes in memory.
The address of the first tensor row is calculated by sign-extending the ADDR field shifted left by 6 positions. Consecutive tensor rows are located at a fixed distance, calculated by zero-extending the STRIDE field in x31 shifted
by 6 positions. This means that all memory accesses by TensorLoadTranspose32 are 64-byte aligned.
The tensor is transposed as it is being loaded. The transposed data is written to ROWS+1 consecutive lines of the
L1 scratchpad, starting at line START, with each row occupying the entire L1 scratchpad line (64 bytes).
When MSK is 1, if the n-th bit in the tensor_mask register is 0 then the n-th row of the transposed tensor will not be
written to the L1 scratchpad.
The CSR bit assignments are described in the following table.


**Return** **Value:** Always returns 0 in xd.


**Operation:**


usemsk = (MSK == 1);
dst = START;
VA = sext(ADDR << 6, 64);
count = ROWS + 1;
stride = zext(STRIDE << 6, 64);


if (!usemsk || tensor_mask != 0) {

// Load 16 x 4*count bytes
for (i = 0; i < 16; i++) {



for (c = 0; c < 16; c++) {

L1Scp[(dst + r) % 48].e[c] = temp[c].e[r];
}
}
}


**Exceptions:**

- If the L1 scratchpad is disabled, no operation is performed and tensor_error[4] is set.


- If loading an element generates an exception, the instruction terminates execution without trapping, and
tensor_error[7] is set.


**Restrictions:** None



MSK START[16:2] ADDR START[1:0] ROWS


**Name:** Tensor load from memory to L2 scratchpad.


**Format:** CSRRW xd, tensor_load_l2, xs


**Description:**
Tensor load to L2 scratchpad (TensorLoadL2Scp) instructions are encoded as writes to the tensor_load_l2 CSR.
The TensorLoadL2Scp instruction copies a tensor from memory, bypassing the L1 data cache and the L2 cache, to
the L2 scratchpad. For the purposes of this instruction a tensor has ROWS+1 rows, and each row is 64 consecutive bytes in memory.
The CSR bit assignments are described in the following table.


Tensor load to L2 scratchpad instructions use x31 as an implicit source register. The value read from x31 is interpret as shown below:


63 48 47 6 5 1 0


ignored STRIDE ignored ID


The ID field encodes a 1-bit identifier which is used by the tensor_wait instruction. The STRIDE field encodes bits

[47:6] of a 64-bit unsigned integer value with bits [5:0] set to zero. This value is the distance in bytes between consecutive tensor rows in memory.
The address of the first tensor row is calculated by sign-extending the ADDR field shifted left by 6 positions. Consecutive tensor rows are located at a fixed distance, calculated by zero-extending the STRIDE field in x31 shifted
by 6 positions. This means that all memory accesses by TensorLoadL2Scp are 64-byte aligned.
The tensor is written to ROWS+1 consecutive lines of the L2 scratchpad slice of the Minion shire containing the
issuing hart, starting at line START.
When MSK is 1, if the n-th bit in the tensor_mask register is 0 then the n-th row of the tensor will generate no memory accesses and no data will be written to the L1 scratchpad.


**Return** **Value:** Always returns 0 in xd.


**Operation:**


usemsk = (MSK == 1);
dst = START;



VA = sext(ADDR << 6, 64);
count = ROWS + 1;

stride = zext(STRIDE << 6, 64);


for (i = 0; i < count; i++) {

if (!usemsk || tensor_mask[i] == 1) {

L2Scp[(dst + i) % L2ScpLines][*] = MEM(VA + i*stride, 512);
}
}


**Exceptions:**

- If loading an element generates an exception, the instruction terminates execution without trapping, and
tensor_error[7] is set.


**Restrictions:** None



MSK 0 BCOLS AROWS ACOLS AOFFSET 0 TENB 0 BSTART 0 ASTART 000 MUL


**Name:** Tensor multiply of FP32 matrices A and B.


**Format:** CSRRW xd, tensor_fma, xs


**Description:** The TensorFMA32 instruction multiplies two matrices A and B, optionally adds the resulting matrix to
a third matrix C, and writes the result back onto matrix C.
The A matrix is an (AROWS+1)×(ACOLS+1) matrix of single-precision floating-point elements. The rows of A are in
consecutives lines in the L1 scratchpad starting at line ASTART. Each row starts at byte n=AOFFSET*4 of the line,
and occupies m=(ACOLS+1)*4 consecutive bytes. If n+m ³ 64B then it is implementation defined what values will
be seen by the operation.
The B matrix is an (ACOLS+1)×(4*BCOLS+4) matrix of single-precision floating-point elements. When TENB is 0,
the rows of B are in consecutive lines in the L1 scratchpad, starting at line BSTART. Each row starts at byte 0 of the
line, and occupies (BCOLS+1)*16 consecutive bytes. When TENB is 1, the B matrix is in the TenB register file.
The P=A×B matrix is an (AROWS+1)×(4*BCOLS+4) matrix of single-precision floating-point elements. When MUL
is 0, P is added to the original value of the C matrix before writing the result.
The C matrix is an (AROWS+1)×(4*BCOLS+4) matrix of single-precision floating-point elements, and is stored in
the vector register file. The n-th row of C is stored in vector registers f2*n and f2*n+1, when BCOLS>=2, or in vector
register f2*n, when BCOLS<=1.

When MSK is 1, if the n-th bit in the tensor_mask register is 0 then the n-th row of C will generate no calculations.
If MUL is 1 then the n-th row of the destination will be set to 0, otherwise no data will be written to the destination.
This instruction performs a sequence of floating-point operations to calculate a C element: C'i,j = Ci,j + Ai,k - Bk,j. In
this sequence, the product and the accumulator from the previous iteration are added with no intermediate rounding using a fused-multiply-add operation as specified by IEEE754. The result is rounded using the rounding mode
in frm.
The CSR bit assignments are described in the following table.



|xs bit|Description|
|---|---|
|0|If set to 1 then matrix product is not added to the C matrix.|


**Return** **Value:** Always returns 0 in xd.


**Operation:**


usemsk = (MSK == 1);
bcols = (BCOLS + 1) - 4;
arows = AROWS + 1;
acols = ACOLS + 1;
offset = AOFFSET;
l1scpb = (TENB == 0);

bstart = BSTART;
astart = ASTART;


for (k = 0; k < acols; k++) {

tmp = l1scpb ? L1Scp[(bstart+k)%48] : TenB[k];
for (i = 0; i < arows; i++) {

if (usemsk && !tensor_mask[i]) {

if (MUL && k == 0) {

for (j = 0; j < bcols; j++) {

f[i*2+j/8].e<j%8> = 0;
}
}
continue;
}

a = L1Scp[(astart+i)%48].e[offset+k];
for (j = 0; j < bcols; j++ ) {

b = tmp.e[j];

if (MUL && k == 0) {

f[i*2+j/8].e<j%8> = f32_mul(a, b);
} else if (a != 0 && b != 0) {

c = f[i*2+j/8].e<j%8>;
f[i*2+j/8].e<j%8> = f32_mulAdd(a, b, c);
}
}
}
}



**Exceptions:**

- If frm encodes an invalid rounding mode, an illegal instruction trap is generated.


- If the L1 scratchpad is disabled, the operation is not performed and tensor_error[4] is set.


- If TENB is 0, and a previously executed TensorLoadB is forward-paired to this instruction, the operation is not
performed and tensor_error[6] is set.

- If TENB is 1, and the backward-paired TensorLoadB is not forward-paired to this instruction, or no TensorLoadB has been executed previously, the operation is not performed and tensor_error[6] is set.


- If TENB is 1, and the paired TensorLoadB ROWS value is not equal to ACOLS from this instruction then the
operation is not performed and tensor_error[6] is set.


**Restrictions:** None



### TensorFMA16A32 Tensor Multiply of FP16 Matrices A and B

**CSR** **Bit** **Assignments:**

|63|62|Col3|57|56 55|54 52|50 47|46 43|42|Col10|21|20|19|18|17 12|11|Col17|10|9 4|3 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|MSK||0||BCOLS|AROWS|ACOLS|AOFFSET||0||TENB||0|BSTART||0||ASTART|001|MUL|



**Name:** Tensor multiply of FP16 matrices A and B.


**Format:** CSRRW xd, tensor_fma, xs


**Description:** The TensorFMA16A32 instruction multiplies two matrices A and B, optionally adds the resulting
matrix to a third matrix C, and writes the result back onto matrix C.
The CSR bit assignments are described in the following table.

|xs bit|Description|
|---|---|
|63|Use tensor_mask CSR to skip operations in an A row granularity.|
|62:57|Reserved, WARL (0).|
|56:55|B matrix number of columns.|
|54:51|A matrix number of rows.|
|50:47|A matrix number of columns.|
|46:43|A matrix starting column (inside the L1 scratchpad line).|
|42:21|Reserved, WARL (0).|
|20|Location of matrix B (0 = L1 scratchpad, 1 = memory).|
|19:18|Reserved, WARL (0).|
|17:12|Starting L1 scratchpad cache line where matrix B is stored, ignored when xs[20] = 1.|
|11:10|Reserved, WARL (0).|
|9:4|Starting L1 scratchpad cache line where matrix A is stored.|
|3:1|TensorType = 001.|
|0|If set to 1 then matrix product is not added to the C matrix.|



The A matrix is an (AROWS+1) × (2*ACOLS+2) matrix of half-precision floating-point elements. The rows of A are
in consecutives lines in the L1 scratchpad starting at line ASTART. Each row starts at byte n = AOFFSET*4 of the
line, and occupies m = (ACOLS+1)*4 consecutive bytes. If n + m >= 64B then it is implementation defined what values will be seen by the operation.
The B matrix is logically an (2*ACOLS+2)×(4*BCOLS+4) matrix of half-precision floating-point elements, but its
elements are interleaved as shown below, where k = 2*ACOLS+2 and n = 4*BCOLS+4:
















|b0,0 |b1,0|b0,1 |b1,1|b0,2 |b1,2|...|b0,n-2 |b1,n-2|b0,n-1 |b1,n-1|
|---|---|---|---|---|---|
|b2,0 |b3,0|b2,1 |b3,1|b2,2 |b3,2|...|b2,n-2 |b3,n-2|b2,n-1 |b3,n-1|
|b4,0 |b5,0|b4,1 |b5,1|b4,2 |b5,2|...|b4,n-2 |b5,n-2|b4,n-1 |b5,n-1|
|. <br>. <br>.|. <br>. <br>.|. <br>. <br>.|. <br>. <br>.|. <br>. <br>.|. <br>. <br>.|
|bk-4,0 |bk-3,0|bk-4,1 |bk-3,1|bk-4,2 |bk-3,2|...|bk-4,n-2 |bk-3,n-2|bk-4,n-1 |bk-3,n-1|
|bk-2,0 |bk-1,0|bk-2,1 |bk-1,1|bk-2,2 |bk-1,2|...|bk-2,n-2 ?|k-1,n-2|bk-2,n-1 |bk-1,n-1|



So, the B matrix is stored as an (ACOLS+1) × (8*BCOLS+8) matrix of half-precision floating-point elements. When
TENB is 0, the rows of B are in consecutive lines in the L1 scratchpad, starting at line BSTART. Each row starts at
byte 0 of the line, and occupies (BCOLS+1)*16 consecutive bytes. When TENB is 1, the B matrix is in the TenB
register file.
The P = A × B matrix is an (AROWS+1) × (4*BCOLS+4) matrix of single-precision floating-point elements. When
MUL is 0, P is added to the original value of the C matrix before writing the result.
The C matrix is an (AROWS+1) × (4*BCOLS+4) matrix of single-precision floating-point elements, and is stored in
the vector register file. The n-th row of C is stored in vector registers f2*n and f2*n+1, when BCOLS³2, or in vector
register f2*n, when BCOLS£1.

When MSK is 1, if the n-th bit in the tensor_mask register is 0 then the n-th row of C will generate no calculations.
If MUL is 1 then the n-th row of the destination will be set to 0, otherwise no data will be written to the destination.

This instruction performs a sequence of floating-point multiply-add operations to calculate a C element:
C'i,j=Ci,j+Ai,k*Bk,j+Ai,k+1*Bk+1,j. In this sequence, Ai,k, Ai,k+1, Bk,j, and Bk+1,j are half-precision values, Ci,j is a single-precision value, and the products Ai,k*Bk,j and Ai,k+1*Bk+1,jj are single-precision values.

The three single-precision values, that is the two products and the accumulator from the previous iteration, are
added with no intermediate rounding. The final sum is calculated using round towards zero. This 3-way addition is
not IEEE754 compatible, and does not give the same result as two separate single-precision additions, such as
C'i,j=Ci,j+(Ai,k*Bk,j+Ai,k+1*Bk+1,j).


**Return** **Value:** Always returns 0 in xd.


**Operation:**


usemsk = (MSK == 1);
bcols = (BCOLS + 1) - 4;
arows = AROWS + 1;
acols = (ACOLS + 1) - 2;
offset = AOFFSET - 2;
l1scpb = (TENB == 0);

bstart = BSTART;
astart = ASTART;


for (k = 0; k < acols; k += 2) {

tmp = l1scpb ? L1Scp[(bstart+k/2)%48] : TenB[k/2];
for (i = 0; i < arows; i++) {

if (usemsk && !tensor_mask[i]) {

if (MUL && k == 0) {

for (j = 0; j < bcols; j++) {

f[i*2+j/8].e<j%8> = 0;
}
}
continue;
}

a1 = L1Scp[(astart+i)%48].h[offset+k+0];
a2 = L1Scp[(astart+i)%48].h[offset+k+1];



for (j = 0; j < bcols; j++) {

b1 = tmp.h[j*2+0];
b2 = tmp.h[j*2+1];
if (MUL && k == 0) {

// c = a1*b1 + a2*b2
f[i*2+j/8].e<j%8> = f1632_mulAdd2(a1, b1, a2, b2);
} else if (a1 != 0 && a2 != 0 && b1 != 0 && b2 != 0) {

// c = c + a1*b1 + a2*b2
c = f[i*2+j/8].e<j%8>;
f[i*2+j/8].e<j%8> = f1632_mulAdd3(a1, b1, a2, b2, c);
}

}
}
}


**Exceptions:**

- If the L1 scratchpad is disabled, the operation is not performed and tensor_error[4] is set.


- If TENB is 0, and a previously executed TensorLoadB is forward-paired to this instruction, the operation is not
performed and tensor_error[6] is set.


- If TENB is 1, and the backward-paired TensorLoadB is not forward-paired to this instruction, or no TensorLoadB has been executed previously, the operation is not performed and tensor_error[6] is set.


- If TENB is 1, and the paired TensorLoadB ROWS value is not equal to ACOLS from this instruction then the
operation is not performed and tensor_error[6] is set.


**Restrictions:** None



### TensorIMA8A32 Tensor Multiply of INT8 Matrices A and B

**CSR** **Bit** **Assignments:**

|63|62|57|56 55 54 52|50 47|46 43|42|Col8|24|23|22|21|20|19 18|17 12 11 10|9 4|3 1|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|MSK||0|BCOLS AROWS|ACOLS|AOFFSET||0||DST|UB|UA|TENB|0|BSTART<br>0|ASTART|<br>011|MUL|



**Name:** Tensor multiply of INT8 matrices A and B.


**Format:** CSRRW xd, tensor_fma, xs


**Description:** The TensorIMA8A32 instruction multiplies two matrices A and B, optionally adds the resulting matrix
to a third matrix C, and writes the result back onto matrix C.
The CSR bit assignments are described in the following table.

|xs bit|Description|
|---|---|
|63|Use tensor_mask CSR to skip operations in an A row granularity.|
|62:57|Reserved, WARL (0).|
|56:55|B matrix number of columns.|
|54:51|A matrix number of rows.|
|50:47|A matrix number of columns.|
|46:43|A matrix starting column for the operation.|
|42:24|Reserved, WARL (0).|
|23|Location of result (0: TenC, 1: floating-point registers).|
|22|TenB is signed (0) or unsigned (1).|
|21|TenA is signed (0) or unsigned (1).|
|20|Location of matrix B (0 = L1 scratchpad, 1 = memory).|
|19:18|Reserved, WARL (0).|
|17:12|Starting L1 scratchpad cache line where matrix B is stored, ignored when xs[20] = 1.|
|11:10|Reserved, WARL (0).|
|9:4|Starting L1 scratchpad cache line where matrix A is stored.|
|3:1|TensorType = 011.|
|0|If set to 0 then the initial value of TenC is added to the result.|



The A matrix is an (AROWS+1) × (4*ACOLS+4) matrix of 8-bit integer elements. When UA is 1 the elements of A
are interpreted as unsigned values, otherwise they are interpreted as signed values. The rows of A are in consecutives lines in the L1 scratchpad starting at line ASTART. Each row starts at byte n=AOFFSET*4 of the line, and
occupies m = (ACOLS+1)*4 consecutive bytes. If n+m>64B then it is implementation defined what values will be
seen by the operation.
The B matrix is logically an (4*ACOLS+4) × (4*BCOLS+4) matrix of 8-bit integer elements, but its elements are
interleaved as shown below, where k = 4*ACOLS+4 and n = 4*BCOLS+4:










|b |b |b |b<br>0,0 1,0 2,0 3,0|b |b |b |b<br>0,1 1,1 2,1 3,1|...|b |b |b |b<br>0,n-1 1,n-1 2,n-1 3,n-1|
|---|---|---|---|
|b4,0 |b5,0 |b6,0 |b7,0|b4,1 |b5,1 |b6,1 |b7,1|...|b4,n-1 |b5,n-1 |b6,n-1 |b7,n-1|
|. <br>.|. <br>.|. <br>.|. <br>.|



|b |b |b |b<br>k-8,0 k-7,0 k-6,0 k-5,0|b |b |b |b<br>k-8,1 k-7,1 k-6,1 k-5,1|...|b |b |b |b<br>k-8,n-1 k-7,n-1 k-6,n-1 k-5,n-1|
|---|---|---|---|
|bk-4,0 |bk-3,0 |bk-2,0 |bk-1,0|bk-4,1 |bk-3,1 |bk-2,1 |bk-1,1|...|bk-4,n-1 |bk-3,n-1 |bk-2,n-1 |bk-1,n-1|


So, the B matrix is stored as an (ACOLS+1) × (16*BCOLS+16) matrix of 8-bit integer elements. When UB is 1 the
elements of B are interpreted as unsigned values, otherwise they are interpreted as signed values. When TENB is
0, the rows of B are in consecutive lines in the L1 scratchpad, starting at line BSTART. Each row starts at byte 0 of
the line, and occupies (BCOLS+1)*16 consecutive bytes. When TENB is 1, the B matrix is in the TenB register file.
The P = A × B matrix is an (AROWS+1) × (4*BCOLS+4) matrix of 32-bit signed integer elements. When MUL is 0,
P is added to the original value of the C matrix before writing the result.
The C matrix is an (AROWS+1) × (4*BCOLS+4) matrix of 32-bit signed integer elements. When MUL is 0, the original value of C is stored in the TeC register file. When DST is 0, the final value of C is stored in the TenC register
file, otherwise it is stored in the vector register file. In the latter case, the n-th row of C is stored in vector registers
f2*n and f2*n+1, when BCOLS³2, or in vector register f2*n, when BCOLS£1. In either case, intermediate results are
written in the TenC register file overwriting the original values in C.
When MSK is 1, if the n-th bit in the tensor_mask register is 0 then the n-th row of C will generate no calculations. If
MUL is 1 then the n-th row of the destination will be set to 0, otherwise if DST is 1 the TenC value is copied to the
destination else no data will be written to the destination.
This instruction performs a sequence of integer multiply-add operations to calculate a C element: C'i,j =
Ci,j+Ai,k*Bk,j+Ai,k+1*Bk+1,j+Ai,k+2*Bk+2,j+Ai,k+3*Bk+3,j. In this sequence, Ai,k, Ai,k+1, Ai,k+2, Ai,k+3, Bk,j, Bk+1,j, Bk+2,j,
and Bk+3,jj are 8-bit signed or unsigned integer values, Ci,j and C'i,j are 32-bit signed integer values, and the products Ai,k*Bk,j, Ai,k+1*Bk+1,j, Ai,k+2*Bk+2,j and Ai,k+3*Bk+3,j are 32-bit signed integer values.


**Return** **Value:** Always returns 0 in xd.


**Operation:**


usemsk = (MSK == 1);
bcols = (BCOLS + 1) - 4;
arows = AROWS + 1;

acols = (ACOLS + 1) - 4;
offset = AOFFSET - 4;
tenc2rf = (DST == 1);
bsgnd = (UB == 0);
asgnd = (UA == 0);
l1scpb = (TENB == 0);

bstart = BSTART;
astart = ASTART;


for (k = 0; k < acols; k += 4) {

tmp = l1scpb ? L1Scp[(bstart+k/4)%48] : TenB[k/4];


for (i = 0; i < arows; i++) {

if (usemsk && !tensor_mask[i]) {

wrf = (tenc2rf && k == acols-4);

mul = (MUL && k == 0);



if (mul && wrf) {

for (j = 0; j < bcols; j++) {

f[i*2+j/8].e<j%8> = 0;
}
} else if (mul) {

for (j = 0; j < bcols; j++) {

TenC[i*2+j/8].e<j%8> = 0;
}
} else if (wrf) {

for (j = 0; j < bcols; j++) {

f[i*2+j/8].e<j%8> = TenC[i*2+j/8].e<j%8>;

}
}
continue;
}

t1 = L1Scp[(astart+i)%48].b[offset+k+0];
t2 = L1Scp[(astart+i)%48].b[offset+k+1];
t3 = L1Scp[(astart+i)%48].b[offset+k+2];
t4 = L1Scp[(astart+i)%48].b[offset+k+3];
a1 = asgnd ? sext(t1, 32) : zext(t1, 32);
a2 = asgnd ? sext(t2, 32) : zext(t2, 32);
a3 = asgnd ? sext(t3, 32) : zext(t3, 32);
a4 = asgnd ? sext(t4, 32) : zext(t4, 32);

for (j = 0; j < bcols; j++) {

t1 = tmp.b[j*4+0];
t2 = tmp.b[j*4+1];
t3 = tmp.b[j*4+2];
t4 = tmp.b[j*4+3];
b1 = bsgnd ? sext(t1, 32) : zext(t1, 32);
b2 = bsgnd ? sext(t2, 32) : zext(t2, 32);
b3 = bsgnd ? sext(t3, 32) : zext(t3, 32);
b4 = bsgnd ? sext(t4, 32) : zext(t4, 32);
if (MUL && k == 0) {

c = a1*b1 + a2*b2 + a3*b3 + a4*b4;
} else {

c0 = TenC[i*2+j/8].e<j%8>;
c = c0 + a1*b1 + a2*b2 + a3*b3 + a4*b4;
}
if (tenc2rf && k == acols-4) {

f[i*2+j/8].e<j%8> = c;
} else {

TenC[i*2+j/8].e<j%8> = c;
}



}
}

}


**Exceptions:**

- If the L1 scratchpad is disabled, the operation is not performed and tensor_error[4] is set.


- If TENB is 0, and a previously executed TensorLoadB is forward-paired to this instruction, the operation is not
performed and tensor_error[6] is set.

- If TENB is 1, and the backward-paired TensorLoadB is not forward-paired to this instruction, or no TensorLoadB has been executed previously, the operation is not performed and tensor_error[6] is set.


- If TENB is 1, and the paired TensorLoadB ROWS value is not equal to ACOLS from this instruction then the
operation is not performed and tensor_error[6] is set.


**Restrictions:** None



### TensorQuant Tensor Transformation

**CSR** **Bit** **Assignments:**


63 62 61 57 56 55 54 51 50 45 44 40 39 36 35 32 31 28 27 24 23 20 19 16 15 12 11 8 7 4 3 0


00 FREG ACOLS AROWS START 00000 TXF9 TXF8 TXF7 TXF6 TXF5 TXF4 TXF32 TXF2 TXF1 TXF0


**Name:** Tensor transformation sequence of matrix A.


**Format:** CSRRW xd, tensor_quant, xs


**Description:** The CSR bit assignments are described in the following table.

|xs bit|Description|
|---|---|
|63:62|Reserved, WARL (0).|
|61:57|Start register.|
|56:55|A matrix number of columns.|
|54:51|A matrix number of rows.|
|50:45|L1 scratchpad cache line where the first vector is stored.|
|44:40|Reserved, WARL (0).|
|39:36|Transformation 9.|
|35:32|Transformation 8.|
|31:28|Transformation 7.|
|27:24|Transformation 6.|
|23:20|Transformation 5.|
|19:16|Transformation 4.|
|15:12|Transformation 3.|
|11:8|Transformation 2.|
|7:4|Transformation 1.|
|3:0|Transformation 0.|



Tensor quantization (TensorQuant) instructions are encoded as writes to the tensor_quant CSR. The TensorQuant
instruction performs a sequence of up to 10 transformations to a matrix A.
The A matrix is an (AROWS+1) × (4*ACOLS+4) matrix of 32-bit elements, and is stored in the vector register file.
The n-th row of A is stored in vector registers fk and fk+1, when BCOLS³2, or in vector register fk, when BCOLS£1,
where k = (FREG+2*n)%32.
Transformations are executed in order, starting with the transformation encoded in TXF0, and up to TXF9 or until
the encoded transformation value is 0. Each transformation overwrites the previous value of A. Transformations
that perform floating-point operations use the rounding mode specified in frm.
Some transformations read values from the L1 scratchpad. The first such transformation reads the L1 scratchpad
line specified in START, and each successive such transformation reads the next line in the L1 scratchpad (wrapping around to line 0 when reaching the last line).
The following table shows all the valid transformation encodings. If tensor_quant is written with an unknown transformation value then it depends on the implementation which vector registers will be written and to what value
when the transformation is executed.



|Value|Name|Description|
|---|---|---|
|0|LAST|Do not perform any more transformations.|
|1|INT32_TO_FP32|Convert all elements of A from 32-bit signed integer values to single-preci- <br>sion floating-point values.|
|2|FP32_TO_INT32|Convert all elements of A from single-precision floating-point values to 32- <br>bit signed integer values.|
|3|RELU|Convert all negative INT32 values in A to 0|
|4|INT32_ADD_ROW|Read the low-order COLS+1 32-bit signed integer values from an L1 <br>scratchpad line, and add this vector to every row of the 32-bit signed integer <br>matrix A.|
|5|INT32_ADD_COL|Read the low-order ROWS+1 32-bit signed integer values from an L1 <br>scratchpad line, and add this vector to every column of the 32-bit signed <br>integer matrix A.|
|6|FP32_MUL_ROW|Read the low-order COLS+1 single-precision floating-point values from an <br>L1 scratchpad line, and multiply the single-precision elements of each row <br>of matrix A element-wise by this vector.|
|7|FP32_MUL_COL|Read the low-order ROWS+1 single-precision floating-point values from an <br>L1 scratchpad line, and multiply the single-precision elements of each col- <br>umn of matrix A element-wise by this vector.|
|8|SATINT8|Clamp all 32-bit signed integer values in A to the range [-128, 127]. The val- <br>ues are written in bits 7:0 of each element, with bits 31:8 set to zero.|
|9|SATUINT8|Clamp all 32-bit signed integer values in A to the range [0, 255]. The values <br>are written in bits 7:0 of each element, with bits 31:8 set to zero.|
|10|PACK_128B|Copy the low-order byte of the n-th 32-bit value in each row of A to the n-th <br>byte of the row.|


**Return** **Value:** Always returns 0 in xd.


**Operation:**


fstart = FREG;
cols = (ACOLS + 1) - 4;

rows = AROWS + 1;
line = START % 48;


for (k = 0; k < 10; k++) {

trans = TXF<k>;
switch (trans) {

case LAST:

return;
case INT32_TO_FP32:

for (i = 0; i < rows; i++) {

for (j = 0; j < cols; j++) {



reg = (fstart + i*2 + j/8) % 32;
f[reg].e<j%8> = i32_to_f32(f[reg].e<j%8>);
}
}
break;
case FP32_TO_INT32:

for (i = 0; i < rows; i++) {

for (j = 0; j < cols; j++) {

reg = (fstart + i*2 + j/8) % 32;
f[reg].e<j%8> = f32_to_i2(f[reg].e<j%8>, rdyn);
}

}

break;
case RELU:

for (i = 0; i < rows; i++) {

for (j = 0; j < cols; j++) {

reg = (fstart + i*2 + j/8) % 32;
f[reg].e<j%8> = max(f[reg].e<j%8>, 0);
}
}
break;

case INT32_ADD_ROW:

for (i = 0; i < rows; i++) {

for (j = 0; j < cols; j++) {

reg = (fstart + i*2 + j/8) % 32;
f[reg].e<j%8> = f[reg].e<j%8> + L1Scp[line].e[j];
}
}
line = (line + 1) % 48;
break;
case INT32_ADD_COL:

for (i = 0; i < rows; i++) {

for (j = 0; j < cols; j++) {

reg = (fstart + i*2 + j/8) % 32;
f[reg].e<j%8> = f[reg].e<j%8> + L1Scp[line].e[i];
}
}

line = (line + 1) % 48;
break;
case FP32_MUL_ROW:

for (i = 0; i < rows; i++) {

for (j = 0; j < cols; j++) {

reg = (fstart + i*2 + j/8) % 32;



f[reg].e<j%8> = f32_mul(f[reg].e<j%8>, L1Scp[line].e[j]);
}

}

line = (line + 1) % 48;
break;

case FP32_MUL_COL:

for (i = 0; i < rows; i++) {

for (j = 0; j < cols; j++) {

reg = (fstart + i*2 + j/8) % 32;
f[reg].e<j%8> = f32_mul(f[reg].e<j%8>, L1Scp[line].e[i]);
}

}

line = (line + 1) % 48;
break;
case SATINT8:

for (i = 0; i < rows; i++) {

for (j = 0; j < cols; j++) {

reg = (fstart + i*2 + j/8) % 32;
f[reg].e<j%8> = max(-128, min(127, f[reg].e<j%8>)) & 0xFF;
}
}
break;
case SATUINT8:

for (i = 0; i < rows; i++) {

for (j = 0; j < cols; j++) {

reg = (fstart + i*2 + j/8) % 32;
f[reg].e<j%8> = max(0, min(255, f[reg].e<j%8>)) & 0xFF;
}
}
break;
case PACK128B:

for (i = 0; i < rows; i++) {

for (j = 0; j < cols; j++) {

f[(fstart + i*2) % 32].b<j> =

f[(fstart + i*2 + j/8) % 32].b<(4*j)%8>;
}
}
break;
}
}



**Exceptions:**

- If frm encodes an invalid rounding mode, an illegal instruction trap is generated.


- If the L1 Scratchpad is disabled, and any of the transformations reads from the scratchpad, the operation is not
performed and tensor_error[4] is set and no operation is performed.


**Restrictions:** None



### TensorStore Tensor Write to Memory

**CSR** **Bit** **Assignments:**

|63 62|61|57|56 55|54|Col6|51|50 49|48|47|Col11|4|3|Col14|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|STEP||FREG|SIZE||ROWS||COOP|0||ADDR|||0000||



**Name:** Tensor store to memory


**Format:** CSRRW xd, tensor_store, xs


**Description:** The TensorStore instruction reads a tensor from the vector register files and writes it to memory,
bypassing the L1 data cache and the L2 cache. For the purposes of this instruction the tensor has ROWS+1 rows,
and each row is 16*SIZE+16 bytes in size.
The CSR bit assignments are described in the following table.

|xs bit|Col2|Description|
|---|---|---|
|63:62|Register stride.||
|61:57|Start register.||
|56:55|A matrix row size.||
|54:51|A matrix number of rows.||
|50:49|Number of minions to cooperate with.||
|48|0.||
|47:4|Virtual Address (4 low order bits omitted).||
|3:0|Reserved, WARL (0).||



The memory address of the first tensor row is calculated by sign-extending the ADDR field shifted left by 4 positions. Consecutive tensor rows are located at a fixed distance, calculated by zero-extending the STRIDE field in
x31 shifted by 4 positions. The final memory address used to access a row is further aligned to avoid misaligned
accesses; each row is written to 16*SIZE+16 consecutive bytes of memory, aligned to the row's size.

The source tensor is read from the vector register file. The n-th row of the tensor is held in vector registers fk and fp,
when SIZE³2, or in vector register fk, when SIZE£1, where k = (FREG+2*n*STEP)%32 and p =
(FREG+2*n*STEP+STEP)%32.
When COOP is 1, the tensor store is performed in cooperation with other harts. Unlike tensor loads, tensor store
cooperation does not use the tensor_coop CSR. Instead, pairs or quads of harts work together to write portions of
the same cache line. There are three cooperation variants as follows:

- 2x16: In this mode, two harts with mhartid values H0 and H1 = H0+2, where H0 is an even number, cooperate to
write two consecutive chunks of 16 bytes to the same cache line, for each tensor row. The 16-byte aligned
memory address M0 generated by H0 must be a multiple of 32, and the 16-byte aligned memory address generated by H1 must be M1 = M0+16, otherwise it depends on the implementation which memory locations will be
written and to what value.

- 2x32: In this mode, two harts with mhartid values 0 and H1 = H0+2, where H0 is an even number, cooperate to
write two consecutive chunks of 32 bytes to the same cache line, for each tensor row. The 32-byte aligned
memory address M0 generated by H0 must be a multiple of 64, and the 32-byte aligned memory address generated by H1 must be M1 = M0+32, otherwise it depends on the implementation which memory locations will be
written and to what value.

- 4x16: In this mode, four harts with mhartid values H0, H1 = H0+2, H2 = H1+2 and H3 = H2+2, where H0 is zero
or a multiple of four, cooperate to write four consecutive chunks of 16 bytes to the same cache line, for each



tensor row. The 16-byte aligned memory address M0 generated by H0 must be a multiple of 64, and the 16byte aligned memory addresses generated by H1, H2 and H3 must be M1 = M0+16, M1 = M0+32 and M1 =
M0+48, respectively, otherwise it depends on the implementation which memory locations will be written and to
what value.


The table below shows all valid COOP and SIZE field combinations of a TensorStore instruction.







|COOP|SIZE|Col3|Col4|Col5|
|---|---|---|---|---|
|<br>**COOP**|**0 **|**1 **|**2 **|**3 **|
|0|1 hart; 16B/row|1 hart; 32B/row|Invalid|1 hart; 64B/row|
|1|2x16|2x32|Invalid|Invalid|
|2|Invalid|Invalid|Invalid|Invalid|
|3|4x16|Invalid|Invalid|Invalid|


Note: If a memory access by a hart generates an exception, the write to memory by that hart will not be executed
even if it is part of a cooperative store.


**Return** **Value:** Always returns 0 in xd.


**Operation:**


fstep = STEP + 1;
fstart = FREG;
bytes = (SIZE + 1) - 16;
rows = ROWS + 1;
VA = sext(ADDR << 4, 64);
stride = zext(STRIDE << 4, 64);


if (bytes == 16) {

for (i = 0; i < rows; i++) {

reg = (fstart + i*fstep) % 32;
MEM(VA + i*stride, 128) = f[reg].b<15...0>;
}
} else if (bytes == 32) {

for (i = 0; i < rows; i++) {

reg = (fstart + i*fstep) % 32;
MEM((VA + i*stride) & ~31, 256) = f[reg];
}
} else if (bytes == 64) {

for (i = 0; i < rows; i++) {

reg0 = (fstart + 2*i*fstep) % 32;

reg1 = (fstart + 2*i*fstep + fstep) % 32;
addr = (VA + i*stride) & ~63;
MEM(addr + 0, 256) = f[reg0];



MEM(addr + 32, 256) = f[reg1];
}

}


**Exceptions:**

- If COOP and SIZE encode an invalid combination, no operation is performed and tensor_error[8] is set.


- If storing an element generates an exception, the instruction terminates execution without trapping, and
tensor_error[7] is set.


**Restrictions:** None



### TensorStoreFromScp Tensor Store from L1 Scratchpad to Memory

**CSR** **Bit** **Assignments:**

|63 62|61 56|55|54|Col5|51|50|49|48|47|Col11|6|5|Col14|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
|STEP|START|0||ROWS|||00|1||ADDR|||000000||



**Name:** Tensor store from L1 scratchpad to memory.


**Format:** CSRRW xd, tensor_store, xs


**Description:** The TensorStoreFromScp instruction reads a tensor from the L1 scratchpad and writes it to memory,
bypassing the L1 data cache and the L2 cache. For the purposes of this instruction the tensor has ROWS+1 rows,
and each row is 64 bytes in size.
The memory address of the first tensor row is calculated by sign-extending the ADDR field shifted left by 6 positions. Consecutive tensor rows are located at a fixed distance, calculated by zero-extending the STRIDE field in
x31, zeroing the lower-order 2 bits, and shifting by 4 positions. This means that all memory accesses by TensorStoreFromScp are 64-byte aligned.
The source tensor is read from the L1 scratchpad. The first row is located in line START, with consecutive rows
located STEP lines apart.
The CSR bit assignments are described in the following table.

|xs bit|Col2|Description|
|---|---|---|
|63:62|L1 scratchpad stride.||
|61:56|L1 scratchpad starting cache line.||
|55|Reserved, WARL (0).||
|54:51|NumLines.||
|50:49|Reserved, WARL (0).||
|48|1.||
|47:6|Virtual Address (6 low order bits omitted).||
|5:0|Reserved, WARL (0).||



**Return** **Value:** Returns value 0 in rd.


**Operation:**


step = STEP + 1;
src = START;
rows = ROWS + 1;
VA = sext(ADDR << 6, 64);
stride = zext((STRIDE & ~3) << 4, 64);


for (i = 0; i < rows; i++) {

MEM(VA + i*stride, 512) = L1Scp[(src + i*step) % 48][*];
}



**Exceptions:**

- If the L1 scratchpad is disabled, no operation is performed and tensor_error[4] is set.


- If storing an element generates an exception, the instruction terminates execution without trapping, and
tensor_error[7] is set.


**Restrictions:** None



