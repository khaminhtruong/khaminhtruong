# Hi, I'm Kha Minh Truong

I'm a final-year Computer Engineering student at Can Tho University, Vietnam. I'm interested in the digital ASIC design flow and aiming to work in **Design Verification (DV)**, **Physical Design (PD)**, and **Static Timing Analysis (STA)**.

[UART verification](#uart-controller-verification) · [APB–UART](#apb-subsystem-with-a-uart) · [APB–SPI](#apb-subsystem-with-an-spi-master) · [Contact](#contact)

## Selected projects

### UART controller verification

*Individual project · SiBridges · May 2026*

The controller sends and receives 8-bit frames with a programmable baud rate, optional parity and one or two stop bits. I built a class-based SystemVerilog testbench with a scoreboard, assertions and functional coverage.

**A framing error that disappeared.** I drove the first stop bit low and the second high. The receiver flagged the first error, then cleared it and accepted the byte. Checking both the error flag and the buffer write exposed a failure that a normal loopback would miss.

[UART testbench and four stop-bit cases →](https://github.com/khaminhtruong/khaminhtruong/blob/main/UART-Verification.md)

### APB subsystem with a UART

*Individual project · June–September 2026*

I integrated the UART IP with an AHB-to-APB bridge. The updated receiver remembers an error on the first stop bit. I used UVM in Xcelium to follow a malformed frame through a status read, a data read and the next valid transfer.

**12/12 RTL tests passed**, with 13,749 scoreboard matches and zero mismatches. After Genus synthesis and Conformal equivalence checking, a December rerun in Tempus exposed a **−47 ps hold violation** between the APB reset synchronizer stages.

[Register interface, UVM checks, synthesis and two-corner STA →](https://github.com/khaminhtruong/khaminhtruong/blob/main/APB-UART.md)

### APB subsystem with an SPI master

*Team of three · Can Tho University · RTL to GDSII · GPDK 45 nm · September–December 2026*

Our subsystem connects a 100 MHz AHB-Lite host to an SPI master through a 10 MHz APB3 interface. It checks that both FIFOs can support an entire frame before starting a transfer of up to 16 words.

I built reusable verification components and used UVM to check the design at block and system level. One test filled the TX FIFO, attempted a seventeenth write and checked that all 16 original words came back in order. I also handled synthesis, physical implementation and STA using Genus, Innovus, Tempus and Tcl.

| Check | Result |
| --- | --- |
| RTL and coverage | 41/41 tests passed. IMC recorded 525/525 system functional bins. |
| Post-route optimization | Innovus worst hold slack improved from −4 ps to +2 ps. Final setup slack was +613 ps. |
| Extracted timing | Tempus reported +611 ps setup and +2 ps hold. |
| Layout and simulation | Pegasus DRC passed and LVS matched. All 19 system tests passed at both SDF MIN and MAX. |

[Design, VIP and coverage](https://github.com/khaminhtruong/khaminhtruong/blob/main/APB-SPI.md) · [Physical design](https://github.com/khaminhtruong/khaminhtruong/blob/main/APB-SPI.md#4-physical-design) · [Timing and PPA analysis](https://github.com/khaminhtruong/khaminhtruong/blob/main/APB-SPI.md#5-post-route-timing)

## Tools and methods

| Area | What I use |
| --- | --- |
| Verification | SystemVerilog, reusable VIP, UVM, SVA, functional coverage, Xcelium, SimVision and IMC |
| Physical implementation | Genus, Innovus, Tcl and Linux shell scripts |
| Timing and design checks | Tempus, SDC, SPEF, Conformal, HAL and Pegasus |

## Contact

If you'd like to discuss a project or request access to selected source files, please email me at [truongkhaminh2005@gmail.com](mailto:truongkhaminh2005@gmail.com).
