### **10 Esperanto Fast Local Barrier Extension**

The Esperanto _Fast Local Barrier_ (FLB) extension is designed to provide fast barrier capabilities across the ET-Minions within a
shire. Multiple "barrier counters" are provided that allow a subset of the threads in a shire to atomically modify the barrier
counter and determine whether all threads participating have indeed reached the barrier or not.


The FLB instruction extension provides 32 barrier counters. The barrier counters are 8 bits wide to support an all-thread (64
threads) barrier in the shire. Barrier counter 'i' should be initialized by software prior to starting the barrier operation using a
regular RISC-V store instruction to address <address + i * 8>. Typically, software will initialize barrier counters to zero, but any
value between 0 and 255 is legal. For maximum performance the FLB counters are directly accessible by the threads in the shire
using CSRRW instructions. Threads participating in a barrier using a CSRRW instruction to atomically increment the barrier
counter. If the thread is the last one to join the barrier, the CSRRW will return a 0x1 value, otherwise it will return a 0x0.


The FLB counters can be used from user mode.

#### **10.1 Instruction Definitions**

The following subsections describe the encoding and operation of each Fast Local Barrier instruction.


**10.1.1** **FLBarrier**


**Encoding** : CSRRW xd, 0x820, xs where


     - xs[63:13] = Write Anything, Read Legal (zero)


     - xs[12:5] = Match Value - 1


     - xs[4:0] = Barrier number


**Description** : The FLBarrier instruction allows one ET-Minion to "join" one of the eight FLB barriers. Field 'xs[12:5]' holds the
expected number of threads (minus 1) that will join in the barrier as well as the barrier number. The instruction atomically
increments the indicated barrier counter. After incrementing, the barrier counter is compared to the 'xs[12:5]' value plus 1. On
match, 'xd' is set to 1 and the barrier counter is reset to zero. Otherwise, 'xd' is set to 0. Notice that if software erroneously provides an 'xs[12:5]' value smaller than the current value in the barrier counter, the atomic increment will still unconditionally
happen and 'xd' will be set to 0.


**Operation** :

```
Newval = atomic_increment(barrier_counter[xs[4:0]]);
xd = (newval == (xs[12:5]+1)) ? 0x1 : 0x0;
if(xd == 1) barrier_counter[xs[4:0]] = 0;

```


