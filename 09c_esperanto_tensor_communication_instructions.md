### TensorSend Tensor Send

**CSR** **Bit** **Assignments:**

|63|Col2|62|61|57|56|Col7|23|22|Col10|16|15|Col13|3|2|1|Col17|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00|||FREG||0|||COUNT|||TARGET||0||00||



**Name:** Tensor send value.


**Format:** CSRRW xd, tensor_reduce, xs


**Description:** The TensorSend instruction reads data from the hart's vector register file and sends it to the hart with
mhartid equal to 2*TARGET.
The source data is read from COUNT consecutive vector registers starting from register FREG, wrapping around to
f0 when reaching f31.
When COUNT is 0, no operation is performed.

This instruction cannot complete execution until the receiving hart issues a TensorRecv instruction with this hart as
a sender.
If the TensorRecv instruction issued on the receiving hart does not specify the same COUNT value, the behavior of
the system becomes undefined.
Note: When issuing a TensorSend instruction on hart A specifying hart B as the target, a reduction graph A®B is
formed from the point of view of A. Until hart B issues a TensorRecv instruction specifying hart A as the source,
where B will form the same reduction graph A®B, no data can be sent to B. On ET-SoC-1 the implementation will
stall the execution of any instruction attempting to access any vector register on any hart of the core containing hart
A until TensorSend transfers the data.
The CSR bit assignments are described in the following table.

|xs bit|Col2|Description|
|---|---|---|
|63:62|Reserved, WARL (0).||
|61:57|Starting floating-point register.||
|56:23|Reserved, WARL (0).||
|22:16|Number of floating-point registers.||
|15:3|Receiver minionID.||
|2|Reserved, WARL (0).||
|1:0|00.||



**Return** **Value:** Returns value 0 in rd.


**Operation:**


fstart = FREG;
fnum = COUNT;
partner = 2*TARGET;


// wait until the receiver is ready to accept data
recv(partner, REDUCE_START);



for (i = 0; i < fnum; i++) {

send(partner, f[(fstart+i)%32]);
}


**Exceptions:**

- If the target hart is the same as the issuing hart, the operation is not performed and tensor_error[9] is set, even
if COUNT is 0.


**Restrictions:** None



### TensorRecv Tensor Receive

**CSR** **Bit** **Assignments:**

|63|Col2|62|61|57|56|Col7|28|27|24|23|22|Col13|16|15|Col16|3|2|1|Col20|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00|||FREG||0|||FUNCT|0||COUNT|||SOURCE||0||01||



**Name:** Tensor receive.


**Format:** CSRRW xd, tensor_reduce, xs


**Description:** The TensorRecv instruction receives data from the hart with mhartid equal to 2*SOURCE, optionally
combines the received data with values stored in the vector register file, and writes the result to the vector register
file.
The CSR bit assignments are described in the following table.

|xs bit|Col2|Description|
|---|---|---|
|63:62|Reserved, WARL (0).||
|61:57|Starting floating-point register.||
|56:28|Reserved, WARL (0).||
|27:24|Function to be performed.||
|23|Reserved, WARL (0).||
|22:16|Number of floating-point registers.||
|15:3|Sender Minion ID.||
|2|Reserved, WARL (0).||
|1:0|01.||



The hart receives 32*COUNT bytes of data from the source hart. Depending on the value of the FUNCT field, the nth 32-byte datum is optionally combined with the original value of vector register fk, and the result is written to the
vector register fk, where k = (FREG+n)%32.

The following table shows all the valid FUNCT field encodings.


|Value|Name|Description|
|---|---|---|
|0|FADD|The result is the addition of the incoming single-precision floating-point data <br>and the single-precision floating-point values in the vector register file.|
|2|FMAX|The result is the maximum of the incoming single-precision floating-point data <br>and the single-precision floating-point values in the vector register file.|
|3|FMIN|The result is the minimum of the incoming single-precision floating-point data <br>and the single-precision floating-point values in the vector register file.|
|4|ADD|The result is the addition of the incoming 32-bit integer data and the 32-bit inte- <br>ger values in the vector register file.|
|6|MAX|The result is the maximum of the incoming 32-bit signed integer data and the <br>32-bit signed integer values in the vector register file.|
|7|MIN|The result is the minimum of the incoming 32-bit signed integer data and the <br>32-bit signed integer values in the vector register file.|



