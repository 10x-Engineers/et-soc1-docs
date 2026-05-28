### **14 ET-Minion Additional Control/Status Registers (CSR)**

#### **14.1 MINSTMASK, MINSTMATCH**

Address: minstmask = 0x7CD, minstmatch = 0x7CC


Privilege: M-mode for both CSRs.


Description: These two CSR's are used to cause a trap to M-code when the ET-Minion decodes a certain instruction pattern.
The instruction pattern is applied *after* expanding RVC compressed instructions. Given a 32b instruction named 'inst', if the
following expression evaluates to 'true' then a trap to M-mode will be taken with mcause set to 0x1C and mtval holding the 32b
of inst:

```
((inst[31:0] & minstmask[31:0]) == (minstmatch[31:0] & minstmask[31:0])) && minstmask[32]
Instruction matching can be disabled by setting minstmask[32] to zero.

#### **14.2 CACHE_INVALIDATE**
```

Address: 0x7D0


Size: 2 bit


Mode: M-mode (shared across all harts of a ET-Minion)


Access: Read/Write


Operation: This register can trigger invalidation of various cache structures used by the ET-Minion core. In particular:


     - Writing a '1' into bit 0 of this CSR invalidates the instruction cache connected to the ET-Minion core that issues
the instruction. Writing '0' into bit 0 does not affect the instruction cache.


     - Writing a '1' into bit 1 of this CSR invalidates the data TLB, the instruction TLB, and the PTW (page table walker)
cache connected to the ET-Minion core that issues the instruction. Writing '0' into bit 1 does not affect the TLBs
nor the PTW.


Writes to any other bits of this register are ignored and do not generate any visible effects.


Reading this register returns all 0s.

#### **14.3 EXCL_MODE**

Address: 0x7d3


Size: 1 bit


Mode: M-mode (shared across all harts of a ET-Minion)


Access: Read/Write


Usage: Sometimes, it is desirable for a hart to execute alone on the processor core (i.e., with all other harts stopped/paused). To
accelerate this operation the `excl_mode` CSR allows a hart to request exclusive access to the core (halting the other hart).


Operation: This register encodes two states:


     - 0: all otherwise enabled harts can execute on the core.


     - 1: only one hart (the hart that successfully wrote 1 into the register) can execute on the core, all other harts are
stalled.



**14.** **ET-Minion** **Additional** **Control/Status** **Regis-** **EXCL_MODE**

A hart writes a 1 to acquire exclusive access of the core and writes a 0 to release its hold of the core.


When a hart changes the value of the register from 0 to 1, the following actions take place in the order specified:


     - Instruction execution stops for all harts. This is a synchronous event for the writing hart, i.e., the instruction after
the CSR write does not execute, but asynchronous for all other harts.


     - All in-flight instructions for all harts complete.


     - The writing hart, and only the writing hart, continues execution at the instruction after the CSR write. All other
harts remain in a stalled state.


NOTE: The above implies that non-memory instructions, by any hart, that have started execution before exclusive mode was
requested may still be in progress after step 3 above.


When a hart changes the value of the register from 1 to 0, the following actions take place in the order specified:


     - Instruction execution stops for the writing hart. This is a synchronous event for the writing hart, i.e., the instruction after the CSR write does not execute.


     - All in-flight instructions for the writing hart complete.


     - All otherwise enabled harts restart execution.


NOTE: The above implies that non-memory instructions, by any hart, that had started execution before leaving exclusive mode
may still be in progress after step 3 above.


Writes that do not change the value of the register have no effect.


While in exclusive mode:


     - Delivery of interrupts is pended for all harts, irrespectively of the global interrupt-enable bits in mstatus and the
interrupt-enables in mie.


     - The WFI instruction acts as a NOP.


     - Writes to the stall CSR act as a NOP.


When multiple harts attempt to write a 1 into `excl_mode` at the same time, only one of the writes succeeds and only one hart
gains exclusive access to the processor. It depends on the implementation which hart succeeds in writing `excl_mode`. The
harts that failed to write `excl_mode` will reattempt the write immediately once they are un-stalled, unless there are pending
interrupts, in which case, it is implementation defined if the interrupts will trap execution before the `excl_mode` write is
attempted.



