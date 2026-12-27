# Kha Minh Truong

**ASIC Physical Design · Static Timing Analysis · Design Verification**

I'm a final-year Computer Engineering student at Can Tho University, Vietnam. I work on digital subsystems, from testing a serial interface to tracking a timing violation through placement and routing.

I'm looking for a full-time Physical Design internship in Ho Chi Minh City starting in January 2027. [Connect on LinkedIn](https://www.linkedin.com/in/kha-minh-truong-90bb39289/)

## Selected projects

### [01 · APB–SPI subsystem from RTL to GDSII](https://github.com/khaminhtruong/khaminhtruong/blob/main/APB-SPI.md)

**GPDK 45 nm · Team of three · Sep – Dec 2026**

Our design connects an AHB-Lite host to an SPI master across two clock domains. I handled physical implementation and STA, wrote Tcl scripts for Innovus and checked timing again in Tempus with extracted parasitics.

| Post-route result | Before optimization | After optimization |
| --- | ---: | ---: |
| Worst setup slack | +614 ps | +613 ps |
| Worst hold slack | −4 ps | +2 ps |
| Chip-select hold slack | −4 ps | +16 ps |

The chip-select path gained 20 ps, but the worst hold slack improved by only 6 ps. The new limiting path was inside the acknowledgment synchronizer.

[Architecture, timing paths, PPA and gate-level results →](https://github.com/khaminhtruong/khaminhtruong/blob/main/APB-SPI.md)

### [02 · APB–UART integration and timing analysis](https://github.com/khaminhtruong/khaminhtruong/blob/main/APB-UART.md)

**Individual project · Jun – Sep 2026**

I integrated a UART behind an AHB-to-APB bridge. All 12 RTL tests passed, and Conformal confirmed equivalence after synthesis. A separate timing check exposed a **47 ps hold violation** in the reset synchronizer at the fast corner.

[Two-corner timing analysis, reset path and power estimates →](https://github.com/khaminhtruong/khaminhtruong/blob/main/APB-UART.md)

### [03 · UART receiver verification](https://github.com/khaminhtruong/khaminhtruong/blob/main/UART-Verification.md)

**Individual project · SiBridges · May 2026**

I built a SystemVerilog testbench and varied the two UART stop bits independently. A valid second stop bit could mask an error on the first and allow a corrupted byte into the receive buffer.

[Testbench architecture, four test cases and failure analysis →](https://github.com/khaminhtruong/khaminhtruong/blob/main/UART-Verification.md)

## Engineering tools

| Area | What I use |
| --- | --- |
| ASIC implementation | Cadence Genus and Innovus, Tcl scripting on Linux |
| Timing and design checks | Tempus, SDC constraints, SPEF parasitics, Conformal and Pegasus reports |
| Verification | SystemVerilog, UVM, SVA, Xcelium, SimVision and IMC |

The project pages contain my analysis of the design and verification results. Source files, process libraries and raw tool reports remain private.