|Value|Name|Description|
|---|---|---|
|8|MOVE|The incoming data is copied to the result without performing any operation.|


When COUNT is 0, no operation is performed.
This instruction cannot complete execution until the sending hart issues a TensorSend instruction with this hart as
a receiver.
If the TensorSend instruction issued on the sending hart does not specify the same COUNT value, the behavior of
the system becomes undefined.
Note: When issuing a TensorRecv instruction on hart B specifying hart A as the source, a reduction graph A®B is
formed from the point of view of B. Until hart A issues a TensorSend instruction specifying hart B as the target,
where A will form the same reduction graph A®B, no data can be sent to B. On ET-SoC-1 the implementation will
stall the execution of any instruction attempting to access any vector register on any hart of the core containing hart
B until TensorRecv receives and operates upon the received data.


**Return** **Value:** Returns value 0 in rd.


**Operation:**


fstart = FREG;
op = FUNCT;

fnum = COUNT;
partner = 2*SOURCE;


// notify sender that we can accept data
send(partner, REDUCE_START);


for (i = 0; i < fnum; i++) {

// wait until data is available
recv(partner, &temp);

k = (fstart + i) % 32;
for (j = 0; j < 8; j++) {

switch (op) {
case FADD: f[k].e<j> = f32_add(temp.e<j>, f[k].e<j>); break;
case FMAX: f[k].e<j> = f32_max(temp.e<j>, f[k].e<j>); break;
case FMIN: f[k].e<j> = f32_min(temp.e<j>, f[k].e<j>); break;
case ADD : f[k].e<j> = temp.e<j> + f[k].e<j>; break;
case MAX : f[k].e<j> = max(temp.e<j>, f[k].e<j>); break;
case MIN : f[k].e<j> = min(temp.e<j>, f[k].e<j>); break;
case MOVE: f[k].e<j> = temp.e<j>; break;
}
}
}



**Exceptions:**

- If the source hart is the same as the issuing hart, the operation is not performed and tensor_error[9] is set,
even if COUNT is 0.

- If FUNCT encodes a non-existent function, the operation is not performed and tensor_error[9] is set, even if
COUNT is 0.


- If FUNCT encodes an FADD operation, and frm encodes an invalid rounding mode, an illegal instruction trap is
generated, even if COUNT is 0.


**Restrictions:** None


**Errors:**



### TensorReduce Tensor Reduction Function

**CSR** **Bit** **Assignments:**

|63|Col2|62|61|57|56|Col7|28|27|24|23|22|Col13|16|15|Col16|7|6 3|2|1|Col21|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00|||FREG||0|||FUNCT|0||COUNT|||0||HEIGHT|0||11||



**Name:** Tensor reduction function.


**Format:** CSRRW xd, tensor_reduce, xs


**Description:** The TensorReduce instruction allows up to 2 [16] harts to collectively calculate a reduction function A =
f(A0,...,An-1). Where A, A0, …, An-1 are vectors of 32*COUNT bytes in size of data. The function is calculated in a
binary-tree fashion, where the source data is originally in the leaf nodes and the final result ends up in the root
node. Each node of the tree calculates the partial result A'y = f(Ax,Ay) and involves two harts, one sending Ax and
the other receiving Ax and performing the operation A'y = f(Ax,Ay).

The source data Ax is originally held in COUNT consecutive vector registers, in the sender, starting from register
FREG, wrapping around to f0 when reaching f31.

The source data Ay and the result A'y are held in COUNT consecutive vector registers, in the receiver, starting from
register FREG, wrapping around to f0 when reaching f31. This means that the receiver overwrites the original value
Ay with the result A'y.

If COUNT encodes a value of 0, then no operation is performed.
The CSR bit assignments are described in the following table.

|xs bit|Col2|Description|
|---|---|---|
|63:62|Reserved, WARL (0).||
|61:57|Starting floating-point register.||
|56:28|Reserved, WARL (0).||
|27:24|Function to be performed.||
|23|Reserved, WARL (0).||
|22:16|Number of floating-point registers.||
|15:7|Reserved, WARL (0).||
|6:3|Tree depth.||
|2|Reserved, WARL (0).||
|1:0|11.||



