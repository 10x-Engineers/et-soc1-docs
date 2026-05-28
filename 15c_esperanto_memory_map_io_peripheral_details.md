**15.1.2.1** **Peripheral** **Subregion** **—** **Platform** **Level** **Interrupt** **Controller** **Address** **Space** **(R_PU_PLIC)**


Table 15-8 defines the registers for the 32-MByte R_PU_PLIC address space shown in Table 15-6 above.


**Table** **15-8** **Description** **of** **PLIC** **Memory** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0000|32|Priority for PU PLIC interrupt source 0. Because source 0 <br>is the special “never interrupt” source, its priority is hard- <br>wired to 0.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0004|32|Priority for PU PLIC interrupt source 1 — I2C.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0008|32|Priority for PU PLIC interrupt source 2 — SPI.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_000C|32|Priority for PU PLIC interrupt source 3 — UART0.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0010|32|Priority for PU PLIC interrupt source 4 — GPIO flag.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0014|32|Priority for PU PLIC interrupt source 5 — Watchdog timer.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0018|32|Priority for PU PLIC interrupt source 6 — Timer 0.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_001C|32|Priority for PU PLIC interrupt source 7 — Timer 1.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0020|32|Priority for PU PLIC interrupt source 8 — Timer 2.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0024|32|Priority for PU PLIC interrupt source 9 — Timer 3.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0028|32|Priority for PU PLIC interrupt source 10 — Timer 4.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_002C|32|Priority for PU PLIC interrupt source 11 — Timer 5.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0030|32|Priority for PU PLIC interrupt source 12 — Timer 6.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0034|32|Priority for PU PLIC interrupt source 13 — Timer 7.|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0038|32|Priority for PU PLIC interrupt source 14 — I3C|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_003C|32|Priority for PU PLIC interrupt source 15 — UART1|
|R_PU_PLIC1 <br>(32 MB)|0x00_1000_0040|32|Priority for PU PLIC interrupt source 16 — PCIe 0 DMA <br>done 0|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0044|32|Priority for PU PLIC interrupt source 17 — PCIe 0 DMA <br>done 1|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0048|32|Priority for PU PLIC interrupt source 18 — PCIe 0 DMA <br>done 2|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_004C|32|Priority for PU PLIC interrupt source 19 — PCIe 0 DMA <br>done 3|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0050|32|Priority for PU PLIC interrupt source 20 — PCIe 0 DMA <br>done 4|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0054|32|Priority for PU PLIC interrupt source 21 — PCIe 0 DMA <br>done 5|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0058|32|Priority for PU PLIC interrupt source 22 — PCIe 0 DMA <br>done 6|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_005C|32|Priority for PU PLIC interrupt source 23 — PCIe 0 DMA <br>done 7|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0060|32|Priority for PU PLIC interrupt source 24 — PCIe MSI con- <br>trol|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0064|32|Priority for PU PLIC interrupt source 25 — USB 0 control|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0068|32|Priority for PU PLIC interrupt source 26 — USB 1 control|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_006C|32|Priority for PU PLIC interrupt source 27 — PU DMA|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0070|32|Priority for PU PLIC interrupt source 28 — eMMC memory|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0074|32|Priority for PU PLIC interrupt source 29 — PCIe interrupt <br>A|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0078|32|Priority for PU PLIC interrupt source 30 — PCIe interrupt <br>B|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_007C|32|Priority for PU PLIC interrupt source 31 — PCIe interrupt <br>C|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0080|32|Priority for PU PLIC interrupt source 32 — PCIe interrupt <br>D|
|R_PU_PLIC <br>(32 MB)<br>(Continued)|0x00_1000_0084|32|Priority for PU PLIC interrupt source 33 — PCIe message <br>interrupt|



1. For each of the registers in this subregion, bits 2:0 are the valid bits and encode one of eight interrupt priorities, with 0x1

being the lowest priority and 0x7 being the highest priority.




**15.1.2.2** **Peripheral** **Subregion** **—** **I2C** **Address** **Space** **(R_PU_I2C)**


Table 15-9 defines the registers for the 4-KByte R_PU_I2C address space shown in Table 15-6 above.


**Table** **15-9** **Description** **of** **I2C** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_I2C <br>(4 KB)|0x00_1200_0000|32|I2C control register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0004|32|I2C target address register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0008|32|I2C slave address register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0010|32|I2C Rx/Tx data buffer and command register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0014|32|I2C standard speed clock high count register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0018|32|I2C standard speed clock low count register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_001C|32|I2C fast mode or fast mode plus clock high count register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0020|32|I2C fast mode or fast mode plus clock low count register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_002C|32|I2C interrupt status register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0030|32|I2C interrupt mask register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0034|32|I2C raw interrupt status register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0038|32|I2C receive FIFO threshold register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_003C|32|I2C transmit FIFO threshold register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0040|32|I2C clear combined and individual interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0044|32|I2C clear RX_UNDER interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0048|32|I2C clear RX_OVER interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_004C|32|I2C clear TX_OVER interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0050|32|I2C clear RD_REQ interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0054|32|I2C clear TX_ABRT interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0058|32|I2C clear RX_DONE interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_005C|32|I2C clear ACTIVITY interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0060|32|I2C clear STOP_DET interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0064|32|I2C clear START_DET interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0068|32|I2C clear GEN_CALL interrupt register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_006C|32|I2C enable register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0070|32|I2C status register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0074|32|I2C transmit FIFO level register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0078|32|I2C receive FIFO level register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_007C|32|I2C SDA hold time length register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0080|32|I2C transmit abort source register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0094|32|I2C SDA setup register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_0098|32|I2C ACK general call register.|
|R_PU_I2C <br>(4 KB)|0x00_1200_009C|32|I2C enable status register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00A0|32|I2C SS, FS, or FM+ spike suppression register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00AC|32|I2C SCL stuck at low time-out register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00B0|32|I2C SDA stuck at low time-out register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00B4|32|I2C SCL stuck at low detect interrupt register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00BC|32|SMBus slave clock extend time-out register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00C0|32|SMBus master clock extend time-out register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00C4|32|SMBus THIGH max bus idle count register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00C8|32|SMBus interrupt status register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00CC|32|SMBus interrupt mask register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00D0|32|SMBus raw interrupt status register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00D4|32|SMBus clear interrupt register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00F0|32|Time-out reset counter register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00F4|32|Component parameter register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00F8|32|I2C Component version register.|
|R_PU_I2C <br>(4 KB)<br>(Continued)|0x00_1200_00FC|32|I2C Component type register.|




**15.1.2.3** **Peripheral** **Subregion** **—** **SPI** **Controller** **Address** **Space** **(R_PU_SPI)**


Table 15-10 defines the registers for the 4-KByte R_PU_SPI address space shown in Table 15-6 above.


**Table** **15-10** **Description** **of** **SPI** **Address** **Space**










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_SPI <br>(4 KB)|0x00_1200_1000|32|SPI control register 0. Controls size, polarity, format, and <br>phase of the transfer.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1004|32|SPI control register 1. Number of data frames. Only visible <br>in SPI master mode.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1008|32|SPI enable register. Bit 0 controls enable/disable.|
|R_PU_SPI <br>(4 KB)|0x00_1200_100C|32|SPI Microwire control register.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1010|32|SPI slave enable register. Only visible in SPI master <br>mode.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1014|32|SPI baud rate register. Provides clock divider ratio. Only <br>visible in SPI master mode.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1018|32|SPI transmit FIFO threshold register. Lower 8 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_101C|32|SPI receive FIFO threshold register. Lower 8 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1020|32|SPI transmit FIFO level register. Lower 9 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1024|32|SPI receive FIFO level register. Lower 9 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1028|32|SPI status register.|
|R_PU_SPI <br>(4 KB)|0x00_1200_102C|32|SPI interrupt mask register. Lower 6 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1030|32|SPI interrupt status register. Lower 6 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1034|32|SPI raw interrupt status register. Lower 6 bits valid.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1038|32|SPI transmit FIFO overflow interrupt clear register. Bit 0 <br>clears overflow interrupt.|
|R_PU_SPI <br>(4 KB)|0x00_1200_103C|32|SPI receive FIFO overflow interrupt clear register. Bit 0 <br>clears overflow interrupt.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1040|32|SPI receive FIFO underflow interrupt clear register. Bit 0 <br>clears underflow interrupt.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1044|32|SPI multi-master interrupt clear register. Bit 0 clears inter- <br>rupt.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1048|32|SPI interrupt clear register. Bit 0 clears interrupt.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1058|32|SPI identification register.|
|R_PU_SPI <br>(4 KB)|0x00_1200_105C|32|SPI version ID register.|
|R_PU_SPI <br>(4 KB)|0x00_1200_1060<br>........<br>0x00_1200_10EC|32|SPI data registers. This block contains thirty-six 32-bit <br>data registers, DR0 - DR35. DR0 is at offset 0x60, DR1 is <br>at offset 0x64, DR2 is at offset 0x68, etc. DR35 is at offset <br>0xEC.|




**15.1.2.4** **Peripheral** **Subregion** **—** **UART** **Address** **Space** **(R_PU_UART0)**


Table 15-11 defines the registers for the 4-KByte R_PU_UART0 address space shown in Table 15-6 above.


