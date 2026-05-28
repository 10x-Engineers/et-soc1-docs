### **11 Esperanto Fast Credit Counter Extension**

The Esperanto Fast Credit Counter extension is designed to provide a fast credit mechanism to coordinate different ET-Minions in the system, either within or across shires.


Each hart _(ET-Minion thread)_ in the system is extended with two local private credit counter CSRs (hence, there are four credit
counters per ET-Minion, two for each thread). The credit counters can be reset by user software locally and atomically incremented by remote harts by writing into the CREDINC0, CREDINC1, CREDINC2 and CREDINC3 ESRs. There is a different
set of CREDINC0/1/2/3 registers located in each shire in the system, so software can send credits to arbitrary harts in the system. The value written into the CREDINC0/1/2/3 ESRs is a 64-bit mask value that indicates which local credit counters for
harts in that particular shire should have their corresponding counter atomically incremented. The CREDINC0/1 ESR is used
to send credits to (potentially all) thread 0's in a given shire, while CREDINC2/3 is used for sending credits to (potentially all)
thread 1's in a given shire.


Software running on a hart can use CSR reading instructions to determine whether there are any credits in its local credits register. If credits are available (the counter is larger than zero), a CSR read causes an atomic decrement of the (local hart) counter
being read. If credits are not available, the CSR read blocks until a credit is received. This mechanism enables very fast coordination between multiple threads.


Table 11.1 shows the register map for the credit increment registers.


**Table** **11.1** **CREDINC** **Register** **Map**


Each of these registers is described in the following subsections.

#### **11.1 CREDINC0 ESR**

Credit increment 0 register. It is a read/write register with user mode privileges.


**Figure** **11-1** **CREDINC0** **Register** **Bit** **Assignments**


63 32 31 0

WARL MASK0


**Table** **11-2** **CREDINC0** **Register** **Bit** **Descriptions**








**11.** **Esperanto** **Fast** **Credit** **Counter** **Extension** **CREDINC1** **ESR**
#### **11.2 CREDINC1 ESR**

Credit increment 1 register. It is a read/write register with user mode privileges.


**Figure** **11-2** **CREDINC1** **Register** **Bit** **Assignments**

|63|Col2|32|31|Col5|0|
|---|---|---|---|---|---|
||WARL|||MASK1||



**Table** **11-3** **CREDINC1** **Register** **Bit** **Descriptions**



|Bit Name|Bit Number|Description|Access|Reset Value|
|---|---|---|---|---|
|WARL|63:32|Write any value, reads legal.|R/W|0|
|MASK1|31:0|Writing this register increments the COUNTER1 credit counter <br>for the first hart of all the cores selected in MASK1. The n-th <br>core of the Shire is selected when the n-th bit of the MASK1 is <br>set.<br> <br>Reading this register returns a value of 0.|R/W|0|

#### **11.3 CREDINC2 ESR**

Credit increment 2 register. It is a read/write register with user mode privileges.


**Figure** **11-3** **CREDINC2** **Register** **Bit** **Assignments**





|63|Col2|32|31|Col5|0|
|---|---|---|---|---|---|
||WARL|||MASK2||


**Table** **11-4** **CREDINC2** **Register** **Bit** **Descriptions**



|Bit Name|Bit Number|Description|Access|Reset Value|
|---|---|---|---|---|
|WARL|63:32|Write any value, reads legal.|R/W|0|
|MASK2|31:0|Writing this register increments the COUNTER0 credit counter <br>for the second hart of all the cores selected in MASK2. The n-th <br>core of the shire is selected when the n-th bit of the MASK2 <br>field is set.<br> <br>Reading this register returns a value of 0.|R/W|0|

#### **11.4 CREDINC3 ESR**

Credit increment 3 register. It is a read/write register with user mode privileges.


**Figure** **11-4 CREDINC3** **Register** **Bit** **Assignments**






|63|Col2|Col3|32|31|Col6|Col7|0|
|---|---|---|---|---|---|---|---|
|||WARL|WARL|MASK3|MASK3|||
||||**Table** **11-5 CREDINC3** **Register** **Bit** **Descriptions**|**Table** **11-5 CREDINC3** **Register** **Bit** **Descriptions**||||
||**Bit** **Name**|**Bit** **Number**|**Description**|**Description**||**Access**|**Reset** **Value**|
||WARL|63:32|Write any value, reads legal.|||R/W|0|



**Esperanto** **Programmer's** **Reference** **Manual**


**11.** **Esperanto** **Fast** **Credit** **Counter** **Extension** **FCC** **CSR**

**Table** **11-5** **CREDINC3** **Register** **Bit** **Descriptions**



|Bit Name|Bit Number|Description|Access|Reset Value|
|---|---|---|---|---|
|MASK3|31:0|Writing this register increments the COUNTER1 credit counter <br>for the second hart of all the cores selected in MASK3. The n-th <br>core of the shire is selected when the n-th bit of MASK3 is set.<br> <br>Reading this register returns a value of 0.|R/W|0|

#### **11.5 FCC CSR**

This register resides at offset address 0x821. It is a read/write register with user mode privileges.


**Figure** **11-5** **FCC** **Register** **Bit** **Assignments**





63 1 0

WARL COUNTER


**Table** **11-6** **FCC** **Register** **Bit** **Descriptions**



|Bit Name|Bit Number|Description|Access|Reset Value|
|---|---|---|---|---|
|WARL|63:1|Write any value, reads legal.|R/W|0|
|COUNTER|0|Writing to the FCC CSR will attempt to decrement the value in <br>the credit counter COUNTER. If the selected credit counter <br>value is zero, execution of the issuing hart will stall until a credit <br>is received by another hart, at which point execution will <br>resume and the counter value will be decremented by one.<br> <br>Note: If a stalled hart receives a single credit, the value of the <br>credit counter will be 0 after it resumes execution, as the credit <br>is consumed immediately as it is received.<br> <br>The maximum value of the credit counters is implementation <br>defined. On overflow, the value of the counter wraps around to <br>zero and tensor_error[3] is set.<br> <br>Note: In ET-SoC-1 the maximum value of the credit counters is <br>65,535.<br> <br>Reading this register returns a value of 0.|R/W|0|

#### **11.6 FCCNB CSR**

This register resides at offset address 0xCC0. It is a read-only register with user mode privileges.


**Figure** **11-6** **FCCNB** **Register** **Bit** **Assignments**






|63|Col2|32|31|Col5|16|15|Col8|0|
|---|---|---|---|---|---|---|---|---|
||WARL|||COUNTER1|||COUNTER0||



**11.** **Esperanto** **Fast** **Credit** **Counter** **Extension** **FCCNB** **CSR**

**Table** **11-7** **FCCNB** **Register** **Bit** **Descriptions**






|Bit Name|Bit Number|Description|Access|Reset Value|
|---|---|---|---|---|
|WARL|63:32|Write any value, reads legal.|RO|0|
|COUNTER1|31:16|The COUNTER0 field gives the value of the hart’s first credit <br>counter.<br> <br>Note: To initialize a credit counter to zero, code should repeat- <br>edly read this register to get the counter value and then write to <br>the FCC CSR to decrement the value by one, until the counter <br>becomes zero.|RO|0|
|COUNTER0|15:0|The COUNTER1 field gives the value of the hart’s second <br>credit counter.<br> <br>Note: To initialize a credit counter to zero, code should repeat- <br>edly read this register to get the counter value and then write to <br>the FCC CSR to decrement the value by one, until the counter <br>becomes zero.|RO|0|



