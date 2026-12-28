# Hi, I'm Kha Minh Truong

I'm a final-year Computer Engineering student at Can Tho University, Vietnam. My focus is the digital ASIC design flow, especially **design verification (DV)**, **physical design (PD)** and **static timing analysis (STA)**.

[UART verification](#uart-controller-verification) · [APB–UART](#apb-subsystem-with-a-uart) · [APB–SPI](#apb-subsystem-with-an-spi-master) · [Contact](#contact)

## Selected projects

### UART controller verification

*Individual project · SiBridges · May 2026*

This UART transmits and receives 8-bit data with configurable parity, baud rate and stop bits. I built a class-based SystemVerilog testbench with a scoreboard and assertions, then reviewed functional coverage in Cadence IMC.

I tested all four stop-bit combinations and found a **framing bug**. When the first stop bit was low and the second was high, the receiver cleared the error and accepted the byte.

[See the testbench and the four stop-bit cases →](https://github.com/khaminhtruong/khaminhtruong/blob/main/UART-Verification.md)

### APB subsystem with a UART

*Individual project · Jun – Sep 2026*

I integrated a UART behind a dual-clock AHB-to-APB bridge. In Xcelium, I used a UVM reference model and scoreboard to check what software reads after a serial error and whether the next valid byte gets through.

**All 12 RTL tests passed**, with 13,749 scoreboard matches and zero mismatches. In a December rerun after synthesis in Genus, I traced a **−47 ps hold violation** in Tempus to the APB reset synchronizer.

[See the error-recovery sequence and two-corner timing analysis →](https://github.com/khaminhtruong/khaminhtruong/blob/main/APB-UART.md)

### APB subsystem with an SPI master

*Team of three · Can Tho University · RTL to GDSII · GPDK 45 nm · Sep – Dec 2026*

Our design connects a 100 MHz AHB-Lite host to a 10 MHz APB interface. The SPI master supports all four SPI modes and transfers up to 16 words per frame. I synthesized the design in Genus, wrote Tcl scripts for place and route in Innovus and checked post-route timing in Tempus.

**Post-route optimization improved worst hold slack from −4 ps to +2 ps** in Innovus, with +613 ps of setup slack. The chip-select path itself gained 20 ps. The tightest hold path then ran through the bridge's acknowledgment synchronizer.

All 19 system tests passed at RTL and in both post-route SDF runs. One test filled a 16-entry FIFO, attempted a seventeenth write and checked that the original 16 words came back in order.

[Explore the verification flow, timing paths and PPA analysis →](https://github.com/khaminhtruong/khaminhtruong/blob/main/APB-SPI.md)

## Tools and methods

| Area | What I use |
| --- | --- |
| Verification | SystemVerilog, UVM, SVA, functional coverage, Xcelium, SimVision and IMC |
| Physical implementation | Genus, Innovus, Tcl and Linux shell scripts |
| Timing and design checks | Tempus, SDC, SPEF, Conformal, HAL and Pegasus |

## Contact

If you'd like to discuss a project or request access to selected source files, please email me at [truongkhaminh2005@gmail.com](mailto:truongkhaminh2005@gmail.com).