**Table** **15-11** **Description** **of** **UART0** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2000|32|UART0 receive buffer / divisor latch low / transmit holding <br>register. Functionality depends on configuration. Lower 8 <br>bits contains value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2004|32|UART0 interrupt enable / divisor latch high register. Func- <br>tionality depends on configuration. Lower 8 bits contains <br>value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2008|32|UART0 interrupt identification / FIFO control register. <br>Functionality depends on configuration. Lower 8 bits con- <br>tains value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_200C|32|Line control register. Lower 8 bits contains valid values.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2010|32|Modem control register. Lower 7 bits contains valid values.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2014|32|Line status register. Lower 9 bits contains valid values.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2018|32|Modem status register. Lower 8 bits contains valid values.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_201C|32|Scratchpad register. Lower 8 bits contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2030|32|Shadow receive buffer 0 / shadow transmit holding 0 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2034|32|Shadow receive buffer 1 / shadow transmit holding 1 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2038|32|Shadow receive buffer 2 / shadow transmit holding 2 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_203C|32|Shadow receive buffer 3 / shadow transmit holding 3 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2040|32|Shadow receive buffer 4 / shadow transmit holding 4 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2044|32|Shadow receive buffer 5 / shadow transmit holding 5 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2048|32|Shadow receive buffer 6 / shadow transmit holding 6 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_204C|32|Shadow receive buffer 7 / shadow transmit holding 7 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)|0x00_1200_2050|32|Shadow receive buffer 8 / shadow transmit holding 8 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2054|32|Shadow receive buffer 9 / shadow transmit holding 9 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2058|32|Shadow receive buffer 10 / shadow transmit holding 10 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_205C|32|Shadow receive buffer 11 / shadow transmit holding 11 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2060|32|Shadow receive buffer 12 / shadow transmit holding 12 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2064|32|Shadow receive buffer 13 / shadow transmit holding 13 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2068|32|Shadow receive buffer 14 / shadow transmit holding 14 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_206C|32|Shadow receive buffer 15 / shadow transmit holding 15 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2070|32|FIFO access register. Bit 0 contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2074|32|Transmit FIFO register. Bits 7:0 contain valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2078|32|Receive FIFO write register. Bits 9:0 contain valid values.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_207C|32|UART0 status register. Bits4:0 contain valid values.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2080|32|Transmit FIFO level register. Bits 6:0 contain valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2084|32|Receive FIFO level register. Bits 6:0 contain valid values.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2088|32|Software reset register. Bits 2:0 contain valid values.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_208C|32|Shadow request to send register. Bit 0 contains valid <br>value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2090|32|Shadow break control register. Bit 0 contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2094|32|Shadow DMA mode register. Bit 0 contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_2098|32|Shadow FIFO enable register. Bit 0 contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_209C|32|Shadow RCVR trigger register. Bits 1:0 contain valid <br>value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20A0|32|Shadow transmit empty trigger register. Bits 1:0 contain <br>valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20A4|32|Halt transmit register. Bit 0 contains valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20A8|32|DMA software acknowledge register. Bit 0 contains valid <br>value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20C0|32|Divisor latch fraction register. Bits 3:0 contain valid value.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20D4|32|Time-out counter reset value register. Bits 3:0 contain <br>valid value.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20F4|32|Component parameter register. Bits 31:0 contain valid val- <br>ues.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20F8|32|UART0 component version register.|
|R_PU_UART0 <br>(4 KB)<br>(Continued)|0x00_1200_20FC|32|UART0 component type register.|



**15.1.2.5** **Peripheral** **Subregion** **—** **GPIO** **Address** **Space** **(R_PU_GPIO)**


Table 15-12 defines the registers for the 4-KByte R_PU_GPIO address space shown in Table 15-6 above.


**Table** **15-12** **Description** **of** **GPIO** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3000|32|GPIO port A data register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3004|32|GPIO port A data register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3008|32|GPIO port A data direction register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3030|32|GPIO interrupt enable register. Interrupts or normal GPIO.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3034|32|GPIO interrupt mask register. One bit per GPIO pin.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3038|32|GPIO interrupt level register. Level or edge sensitive.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_303C|32|GPIO interrupt polarity register. Rising edge or falling <br>edge when set to edge-sensitive.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3040|32|GPIO interrupt status register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3044|32|GPIO raw interrupt status register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3048|32|GPIO debounce enable register. For glitch control.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_304C|32|GPIO port A clear interrupt register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3050|32|GPIO port A external interrupt register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3060|32|GPIO synchronization level register. Bit 0 contains valid <br>value.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3064|32|GPIO ID code register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_306C|32|GPIO component version register.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3070|32|GPIO configuration register 2.|
|R_PU_GPIO <br>(4 KB)|0x00_1200_3074|32|GPIO configuration register 1.|




**15.1.2.6** **Peripheral** **Subregion** **—** **Watchdog** **Timer** **Address** **Space** **(R_PU_WDT)**


Table 15-13 defines the registers for the 4-KByte R_PU_WDT address space shown in Table 15-6 above.


**Table** **15-13** **Description** **of** **WDT** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_WDT <br>(4 KB)|0x00_1200_4000|32|Watchdog timer control register.|
|R_PU_WDT <br>(4 KB)|0x00_1200_4004|32|Watchdog timer time-out range register.|
|R_PU_WDT <br>(4 KB)|0x00_1200_4008|32|Watchdog timer current counter value register.|
|R_PU_WDT <br>(4 KB)|0x00_1200_400C|32|Watchdog timer counter restart register. Lower 8 bits.|
|R_PU_WDT <br>(4 KB)|0x00_1200_4010|32|Watchdog timer interrupt status register. Bit 0 contains <br>valid value.|
|R_PU_WDT <br>(4 KB)|0x00_1200_4014|32|Watchdog timer interrupt clear register. Bit 0 contains valid <br>value.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40E4|32|Watchdog timer component parameters register 5.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40E8|32|Watchdog timer component parameters register 4.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40EC|32|Watchdog timer component parameters register 3.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40F0|32|Watchdog timer component parameters register 2.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40F4|32|Watchdog timer component parameters register 1.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40F8|32|Watchdog timer component version register.|
|R_PU_WDT <br>(4 KB)|0x00_1200_40FC|32|Watchdog timer component type register.|




**15.1.2.7** **Peripheral** **Subregion** **—** **Timer** **Address** **Space** **(R_PU_TIMER)**


Table 15-14 defines the registers for the 4-KByte R_PU_TIMER address space shown in Table 15-6 above.


**Table** **15-14** **Description** **of** **TIMER** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5000|32|Timer 1 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5004|32|Timer 1 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5008|32|Timer 1 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_500C|32|Timer 1 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5010|32|Timer 1 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5014|32|Timer 2 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5018|32|Timer 2 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_501C|32|Timer 2 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5020|32|Timer 2 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5024|32|Timer 2 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5028|32|Timer 3 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_502C|32|Timer 3 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5030|32|Timer 3 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5033|32|Timer 3 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5038|32|Timer 3 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_503C|32|Timer 4 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5040|32|Timer 4 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5044|32|Timer 4 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5048|32|Timer 4 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_504C|32|Timer 4 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5050|32|Timer 5 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5054|32|Timer 5 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5058|32|Timer 5 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_505C|32|Timer 5 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5060|32|Timer 5 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5064|32|Timer 6 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5068|32|Timer 6 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_506C|32|Timer 6 control register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5070|32|Timer 6 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5074|32|Timer 6 interrupt status register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5078|32|Timer 7 load count register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_507C|32|Timer 7 current value register.|
|R_PU_TIMER <br>(4 KB)|0x00_1200_5080|32|Timer 7 control register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_5084|32|Timer 7 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_5088|32|Timer 7 interrupt status register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_508C|32|Timer 8 load count register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_5090|32|Timer 8 current value register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_5094|32|Timer 8 control register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_5098|32|Timer 8 end-of-interrupt register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_509C|32|Timer 8 interrupt status register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50A0|32|Timers interrupt status register. Status of all timers. Bits <br>7:0 contain valid values for timers 1 - 8.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50A4|32|Timers end-of-interrupt register. Clears all timers. Bits 7:0 <br>contain valid values for timers 1 - 8.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50A8|32|Timers raw interrupt status register. Status of unmasked <br>interrupts. Bits 7:0 contain valid values.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50AC|32|Timers component register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50B0|32|Timer 1 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50B4|32|Timer 2 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50B8|32|Timer 3 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50B9|32|Timer 4 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50C0|32|Timer 5 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50C4|32|Timer 6 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50C8|32|Timer 7 load count 2 register.|
|R_PU_TIMER <br>(4 KB)<br>(Continued)|0x00_1200_50CC|32|Timer 8 load count 2 register.|




**15.1.2.8** **Peripheral** **Subregion** **—** **I3C** **Address** **Space** **(R_PU_I3C)**


Table 15-15 defines the registers for the 4-KByte R_PU_I3C address space shown in Table 15-6 above.


**Table** **15-15** **Description** **of** **I3C** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_I3C <br>(4 KB)|0x00_1200_6000|32|I3C device control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6004|32|I3C device address register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6008|32|I3C hardware capability register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_600C|32|I3C command queue port register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6010|32|I3C response queue port register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6014|32|I3C Tx data port / Rx data port register. Contents depends <br>on read or write operation.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6018|32|I3C in-band interrupt queue status / in-band interrupt <br>queue data register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_601C|32|I3C command queue threshold control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6020|32|I3C transmit FIFO data buffer threshold control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6024|32|I3C IBI queue control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6030|32|I3C IBI slave interrupt request rejection control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6034|32|I3C interface reset control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6038|32|I3C slave event control register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_603C|32|I3C interrupt status register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6040|32|I3C interrupt status enable register.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6044|32|I3C interrupt signal enable register. One signal each on <br>bits 9 and 5:0.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6048|32|I3C interrupt force enable register. Force interrupt on each <br>signal on bits 9 and 5:0.|
|R_PU_I3C <br>(4 KB)|0x00_1200_604C|32|I3C queue status level register. For command, response, <br>IBI, and status buffers,|
|R_PU_I3C <br>(4 KB)|0x00_1200_6050|32|I3C data buffer status level registers. For 8-bit transmit <br>and receive buffers.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6054|32|I3C present state register. Encodes transfer type and <br>transfer state.|
|R_PU_I3C <br>(4 KB)|0x00_1200_605C|32|I3C device address table pointer register. Starting address <br>and table depth.|
|R_PU_I3C <br>(4 KB)|0x00_1200_6060|32|I3C device characteristics table pointer register. Starting <br>address and table depth.|
|R_PU_I3C <br>(4 KB)|0x00_1200_606C|32|I3C vendor specific register pointer. Starting address of <br>vendor registers.|
|R_PU_I3C <br>(4 KB)|0x00_1200_60B0|32|I3C device control extended register. Device operation <br>mode in bits 1:0.|
|R_PU_I3C <br>(4 KB)|0x00_1200_60B4|32|I3C serial clock (SCK) open drain timing register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60B8|32|I3C serial clock (SCK) push-pull timing register. 16-bit <br>counter in bits 23:16 and 7:0.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60BC|32|I3C serial clock (SCK) fast mode timing register. 32-bit <br>counter.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60C0|32|I3C serial clock (SCK) fast mode plus timing register. 32- <br>bit counter.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60C8|32|I3C serial clock (SCK) extended low count timing register. <br>Four 8-bit counters for SDR1 - SDR4.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60CC|32|I3C serial clock (SCK) termination bit low count timing reg- <br>ister. Bit low count for I3C read transfers.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60D4|32|I3C serial clock (SCK) bus free timing register. Counter in <br>bits 15:0.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60E0|32|I3C version ID register.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60E4|32|I3C version type register.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_60E8|32|I3C extended capabilities register. Bits 11:0 contain valid <br>values.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6200|32|I3C device characteristics table, location 1 of device 1. <br>Contains lower 32 bits of provisional ID.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6204|32|I3C device characteristics table, location 2 of device 1. <br>Contains upper 16 bits of provisional ID.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6208|32|I3C device characteristics table, location 3 of device 1. <br>Contains 8-bit device characteristics and 8-bit bus charac- <br>teristics values.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_620C|32|I3C device characteristics table, location 4 of device 1. <br>Contains 8-bit device dynamic address.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6210|32|I3C device characteristics table, location 1 of device 2. <br>Contains lower 32 bits of provisional ID.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6214|32|I3C device characteristics table, location 2 of device 2. <br>Contains upper 16 bits of provisional ID.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6218|32|I3C device characteristics table, location 3 of device 2. <br>Contains 8-bit device characteristics and 8-bit bus charac- <br>teristics values.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_621C|32|I3C device characteristics table, location 4 of device 2. <br>Contains 8-bit device dynamic address.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6220|32|I3C device address table for device 1. Contains static and <br>dynamic device addresses.|
|R_PU_I3C <br>(4 KB)<br>(Continued)|0x00_1200_6224|32|I3C device address table for device 2. Contains static and <br>dynamic device addresses.|




