#### **15.8 Other Access Restrictions**

In addition to the access restrictions specified by the PMA, within certain regions there are more fine-grain restrictions.


An access by a Hart that is not permitted by the receiving agent, according to the rules presented in the following subsections,
generates a bus error interrupt. Furthermore, in the case of a read, the destination register of the instruction is not written with
the result of the read.


**15.8.1** **Other** **Agents**


There are other requesters in the system besides processors and the PCIE host. Specifically DMA agents including DMA blocks,
USB and eMMC are allowed to access SRAM, Scratchpad, and both high and low non-M-mode DRAM only if configured by
the SP. There are no other alignment restrictions beyond those enforced by the target regions (e.g. uncacheable must be naturally aligned).


Note that if any of the mentioned requesters attempts an access to an address above the installed DRAM, it will receive a bus
error. Table 15-102 shows the access permissions by requesting agent per memory region.


**Table** **15-102** **Access** **Permissions** **per** **Requesting** **Agent**

















|Region Name|Vault|DMA|Col4|USB|Col6|eMMC|
|---|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|<br> <br>**Vault**|<br>**SPIO**|<br>**PU**|**0 **<br>**(Device)**|**1** <br>**(OTG)**|<br>**R/W**|
|IO Region|Y|Y|N1|N1|N1|N1|
|SP Region|Y|Y|N|N|N|N|
|SCP Region|Y|Y|Y|Y|Y|Y|
|ESR Region|Y|Y|N|N|N|N|
|PCIE Region|Y|Y|N|N|N|N|
|Low M-mode subregion|Y|Y|N|N|N|N|
|Low OS subregion|Y|Y|N2|N2|N2|N2|
|Low memory subregion|Y|Y|Y|Y|Y|Y|
|High M-mode subregion|Y|Y|N|N|N|N|
|High OS subregion|Y|Y|N2|N2|N2|N2|
|High memory subregion|Y|Y|N2|N2|N2|N2|


1. Except the R_PU_SRAM_LO, R_PU_SRAM_MID, R_PU_SRAM_HI subregions.
2. Not accessible unless access is granted by the Service Processor.



**15.8.2** **Mailbox** **Access** **Restrictions**


The system mailbox and associated triggers that can be found in the IO Region have their access limited to the corresponding
owners. The mailboxes allow the various requesting agents to communicate with one another.


Table 15-103 shows each mailbox region and its associated access permissions per requesting agent. The region names are
defined as follows:


MM = master Minion
MX = Maxion
PC = PCIe
SP = Service Processor


**Table** **15-103** **Mailbox** **Access** **Restrictions**







|Region name|SvcProc|Col3|Minion|Col5|Maxion|Col7|PCIe host|Col9|
|---|---|---|---|---|---|---|---|---|
|<br>**Region** **name**|**Rd**|**Wr**|**Rd**|**Wr**|**Rd**|**Wr**|**Rd**|**Wr**|
|R_PU_MBOX_MM_MX|Y|Y|~mprot[1:0]|~mprot[1:0]|Y|Y|N|N|
|R_PU_MBOX_MM_SP|Y|Y|~mprot[1:0]|~mprot[1:0]|N|N|N|N|
|R_PU_MBOX_PC_MM|Y|Y|~mprot[1:0]|~mprot[1:0]|N|N|Y|Y|
|R_PU_MBOX_MX_SP|Y|Y|N|N|Y|Y|N|N|
|R_PU_MBOX_PC_MX|Y|Y|N|N|Y|Y|Y|Y|
|R_PU_MBOX_SPARE|Y|Y|N|N|N|N|N|N|
|R_PU_MBOX_PC_SP|Y|Y|N|N|N|N|Y|Y|


In addition to the mailbox regions, there are also trigger regions as described in Section 15.1.3.2 “Trigger Subregion”. The following four agents can be used to trigger a mailbox transaction: SP, Maxion, Master Minion, PCIe.


For reference, these trigger regions are defined as follows:


**Table** **15-104** **Trigger** **Regions**

|Region|Access|
|---|---|
|R_PU_TRG_MMIN|Master Minion|
|R_PU_TRG_MMIN_SP|Service Processor|
|R_PU_TRG_MAX|Maxion|
|R_PU_TRG_MAX_SP|Service Processor|
|R_PU_TRG_PCIE|PCIe Host|
|R_PU_TRG_PCIE_SP|Service Processor|



**15.8.3** **ESR** **Accesses**


Accesses to addresses in the ESR region that do not correspond to an existing ESR are considered illegal.



**15.8.4** **DRAM** **Accesses**


Accesses to offsets higher than the total amount of DRAM installed in the system are considered illegal. This could result in
either an access fault exception (in Minions) or bus errors (PU DMA agents, Maxion, PCIE, Service Processor). Any access over
32G done by the Service Processor will generate an access fault exception.






