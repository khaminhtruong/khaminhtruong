# Kha Minh Truong

I’m a final-year Computer Engineering student at Can Tho University, Vietnam. I’m looking for an **ASIC Physical Design internship** and can start full-time in January 2027.

I like working on the boundary between implementation and verification. When a timing report looks clean, my next question is which paths the tool actually checked.

[LinkedIn](https://www.linkedin.com/in/kha-minh-truong-90bb39289/)

## Physical design and timing

### APB–SPI subsystem · 45 nm · Team of three

Our dual-clock subsystem lets an AHB-Lite host configure an SPI master over APB. My main responsibility was physical implementation and static timing analysis. I synthesized the design in Genus and wrote Tcl scripts on Linux to run the Innovus flow from floorplanning and power planning through placement, clock tree synthesis and routing.

After CTS, I traced hold violations to the SPI outputs and reviewed the output delay constraints. Hold passed after optimization, then a violation appeared after routing. I compared the Innovus reports before and after the final optimization.

| Innovus stage | Worst setup slack | Worst hold slack |
| :--- | ---: | ---: |
| After routing | +614 ps | −4 ps |
| After post-route optimization | +613 ps | +2 ps |

Worst hold slack improved by 6 ps while worst setup slack decreased by 1 ps. I checked the routed design again in Tempus using extracted parasitics. The tightest hold path ran between the two stages of the acknowledgment synchronizer.

**What the summary missed.** Tempus reported no violations among the checks it evaluated. Its coverage report also listed 415 untested checks, including 358 pulse-width checks. I kept these separate from the passing checks when reporting the results.

**Gate-level verification.** All 19 system tests passed with both minimum and maximum SDF delays. I compared the waveforms for a status read to verify that the data arrived at different times but returned the same value.

### APB–UART subsystem · Individual project

I integrated a UART behind an AHB-to-APB bridge and tested register access, baud rate configuration, concurrent transfers and error recovery. All 12 RTL regression tests passed.

I reviewed clock domain crossings in HAL, synthesized the RTL in Genus and checked equivalence in Conformal. The netlist matched the RTL. In the best-case timing corner, Tempus still reported a hold violation of 47 ps between the two flip-flops of the APB reset synchronizer.

## Design verification

### UART receiver · Individual project at SiBridges

I built a SystemVerilog testbench with a driver, monitor, scoreboard, assertions and functional coverage. To test framing errors in two-stop-bit mode, I tried four cases.

| First stop bit | Second stop bit | Expected receiver behavior |
| :---: | :---: | :--- |
| Valid | Valid | Accept the byte |
| Invalid | Valid | Flag a framing error and discard the byte |
| Valid | Invalid | Flag a framing error and discard the byte |
| Invalid | Invalid | Flag a framing error and discard the byte |

The second case exposed a bug. The receiver detected the bad first stop bit, but a valid second stop bit could still cause it to accept the byte. I documented the stimulus and compared the observed status flags with the specification.

## Tools I use

- **Implementation and STA** — Cadence Genus, Innovus and Tempus, Tcl on Linux, SDC constraints and SPEF parasitics
- **Verification** — SystemVerilog, UVM, SVA, Xcelium, SimVision and IMC

The source code and EDA files are private. I’m happy to walk through the timing reports or explain how I reproduced the UART issue.