**15.1.2.9** **Peripheral** **Subregion** **—** **UART1** **Address** **Space** **(R_PU_UART1)**


Table 15-16 defines the registers for the 4-KByte R_PU_UART1 address space shown in Table 15-6 above.


**Table** **15-16** **Description** **of** **UART1** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7000|32|UART1 receive buffer / divisor latch low / transmit holding <br>register. Functionality depends on configuration. Lower 8 <br>bits contains value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7004|32|UART1 interrupt enable / divisor latch high register. Func- <br>tionality depends on configuration. Lower 8 bits contains <br>value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7008|32|UART1 interrupt identification / FIFO control register. <br>Functionality depends on configuration. Lower 8 bits con- <br>tains value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_700C|32|Line control register. Lower 8 bits contains valid values.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7010|32|Modem control register. Lower 7 bits contains valid values.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7014|32|Line status register. Lower 9 bits contains valid values.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7018|32|Modem status register. Lower 8 bits contains valid values.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_701C|32|Scratchpad register. Lower 8 bits contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7030|32|Shadow receive buffer 0 / shadow transmit holding 0 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7034|32|Shadow receive buffer 1 / shadow transmit holding 1 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7038|32|Shadow receive buffer 2 / shadow transmit holding 2 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_703C|32|Shadow receive buffer 3 / shadow transmit holding 3 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7040|32|Shadow receive buffer 4 / shadow transmit holding 4 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7044|32|Shadow receive buffer 5 / shadow transmit holding 5 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7048|32|Shadow receive buffer 6 / shadow transmit holding 6 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_704C|32|Shadow receive buffer 7 / shadow transmit holding 7 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)|0x00_1200_7050|32|Shadow receive buffer 8 / shadow transmit holding 8 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7054|32|Shadow receive buffer 9 / shadow transmit holding 9 reg- <br>ister. Functionality depends on configuration. Lower 8 bits <br>contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7058|32|Shadow receive buffer 10 / shadow transmit holding 10 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_705C|32|Shadow receive buffer 11 / shadow transmit holding 11 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7060|32|Shadow receive buffer 12 / shadow transmit holding 12 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7064|32|Shadow receive buffer 13 / shadow transmit holding 13 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7068|32|Shadow receive buffer 14 / shadow transmit holding 14 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_706C|32|Shadow receive buffer 15 / shadow transmit holding 15 <br>register. Functionality depends on configuration. Lower 8 <br>bits contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7070|32|FIFO access register. Bit 0 contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7074|32|Transmit FIFO register. Bits 7:0 contain valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7078|32|Receive FIFO write register. Bits 9:0 contain valid values.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_707C|32|UART1 status register. Bits4:0 contain valid values.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7080|32|Transmit FIFO level register. Bits 6:0 contain valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7084|32|Receive FIFO level register. Bits 6:0 contain valid values.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7088|32|Software reset register. Bits 2:0 contain valid values.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_708C|32|Shadow request to send register. Bit 0 contains valid <br>value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7090|32|Shadow break control register. Bit 0 contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7094|32|Shadow DMA mode register. Bit 0 contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_7098|32|Shadow FIFO enable register. Bit 0 contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_709C|32|Shadow RCVR trigger register. Bits 1:0 contain valid <br>value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70A0|32|Shadow transmit empty trigger register. Bits 1:0 contain <br>valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70A4|32|Halt transmit register. Bit 0 contains valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70A8|32|DMA software acknowledge register. Bit 0 contains valid <br>value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70C0|32|Divisor latch fraction register. Bits 3:0 contain valid value.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70D4|32|Time-out counter reset value register. Bits 3:0 contain <br>valid value.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70F4|32|Component parameters register. Bits 31:0 contain valid <br>values.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70F8|32|UART1 component version register.|
|R_PU_UART1 <br>(4 KB)<br>(Continued)|0x00_1200_70FC|32|UART1 component type register.|




**15.1.2.10** **Peripheral** **Subregion** **—** **USB0** **Relocation** **Address** **Space** **(R_PU_USB0_RELOC)**


Table 15-17 defines the registers for the 4-KByte R_PU_USB0_RELOC address space shown in Table 15-6 above.


**Table** **15-17** **Description** **of** **USB0_RELOC** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8000|32|Relocation address 0. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 0 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8004|32|Relocation address 1. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 1 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8008|32|Relocation address 2. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 2 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_800C|32|Relocation address 3. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 3 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8010|32|Relocation address 4. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 4 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8014|32|Relocation address 5. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 5 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8018|32|Relocation address 6. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 6 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_801C|32|Relocation address 7. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 7 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8020|32|Relocation address 8. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 8 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8024|32|Relocation address 9. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 9 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8028|32|Relocation address 10. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 10 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_802C|32|Relocation address 11. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 11 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8030|32|Relocation address 12. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 12 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8034|32|Relocation address 13. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 13 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8038|32|Relocation address 14. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 14 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_803C|32|Relocation address 15. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 15 of USB 0.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8040|32|AXI error interrupt pending for USB 0. Bits 0 and 1 indicate <br>slave error or decode error.|
|R_PU_USB0_RELOC <br>(4 KB)|0x00_1200_8044|32|AXI interrupt clear for USB 0. Bit 0 clears all pending inter- <br>rupts.|




**15.1.2.11** **Peripheral** **Subregion** **—** **USB1** **Relocation** **Address** **Space** **(R_PU_USB1_RELOC)**


Table 15-18 defines the registers for the 4-KByte R_PU_USB1_RELOC address space shown in Table 15-6 above.


**Table** **15-18** **Description** **of** **USB1_RELOC** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9000|32|Relocation address 0. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 0 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9004|32|Relocation address 1. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 1 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9008|32|Relocation address 2. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 2 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_900C|32|Relocation address 3. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 3 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9010|32|Relocation address 4. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 4 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9014|32|Relocation address 5. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 5 of USB 0.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9018|32|Relocation address 6. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 6 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_901C|32|Relocation address 7. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 7 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9020|32|Relocation address 8. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 8 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9024|32|Relocation address 9. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 9 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9028|32|Relocation address 10. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 10 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_902C|32|Relocation address 11. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 11 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9030|32|Relocation address 12. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 12 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9034|32|Relocation address 13. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 13 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9038|32|Relocation address 14. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 14 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_903C|32|Relocation address 15. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 15 of USB 1.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9040|32|AXI error interrupt pending for USB 1. Bit 0 and 1 indicate <br>slave error or decode error.|
|R_PU_USB1_RELOC <br>(4 KB)|0x00_1200_9044|32|AXI interrupt clear for USB 1. Bit 0 clears all pending inter- <br>rupts.|




**15.1.2.12** **Peripheral** **Subregion** **—** **DMA** **Relocation** **Address** **Space** **(R_PU_DMA_RELOC)**


Table 15-19 defines the registers for the 4-KByte R_PU_DMA_RELOC address space shown in Table 15-6 above.


**Table** **15-19** **Description** **of** **DMA_RELOC** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A000|32|Relocation address 0. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 0 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A004|32|Relocation address 1. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 1 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A008|32|Relocation address 2. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 2 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A00C|32|Relocation address 3. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 3 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A010|32|Relocation address 4. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 4 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A014|32|Relocation address 5. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 5 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A018|32|Relocation address 6. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 6 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A01C|32|Relocation address 7. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 7 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A020|32|Relocation address 8. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 8 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A024|32|Relocation address 9. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 9 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A028|32|Relocation address 10. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 10 of the DMA control- <br>ler.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A02C|32|Relocation address 11. Bits 11:0 contain 12-bit output relo- <br>cation address for lookup table 11 of the DMA controller.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A030|32|Relocation address 12. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 12 of the DMA control- <br>ler.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A034|32|Relocation address 13. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 13 of the DMA control- <br>ler.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A038|32|Relocation address 14. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 14 of the DMA control- <br>ler.|
|R_PU_DMA_RELOC <br>(4 KB)|0x00_1200_A03C|32|Relocation address 15. Bits 11:0 contain 12-bit output <br>relocation address for lookup table 15 of the DMA control- <br>ler.|




**15.1.2.13** **Peripheral** **Subregion** **—** **Static** **Address** **Space** **(R_PU_STATIC)**


Table 15-20 defines the registers for the 256-KByte R_PU_STATIC address space shown in Table 15-6 above.


**Table** **15-20** **Description** **of** **STATIC** **Address** **Space**






|Region Name|Starting Address|Ending Address|Description|
|---|---|---|---|
|R_PU_STATIC <br>(256 KB)|0x00_1400_0000|0x00_1403_FFFF|This 256 KB space is used for SRAM storage. This <br>space is available for use only by the Maxion cores <br>and the Service Processor (SP).<br> <br>It is NOT available for use by any of the peripheral <br>devices or the PCIe bus.|




**15.1.2.14** **Peripheral** **Subregion** **—** **USB0** **Address** **Space** **(R_PU_USB0)**


Table 15-21 defines the registers for the 256-KByte R_PU_USB0 address space what contains the USB device port. This port
can operate only in slave modes. This is different than the USB1 port, which is called USB On-the-Go (OTG) which can operate in either device or slave mode.