The function f(Ax,Ay) performed by the receiving hart is specified in FUNCT. The following table shows all the valid
FUNCT encodings for the receiver. The FUNCT field is ignored by the sender.
The following table shows all the valid FUNCT field encodings.


|Value|Name|Description|
|---|---|---|
|0|FADD|The result is the addition of the incoming single-precision floating-point data <br>and the single-precision floating-point values in the vector register file.|
|2|FMAX|The result is the maximum of the incoming single-precision floating-point data <br>and the single-precision floating-point values in the vector register file.|



|Value|Name|Description|
|---|---|---|
|3|FMIN|The result is the minimum of the incoming single-precision floating-point data <br>and the single-precision floating-point values in the vector register file.|
|4|ADD|The result is the addition of the incoming 32-bit integer data and the 32-bit inte- <br>ger values in the vector register file.|
|6|MAX|The result is the maximum of the incoming 32-bit signed integer data and the <br>32-bit signed integer values in the vector register file.|
|7|MIN|The result is the minimum of the incoming 32-bit signed integer data and the <br>32-bit signed integer values in the vector register file.|
|8|MOVE|The incoming data is copied to the result without performing any operation.|


The reduction operation is calculated in a fully-balanced binary-tree fashion, where each participating hart is a
node in the tree. In a tree, the height of a node is the length of the longest downwards path from the node to a leaf
node, with zero height specifying a leaf node. The height of a participating hart is HEIGHT+1 in a reduction operation.
If a hart will act as a sender or receiver, and respectively which hart it should send data to or receive data from is
determined by HEIGHT and the hart's mhartid value as follows:

- If mod(mhartid, 2 [HEIGHT+2] ) = 0 then the hart is a receiver and it receives data from hart mhartid+2 [HEIGHT+1] .

- If mod(mhartid, 2 [HEIGHT+2] ) = 2 [HEIGHT+1] then the hart is a sender and it sends data to hart mhartid-2 [HEIGHT+1] .


- Otherwise the hart does not participate in the reduction, and it neither sends, nor receives data, nor it synchronizes with any other hart.

Only harts with mhartid in the range [0, 2 [HEIGHT+2] ) participate in the reduction. If HEIGHT specifies more harts than
are available in the system then the behavior of the system becomes undefined, even if COUNT encodes a value 0,
or the operation encoded in FUNCT would otherwise generate an error.
**Note** : When issuing a TensorReduce instruction on hart A, and hart A is a sender with hart B the corresponding
receiver, a reduction graph A®B is formed from the point of view of A. Until hart B issues a TensorReduce instruction, where B will form the same reduction graph A®B, no data can be sent to B. On ET-SoC-1 the implementation
will stall the execution of any instruction attempting to access any vector register on any hart of the core containing
hart A until TensorReduce transfers the data.
**Note** : When issuing a TensorReduce instruction on hart B, and hart B is a receiver with hart A as the corresponding
sender, a reduction graph A®B is formed from the point of view of B. Until hart A issues a TensorReduce instruction, where A will form the same reduction graph A®B, no data can be sent to B. On ET-SoC-1 the implementation
will stall the execution of any instruction attempting to access any vector register on any hart of the core containing
hart B until TensorReduce receives and operates upon the received data.
To perform a reduction operation across N harts, each participating hart needs to execute a sequence of log2N
TensorReduce operations, with each operation specifying a new, increasing, node height 0...log2(N)-1. As a way of
example, the following table shows a reduction across 8 harts with mhartid 0, 2, 4, …, 14. At the end of the operation hart 0 holds the final result. Each column of the table shows the values in the register file in each hart after executing one TensorReduce instruction. Cells with "R:" identify a hart that was a receiver at this step, cells with "S:"
identify a hart that was a sender, and empty cells identify harts that do not participate in the reduction at this step
(their register file contents do not change).



|mhartid|Initial<br>values|HEIGHT = 0|HEIGHT = 1|HEIGHT = 2|
|---|---|---|---|---|
|0|A0|R: A'0=f(A1,A0)|R: A''0=f(A'2,A'0)|R: A'''0=f(A''4,A''0)|
|2|A1|S: A1|||
|4|A2|R: A'2=f(A3,A2)|S: A'2||
|6|A3|S: A3|||
|8|A4|R: A'4=f(A5,A4)|R: A''4=f(A'6,A'4)|S: A''4|
|10|A5|S: A5|||
|12|A6|R: A'6=f(A7,A6)|S: A'6||
|14|A7|S: A7|||


