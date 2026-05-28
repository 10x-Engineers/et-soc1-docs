#### **15.2 Service Processor Region**

This 1G Service Processor (SP) address space is completely private to the service processor located in the I/O Shire and can not
be accessed from any other agent. As such, all agents in the platform other than the SP will generate an access fault on any type
of access (read, write, execute, atomic) to this region.


**15.2.1** **Service** **Processor** **Address** **Map**


Table 15-36 below documents the sub-regions within the SP region.


**Table** **15-36** **Service** **Processor** **Region** **Address** **Map**






























|Region Name|Description|Starting Address|Ending Address|Region<br>Size|
|---|---|---|---|---|
|R_SP_ROM|Service Processor ROM|0x00_4000_0000|0x00_4001_FFFF|128K|
|R_SP_U0ESR|Service Processor User 0 ESR|0x00_4008_0000|0x00_4008_0FFF|4K|
|R_SP_U1ESR|Service Processor User 1 ESR|0x00_4008_1000|0x00_4008_1FFF|4K|
|R_SP_SPIO_REGBUS|Service Processor I/O Register Bus|0x00_4010_0000|0x00_401F_FFFF|1M|
|R_SP_PU_MAIN_REGBUS|Service Processor Main Register Bus|0x00_4020_0000|0x00_402F_FFFF|1M|
|R_SP_PSHIRE_REGBUS|Service Processor PCIe Shire Register <br>Bus|0x00_4030_0000|0x00_403F_FFFF|1M|
|R_SP_SRAM|Service Processor SRAM|0x00_4040_0000|0x00_404F_FFFF|1M|
|R_SP_MAIN_NOC_REGBUS|Service Processor Main NOC Register <br>Bus|0x00_4200_0000|0x00_43FF_FFFF|32M|
|R_SP_PLIC|Service Processor PLIC|0x00_5000_0000|0x00_51FF_FFFF|32M|
|R_SP_VAULT|Service Processor Vault|0x00_5200_0000|0x00_5201_FFFF|128K|
|R_SP_I2C0|Service Processor I2C 0 port|0x00_5202_0000|0x00_5202_0FFF|4K|
|R_SP_SPI0|Service Processor SPI 0 port|0x00_5202_1000|0x00_5202_1FFF|4K|
|R_SP_UART0|Service Processor UART 0 port|0x00_5202_2000|0x00_5202_2FFF|4K|
|R_SP_GPIO|Service Processor GPIO port|0x00_5202_3000|0x00_5202_3FFF|4K|
|R_SP_WDT|Service Processor Watchdog Timer|0x00_5202_4000|0x00_5202_4FFF|4K|
|R_SP_TIMER|Service Processor Timer|0x00_5202_5000|0x00_5202_5FFF|4K|
|R_SP_EFUSE|Service Processor eFuse bank|0x00_5202_6000|0x00_5202_7FFF|8K|
|R_SP_CRU|Service Processor Clock and Reset|0x00_5202_8000|0x00_5202_8FFF|4K|
|R_SP_MISC|Service Processor Miscellaneous|0x00_5202_9000|0x00_5202_9FFF|4K|
|R_SP_RVTIM|Service Processor RISC-V timer|0x00_5210_0000|0x00_5210_0FFF|4K|
|R_SP_PVT0|Service Processor Process/Voltage/ <br>Temp 0|0x00_5400_0000|0x00_5400_FFFF|64K|
|R_SP_PVT1|Service Processor Process/Voltage/ <br>Temp 1|0x00_5401_0000|0x00_5401_FFFF|64K|
|R_SP_PVT2|Service Processor Process/Voltage/ <br>Temp 2|0x00_5402_0000|0x00_5402_FFFF|64K|
|R_SP_PVT3|Service Processor Process/Voltage/ <br>Temp 3|0x00_5403_0000|0x00_5403_FFFF|64K|



