**Table** **15-21** **Description** **of** **USB0** **Device** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0000|32|GOTGCTL. The OTG Control and Status register controls <br>the behavior and reflects the status of the OTG function of <br>the controller.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0004|32|GOTCINT. The application reads this register whenever <br>there is an OTG interrupt and clears the bits in this register <br>to clear the OTG interrupt.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0008|32|GAHBCFG. AHB configuration register. This register can <br>be used to configure the core after power-on or a change <br>in mode. This register mainly contains AHB system- <br>related configuration parameters.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_000C|32|GUSBCFG. USB configuration register. This register can <br>be used to configure the core after power-on or when <br>changing to Host mode or Device mode. It contains USB <br>and USB-PHY related configuration parameters.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0010|32|GRSTCTL. Reset control register. The application uses <br>this register to reset various hardware features inside the <br>controller.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0014|32|GTINSTS. Interrupt status register. This register interrupts <br>the application for system-level events in the current mode <br>(Device mode).|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0018|32|GTINMSK. Interrupt mask register. When a bit in the <br>above register is set, the interrupt associated with that bit <br>is not generated.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_001C|32|GRXSTSR. Receive status debug read register. Returns <br>the contents of the top of the receive FIFO.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0020|32|GRXSTSP. Receive status read/pop register. Returns the <br>contents of the top of the receive FIFO and additionally <br>pops the top data entry out of the RxFIFO.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0024|32|RGXFSIZ. Receive FIFO size register. Programs the <br>SRAM size allocated to the RxFIFO.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0028|32|GNPTXFSIZ. Non-periodic transfer FIFO size register. <br>Used to program the RAM size and the memory start <br>address for the non-periodic TxFIFO.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_002C|32|GNPTXSTS. Non-periodic transfer FIFO queue status <br>register. Stores the free space information for the non- <br>periodic TxFIFO and the non-periodic transmit request <br>queue.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0040|32|GSNPSID. ID register. Contains the release number of the <br>USB core.|
|R_PU_USB0 <br>(256 KB)|0x00_1800_0044|32|GHWCFG1. User hardware configuration 1 register. Con- <br>tains the logical endpoint direction(s).|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0048|32|GHWCFG2. User hardware configuration 2 register. Con- <br>tains USB configuration options.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_004C|32|GHWCFG3. User hardware configuration 3 register. Con- <br>tains widths or packet and transfer size counters.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0050|32|GHWCFG4. User hardware configuration 4 register. Con- <br>tains widths or packet and transfer size counters.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0800|32|DCFG. Device configuration register. This register config- <br>ures the USB core in Device mode|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0804|32|DCTL. Device control register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0808|32|DSTS. Device status register. Indicates the status of the <br>USB OTC core with respect to USB-related events.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0810|32|DIEPMSK, Device IN endpoint common interrupt mask <br>register. This register works with each of the Device IN <br>Endpoint Interrupt (DIEPINTn) registers for all endpoints <br>to generate an interrupt per IN endpoint.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0814|32|DOEPMSK. Device OUT endpoint common interrupt mask <br>register. This register works with each of the Device OUT <br>Endpoint Interrupt (DOEPINTn) registers for all endpoints <br>to generate an interrupt per OUT endpoint.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0818|32|DAINT. Device ALL endpoint interrupt register. When a <br>significant event occurs on an endpoint, a Device All End- <br>points Interrupt register interrupts the application using the <br>Device OUT Endpoints Interrupt bit or Device IN End- <br>points Interrupt bit of the Core Interrupt register <br>(GINTSTS.OEPInt or GINTSTS.IEPInt, respectively).|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_081C|32|DAINTMSK. Device ALL endpoint interrupt mask register. <br>The Device Endpoint Interrupt Mask register works with <br>the Device Endpoint Interrupt register to interrupt the <br>application when an event occurs on a device endpoint.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0820|32|DTKNQR1. Device IN token sequence learning queue <br>read register 1. Only valid in non-periodic shared FIFO <br>operation.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0824|32|DTKNQR2. Device IN token sequence learning queue <br>read register 2. Only valid in non-periodic shared FIFO <br>operation.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0828|32|DVBUSDIS. Device VBUS discharge time register. Speci- <br>fies the VBUS discharge time.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_082C|32|DVBUSPULSE. Device VBUS pulsing time register. Spec- <br>ifies the VBUS pulsing time.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0830|32|DTKNQR3. Device IN token sequence learning queue <br>read register 3.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0834|32|DTKNQR4. Device IN token sequence learning queue <br>read register 4.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0900|32|DIEPCTL0. Device control IN endpoint 0 control register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0908|32|DIEPINT0. Device IN endpoint 0 interrupt register. This <br>register indicates the status of an endpoint with respect to <br>USB- and AHB-related events.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0910|32|DIEPTSIZ0. Device IN endpoint 0 transfer size register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0914|32|DIEPDMA0. Device IN endpoint 0 DMA address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0918|32|DTXFSTS0. Device IN endpoint 0 transmit FIFO status <br>register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0920|32|DIEPCTL1. Device control IN endpoint 1 control register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0928|32|DIEPINT1. Device IN endpoint 1 interrupt register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0930|32|DIEPTSIZ1. Device IN endpoint 1 transfer size register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0934|32|DIEPDMA1. Device IN endpoint 1 DMA address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0938|32|DTXFSTS1. Device IN endpoint 1 transmit FIFO status <br>register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0940|32|DIEPCTL2. Device control IN endpoint 2 control register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0948|32|DIEPINT2. Device IN endpoint 2 interrupt register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0950|32|DIEPTSIZ2. Device IN endpoint 2 transfer size register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0954|32|DIEPDMA2. Device IN endpoint 2 DMA address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0958|32|DTXFSTS2. Device IN endpoint 2 transmit FIFO status <br>register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B00|32|DOEPCTL0. Device control OUT endpoint 0 control regis- <br>ter.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B08|32|DOEPINT0. Device control OUT endpoint 0 interrupt reg- <br>ister.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B10|32|DOEPTSIZ0. Device control OUT endpoint 0 transfer size <br>register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B14|32|DOEPDMA0. Device control OUT endpoint 0 DMA <br>address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B20|32|DOEPCTL1. Device control OUT endpoint 1 control regis- <br>ter.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B28|32|DOEPINT1. Device control OUT endpoint 1 interrupt reg- <br>ister.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B30|32|DOEPTSIZ1. Device control OUT endpoint 1 transfer size <br>register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B34|32|DOEPDMA1. Device control OUT endpoint 1 DMA <br>address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B40|32|DOEPCTL2. Device control OUT endpoint 2 control regis- <br>ter.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B48|32|DOEPINT2. Device control OUT endpoint 2 interrupt reg- <br>ister.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B50|32|DOEPTSIZ2. Device control OUT endpoint 2 transfer size <br>register.|














|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0B54|32|DOEPDMA2. Device control OUT endpoint 2 DMA <br>address register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_0E00|32|PCGTCCTL. Power and clock gating control register.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)||||
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_1000 - <br>0x00_1800_1FFF|4096|Data FIFO access register map 0 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_2000 - <br>0x00_1800_2FFF|4096|Data FIFO access register map 1 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_3000 - <br>0x00_1800_3FFF|4096|Data FIFO access register map 2 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_4000 - <br>0x00_1800_4FFF|4096|Data FIFO access register map 3 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_5000 - <br>0x00_1800_5FFF|4096|Data FIFO access register map 4 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_6000 - <br>0x00_1800_6FFF|4096|Data FIFO access register map 5 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_7000 - <br>0x00_1800_7FFF|4096|Data FIFO access register map 6 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_8000 - <br>0x00_1800_8FFF|4096|Data FIFO access register map 7 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_9000 - <br>0x00_1800_9FFF|4096|Data FIFO access register map 8 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_A000 - <br>0x00_1800_AFFF|4096|Data FIFO access register map 9 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_B000 - <br>0x00_1800_BFFF|4096|Data FIFO access register map 10 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_C000 - <br>0x00_1800_CFFF|4096|Data FIFO access register map 11 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_D000 - <br>0x00_1800_DFFF|4096|Data FIFO access register map 12 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_E000 - <br>0x00_1800_EFFF|4096|Data FIFO access register map 13 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1800_F000 - <br>0x00_1800_FFFF|4096|Data FIFO access register map 14 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1805_0000 - <br>0x00_1805_0FFF|4096|Data FIFO access register map 15 memory space.|
|R_PU_USB0 <br>(256 KB)<br>(Continued)|0x00_1806_0000 - <br>0x00_1807_FFFF|131072|Data FIFO direct access register map memory space.|




**15.1.2.15** **Peripheral** **Subregion** **—** **USB1** **Address** **Space** **(R_PU_USB1)**


Table 15-22 defines the registers for the 256-KByte R_PU_USB1 address space what contains the USB On-the-Go (OTG) port.
This port can operate in both master and slave modes. This is different than the USB0 port, which is called USB Device to indicate it can only operate in device or slave mode.