**Note** : As shown in the above table, not all harts need to execute all steps of the reduction operation. Only the harts
that participate in a given reduction step, as specified by the HEIGHT field, need to execute the TensorReduction
instruction.


**Return** **Value:** Returns value 0 in rd.


**Operation:**


fstart = FREG;
op = FUNCT;
fnum = COUNT;
height = HEIGHT;


switch (mhartid % (1 << (height+2)) {
case 0:

// this ET-Minion is a receiver
partner = mhartid + (1 << (height+1));
// notify sender that we can accept data
send(partner, REDUCE_START);
for (i = 0; i < fnum; i++) {

// wait until data is available
recv(partner, &temp);

k = (fstart + i) % 32;
for (j = 0; j < 8; j++) {

switch (op) {
case FADD: f[k].e<j> = f32_add(temp.e<j>, f[k].e<j>); break;
case FMAX: f[k].e<j> = f32_max(temp.e<j>, f[k].e<j>); break;
case FMIN: f[k].e<j> = f32_min(temp.e<j>, f[k].e<j>); break;
case ADD : f[k].e<j> = temp.e<j> + f[k].e<j>; break;



case MAX : f[k].e<j> = max(temp.e<j>, f[k].e<j>); break;
case MIN : f[k].e<j> = min(temp.e<j>, f[k].e<j>); break;
case MOVE: f[k].e<j> = temp.e<j>; break;

}
}
}
break;
case 1 << (height+1):

// this ET-Minion is a sender

partner = mhartid  - (1 << (height+1));
recv(partner, REDUCE_START);

for (i = 0; i < fnum; i++) {

send(partner, f[(fstart+i)%32].e<*>);
}

break;
default:

// this ET-Minion does nothing
break;
}


**Exceptions:**

- If FUNCT encodes a non-existent function, the operation is not performed and tensor_error[9] is set, even if
COUNT is 0.


- If FUNCT encodes an FADD operation, and frm encodes an invalid rounding mode, an illegal instruction trap is
generated, even if COUNT is 0.


**Restrictions:** None



### TensorBroadcast Tensor Broadcast to Hart 0

**CSR** **Bit** **Assignments:**

|63|Col2|62|61|57|56|Col7|28|27|24|23|22|Col13|16|15|Col16|7|6 3|2|1|Col21|0|
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
||00|||FREG||0|||FUNCT|0||COUNT|||0||HEIGHT|0||10||



**Name:** Tensor broadcast to hart 0.


**Format:** CSRRW xd, tensor_reduce, xs


**Description:** The TensorBroadcast instruction allows up to 2 [16] harts to receive values held in the vector registers
of one of the harts in the group. The broadcast operation is performed in a binary-tree fashion, where the source
data is originally in the root node and the final result ends up in the leaf nodes. Each node of the tree calculates the
partial result A'y = f(Ax,Ay) and involves two harts, one sending Ax and the other receiving Ax and performing the
operation A'y = f(Ax,Ay), where Ax, Ay, A'x, and A'y are vectors of 32*COUNT bytes in size of data.

The source data Ax is originally held in COUNT consecutive vector registers, in the sender, starting from register
FREG, wrapping around to f0 when reaching f31.
The source data Ay and the result A'y are held in COUNT consecutive vector registers, in the receiver, starting from
register FREG, wrapping around to f0 when reaching f31. This means that the receiver overwrites the original value
Ay with the result A'y.

If COUNT encodes a value of 0, then no operation is performed.
The CSR bit assignments are described in the following table.

|xs bit|Col2|Description|
|---|---|---|
|63:62|Reserved, WARL (0).||
|61:57|Starting floating-point register.||
|56:28|Reserved, WARL (0).||
|27:24|Function to be performed.||
|23|Reserved, WARL (0).||
|22:16|Number of floating-point registers.||
|15:7|Reserved, WARL (0).||
|6:3|Tree depth.||
|2|Reserved, WARL (0).||
|1:0|10.||



The function f(Ax,Ay) performed by the receiving hart is specified in FUNCT. The following table shows all the valid
FUNCT encoding for the receiver. The FUNCT field is ignored by the sender.


|Value|Name|Description|
|---|---|---|
|0|FADD|The result is the addition of the incoming single-precision floating-point data <br>and the single-precision floating-point values in the vector register file.|
|2|FMAX|The result is the maximum of the incoming single-precision floating-point data <br>and the single-precision floating-point values in the vector register file.|
|3|FMIN|The result is the minimum of the incoming single-precision floating-point data <br>and the single-precision floating-point values in the vector register file.|



|Value|Name|Description|
|---|---|---|
|4|ADD|The result is the addition of the incoming 32-bit integer data and the 32-bit inte- <br>ger values in the vector register file.|
|6|MAX|The result is the maximum of the incoming 32-bit signed integer data and the <br>32-bit signed integer values in the vector register file.|
|7|MIN|The result is the minimum of the incoming 32-bit signed integer data and the <br>32-bit signed integer values in the vector register file.|
|8|MOVE|The incoming data is copied to the result without performing any operation.|


The broadcast operation is performed in a fully-balanced binary-tree fashion, where each participating hart is a
node in the tree. In a tree, the height of a node is the length of the longest downwards path from the node to a leaf
node, with zero height specifying a leaf node. The height of a participating hart is HEIGHT+1 in a broadcast operation.
If a hart will act as a sender or receiver, and respectively which hart it should send data to or receive data from is
determined by HEIGHT and the hart's mhartid value as follows:

- If mod(mhartid, 2 [HEIGHT+2] ) = 0 then the hart is a sender and it sends data to hart mhartid+2 [HEIGHT+1] .


If mod(mhartid, 2 [HEIGHT+2] ) = 2 [HEIGHT+1] then the hart is a receiver and it receives data from hart mhartid
2 [HEIGHT+1] .


- Otherwise the hart does not participate in the reduction, and it neither sends, nor receives data, nor it synchronizes with any other hart.


Only harts with mhartid in the range [0, 2 [HEIGHT+2] ) participate in the broadcast. If HEIGHT specifies more harts than
are available in the system then the behavior of the system becomes undefined, even if COUNT encodes a value
0, or the operation encoded in FUNCT would otherwise generate an error.
**Note** : When issuing a TensorBroadcast instruction on hart A, and hart A is a sender with hart B the corresponding
receiver, a reduction graph A®B is formed from the point of view of A. Until hart B issues a TensorBroadcast
instruction, where B will form the same reduction graph A®B, no data can be sent to B. On ET-SoC-1 the implementation will stall the execution of any instruction attempting to access any vector register on any hart of the core
containing hart A until TensorBroadcast transfers the data.
**Note** : When issuing a TensorBroadcast instruction on hart B, and hart B is a receiver with hart A as the corresponding sender, a reduction graph A®B is formed from the point of view of B. Until hart A issues a TensorBroadcast instruction, where A will form the same reduction graph A®B, no data can be sent to B. On ET-SoC-1 the
implementation will stall the execution of any instruction attempting to access any vector register on any hart of the
core containing hart B until TensorBroadcast receives and operates upon the received data.
To perform a broadcast operation across N harts, each participating hart needs to execute a sequence of log2N
TensorBroadcast operations, with each operation specifying a new, decreasing, node height log2(N)-1 ..... 0. As a
way of example, the following table shows a reduction across 8 harts with mhartid 0, 2, 4, …, 14. At the start of the
sequence hart 0 holds the source data, and at the end of the sequence all harts hold a value that is a function of
hart 0's original data. Each column of the table shows the values in the register file in each hart after executing one
TensorBroadcast instruction. Cells with "R:" identify a hart that was a receiver at this step, cells with "S:" identify a
hart that was a sender, and empty cells identify harts that do not participate in the reduction at this step (their register file contents do not change).



|mhartid|Initial<br>values|HEIGHT = 2|HEIGHT = 1|HEIGHT = 0|
|---|---|---|---|---|
|0|A0|S: A0|S: A0|S: A0|
|2|A1|||R: A'1=f(A0,A1)|
|4|A2||R: A'2=f(A0,A2)|S: A'2|
|6|A3|||R: A'3=f(A'2,A3)|
|8|A4|R: A'4=f(A0,A4)|S: A'4|S: A'4|
|10|A5|||R: A'5=f(A'4,A5)|
|12|A6||R: A'6=f(A'4,A6)|S: A'6|
|14|A7|||R: A'7=f(A'6,A7)|


