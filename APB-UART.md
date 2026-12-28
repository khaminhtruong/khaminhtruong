[All projects](./README.md) / APB–UART

# APB subsystem with a UART

*Individual project · June–September 2026 · RTL verification through post-synthesis STA*

I integrated the UART IP from my [standalone verification project](./UART-Verification.md) into a memory-mapped subsystem. That project exposed a receiver that could forget a bad first stop bit. Here I checked how the integrated receiver handles the same frame, what software reads back and whether the next valid byte reaches the host.

The December 2026 regression passed **12/12 RTL tests**. Conformal matched the mapped logic to the final netlist. A separate fast-corner check in Tempus exposed a **−47 ps hold violation** in the PCLK reset synchronizer.

[Design](#1-design-and-register-interface) · [Verification](#2-subsystem-verification) · [Synthesis and LEC](#3-synthesis-and-equivalence) · [STA](#4-post-synthesis-timing) · [Power](#5-power-estimates)

## 1. Design and register interface

A two-phase toggle handshake carries requests from a 100 MHz AHB host to a 10 MHz APB peripheral and returns the response. Each side synchronizes the incoming control toggle through two flip-flops. The UART supports independent TX and RX enables, a programmable baud divider, optional odd or even parity and one or two stop bits.

```mermaid
flowchart TD
    H["AHB host · HCLK"] <-->|Request and response| B["AHB-to-APB bridge"]
    B <-->|APB · PCLK| R["Control and status registers"]
    R -->|TX byte| T["UART transmitter"]
    T -->|TX| P["Serial peer"]
    P -->|RX| U["UART receiver"]
    U -->|Data and errors| R
```

| Offset | Register | What software can do |
| --- | --- | --- |
| `0x0` | `CTRL_CFG` | Set the baud divider, parity, frame format and channel enables. |
| `0x4` | `STATUS` | Read TX ready, RX valid, parity error and framing error. |
| `0x8` | `TX_DATA` | Write a byte for transmission. |
| `0xC` | `RX_DATA` | Read the receive buffer and acknowledge the pending receive condition. |

**The receiver changed between projects.** The integrated RTL retains a first-stop error in `frame_err_pending`. At the final sample, either a pending error or a low second stop bit blocks the buffer write. The bridge also records the framing flag during a status read so it can distinguish a framing error from a parity error on the next data read.

### Lint and clock crossings

Cadence HAL flagged two clock-domain crossings involving `PWDATA` and `HRDATA`, along with nine combinational paths across module boundaries. I reviewed the request and acknowledgment logic separately from the data bus. The two-flop chains synchronize the control signals. The payload must stay stable until the destination captures it.

The SDC applies a 10 ns maximum delay in both directions and excludes inter-clock hold checks. The handshake and timing constraints address different risks. The lint findings still require a stability and exception review before CDC signoff.

## 2. Subsystem verification

I built a SystemVerilog/UVM environment in Cadence Xcelium. A virtual sequence coordinated the AHB master, UART driver and reset agent. An APB monitor observed register accesses. The reference model decoded RX frames, tracked register state and predicted bus responses. The scoreboard checked AHB transactions, APB transactions and transmitted serial frames.

I used assertions for transfer-size errors, reset behavior, TX frame width and RX error priority. The coverage model crossed parity with frame length, data direction with payload and frame mode with error events.

### Following a framing error from RX to the host

One sequence in `test_error_recovery` exercised both rejection and recovery.

| Step | Stimulus | What I checked |
| --- | --- | --- |
| 1 | Send `0xCD` with stop bits `0, 1` | RX remembers the first error through the second sample and suppresses the buffer write. |
| 2 | Poll `STATUS` and read `RX_DATA` | The host sees the framing flag and the bridge returns its framing-error response on the data read. |
| 3 | Send `0x34` with two valid stop bits | The next read returns `0x34` without a framing error. |

The poll finishes on data valid **or** an error flag. Waiting for data valid alone would time out when the receiver correctly drops a frame. The same test also exercised a bad second stop bit, two bad stop bits, simultaneous parity and framing errors, and a short glitch on RX.

### Regression and coverage

I used `./run_tb.csh -tc test_error_recovery` to isolate the failure scenario, then `./run_all.csh` for the full regression. The simulation scripts also support merging the Xcelium coverage databases for review in IMC.

| Test group | Cases | Passed |
| --- | --- | ---: |
| Bus and registers | AHB protocol, configuration, write/read, status flags | 4/4 |
| Serial traffic | Baud rate, UART modes, concurrent TX/RX, corner data | 4/4 |
| State changes | Enable, reset, error recovery, combined scenarios | 4/4 |

The mode test swept all six legal combinations of parity and stop-bit count. The reset test interrupted the bridge and UART state machines during active transfers, then sent fresh traffic to check recovery.

| Per-test covergroup result | UART modes | Error recovery |
| --- | ---: | ---: |
| Data | 86.90% | 61.51% |
| Status | 42.22% | 93.33% |

The mode sweep exercised more data combinations, while error injection reached more status bins. These percentages come from individual test logs. Averaging them would count overlapping bins twice, so I kept them separate from the regression totals.

All **12 RTL tests passed** with zero scoreboard mismatches or UVM errors. The regression covered AHB protocol handling, register accesses, serial modes, reset, concurrent traffic and error recovery.

| Scoreboard comparison | Matches |
| --- | ---: |
| AHB transactions | 6,844 |
| APB transactions | 6,809 |
| UART TX frames | 96 |
| **Total** | **13,749** |

The UART count covers transmitted frames. RX stimulus feeds the reference model, and its effects are checked on the bus. For example, the error-recovery test recorded 74 AHB and 72 APB matches without sending a TX frame.

## 3. Synthesis and equivalence

I used Genus to read the RTL and SDC, run generic synthesis, map to the 45 nm cell library and optimize the mapped design. The December rerun produced 232 sequential and 456 combinational cells, with **2,375.874 µm²** of cell area. The Genus setup report showed +2,179.9 ps for HCLK and +9,070.1 ps for PCLK, with zero total negative slack.

I used Conformal to check the two transitions in the synthesis flow.

| Comparison | Scope | Result |
| --- | --- | --- |
| RTL to intermediate mapped netlist | Hierarchical, top-level row | 139 equivalent points, including 36 outputs, 101 flip-flops and 2 black-box points |
| Intermediate to final netlist | Flat core | 268 equivalent points, including 36 outputs and 232 flip-flops |

The flat comparison includes all 232 sequential cells from the Genus report. The hierarchical row represents child logic at module boundaries. Adding the two counts would double-count logic.

## 4. Post-synthesis timing

I ran Tempus on the synthesized netlist with HCLK constrained to 10 ns and PCLK to 100 ns. The table shows the minimum reported slack in each group. Positive slack means the evaluated path met the specified requirement.

| Path group | Fast · 1.1 V · 0 °C | Slow · 0.9 V · 125 °C |
| --- | ---: | ---: |
| Input to register, setup | +3.346 ns | +2.129 ns |
| Register to register, setup | +9.171 ns | +7.340 ns |
| Register to output, setup | +5.439 ns | +4.614 ns |
| Input to register, hold | +950 ps | +941 ps |
| Register to register, hold | **−47 ps** | +92 ps |
| Register to output, hold | +579 ps | +921 ps |

The slow corner had the smallest setup margin. The fast corner had **208 failing hold checks**, all in the register-to-register group. The coverage reports also listed 51 untested hold checks and 2 untested setup checks per corner.

### Why the reset path failed hold

I traced the worst reported path from the first reset synchronizer flip-flop to the second, both clocked by PCLK. The fast-corner report gives the following timing budget.

| Quantity | Value |
| --- | ---: |
| Data arrival | 100 ps |
| Library hold requirement | 47 ps |
| Hold uncertainty | 100 ps |
| Required arrival | 147 ps |
| **Hold slack** | **100 − 147 = −47 ps** |

Both flip-flops use the same PCLK edge. Increasing the PCLK period would leave that 47 ps shortfall unchanged. I would first confirm the constraints, then check the path again with a propagated clock and extracted routing delays. Any added delay between synchronizer stages would also need a review of the time available for metastability resolution.

The inter-clock hold exception does not apply to this same-clock path. This check is on the data path between the two stages, separate from asynchronous reset recovery and removal.

## 5. Power estimates

Tempus estimated power on the synthesized design before clock tree insertion and routing.

| Tempus estimate | Fast | Slow |
| --- | ---: | ---: |
| Internal power | 62.85 µW | 40.20 µW |
| Switching power | 39.35 µW | 25.66 µW |
| Leakage power | 0.15 µW | 0.05 µW |
| **Total** | **102.35 µW** | **65.92 µW** |

The fast view estimated more power despite having the better setup margin. The two views change process, voltage and temperature together, so the table cannot isolate the effect of voltage alone. Both used a primary input activity setting of 0.5 and no simulation activity file.

### Scope of the result

The fast-corner hold violation remains open. This project ends at post-synthesis STA. In the [APB–SPI project](./APB-SPI.md#how-the-critical-path-changed), I followed a different hold problem through clock tree synthesis, routing and optimization.

---

[All projects](./README.md) · [UART controller](./UART-Verification.md) · [APB–SPI](./APB-SPI.md)

For questions or source code requests, please contact me at [truongkhaminh2005@gmail.com](mailto:truongkhaminh2005@gmail.com).