**Table** **15-22** **Description** **of** **USB1** **OTG** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0000|32|OTG control and status register.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0004|32|OTG interrupt register.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0008|32|AHB configuration register.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_000C|32|USB configuration register.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0010|32|Reset control register. Resets various hardware interfaces <br>inside the USB controller.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0014|32|Interrupt register. Interrupts system-level events in the cur- <br>rent mode.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0018|32|Interrupt mask register. When a bit in the above register is <br>set, the interrupt associated with that bit is not generated.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_001C|32|Receive status debug read register. Returns the contents <br>of the top of the Receive FIFO.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0020|32|Receive status read/pop register. Returns the contents of <br>the top of the receive FIFO and additionally pops the top <br>data entry out of the RxFIFO.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0024|32|Receive FIFO size register. Programs the SRAM size allo- <br>cated to the RxFIFO.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0028|32|Non-periodic transfer FIFO size register. Used to program <br>the RAM size and the memory start address for the non- <br>periodic TxFIFO.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_002C|32|Non-periodic transfer FIFO queue status register. Stores <br>the free space information for the non-periodic TxFIFO <br>and the non-periodic transmit request queue.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0040|32|ID register. Contains the release number of the USB core.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0044|32|User hardware configuration 1 register. Contains the logi- <br>cal endpoint direction(s).|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0048|32|User hardware configuration 2 register. Contains USB <br>configuration options.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_004C|32|User hardware configuration 3 register. Contains widths or <br>packet and transfer size counters.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0050|32|User hardware configuration 4 register. Contains widths or <br>packet and transfer size counters.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_0068|32|Interrupt mask register 2. When a bit in the register below <br>is set, the interrupt associated with that bit is not gener- <br>ated.|
|R_PU_USB1 <br>(256 KB)|0x00_1804_006C|32|Interrupt status register 2. Interrupts system-level events <br>in the current mode.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0100|32|Host periodic transmit FIFO size register. This register <br>holds the size and the memory start address of the peri- <br>odic TxFIFO.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0400|32|Host configuration register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0404|32|Host frame interval register. Stores the host frame interval.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0408|32|Host frame number/frame time remaining register. This <br>register indicates the current frame number.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0414|32|Host all channels interrupt register. One interrupt bit per <br>channel, up to a maximum of 16 bits.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0418|32|Host all channels interrupt mask register. Works with the <br>host all channel interrupt register at offset 0x0414 above <br>to interrupt the application when an event occurs on a <br>channel.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0440|32|Host port control and status register. This register is avail- <br>able only in host mode.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0500|32|Host channel 0 characteristics register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0504|32|Host channel 0 split control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0508|32|Host channel 0 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_050C|32|Host channel 0 interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0510|32|Host channel 0 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0514|32|Host channel 0 address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0520|32|Host channel 1 characteristics register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0524|32|Host channel 1 split control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0528|32|Host channel 1 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_052C|32|Host channel 1 interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0530|32|Host channel 1 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0534|32|Host channel 1 address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0540|32|Host channel 2 characteristics register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0544|32|Host channel 2 split control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0548|32|Host channel 2 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_054C|32|Host channel 2 interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0550|32|Host channel 2 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0554|32|Host channel 2 address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0560|32|Host channel 3 characteristics register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0564|32|Host channel 3 split control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0568|32|Host channel 3 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_056C|32|Host channel 3 interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0570|32|Host channel 3 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0574|32|Host channel 3 address register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0800|32|Device configuration register. This register configures the <br>USB core in Device mode|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0804|32|Device control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0808|32|Device status register. Indicates the status of the USB <br>OTC core with respect to USB-related events.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0810|32|Device IN endpoint common interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0814|32|Device OUT endpoint common interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0818|32|Device ALL endpoint interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_081C|32|Device ALL endpoint interrupt mask register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0820|32|Device IN token sequence learning queue read register 1. <br>Only valid in non-periodic shared FIFO operation.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0824|32|Device IN token sequence learning queue read register 2. <br>Only valid in non-periodic shared FIFO operation.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0828|32|Device VBUS discharge time register. Specifies the VBUS <br>discharge time.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_082C|32|Device VBUS pulsing time register. Specifies the VBUS <br>pulsing time.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0830|32|Device IN token sequence learning queue read register 3.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0834|32|Device IN token sequence learning queue read register 4.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0900|32|Device control IN endpoint 0 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0908|32|Device IN endpoint 0 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0910|32|Device IN endpoint 0 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0914|32|Device IN endpoint 0 DMA address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0918|32|Device IN endpoint 0 transmit FIFO status register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0920|32|Device control IN endpoint 1 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0928|32|Device IN endpoint 1 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0930|32|Device IN endpoint 1 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0934|32|Device IN endpoint 1 DMA address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0938|32|Device IN endpoint 1 transmit FIFO status register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0940|32|Device control IN endpoint 2 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0948|32|Device IN endpoint 2 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0950|32|Device IN endpoint 2 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0954|32|Device IN endpoint 2 DMA address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0958|32|Device IN endpoint 2 transmit FIFO status register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B00|32|Device control OUT endpoint 0 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B08|32|Device control OUT endpoint 0 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B10|32|Device control OUT endpoint 0 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B14|32|Device control OUT endpoint 0 DMA address register.|














|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B20|32|Device control OUT endpoint 1 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B28|32|Device control OUT endpoint 1 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B30|32|Device control OUT endpoint 1 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B34|32|Device control OUT endpoint 1 DMA address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B40|32|Device control OUT endpoint 2 control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B48|32|Device control OUT endpoint 2 interrupt register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B50|32|Device control OUT endpoint 2 transfer size register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0B54|32|Device control OUT endpoint 2 DMA address register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_0E00|32|Power and clock gating control register.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)||||
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_1000 - <br>0x00_1804_1FFF|4096|Data FIFO access register map 0 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_2000 - <br>0x00_1804_2FFF|4096|Data FIFO access register map 1 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_3000 - <br>0x00_1804_3FFF|4096|Data FIFO access register map 2 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_4000 - <br>0x00_1804_4FFF|4096|Data FIFO access register map 3 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_5000 - <br>0x00_1804_5FFF|4096|Data FIFO access register map 4 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_6000 - <br>0x00_1804_6FFF|4096|Data FIFO access register map 5 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_7000 - <br>0x00_1804_7FFF|4096|Data FIFO access register map 6 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_8000 - <br>0x00_1804_8FFF|4096|Data FIFO access register map 7 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_9000 - <br>0x00_1804_9FFF|4096|Data FIFO access register map 8 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_A000 - <br>0x00_1804_AFFF|4096|Data FIFO access register map 9 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_B000 - <br>0x00_1804_BFFF|4096|Data FIFO access register map 10 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_C000 - <br>0x00_1804_CFFF|4096|Data FIFO access register map 11 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_D000 - <br>0x00_1804_DFFF|4096|Data FIFO access register map 12 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_E000 - <br>0x00_1804_EFFF|4096|Data FIFO access register map 13 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1804_F000 - <br>0x00_1804_FFFF|4096|Data FIFO access register map 14 memory space.|












|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1805_0000 - <br>0x00_1805_0FFF|4096|Data FIFO access register map 15 memory space.|
|R_PU_USB1 <br>(256 KB)<br>(Continued)|0x00_1806_0000 - <br>0x00_1807_FFFF|131072|Data FIFO direct access register map memory space.|




**15.1.2.16** **Peripheral** **Subregion** **—** **EMMC** **Configuration** **Address** **Space** **(R_PU_EMMC_CFG)**


Table 15-23 defines the registers for the 8-KByte R_PU_EMMC_CFG address space shown in Table 15-6 above.


**Table** **15-23** **Description** **of** **eMMC** **Address** **Space**






|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0000|32|SDMA system address register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0004|16|16-bit SDMA block size register. Configures SDMA buffer <br>boundary and number of bytes in a data block.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0006|16|16-bit SDMA block count register. Configures the number <br>of data blocks in the transaction.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0008|32|Command argument register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_000C|16|eMMC transfer mode register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_000E|16|eMMC command register. Provides information about the <br>command.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0010|32|eMMC response 0/1 register. Stores bits 39:8 of the 128- <br>bit response field.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0014|32|eMMC response 2/3 register. Stores bits 71:40 of the 128- <br>bit response field.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0018|32|eMMC response 4/5 register. Stores bits 103:72 of the <br>128-bit response field.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_001C|32|eMMC response 6/7 register. Stores bits 135:104 of the <br>128-bit response field.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0020|32|eMMC buffer data port register. Used to access the packet <br>buffer.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0024|32|eMMC present state register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0028|32|eMMC host control 1 register. Controls operation of host <br>controller 1.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0029|8|eMMC bus power control register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_002A|8|eMMC block gap control register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_002B|8|eMMC wakeup control register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_002C|16|eMMC clock control register. Control frequency of SDCLK.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_002E|8|eMMC data time-out counter value register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_002F|8|eMMC software reset register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0030|16|eMMC normal interrupt status register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0032|16|eMMC error interrupt status register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0034|16|eMMC normal interrupt status enable register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0036|16|eMMC error interrupt status enable register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_0038|16|eMMC normal interrupt signal enable register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_003A|16|eMMC error interrupt signal enable register.|
|R_PU_EMMC_CFG <br>(8 KB)|0x00_1808_003C|16|eMMC auto command status register. Indicates CMD12 or <br>CMD23 interrupt status.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_003E|16|eMMC host control 2 register. Controls operation of host <br>controller 2.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0040|32|eMMC host controller capabilities 1 register. Stores bits <br>31:0 of the host capability and provides the host driver <br>with information specific to the implementation.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0044|32|eMMC host controller capabilities 2 register. Stores bits <br>63:32 of the host capability and provides the host driver <br>with information specific to the implementation.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0048|32|eMMC host controller current capabilities 1 register. <br>Stores bits 31:0 of the maximum current capability for <br>VDD1.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_004C|32|eMMC host controller current capabilities 2 register. <br>Stores bits 63:32 of the maximum current capability for <br>VDD2.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0050|16|eMMC force event for auto command error status register. <br>Provides address at which the Auto CMD error status can <br>be written.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0052|16|eMMC force event for error interrupt status register. Pro- <br>vides address at which the interrupt status can be written.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0054|32|eMMC ADMA error status register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0058|32|eMMC system address register low. Contains lower 32 <br>bits of system address for the DMA transfer.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_005C|32|eMMC system address register high. Contains upper 32 <br>bits of system address for the DMA transfer.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0060|32|eMMC initialization register. Contains the preset value for <br>Initialization in eMMC mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0062|16|eMMC default speed register. Contains the preset value <br>for the default speed in eMMC mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0064|16|eMMC high speed register. Contains the preset value for <br>the high speed mode in eMMC mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0066|16|eMMC legacy speed mode register. Contains the preset <br>value for the legacy speed mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0068|16|eMMC high speed SDR mode register. Contains the pre- <br>set value for the high speed SDR mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_006A|16|eMMC SDR50 register. Contains the preset value for the <br>SDR50 mode. Not used by the eMMC.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_006C|16|eMMC HS200 speed mode register. Contains the preset <br>value for the HS200 mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_006E|16|eMMC DDR50 mode register. Contains the preset value <br>for the high speed DDR mode.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0074|16|eMMC HS400 speed mode register. Contains the preset <br>value for the HS400 speed mode.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_00E6|16|eMMC embedded control register. Contains the address <br>offset of the embedded control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_00E8|16|eMMC vendor specific area 1 register. Contains a pointer <br>to vendor specific area 1.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_00EA|16|eMMC vendor specific area 2 register. Contains a pointer <br>to vendor specific area 2.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_00FC|16|eMMC slot interrupt status register. Lower 8 bits contain <br>interrupt signal for each slot.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_00FE|16|eMMC host controller version register. Lower 8 bits con- <br>tain the host controller version number.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0300|32|eMMC PHY configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0304|16|eMMC PHY Command/Response Pad setting configura- <br>tion register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0306|16|eMMC PHY Data Pad setting configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0308|16|eMMC PHY Clock Pad setting configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_030A|16|eMMC PHY Strobe Pad setting configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_030C|16|eMMC PHY Reset Pad setting configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_030E|16|eMMC PHY Pad test setting configuration register. For <br>test path and direction control.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0310|16|eMMC PHY Pad test data out value register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0312|16|eMMC PHY Pad test data in value register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0318|16|eMMC PHY PRBS configuration register. Used as a seed <br>for the random bit sequence engine.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_031A|16|eMMC PHY loopback enable register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_031C|8|eMMC PHY common delay line configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_031D|8|eMMC PHY clock delay line configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_031E|8|eMMC PHY clock delay line delay code value register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0320|8|eMMC PHY cclk_rx delay line configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0321|8|eMMC PHY drift_cclk_rx delay line configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0324|8|eMMC PHY DLL control settings register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0325|8|eMMC PHY DLL configuration register 1.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0326|8|eMMC PHY DLL configuration register 2.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0328|8|eMMC PHY DLL master and slave configuration register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0329|8|eMMC PHY DLL offset register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_032A|8|eMMC PHY DLL master test code setting register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_032C|16|eMMC PHY DLL low bandwidth timer configuration regis- <br>ter.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_032E|8|eMMC PHY DLL status register.|










