### **13 Esperanto Inter-Processor Interrupt Facility**

The Esperanto extension for inter-processor interrupts (IPI) supports two major use cases:


     - Redirecting one or more (or all) the ET-Minions in a shire to a particular virtual PC


     - Sending a "classic" RISC-V software interrupt to one or more (or all) the ET-Minions in a Shire


Redirection IPIs are supported in U-mode so that high performance software can use them without cross-mode penalties. The
classic flavor of the IP sets the MSIP bit in the target processor and can be used by operating systems like Linux.

#### **13.1 IPI_TRIGGER ESR — Address 0x01_C034_0090**


**Figure** **13-1** **IPI** **Trigger** **Register** **Bit** **Assignments**


63 0

IPI_TRIGGER


**Table** **13-1** **IPI** **Trigger** **Register** **Bit** **Descriptions**












#### **13.2 IPI_TRIGGER_CLEAR ESR — Address 0x01C0340098**

**Figure** **13-2** **IPI** **Trigger** **Clear** **Register** **Bit** **Assignments**





63 0

IPI_TRIGGER_CLEAR



**13.** **Esperanto** **Inter-Processor** **Interrupt** **Facility** **IPI_TRIGGER_CLEAR** **ESR** **—** **Address** **0x01C0340098**

**Table** **13-2** **IPI** **Trigger** **Clear** **Register** **Bit** **Descriptions**
















|Bit Name|Bit<br>Number|Description|Access|Reset<br>Value|
|---|---|---|---|---|
|IPI_TRIGGER_CLEAR|63:0|Machine-level software writes a bit-mask into this register to clear <br>the MSIP bit of one or more harts in a given shire.<br> <br>Bit 0 in the mask corresponds to hart 0 in the shire (minion 0, <br>thread 0), bit 1 to hart 1 (minion 0, thread 1) and bit 63 corre- <br>sponds to hart 63 (minion 31, thread 1). Reading this register <br>returns a 0x0 value.|R/W|0x0|



