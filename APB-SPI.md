[All projects](./README.md) / APB–SPI

# APB subsystem with an SPI master

*Team of three · Can Tho University · September – December 2026 · Cadence GPDK 45 nm*

A processor on a 100 MHz AHB-Lite bus can configure the SPI master through a 10 MHz APB register interface, queue transmit data and read received words. The master supports four SPI modes, both bit orders, 8-, 16- and 32-bit words and bursts of up to 16 words per frame.

**My role.** I handled synthesis, physical implementation and static timing analysis. I wrote Tcl scripts for the Innovus flow on Linux and inspected the layout and reports at each stage. I also contributed to verification planning, assertions and UVM sequences.

| Final check | Result |
| --- | --- |
| Innovus after routing and optimization | +613 ps setup, +2 ps hold |
| Tempus with extracted parasitics | +611 ps setup, +2 ps hold |
| Xcelium with post-route SDF | 19/19 tests passed at MIN and 19/19 at MAX |
| Pegasus physical verification | 562 DRC checks, zero reported violations, LVS matched |

## Architecture and verification

```mermaid
flowchart LR
    H["AHB-Lite host"] <-->|"100 MHz"| B["Dual-clock bridge"]
    B <-->|"APB 10 MHz"| R["Control and status registers"]
    R <-->|"Data and control"| S["SPI master"]
    S <-->|"SPI"| D["External device"]
```

Separate 16-entry TX and RX FIFOs let the host queue a full frame. A sticky error register records why a transfer failed, including writes to a full TX FIFO and reads from an empty RX FIFO. Software clears selected flags by writing ones to the corresponding bits.

The SystemVerilog/UVM environment uses a reference model and scoreboard to compare bus transfers, SPI frames and interrupts. At RTL, the APB monitor also checks the internal bridge transactions. For gate-level simulation (GLS), we disabled that internal monitor and reused the system tests at the chip pins, including the I/O pads.

### Testing the seventeenth write

1. Fill the TX FIFO with 16 words, then attempt a seventeenth write. The write should return an error and set bit 14 of `ERR_DETAIL`.
2. Start a 16-word loopback transfer and read all 16 words back to check that the rejected write did not displace queued data.
3. Exercise pointer wraparound, read from the empty RX FIFO, clear the sticky flags and run another transfer with an external SPI peer.

The FIFO test passed at RTL and in both gate-level runs. All three runs recorded 1,980 AHB matches and 54 SPI matches. The RTL scoreboard also recorded 1,980 internal APB matches, which explains the change from 4,014 matches at RTL to 2,034 in each GLS run.

| Regression | Passed | Scope |
| --- | ---: | --- |
| RTL blocks | 22/22 | Bridge, register bank, reset and SPI core |
| RTL subsystem | 19/19 | Modes, word lengths, FIFO limits, interrupts, errors and concurrent accesses |
| Routed netlist, SDF MIN | 19/19 | Minimum delays, zero reported timing violations |
| Routed netlist, SDF MAX | 19/19 | Maximum delays, zero reported timing violations |

## Physical implementation

| Stage | What I did and checked |
| --- | --- |
| Synthesis | Synthesized the RTL in Genus with 10 ns HCLK and 100 ns PCLK constraints. Recorded cell count and area for comparison after routing. |
| Floorplan and I/O | Imported the netlist into Innovus, set a 2,800 × 2,850 µm die with 400 µm core margins and checked pad placement. |
| Power planning | Built VDD/VSS core rings and vertical Metal 6 stripes. Checked power connectivity and geometry. |
| Placement | Placed standard cells and inspected the pre-CTS timing report. Worst setup slack was +4 ps. |
| Clock tree synthesis | Set a 50 ps skew target for both clocks and checked setup and hold with the implemented clock trees. |
| Routing and export | Routed signals, extracted parasitics and ran setup, design-rule and hold optimization. Exported the routed netlist, SPEF, SDF and GDSII for downstream checks. |