|Region Name|Starting Address|Width|Description|
|---|---|---|---|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0330|8|eMMC PHY master lock code debug register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0332|8|eMMC PHY DLL master slave code debug register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0500|32|eMMC MSHC version ID register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0504|32|eMMC MSHC version type register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0508|8|eMMC MSHC control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0510|32|eMMC master bus interface control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_052C|16|eMMC control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_052E|16|eMMC boot operation control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0530|32|eMMC general purpose input register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0534|32|eMMC general purpose output register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0540|32|eMMC tuning and auto-tuning control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0544|32|eMMC tuning and auto-tuning status register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_0F6C|32|eMMC embedded control register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1004|32|eMMC command queue capabilities register.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1008|32|eMMC command queue configuration register. Enable is <br>bit 1. All others reserved.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1070|32|eMMC non-queue parameters register. Index and enable <br>for non-queue data transfers.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1074|32|eMMC non-queue data unit number register. Used for <br>non-command queue transactions.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1078|32|eMMC non-queue interrupt status register. Indicates pend- <br>ing interrupts that require service.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_107C|32|eMMC non-queue interrupt enable register. Bits 0 and 1 <br>are general interrupt enable and invalid error enable.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1100|32|eMMC crypto capability register. Provides capabilities of <br>host controller’s cryptographic software.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1104|32|eMMC crypto capability array 0 register. Provides capabili- <br>ties of host controller’s cryptographic hardware.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1108|32|eMMC crypto capability array 1 register. Provides capabili- <br>ties of host controller’s cryptographic hardware.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_110C|32|eMMC crypto capability array 2 register. Provides capabili- <br>ties of host controller’s cryptographic hardware.|
|R_PU_EMMC_CFG <br>(8 KB)<br>(Continued)|0x00_1808_1110|32|eMMC crypto capability array 3 register. Provides capabili- <br>ties of host controller’s cryptographic hardware.|




Table 15-24 shows the addressing of the eMMC crypto configuration registers. There are a total of 16 different configurations,
with each configuration requiring 32 registers. Therefore, each entry in the table below corresponds to 32 registers required to
store the configuration parameters for each of the 16 cryptographic functions.


**Table** **15-24** **Addressing** **of** **eMMC** **Crypto** **Configuration** **Registers**


|Starting Address|Ending Address|Width|Description|
|---|---|---|---|
|0x00_1808_1800|0x00_1808_187F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 0.|
|0x00_1808_1880|0x00_1808_18FF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 1.|
|0x00_1808_1900|0x00_1808_197F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 2.|
|0x00_1808_1980|0x00_1808_19FF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 3.|
|0x00_1808_1A00|0x00_1808_1A7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 4.|
|0x00_1808_1A80|0x00_1808_1AFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 5.|
|0x00_1808_1B00|0x00_1808_1B7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 6.|
|0x00_1808_1B80|0x00_1808_1BFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 7.|
|0x00_1808_1C00|0x00_1808_1C7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 8.|
|0x00_1808_1C80|0x00_1808_1CFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 9.|
|0x00_1808_1D00|0x00_1808_1D7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 10.|
|0x00_1808_1D80|0x00_1808_1DFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 11.|
|0x00_1808_1E00|0x00_1808_1E7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 12.|
|0x00_1808_1E80|0x00_1808_1EFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 13.|
|0x00_1808_1F00|0x00_1808_1F7F|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 14.|
|0x00_1808_1F80|0x00_1808_1FFF|32 x 32|eMMC crypto 0 - 31 registers for crypto configuration 15.|




**15.1.2.17** **Peripheral** **Subregion** **—** **DMA** **Configuration** **Address** **Space** **(R_PU_DMA_CFG)**


Table 15-25 defines the registers for the 4-KByte R_PU_DMA_CFG address space shown in Table 15-6 above.


**Table** **15-25** **Description** **of** **DMA** **Address** **Space**






|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2000|64|Channel 0 source address register. The starting source address is <br>programmed by software before the DMA channel is enabled,|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2008|64|Channel 0 destination address register. The starting destination <br>address is programmed by software before the DMA channel is <br>enabled,|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2010|64|Channel 0 linked list pointer register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2018|64|Channel 0 control register. Contains information that controls the <br>DMA transfer. Must be programmed prior to enabling channel 0.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2020|64|Channel 0 source status register. After each block transfer com- <br>pletes, hardware can retrieve the source status information from the <br>address pointed to by the channel 0 Source Status Address register <br>below.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2028|64|Channel 0 destination status register. After each block transfer com- <br>pletes, hardware can retrieve the destination status information from <br>the address pointed to by the channel 0 Destination Status Address <br>register below.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2030|64|Channel 0 source status address register. After each block transfer <br>completes, hardware can retrieve the source status information from <br>the address pointed to by the this register and place it into the chan- <br>nel 0 Source Status register above.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2038|64|Channel 0 destination status register. After each block transfer com- <br>pletes, hardware can retrieve the destination status information from <br>the address pointed to by this register and place it into the channel 0 <br>Destination Status register above.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2040|64|Channel 0 configuration register. Contains fields used to configure <br>the channel 0 DMA transfer.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2048|64|Channel 0 source gather register. Specifies the number of contigu- <br>ous source transfers and whether the address increments or decre- <br>ments.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2050|64|Channel 0 destination scatter register. Specifies the number of con- <br>tiguous destination transfers and whether the address increments or <br>decrements.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2058|64|Channel 1 source address register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2060|64|Channel 1 destination address register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2068|64|Channel 1 linked list pointer register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2070|64|Channel 1 control register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2078|64|Channel 1 source status register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2080|64|Channel 1 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)|0x00_1808_2088|64|Channel 1 source status address register.|










|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2090|64|Channel 1 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2098|64|Channel 1 configuration register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20A0|64|Channel 1 source gather register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20A8|64|Channel 1 destination scatter register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20B0|64|Channel 2 source address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20B8|64|Channel 2 destination address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20C0|64|Channel 2 linked list pointer register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20C8|64|Channel 2 control register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20D0|64|Channel 2 source status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20D8|64|Channel 2 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20E0|64|Channel 2 source status address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20E8|64|Channel 2 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20F0|64|Channel 2 configuration register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_20F8|64|Channel 2 source gather register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2100|64|Channel 2 destination scatter register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2108|64|Channel 3 source address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2110|64|Channel 3 destination address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2118|64|Channel 3 linked list pointer register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2120|64|Channel 3 control register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2128|64|Channel 3 source status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2130|64|Channel 3 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2138|64|Channel 3 source status address register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2140|64|Channel 3 destination status register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2148|64|Channel 3 configuration register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2150|64|Channel 3 source gather register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2158|64|Channel 3 destination scatter register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22C0|64|Raw status for interrupt transfer register. Interrupt events are stored <br>in this register before masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22C8|64|Raw status for IntBlock Interrupt register. Interrupt events are stored <br>in this register before masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22D0|64|Raw status for IntSrcTran interrupt source register. Interrupt events <br>are stored in this register before masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22D8|64|Raw status for IntDestTran interrupt destination register. Interrupt <br>events are stored in this register before masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22E0|64|Raw status for IntErr Interrupt. Interrupt events are stored in this reg- <br>ister before masking.|










|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22E8|64|Status for IntTfr interrupt register. Channel DMA transfer complete <br>interrupt event from all channels is stored in this register after mask- <br>ing.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22F0|64|Status for IntBlock Interrupt register. Channel block complete inter- <br>rupt event from all channels is stored in this register after masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_22F8|64|Status for IntSrcTran Interrupt. Channel source transaction complete <br>interrupt event from all channels is stored in this register after mask- <br>ing.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2300|64|Status for IntDestTran Interrupt. Channel destination transaction <br>complete interrupt event from all channels is stored in this register <br>after masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2308|64|Status for IntErr Interrupt. Channel error interrupt event from all <br>channels is stored in this register after masking.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2310|64|Mask for IntTfr Interrupt. The contents of the Raw Status register <br>‘RawTfr’ above is masked with the contents of this mask register <br>(MaskTfr).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2318|64|Mask for IntBlock Interrupt. The contents of the Raw Block register <br>‘RawBlock’ above is masked with the contents of this mask register <br>(MaskBlock).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2320|64|Mask for interrupt source transaction Interrupt. The contents of the <br>Raw Status register ‘RawSrcTran’ above is masked with the con- <br>tents of this Mask register (MaskSrcTran).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2328|64|Mask for interrupt destination transaction Interrupt. The contents of <br>the Raw Status register ‘RawDestTran’ above is masked with the <br>contents of this Mask register (MaskDestTran).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2330|64|Mask for error interrupt IntErr register. The contents of the Raw Sta- <br>tus register ‘RawErr’ above are masked with the contents of this reg- <br>ister (MaskErr).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2338|64|Clear for interrupt transfer (IntTfr) register. Each bit in the Raw <br>Transfer (RawTfr) and Status Transfer (StatusTfr) registers above <br>are cleared on the same cycle by writing a 1 to the corresponding <br>location in this register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2340|64|Clear for interrupt block (IntBlock) register Each bit in the Raw Block <br>(RawBlock) and Status Block (StatusBlock) registers above will be <br>cleared on the same cycle by setting the corresponding bit in this <br>register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2348|64|Clear for interrupt source transaction (IntSrcTran) register. Each bit <br>in the Raw Source Transaction (RawSrcTran) and Status Source <br>Transaction (StatusSrcTran) is cleared on the same cycle by setting <br>the corresponding bit in this register.|