|Region Name|Description|Starting Address|Ending Address|Region<br>Size|
|---|---|---|---|---|
|R_SP_PVT4|Service Processor Process/Voltage/ <br>Temp 4|0x00_5404_0000|0x00_5404_FFFF|64K|
|R_SP_I2C1|Service Processor I2C 1 port|0x00_5405_0000|0x00_5405_0FFF|4K|
|R_SP_SPI1|Service Processor SPI 1 port|0x00_5405_1000|0x00_5405_1FFF|4K|
|R_SP_UART1|Service Processor UART 1 port|0x00_5405_2000|0x00_5405_2FFF|4K|
|R_SP_PLL0|Service Processor PLL0|0x00_5405_3000|0x00_5405_3FFF|4K|
|R_SP_PLL1|Service Processor PLL1|0x00_5405_4000|0x00_5405_4FFF|4K|
|R_SP_PLL2|Service Processor PLL2|0x00_5405_5000|0x00_5405_5FFF|4K|
|R_SP_PLL3|Service Processor PLL3|0x00_5405_6000|0x00_5405_6FFF|4K|
|R_SP_PLL4|Service Processor PLL4|0x00_5405_7000|0x00_5405_7FFF|4K|
|R_SP_DMA_RELOC|Service Processor DMA relocation|0x00_5405_8000|0x00_5405_8FFF|4K|
|R_SP_DMA|Service Processor DMA memory|0x00_5600_7000|0x00_5600_7FFF|4K|
|R_SP_AXI_COMM|Service Processor AXI communicator|0x00_5610_0000|0x00_561F_FFFF|1M|
|R_SP_PLLMX0|Service Processor PLLMX0|0x00_5800_0000|0x00_5800_0FFF|4K|
|R_SP_PLLMX1|Service Processor PLLMX1|0x00_5800_1000|0x00_5800_1FFF|4K|
|R_PCIE_ESR|Service Processor PCIe <br>Esperanto Status Registers|0x00_5820_0000|0x00_5820_0FFF|4K|
|R_PCIE_PLLP0|PCIe PLL 0 for PCie Shire 0|0x00_5820_1000|0x00_5820_1FFF|4K|
|R_PCIE_APB_SUBSYS|PCIe APB subsystem|0x00_5840_0000|0x00_585F_FFFF|2M|
|R_SHIRE_LPDDR|Shire low-power DDR memory|0x00_6000_0000|0x00_7FFF_FFFF|512M|


**15.2.2** **Service** **Processor** **I/O** **Access** **Permissions**


Table 15-37 shows the access permissions for the various SPIO subregions.


**Table** **15-37** **SPIO** **Subregion** **Access** **Permissions**














|Region Name|Access Permissions|Col3|Col4|Col5|Col6|
|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|**Service** <br>**Processor**|**Maxion** **Cores**|**Minion** <br>**Cores**|**Peripheral** <br>**Unit**|<br>**PCIe**|
|R_SP_ROM|Yes|No|No|No|No|
|R_SP_U0ESR|Yes|No|No|No|No|
|R_SP_U1ESR|Yes|No|No|No|No|
|R_SP_SPIO_Regbus|Yes|No|No|No|No|
|R_SP_PU_Main_Regbus|Yes|No|No|No|No|
|R_SP_PShire_RegBus|Yes|No|No|No|No|
|R_SP_SRAM|Yes|No|No|No|No|
|R_SP_Main_NOC_Regbus|Yes|No|No|No|No|


















|Region Name|Access Permissions|Col3|Col4|Col5|Col6|
|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|**Service** <br>**Processor**|**Maxion** **Cores**|**Minion** <br>**Cores**|**Peripheral** <br>**Unit**|<br>**PCIe**|
|R_SP_PLIC|Yes|No|No|No|No|
|R_SP_Vault|Yes|No|No|No|No|
|R_SP_i2c0|Yes|No|No|No|No|
|R_SP_spi0|Yes|No|No|No|No|
|R_SP_uart0|Yes|No|No|No|No|
|R_SP_gpio|Yes|No|No|No|No|
|R_SP_wdt|Yes|No|No|No|No|
|R_SP_timer|Yes|No|No|No|No|
|R_SP_eFuse|Yes|No|No|No|No|
|R_SP_CRU|Yes|No|No|No|No|
|R_SP_MISC|Yes|No|No|No|No|
|R_SP_RVTim|Yes|No|No|No|No|
|R_SP_PVT0|Yes|No|No|No|No|
|R_SP_PVT1|Yes|No|No|No|No|
|R_SP_PVT2|Yes|No|No|No|No|
|R_SP_PVT3|Yes|No|No|No|No|
|R_SP_PVT4|Yes|No|No|No|No|
|R_SP_i2c1|Yes|No|No|No|No|
|R_SP_spi1|Yes|No|No|No|No|
|R_SP_uart1|Yes|No|No|No|No|
|R_SP_PLL0|Yes|No|No|No|No|
|R_SP_PLL1|Yes|No|No|No|No|
|R_SP_PLL2|Yes|No|No|No|No|
|R_SP_PLL3|Yes|No|No|No|No|
|R_SP_PLL4|Yes|No|No|No|No|
|R_SP_DMA_RELOC|Yes|No|No|No|No|
|R_SP_DMA|Yes|No|No|No|No|
|R_SP_AXI_COMM|Yes|No|No|No|No|
|R_SP_PLLMX0|Yes|No|No|No|No|
|R_SP_PLLMX1|Yes|No|No|No|No|
|R_PCIE_ESR|Yes|No|No|No|No|
|R_PCIE_PLLP0|Yes|No|No|No|No|
|R_PCIE_APB_SUBSYS|Yes|No|No|No|No|
|R_SHIRE_lpddr|Yes|No|No|No|No|



