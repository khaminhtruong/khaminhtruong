[All projects](./README.md) / APB–SPI

# APB subsystem with an SPI master

*Can Tho University · Team of three · September–December 2026 · Cadence GPDK 45 nm*

Our design lets a processor queue a full SPI frame over AHB-Lite, start the transfer with one command and read the received words over the same bus. The bridge connects a 100 MHz host to a 10 MHz APB3 register bank. Two 16-entry FIFOs decouple the host from the serial transfer.

I helped define the peripheral behavior, built reusable verification IP (VIP) and contributed to the UVM test plan, sequences and assertions. I handled synthesis, physical implementation and static timing analysis. I wrote Tcl scripts for Innovus, inspected the layout after each stage and compared the timing reports before and after optimization.

[RTL](#1-rtl-architecture) · [Verification](#2-verification) · [Synthesis](#3-synthesis-and-equivalence) · [Physical design](#4-physical-design) · [STA](#5-post-route-timing) · [PPA](#6-power-performance-and-area) · [Layout and GLS](#7-layout-and-gate-level-checks)

| Question | Result |
| --- | --- |
| Did the RTL pass the planned tests? | 22/22 block tests and 19/19 system tests passed. IMC recorded 525/525 system functional bins. |
| Where was timing tightest? | After routing, chip select missed hold by 4 ps. After optimization, the first hold path in the report was inside the bridge, with 2 ps of margin. |
| Did the routed design preserve behavior? | Both post-route equivalence checks passed. All 19 system tests passed with SDF MIN and again with SDF MAX. |

## 1. RTL architecture

```mermaid
flowchart TD
    H["AHB-Lite host · 100 MHz"] <--> B["Dual-clock bridge"]
    B <-->|APB3 · 10 MHz| R["Control and status registers"]
    R -->|TXDATA| T["TX FIFO · 16 × 32"]
    T --> S["SPI master"]
    S --> F["RX FIFO · 16 × 32"]
    F -->|RXDATA| R
    S <-->|SCK, CS_n, MOSI, MISO| P["SPI peripheral"]
    R -->|Interrupt| H
```

**Across the two clocks.** The bridge holds the request payload stable and toggles a request bit. Two flip-flops synchronize that toggle to PCLK. The APB side performs SETUP and ACCESS, captures the result and sends an acknowledgment toggle back through another synchronizer. The register bank ties `PREADY` high, but the AHB host still sees wait cycles while the request and acknowledgment cross domains.

**At the serial interface.** The master supports modes 0–3, MSB-first or LSB-first transfers, 8-, 16- and 32-bit words, internal loopback and 1–16 words per frame. Each half-period of SCK lasts `DIV + 1` PCLK cycles. For example, at 10 MHz PCLK and `DIV = 3`, the expected SCK period is 800 ns.

### What happens when software issues an invalid command?

The 12-register interface checks the whole request before changing the transfer state.

| Operation | Rule | Observable behavior |
| --- | --- | --- |
| Configure format or divider | SPI must be disabled and both FIFOs empty. | A locked write leaves the active configuration unchanged. |
| Start an N-word frame | The core must be enabled and idle, with at least N TX words and N free RX slots. | The command is rejected if either FIFO cannot support the full frame. |
| Write a full TX FIFO or read an empty RX FIFO | The access must leave queued data intact. | Bits 14 and 13 of `ERR_DETAIL` distinguish overflow from underflow. |

The 15 sticky error bits cover access, configuration, command and FIFO errors. Software writes ones to clear selected bits. Completion, error, RX data available and TX space available share one interrupt output with separate mask bits.

## 2. Verification

### Reusing VIP from block tests to the subsystem

I organized the SystemVerilog/UVM bus and serial agents around a transaction type, a monitor and a coverage collector. Active agents also use a sequencer and driver. At block level, I could control the APB response directly. At system level, I drove the AHB and SPI interfaces and observed the real register bank.

| Test target | Stimulus and checks | RTL tests passed |
| --- | --- | ---: |
| AHB-to-APB bridge | AHB master and APB slave agents. Randomize wait states, data and slave errors. Check transfer ordering and responses. | 4/4 |
| Register bank | APB master agent. Check access permissions, reset values, write-one-to-clear behavior and simultaneous errors. | 5/5 |
| SPI master | SPI slave agent. Drive MISO and check MOSI, clock edges, word length, bit order and frame boundaries. | 12/12 |
| Reset and synchronizers | Standalone SystemVerilog tests for reset and synchronization behavior. | 1/1 |
| Integrated subsystem | AHB and SPI agents, passive APB observation, reset stimulus and interrupt monitoring. | 19/19 |

The reference model predicts bus responses, serial transfers and interrupts. The scoreboard compares those predictions with monitor transactions. Assertions check cycle-level behavior, including stable configuration on rejected writes and interrupt generation from the masked sources.

### A boundary test that checks data integrity

In `test_fifo_boundary`, I checked whether a rejected write could corrupt data already in the FIFO.

1. Write `0xA0` through `0xAF`, then attempt to write `0xFF` as a seventeenth word. Expect an error on the extra write.
2. Start a 16-word loopback frame. Drain RX and compare the returned words with the original sequence.
3. Run shorter bursts across the FIFO pointer wraparound. Read an empty RX FIFO, clear the sticky flags and complete a transfer with an external SPI peer.

The test passed at RTL and in both gate-level runs. The [scoreboard breakdown](#7-layout-and-gate-level-checks) explains why the match counts differ.

### Coverage review in Cadence IMC

I ran the regression in Xcelium, merged coverage databases separately for each target and reviewed the results in IMC. Crosses included SPI mode × word length × bit order, CPHA × burst length and register × access direction × response.

| Scope | Functional bins hit | FSM state and transition coverage | Toggle coverage | Code coverage |
| --- | ---: | ---: | ---: | ---: |
| Bridge | 260/260 | 100% | 98.48% | 98.96% |
| Register bank | 344/344 | N/A | **88.42%** | 94.97% |
| SPI master | 395/395 | 100% | 98.90% | 98.99% |
| Subsystem | **525/525** | 100% | 97.14% | 97.74% |

The subsystem count includes 388 subsystem bins and 137 VIP bins. IMC reported 100% assertion coverage with no assertion failures in the 19 system tests. The code and toggle columns use the IMC covered grade. Each row has its own coverage model.

**Why the register bank missed its 90% toggle target.** Only 336 of 380 bits toggled. I traced nine constant-high bits to `PREADY` and the low byte of `word_mask`. Every legal word length includes that byte. The remaining 35 are fixed-zero positions in event, interrupt and status signals. I proposed exclusions for review and kept the measured 88.42% in the table.

<details>
<summary>How I ran the regression and reviewed coverage</summary>

From the project's simulation directory, I used these commands with the Cadence environment configured.

```sh
./run_tb.csh -target dut -tc test_fifo_boundary
./run_all.csh -target all
./run_cov_merge.csh -target all
./run_imc.csh -target dut
```

I checked each test summary for scoreboard mismatches, assertion failures and UVM errors before reviewing the merged coverage. At bridge level I injected APB wait states with the slave VIP. In the integrated design the register bank always responds immediately, so those cases belong to the bridge test plan.

</details>

## 3. Synthesis and equivalence

I read the RTL, timing libraries and SDC into Genus, then ran generic synthesis, technology mapping and optimization. The core uses a 10 ns HCLK and a 100 ns PCLK. Setup uncertainty was 300 ps on HCLK and 500 ps on PCLK. Hold uncertainty was 50 ps on each.

| Genus setup group | Worst slack | Total negative slack | Violating paths |
| --- | ---: | ---: | ---: |
| HCLK | +1,335.2 ps | 0 ps | 0 |
| PCLK | +9,014.4 ps | 0 ps | 0 |

The mapped core contained 1,382 sequential and 1,919 combinational cells. These figures describe the core before pad integration, clock tree insertion and routed parasitics.

In Conformal, I checked the RTL against the intermediate mapped design hierarchically. All four modules passed, with 1,256 equivalent points at the top level. The flat comparison from the intermediate design to the final netlist matched 1,420 points, comprising 38 outputs and 1,382 flip-flops. The two counts reflect different comparison boundaries.

## 4. Physical design

I used a Tcl script for each stage and saved Innovus checkpoints so I could reopen the layout and inspect the report that first showed a problem.

### Import and timing views

I integrated the synthesized core with the I/O pads and loaded the chip netlist, LEF, SDC and multi-mode, multi-corner views. I checked the clocks and libraries with `checkDesign` and `check_timing`. The initial chip-level setup slack was +1,139 ps. This gave me a baseline before placement.

### Floorplan and I/O

I defined a 2,800 × 2,850 µm die with a 400 µm margin on each side. The pad ring contains 77 input pads, 38 output pads, four supply pads and four corner cells. I checked the pad arrangement and filled the gaps in the ring.

The floorplan report listed 3,301 unplaced instances, exactly the synthesized core cell count. I used the placement report to check that this count fell to zero.

### Power planning

I built the VDD/VSS core ring with horizontal Metal 5 and vertical Metal 6 segments. Vertical Metal 6 stripes and Metal 1 followpins distribute power to the standard-cell rows. The power connectivity check reported no problems, and the power-grid DRC report listed no violations. These checks cover connectivity and geometry. IR drop was outside this run.

### Placement

After standard-cell placement, `checkPlace` reported zero unplaced instances. With ideal clocks, the worst setup slack was **+4 ps** across 4,126 paths, while the register-to-register group had +8,067 ps. The limiting path ran from `HADDR[0]` to the `HRDATA[6]` register. Reviewing only register-to-register paths would have missed the tightest input path.

### Clock tree synthesis

I used CCOpt to build both trees and set a 50 ps skew target. The late setup view showed different results for the two clocks.

| Clock | Sinks | Earliest insertion | Latest insertion | Skew |
| --- | ---: | ---: | ---: | ---: |
| HCLK | 86 | 1,105 ps | 1,163 ps | **58 ps** |
| PCLK | 1,296 | 951 ps | 966 ps | 15 ps |

The smaller HCLK tree exceeded the target by 8 ps. I kept this as an open implementation issue. Skew measures the spread in clock arrivals, while a path's setup and hold checks also depend on launch and capture timing, data delay and constraints.

### Routing and extraction

I routed signals on Metal 2–5, extracted parasitics and checked timing again. Metal 2 and Metal 3 carried 193,993 µm of the 218,450 µm reported wire length, about 88.8%. I exported separate SPEF files for the maximum and minimum RC views.

After routing, eight nets exceeded the maximum transition limit and one output failed hold. I ran post-route setup optimization, design-rule repair and then hold optimization. The worst transition exceeded the limit by 94 ps before optimization. The final report showed zero transition violations. I then checked setup and hold again.

## 5. Post-route timing

### How the critical path changed

| Innovus checkpoint | Worst setup slack | Worst hold slack | Failing hold paths |
| --- | ---: | ---: | ---: |
| Before placement | +1,139 ps | — | — |
| After placement, before CTS | +4 ps | — | — |
| After CTS | +670 ps | −1,073 ps | 4 |
| After post-CTS optimization | +700 ps | +2 ps | 0 |
| After routing | +614 ps | −4 ps | 1 |
| After post-route optimization | **+613 ps** | **+2 ps** | **0** |

Dashes mark stages where I did not report hold. After CTS, all four failing endpoints were SPI outputs. SCK had the largest violation at −1,073 ps, followed by the interrupt output, MOSI and chip select.

### Why the chip-select path gained 20 ps while worst hold slack gained 6 ps

I matched the rising transition at `CS_n` in the two Innovus reports. The minimum output delay constraint was −2 ns and the hold uncertainty was 50 ps. The required time stayed at 2,050 ps.

| Hold check | Before optimization | After optimization |
| --- | ---: | ---: |
| Chip-select arrival | 2,046 ps | 2,066 ps |
| Chip-select slack | −4 ps | +16 ps |
| Acknowledgment synchronizer slack | +2 ps | +2 ps |
| Design minimum | −4 ps | +2 ps |

The original output path gained 20 ps of delay. The synchronizer was already at +2 ps, so it became the first path in the final hold report. Checking the endpoint and transition explains the difference between the improvement on one path and the improvement across the design.

### Tempus with extracted parasitics

I loaded the routed netlist, SDC and corner-specific SPEF files. The table lists core library conditions.

| Check | PVT and RC | Path | Required | Arrival | Slack |
| --- | --- | --- | ---: | ---: | ---: |
| Setup | Slow, 0.9 V, 125 °C, RC max | `HADDR[0]` to `HRDATA[16]` register | 10,671 ps | 10,060 ps | **+611 ps** |
| Hold | Fast, 1.1 V, 0 °C, RC min | First to second acknowledgment synchronizer stage | 354 ps | 356 ps | **+2 ps** |

Innovus and Tempus agreed on the smallest hold margin. Their setup results differed by 2 ps. On the hold path, both flip-flops use HCLK. The check between these two stages remains active even though the acknowledgment enters from another clock domain.

**Checking the crossing constraints.** I applied a 10 ns maximum delay in both directions between HCLK and PCLK, with inter-clock hold exceptions. The first reported setup paths in the two crossing reports had +8.255 ns of slack toward APB and +8.209 ns toward AHB. A separate protocol check is still needed to establish that the sender keeps the data stable through the handshake.

**Timing coverage.** Tempus evaluated 10,971 of 11,386 checks. None of those evaluated failed. Of the 415 untested checks, 358 were pulse-width checks, 47 hold, 2 setup and 8 recovery or removal. I would review the affected pins, clocks and exceptions before closing coverage. The +2 ps margin applies to the analyzed views.

## 6. Power, performance and area

I compared the same core hierarchy at synthesis and after routing, excluding the I/O ring.

| Metric | Genus | Routed core | Change |
| --- | ---: | ---: | ---: |
| Cell count | 3,301 | 4,095 | +794 |
| Cell area | 13,577.742 µm² | 14,996.016 µm² | +10.4% |

The increase includes clock tree insertion and timing repairs. The final core density was only 0.378% after subtracting physical cells. With a large pad ring and a small digital core, die area alone would obscure changes in the logic. The 100 MHz and 10 MHz clocks were the design targets. I did not sweep for maximum frequency.

| Post-route power estimate | Innovus | Tempus |
| --- | ---: | ---: |
| Internal | 88.80 µW | 95.18 µW |
| Switching | 297.22 µW | 165.24 µW |
| Leakage | 0.33 µW | 0.33 µW |
| **Total** | **386.36 µW** | **260.75 µW** |

Switching accounts for most of the difference. Innovus lists a separate 2.5 V I/O rail contributing about 142 µW. The Tempus summary lists a single 0.9 V rail. Both runs used assumed activity. I would match the rail coverage, output loads and switching stimulus before using those figures to assess a power optimization.

## 7. Layout and gate-level checks

The final Innovus reports showed zero unplaced instances, clean signal and power connectivity, and no reported geometry or antenna violations. I exported the routed netlist, the two SPEF files for STA and an SDF file with MIN and MAX delay views for simulation.

For GDSII stream-out, I merged the standard-cell and I/O pad layouts with the routed top level, then inspected the chip in Virtuoso. I used Pegasus to check the layout and Conformal to verify the logic after physical optimization.

| Check | Result |
| --- | --- |
| Pegasus DRC | Zero violations across 562 rule checks. Metal density was outside this rule set. |
| Pegasus LVS | Layout and schematic matched after reduction, with 46,818 devices, 119 pins and 16,843 nets. |
| Conformal, pre- vs. post-route chip netlists | 1,420 equivalent points, zero differences. |
| Conformal, RTL vs. routed core | 1,420 equivalent points, zero differences. |

For gate-level simulation (GLS), I used the routed chip netlist with I/O pads and annotated SDF delays in Xcelium. I ran the same system tests with `-gls` for MAX and `-gls -sdf_min` for MIN. Both runs passed 19/19 tests with zero reported mismatches or timing violations.

### Why the match count changed in the FIFO test

| Run | AHB | APB | SPI | Total matches |
| --- | ---: | ---: | ---: | ---: |
| RTL | 1,980 | 1,980 | 54 | 4,014 |
| GLS MIN | 1,980 | Disabled | 54 | 2,034 |
| GLS MAX | 1,980 | Disabled | 54 | 2,034 |

The internal APB monitor was disabled in GLS. The AHB and SPI counts stayed the same. The missing 1,980 APB checks explain the entire difference.

In one `STATUS` read, both delay selections returned `0x0001_0008`. Measured from the rising HCLK edge to the change on HRDATA, the delay was 0.99 ns at MIN and 2.97 ns at MAX. This measurement describes that transaction. STA covers a wider set of constrained paths.

The academic flow did not include crosstalk analysis or IR-drop analysis. HCLK skew and the untested timing checks remain the first items I would revisit.

---

[All projects](./README.md) · [UART controller](./UART-Verification.md) · [APB–UART](./APB-UART.md)

For questions or source code requests, please contact me at [truongkhaminh2005@gmail.com](mailto:truongkhaminh2005@gmail.com).