|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2350|64|Clear for interrupt destination transaction (IntDestTran) register. <br>Each bit in the Raw DestinationTransaction (RawDestTran) and Sta- <br>tus Destination Transaction (StatusDestTran) is cleared on the same <br>cycle by setting the corresponding bit in this register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2358|64|Clear for interrupt error (IntErr) register. Each bit in the Raw Error <br>(RawErr) and Status Error (StatusErr) is cleared on the same cycle <br>by setting the corresponding bit in this register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2360|64|Status for each Interrupt type. The contents of each of the five Sta- <br>tus registers (StatusTfr, StatusBlock, StatusSrcTran, StatusDstTran, <br>StatusErr) are logically ORed to produce a single bit for each inter- <br>rupt type in this register (StatusInt).|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2368|64|Source software transaction request register. One bit per channel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2370|64|Destination software transaction request register. One bit per chan- <br>nel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2370|64|Source single transaction request register. One bit per channel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2378|64|Destination single transaction request register. One bit per channel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2380|64|Source last transaction request register. One bit per channel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2388|64|Destination last transaction request register. One bit per channel.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_2398|64|DMAC configuration register. Must be programmed before any <br>channel is enabled.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23A0|64|DMAC channel enable register. Software reads this register to <br>determine which channels are currently inactive, then enable the <br>channel by setting the corresponding bit.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23A8|64|DMAC ID register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23B0|64|DMAC test register.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23C8|64|DMAC component parameters register 6. Contains encoded infor- <br>mation about the component parameter settings for DMA channel 7.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23D0|64|DMAC component parameters register 5. Contains encoded infor- <br>mation about the component parameter settings for DMA channels <br>5 and 6.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23D8|64|DMAC component parameters register 4. Contains encoded infor- <br>mation about the component parameter settings for DMA channels <br>3 and 4.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23E0|64|DMAC component parameters register 3. Contains encoded infor- <br>mation about the component parameter settings for DMA channels <br>1 and 2.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23E8|64|DMAC component parameters register 2. Contains encoded infor- <br>mation about the component parameter settings.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23F0|64|DMAC component parameters register 1. Contains encoded infor- <br>mation about the component parameter settings.|
|R_PU_DMA_CFG <br>(4 KB)<br>(Continued)|0x00_1808_23F8|64|DMAC component ID register. Contains encoded information about <br>the component version in the upper 32 bits, and component type in <br>the lower 32 bits.|



**15.1.3** **Mailbox** **and** **Trigger** **Subregion** **Mapping**


The Mailbox subregion memory map contains both mailboxes spaces and trigger spaces. There are a total of six mailboxes that
are used to communicate between the different agents, such as the Master Minion, Maxions, PCIe, and Service Processor (SP).
There are also two dedicated SRAM spaces for use by the various agents.


There are a total of six mailboxes and a total of three triggers.


**15.1.3.1** **Mailbox** **Subregion**


Table 15-26 shows the various regions used to access the mailboxes. Each mailbox is used to communicate between different
elements of the hardware, such as Minion, Maxion, Service Processor, and PCIe. Note that the Mailbox regions (MBOX) can
only be accessed by the specific agents as indicated in the region name.


**Table** **15-26** **Mailbox** **Subregion** **Address** **Space**













|Region Name|Region Type|Starting Address|Ending Address|Overall Region<br>Size|
|---|---|---|---|---|
|R_PU_SRAM_MM_MX|SRAM|0x00_2000_4000|0x00_2000_4FFF|4K|
|R_PU_MBOX_MM_MX|Mailbox|0x00_2000_5000|0x00_2000_5FFF|4K|
|R_PU_MBOX_MM_SP|Mailbox|0x00_2000_6000|0x00_2000_6FFF|4K|
|R_PU_MBOX_PC_MM|Mailbox|0x00_2000_7000|0x00_2000_7FFF|4K|
|R_PU_SRAM|SRAM|0x00_2000_8000|0x00_2003_FFFF|224K|
|R_PU_MBOX_MX_SP|Mailbox|0x00_3000_0000|0x00_3000_0FFF|4K|
|R_PU_MBOX_PC_MX|Mailbox|0x00_3000_1000|0x00_3000_1FFF|4K|
|R_PU_MBOX_SPARE|Mailbox|0x00_3000_2000|0x00_3000_2FFF|4K|
|R_PU_MBOX_PC_SP|Mailbox|0x00_3000_3000|0x00_3000_3FFF|4K|


_**Mailbox**_ _**Subregion**_ _**—**_ _**Master**_ _**Minion**_ _**and**_ _**Maxion**_ _**SRAM**_ _**(R_PU_SRAM_MM_MX)**_


This 4 KB SRAM space is used to provide temporary storage for us by the Master Minion and Maxion cores. Note that this
space is accessible by the Service Processor (SP), the Master Minion, and the Maxion cores. It is not accessible by any other
agent.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Master**_ _**Minion**_ _**to**_ _**Maxion**_ _**Mailbox**_ _**(R_PU_MBOX_MM_MX)**_


This 4 KB SRAM space is used to pass messages between the Master Minion core and the Maxion cores. Note that this space is
accessible by the Service Processor (SP), the Master Minion, and the Maxion cores. It is not accessible by any other agent.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Master**_ _**Minion**_ _**to**_ _**Service**_ _**Processor**_ _**Mailbox**_ _**(R_PU_MBOX_MM_SP)**_


This 4 KB SRAM space is used to pass messages between the Master Minion and the Service Processor (SP). Note that this
space is only accessible by the Service Processor (SP) and the Master Minion. It is not accessible by any other agent.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Master**_ _**Minion**_ _**to**_ _**PCIe**_ _**Mailbox**_ _**(R_PU_MBOX_PC_MM)**_


This 4 KB SRAM space is used to pass messages between the PCIe interface and the Master Minion (MM). Note that this space
is accessible by the Service Processor (SP), the Master Minion core, and the PCIe interface. It is not accessible by any other
agent.




_**Mailbox**_ _**Subregion**_ _**—**_ _**SRAM**_ _**(R_PU_SRAM)**_


This 224 KB SRAM space is used the temporary storage of information and is accessible by any of the following agents: Service
Processor (SP), Maxion cores, Master Minion core, and any of the peripherals (USB, UART, SPI, etc.). It is NOT accessible by
the PCIe interface.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Maxion**_ _**to**_ _**Service**_ _**Processor**_ _**Mailbox**_ _**(R_PU_MBOX_MX_SP)**_


This 4 KB space is used to pass messages between the Maxion cores and the Service Processor (SP). Note that this space is only
accessible by the Service Processor (SP) and the Maxion cores. It is not accessible by any other agent.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Maxion**_ _**to**_ _**PCIe**_ _**Mailbox**_ _**(R_PU_MBOX_PC_MX)**_


This 4 KB space is used to pass messages between the PCIe interface and the Maxion cores. Note that this space is accessible
only by the Service Processor (SP), Maxion cores, and the PCIe interface. It is not accessible by any other agent.


_**Mailbox**_ _**Subregion**_ _**—**_ _**Spare**_ _**Mailbox**_ _**(R_PU_SPARE)**_


This 4 KB space is a spare mailbox. This space is only accessible only by the Service Processor (SP).


_**Mailbox**_ _**Subregion**_ _**—**_ _**Service**_ _**Processor**_ _**to**_ _**PCIe**_ _**Mailbox**_ _**(R_PU_MBOX_PC_SP)**_


This 4 KB space is used to pass messages between the PCIe interface and the Service Processor (SP). Note that this space is
accessible only by the Service Processor (SP) and the PCIe interface. It is not accessible by any other agent.




**15.1.3.2** **Trigger** **Subregion**


The ET-SoC-1 provides a trigger subregion implemented as ESR registers that allow an agent to interrupt the SP by writing to
the dedicated space.


Table 15-27 shows the various regions used as triggers to initiate interrupts to the SP. Each trigger is used to communicate
between different elements of the hardware, such as Minion, Maxion, Service Processor, and PCIe. Note that the trigger subregions (TRG) can only be accessed by the dedicated agent(s) as shown.


**Table** **15-27** **Trigger** **Subregion** **Address** **Space**











|Region Name|Register Type|Starting Address|Ending Address|Overall Region<br>Size|
|---|---|---|---|---|
|R_PU_TRG_MMIN|Trigger|0x00_2000_0000|0x00_2000_1FFF|8K|
|R_PU_TRG_MMIN_SP|Trigger|0x00_2000_2000|0x00_2000_3FFF|8K|
|R_PU_TRG_MAX|Trigger|0x00_3000_4000|0x00_3000_5FFF|8K|
|R_PU_TRG_MAX_SP|Trigger|0x00_3000_6000|0x00_3000_7FFF|8K|
|R_PU_TRG_PCIE|Trigger|0x00_3000_8000|0x00_3000_9FFF|8K|
|R_PU_TRG_PCIE_SP|Trigger|0x00_3000_A000|0x00_3000_BFFF|8K|


_**Trigger**_ _**Register**_ _**Read/Write**_ _**Attributes**_


The address spaces above are divided into the following three agents; Master Minion, Maxion, and PCIe. Each agent contains a
‘trigger’ register programmed by the agent at an offset of 0x0, and a ‘clear’ register programmed by the Service Processor (SP) at
an offset of 0x2000. Each of the three ‘trigger’ regions contains a subset of registers described in the following subsections.
These read-write status of these registers is described in Table 15-28.


**Table** **15-28** **Trigger** **Register** **Read/Write** **Attributes**













|Register|Offset|Read/Write Attributes|Col4|Col5|
|---|---|---|---|---|
|<br> <br> <br> <br>**Register**|<br> <br> <br> <br>**Offset**|**Master** **Minion**|**Maxion**|**PCIe**|
|<br> <br> <br> <br>**Register**|<br> <br> <br> <br>**Offset**|**R_PU_TRG_MMIN** <br>**(0x00_2000_0000)**|**R_PU_TRG_MAX** <br>**(0x00_3000_4000)**|**R_PU_TRG_PCIE** <br>**(0x00_3000_8000)**|
|IPI_TRIGGER|0x0|RW1S|RW1S|RW1S|
|MMM_INT_INC|0x4|N/A|N/A|WO|
|PCI_INT_DEC|0x8|WO|WO|N/A|
|PCI_MMM_CNT|0xC|RO|RO|RO|
|IPI_CLEAR|0x2000|RW1C|RW1C|R1WC|


_**Trigger**_ _**Subregion**_ _**—**_ _**Master**_ _**Minion**_ _**Trigger**_ _**Interrupt**_ _**to**_ _**Service**_ _**Processor**_ _**(R_PU_TRG_MMIN)**_


This 8 KB memory space is used to trigger an interrupt by the Master Minion (MM). A write to one or more of the 32 bits at
address 0x00_2000_0000 triggers an interrupt to the Service Processor (SP). Once the bit is set, the SP services the interrupt,
then clears the interrupt by setting the same bit(s) in the R_PU_TRG_MMIN_SP space at 0x00_2000_2000 as described in the
following subsection. Note that this space is only accessible by the Service Processor (SP) and the MM.




Table 15-29 defines the registers for the 8-KByte R_PU_TRG_MMIN address space shown in Table 15-27 above.


**Table** **15-29** **Description** **of** **Master** **Minion** **Trigger** **Address** **Space**

|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_MMIN|0x00_2000_0000|32|Master Minion to Service Processor Interrupt Trigger (IPI_TRIGGER). <br>Allows Master Minion to trigger an interrupt to the Service Processor. <br>Setting any bit in this register will trigger an interrupt.|
|R_PU_TRG_MMIN|0x00_2000_0008|32|Master Minion Interrupt Decrement (PCI_INT_DEC). Writing 1 to a bit in <br>this register decrements the Master Minion interrupt counter. Reading <br>this bit always returns 0 and has no side effects.|
|R_PU_TRG_MMIN|0x00_2000_000C|32|Master Minion Interrupt Count (PCI_MMM_CNT).<br>This read-only register contains the current value of the Master Minion <br>interrupt counter.|