**Note** : Notice that not all harts need to execute all steps of the broadcast operation. Only the harts that participate in
a given broadcast step, as specified by the HEIGHT field, need to execute the _TensorBroadcast_ instruction.

If FUNCT encodes a MOVE operation, i.e., f(Ax,Ay) = Ax, then in the above example, all harts will end up with the
value A0 in their vector registers, effectively implementing a broadcast of A0.


**Return** **Value:** Returns value 0 in rd.


**Operation:**


fstart = FREG;
op = FUNCT;
fnum = COUNT;
height = HEIGHT;


switch (mhartid % (1 << (height+2)) {
case 0:

// this ET-Minion is a sender

partner = mhartid + (1 << (height+1));
recv(partner, REDUCE_START);
for (i = 0; i < fnum; i++) {

send(partner, f[(fstart+i)%32].e<*>);
}
break;
case 1 << (height+1):

// this ET-Minion is a receiver
partner = mhartid  - (1 << (height+1));
// notify sender that we can accept data
send(partner, REDUCE_START);
for (i = 0; i < fnum; i++) {



// wait until data is available
recv(partner, &temp);
k = (fstart + i) % 32;
for (j = 0; j < 8; j++) {

switch (op) {

case FADD: f[k].e<j> = f32_add(temp.e<j>, f[k].e<j>); break;
case FMAX: f[k].e<j> = f32_max(temp.e<j>, f[k].e<j>); break;
case FMIN: f[k].e<j> = f32_min(temp.e<j>, f[k].e<j>); break;
case ADD : f[k].e<j> = temp.e<j> + f[k].e<j>; break;

case MAX : f[k].e<j> = max(temp.e<j>, f[k].e<j>); break;
case MIN : f[k].e<j> = min(temp.e<j>, f[k].e<j>); break;

case MOVE: f[k].e<j> = temp.e<j>; break;
}
}
}

break;
default:

// this ET-Minion does nothing
break;
}?


**Exceptions:**

- If FUNCT encodes a non-existent function, the operation is not performed and tensor_error[9] is set, even if
COUNT is 0.

- If FUNCT encodes an FADD operation, and frm encodes an invalid rounding mode, an illegal instruction trap is
generated, even if COUNT is 0.


**Restrictions:** None



### TensorWait Tensor Wait

**CSR** **Bit** **Assignments:**


63 4 3 0


0 EVENT


**Name:** Tensor fence.


**Format:** CSRRW xd, tensor_wait, xs


**Description:** The tensor co-processor and the cache management co-processor are tightly coupled to a hart, but
their effects do not follow the program order of the hart. In certain cases, dependencies or resource conflicts
between co-processor instructions and other program instructions need to be explicitly managed by executing a
tensor fence instruction, that ensures that a subsequent instruction will not start execution until a previously issued
tensor or cache management instruction completes execution.
Tensor fence instructions are encoded as writes to the tensor_wait CSR.
Reading the tensor_wait register returns a value of 0.
The CSR bit assignments are described in the following table.

|xs bit|Col2|Description|
|---|---|---|
|63:4|Reserved, WARL (0).||
|3:0|Stores the ID of the event to wait for.||



The EVENT field encodes which instruction’s completion future instructions must wait for before execution can be
resumed. The table below shows all possible EVENT encodings and their meaning.

|ID|EventName|Event Description|
|---|---|---|
|0|TensorLoad_0|Tensor load to L1 Scratchpad with ID = 0 is complete.|
|1|TensorLoad_1|Tensor load to L1 Scratchpad with ID = 1 is complete.|
|2|TensorLoadL2_0|TensorLoadL2 with ID = 0 is complete.|
|3|TensorLoadL2_1|TensorLoadL2 with ID = 1 is complete.|
|4|Prefetch_0|Prefetch to L2/L3 with ID = 0 is complete.|
|5|Prefetch_1|Prefetch to L2/L3 with ID = 1 is complete.|
|6|CacheOp|All previous cacheops are complete.|
|7|TensorFMA|All previous tensor matrix multiplication instructions are complete.|
|8|TensorStore|All previous tensor store instructions are complete.|
|9|TensorReduce|All previous tensor reduction instructions are complete.|
|10|TensorQuant|TensorQuant is complete.|
|11 - 15||No event; do not stall execution.|



**Note** : To wait for the completion of an L1 prefetch instruction, software must execute a _TensorWait_ with ID = 6, followed by a FENCE instruction.
**Note** : At most one event can be specified in a tensor_wait write. If software wants to synchronize the execution of
multiple previous tensor or cache management instructions, then multiple tensor_wait writes are needed with the
appropriate EVENT value.



In some cases, when an instruction A produces a result that a later instruction B consumes, a tensor_wait instruction must be executed after A and before B to guarantee that B consumes the data that were produced by A, otherwise the inputs of B are undefined.
These cases are shown in the table below:


























|Older Instruction|Younger Instruction|Synchronization|
|---|---|---|
|Tensor load instruction, except <br>TensorLoadB|Any instruction that reads from L1SCP|TensorWait 0, 1|
|TensorLoadL2Scp|Any instruction|TensorWait 2, 3|
|TensorLoadB|Tensor matrix multiplication|Not needed|
|Any Tensor instruction except TensorStore- <br>FromScp|Any Tensor instruction except TensorStore- <br>FromScp|Not needed|
|Tensor multiplication, reduction, or quanti- <br>zation|Any SIMD or scalar floating-point instruction|TensorWait 7, 9, 10 <br>(depending on tensor op)|
|TensorStore or TensorStoreFromScp|Any SIMD or scalar floating-point instruction|TensorWait 8|
|Any SIMD or scalar floating-point instruc- <br>tion|Tensor multiplication, reduction, quantifica- <br>tion, or TensorStore|Not needed|
|Any cache management instruction|Any memory operation that reads from any <br>cache line affected by the cache management <br>instruction.|TensorWait 6|
|TensorStore|Any memory operation that reads from any <br>cache line written by the TensorStore.|TensorWait 8|



In some cases, when an instruction A consumes a value that a later instruction B overwrites, a tensor_wait instruction must be executed after A and before B to guarantee that A consumes the data before A overwrites it, otherwise the results of A and B are undefined.
These cases are shown in the table below:












|Older Instruction|Younger Instruction|Synchronization|
|---|---|---|
|Tensor matrix multiplication|Tensor load instruction except TensorLoadB|TensorWait 7|
|TensorQuant with transform that <br>reads from L1SCP|Tensor load instruction except TensorLoadB|TensorWait 10|
|Tensor or cache management instruction <br>that reads from address A|Tensor or cache management instruction that <br>writes address A|TensorWait <ID depends on <br>type of older instruction>|
|Tensor load instruction except TensorLoadB|Any memory operation that writes to any cache <br>line read by the Tensor load|TensorWait 0, 1|
|TensorLoadL2Scp|Any memory operation that writes to any cache <br>line read by the TensorLoadL2Scp|TensorWait 2, 3|
|Prefetch cache management instruction|Any memory operation that writes to any cache <br>line read by the Prefetch|TensorWait 4, 5|



In some cases, when an instruction A writes a location that a later instruction B overwrites, a tensor_wait instruction must be executed after A and before B to guarantee that the writes to said location are properly ordered, otherwise the results of A and B are undefined. These cases are shown in the table below:














|Older Instruction|Younger Instruction|Synchronization|
|---|---|---|
|Cache management <br>instruction|Any memory operation that writes to any cache line affected by the <br>cache management instruction|TensorWait 6|
|TensorStore|Any memory operation that writes to any cache line written by the Ten- <br>sorStore|TensorWait 8|
|Tensor load instruction, <br>except TensorLoadB|Tensor load that writes to any L1SCP line written by the older tensor load|TensorWait 0, 1|



In some cases, when two instructions A and B use the same hardware resources, a tensor_wait must be executed
in between the two instructions to avoid the younger instruction using resources that the older instruction has not
released yet, otherwise the state of the system becomes undefined. These cases are shown in the table below:







|Older Instruction|Younger Instruction|Synchronization|
|---|---|---|
|TensorStoreFromScp|Tensor multiplication or <br>quantification instruction|TensorWait 8|
|Tensor multiplication instruction|TensorStoreFromScp|TensorWait 7|
|TensorQuant|TensorStoreFromScp|TensorWait 10|
|Tensor multiplication instruction with TENB = 0|TensorLoadB|TensorWait 7|


**Return** **Value:** Returns value 0 in xd.


**Operation:** None


**Exceptions:** None


**Restrictions:** None