### How the critical path changed

After CTS, SCK, the interrupt output, MOSI and chip select all failed hold. SCK was worst at −1,073 ps. I reviewed the output delay constraints, checked the results of hold optimization, and repeated STA after routing. One output then missed its hold requirement by 4 ps.

| Innovus stage | Worst setup slack | Worst hold slack | Failing hold paths |
| --- | ---: | ---: | ---: |
| After CTS | +670 ps | −1,073 ps | 4 |
| After hold optimization | +700 ps | +2 ps | 0 |
| After routing | +614 ps | −4 ps | 1 |
| After post-route optimization | +613 ps | +2 ps | 0 |

**Why did a 20 ps gain improve worst hold slack by only 6 ps?** On the rising transition of `CS_n`, the required time stayed at 2.050 ns. The arrival time moved from 2.046 ns to 2.066 ns, taking that path from **−4 ps to +16 ps**.

The acknowledgment synchronizer already had **+2 ps** of hold slack before optimization. Once chip select reached +16 ps, the synchronizer appeared first in the final hold report. Comparing the endpoints explains why the overall improvement stopped at 6 ps.

### Post-route STA in Tempus

I used the routed netlist and SPEF parasitics to inspect the critical paths. These are the core library conditions for the two analysis views.

| Check | Process, voltage, temperature | RC corner | Critical path | Slack |
| --- | --- | --- | --- | ---: |
| Setup | Slow, 0.9 V, 125 °C | RC max | AHB address input to read-data register | +611 ps |
| Hold | Fast, 1.1 V, 0 °C | RC min | First to second stage of the acknowledgment synchronizer | +2 ps |

For setup, required time was 10.671 ns and arrival was 10.060 ns. For hold, data arrived at 0.356 ns against a requirement of 0.354 ns, including 50 ps of hold uncertainty. The two tools agreed on the minimum hold slack. Their final setup values differed by 2 ps.

## Power, performance and area

| Metric | After synthesis | After routing | Change |
| --- | ---: | ---: | ---: |
| Core cell count | 3,301 | 4,095 | +794 |
| Core cell area | 13,577.742 µm² | 14,996.016 µm² | +10.4% |

The increase includes clock tree buffers and timing fixes. I compared the same core hierarchy at both stages to keep the I/O pad ring out of the area comparison. The 100 MHz and 10 MHz clocks were the design targets. I did not run a maximum-frequency sweep.

### Why the power reports differ

| Estimated power | Innovus | Tempus |
| --- | ---: | ---: |
| Internal | 88.80 µW | 95.18 µW |
| Switching | 297.22 µW | 165.24 µW |
| Leakage | 0.33 µW | 0.33 µW |
| **Total** | **386.36 µW** | **260.75 µW** |

Switching accounts for most of the gap. Innovus reports a separate 2.5 V I/O rail contributing about 142 µW, while the Tempus rail summary lists a single 0.9 V supply. Both estimates use assumed activity. A meaningful comparison would require matching supply coverage, loads and switching stimulus across tools. I therefore treated the two values as separate estimates.

## What the timing summary leaves out

Tempus evaluated **10,971 of 11,386 checks** and reported zero violations among those evaluated. The remaining 415 were 358 pulse-width checks, 47 hold checks, 2 setup checks and 8 recovery/removal checks. I would review their constraints and exceptions before claiming full timing coverage.

In the late setup view, PCLK skew was 15 ps and HCLK skew was 58 ps. HCLK exceeded the 50 ps target by 8 ps even though the reported setup and hold paths met timing. The +2 ps hold margin applies only to the analyzed views. The academic flow did not cover crosstalk, IR drop or metal density.

---

[All projects](./README.md) · [UART controller](./UART-Verification.md) · [APB–UART](./APB-UART.md)

For questions or source code requests, please contact me at [truongkhaminh2005@gmail.com](mailto:truongkhaminh2005@gmail.com).