_**Trigger**_ _**Subregion**_ _**—**_ _**Service**_ _**Processor**_ _**Clear**_ _**Master**_ _**Minion**_ _**Interrupt**_ _**(R_PU_TRG_MMIN_SP)**_


This 8 KB memory space is used to clear the interrupt generated by the Master Minion (MM) to the SP by writing to the
R_PU_TRG_MMIN space as described above. After servicing the interrupt, the SP clears the interrupt by setting one or more
of the 32 bits at 0x2000_2000. The SP can set the same bits that were set by the MM at 0x2000_0000, or it can set all of the bits
of the register to ensure that all bits are cleared. Clearing a bit that has not been set has no meaning. Note that this space is only
accessible by the Service Processor (SP) and is NOT accessible by the MM.


Table 15-30 defines the registers for the 8-KByte R_PU_TRG_MMIN_SP address space shown in Table 15-27 above.


**Table** **15-30** **Description** **of** **SP** **Clear** **Master** **Minion** **Address** **Space**

|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_MMIN_SP|0x00_2000_2000|32|Service Processor Clear Master Minion Interrupt (IPI_CLEAR). <br>Writing to this register results in an atomic bit-wise AND of the cur- <br>rent state of the register and the bit-wise INVERSE of the value to <br>be written. Reading the register returns the current value.<br> <br>This register is an alias of the IPI_TRIGGER register described in <br>the previous subsection. This register is used to clear the SP PLIC <br>interrupt. The SP can set only those bits that were also set in the <br>IPI_TRIGGER register to clear them, or it can write a value of <br>0xFFFF_FFFF to clear all bits of the IPI_TRIGGER register.|



_**Trigger**_ _**Subregion**_ _**—**_ _**Maxion**_ _**Trigger**_ _**Interrupt**_ _**to**_ _**Service**_ _**Processor**_ _**(R_PU_TRG_MAX)**_


This 8 KB memory space is used to trigger an interrupt by the Maxion cores. A write to one or more of the 32 bits at address
0x00_3000_4000 triggers an interrupt to the Service Processor (SP). Once the bit is set, the SP services the interrupt, then clears
the interrupt by setting the same bit(s) in the R_PU_TRG_MAX_SP space at 0x00_3000_6000 as described below. Note that
this space is only accessible by the Service Processor (SP) and the Maxion cores.




Table 15-31 defines the registers for the 8-KByte R_PU_TRG_MAX address space shown in Table 15-27 above.


**Table** **15-31** **Description** **of** **Maxion** **Trigger** **Address** **Space**

|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_MAX|0x00_3000_4000|32|Maxion to Service Processor Interrupt Trigger (IPI_TRIGGER).<br>Allows the Maxions to trigger an interrupt to the Service Processor. Set- <br>ting any bit in this register will trigger an interrupt.|
|R_PU_TRG_MAX|0x00_3000_4008|32|Maxion Interrupt Decrement (PCI_INT_DEC). Writing 1 to a bit in this <br>register decrements the Maxion interrupt counter. Reading this bit always <br>returns 0 and has no side effects.|
|R_PU_TRG_MAX|0x00_3000_400C|32|Maxion Interrupt Count (PCI_MMM_CNT).<br>This read-only register contains the current value of the Maxion interrupt <br>counter.|



_**Trigger**_ _**Subregion**_ _**—**_ _**Service**_ _**Processor**_ _**Clear**_ _**Maxion**_ _**Interrupt**_ _**(R_PU_TRG_MAX_SP)**_


This 8 KB memory space is used to clear the interrupt generated by the Maxion core to the SP by writing to the
R_PU_TRG_MAX space as described above. After servicing the interrupt, the SP clears the interrupt by setting one or more of
the 32 bits at 0x3000_6000. The SP can set the same bits that were set by the MAX at 0x3000_4000, or it can set all of the bits of
the register to ensure that all bits are cleared. Clearing a bit that has not been set has no meaning. Note that this space is only
accessible by the Service Processor (SP) and is NOT accessible by the Maxions.


Table 15-32 defines the registers for the 8-KByte R_PU_TRG_MAX_SP address space shown in Table 15-27 above.


**Table** **15-32** **Description** **of** **SP** **Clear** **Maxion** **Address** **Space**

|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_MAXN_SP|0x00_3000_6000|32|Service Processor Clear Maxion Interrupt (IPI_CLEAR).<br>Writing to this register results in an atomic bit-wise AND of the cur- <br>rent state of the register and the bit-wise INVERSE of the value to <br>be written. Reading the register returns the current value.<br> <br>This register is an alias of the IPI_TRIGGER register described in <br>the previous subsection. This register is used to clear the SP PLIC <br>interrupt. The SP can set only those bits that were also set in the <br>IPI_TRIGGER register to clear them, or it can write a value of <br>0xFFFF_FFFF to clear all bits of the IPI_TRIGGER register.|



_**Trigger**_ _**Subregion**_ _**—**_ _**PCIe**_ _**Interrupt**_ _**to**_ _**Service**_ _**Processor**_ _**(R_PU_TRG_PCIE)**_


This 8 KB memory space is used to trigger an interrupt by the PCIe interface. A write to one or more of the 32 bits at address
0x00_3000_8000 causes the PCIe interface to trigger an interrupt to the Service Processor (SP). Once the bit is set, the SP services the interrupt, then clears the interrupt by setting the same bit(s) in the R_PU_TRG_PCIE_SP space at 0x00_3000_A000
as described below. Note that this space is only accessible by the Service Processor (SP) and the PCIe interface.




Table 15-33 defines the registers for the 8-KByte R_PU_TRG_PCIE address space shown in Table 15-27 above.


**Table** **15-33** **Description** **of** **PCIe** **Trigger** **Address** **Space**

|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_PCIE|0x00_3000_8000|32|PCIe to Service Processor Interrupt Trigger (IPI_TRIGGER).<br>Allows PCIe to trigger an interrupt to the Service Processor. Setting any <br>bit in this register will trigger an interrupt.|
|R_PU_TRG_PCIE|0x00_3000_8004|32|PCIe Interrupt Increment (MMM_INT_INC). Writing 1 to a bit in this regis- <br>ter increments the PCIe interrupt counter. Reading this bit always returns <br>0 and has no side effects.|
|R_PU_TRG_PCIE|0x00_3000_800C|32|PCIe Interrupt Count (PCI_MMM_CNT).<br>This read-only register contains the current value of the Maxion interrupt <br>counter.|



_**Trigger**_ _**Subregion**_ _**—**_ _**Service**_ _**Processor**_ _**Clear**_ _**PCIe**_ _**Interrupt**_ _**(R_PU_TRG_PCIE_SP)**_


This 8 KB memory space is used to clear the interrupt generated by the PCIe interface to the SP by writing to the
R_PU_TRG_PCIE space as described above. After servicing the interrupt, the SP clears the interrupt by setting one or more of
the 32 bits at 0x3000_A000. The SP can set the same bits that were set by the PCIE at 0x3000_8000, or it can set all of the bits of
the register to ensure that all bits are cleared. Clearing a bit that has not been set has no meaning. Note that this space is only
accessible by the Service Processor (SP) and is NOT accessible by the PCIe interface.


Table 15-34 defines the registers for the 8-KByte R_PU_TRG_PCIE_SP address space shown in Table 15-27 above.


**Table** **15-34** **Description** **of** **SP** **Clear** **Maxion** **Address** **Space**


|Region Name|Address|Width|Description|
|---|---|---|---|
|R_PU_TRG_PCIE_SP|0x00_3000_A000|32|Service Processor Clear PCIe Interrupt (IPI_CLEAR).<br>Writing to this register results in an atomic bit-wise AND of the cur- <br>rent state of the register and the bit-wise INVERSE of the value to <br>be written. Reading the register returns the current value.<br> <br>This register is an alias of the IPI_TRIGGER register described in <br>the previous subsection. This register is used to clear the SP PLIC <br>interrupt. The SP can set only those bits that were also set in the <br>IPI_TRIGGER register to clear them, or it can write a value of <br>0xFFFF_FFFF to clear all bits of the IPI_TRIGGER register.|




**15.1.3.3** **Mailbox** **Subregion** **Access** **Permissions**


Table 15-35 shows the various regions used to access the mailboxes. Each mailbox is used to communicate between different
elements of the hardware, such as Minion, Maxion, Service Processor, Peripheral Unit interfaces, and PCIe. Note that the Mailbox regions (MBOX) and the corresponding trigger subregions (TRG) can only be accessed by the specific masters.


**Table** **15-35** **Mailbox** **Subregion** **Access** **Permissions**















|Region Name|Access Permissions|Col3|Col4|Col5|Col6|
|---|---|---|---|---|---|
|<br> <br>**Region** **Name**|**Service** <br>**Processor**|**Maxion** <br>**Cores**|**Minion** <br>**Cores**|**Peripheral** <br>**Unit**|<br>**PCIe**|
|R_PU_TRG_MMIN|Yes|No|PMA_E1|No|No|
|R_PU_TRG_MMIN_SP|Yes|No|No|No|No|
|R_PU_SRAM_MM_MX|Yes|Yes|PMA_E|No|No|
|R_PU_MBOX_MM_MX|Yes|Yes|PMA_E|No|No|
|R_PU_MBOX_MM_SP|Yes|No|PMA_E|No|No|
|R_PU_MBOX_PC_MM|Yes|No|PMA_E|No|Yes|
|R_PU_SRAM_LO|Yes|Yes|PMA_E|Yes|No|
|R_PU_SRAM_MID|Yes|Yes|PMA_E|Yes|No|
|R_PU_SRAM_HI|Yes|Yes|PMA_E|Yes|No|
|R_PU_MBOX_MX_SP|Yes|Yes|No|No|No|
|R_PU_MBOX_PC_MX|Yes|Yes|No|No|Yes|
|R_PU_MBOX_SPARE|Yes|No|No|No|No|
|R_PU_MBOX_PC_SP|Yes|No|No|No|Yes|
|R_PU_TRG_MAX|Yes|Yes|No|No|No|
|R_PU_TRG_MAX_SP|Yes|No|No|No|No|
|R_PU_TRG_PCIE|Yes|No|No|No|Yes|
|R_PU_TRG_PCIE_SP|Yes|No|No|No|No|


1. This is a conditional access. PMA_E is a configuration bit in each Minion Shire.



