[All projects](./README.md) / APB–UART

# APB subsystem with a UART

*Individual project · June – September 2026 · RTL verification, logic synthesis and STA*

I integrated a UART with a 100 MHz AHB host through a 10 MHz APB interface. Software can set the baud rate and frame format, send a byte and read back received data and error flags. The bridge uses a request/acknowledgment handshake to carry each transfer across the clock domains.

I wanted to check what the host would see if the UART rejected a frame. The [standalone UART test](./UART-Verification.md) had already exposed a case where an error pulse could hide an invalid buffer write.

```mermaid
flowchart LR
    H["AHB host"] <-->|"HCLK 100 MHz"| B["AHB to APB bridge"]
    B <-->|"PCLK 10 MHz"| R["Data, control and status"]
    R <--> U["UART TX and RX"]
    U <-->|"Serial lines"| P["External peer"]
```

## Following a framing error from RX to the host

I used SystemVerilog and UVM in Cadence Xcelium. A virtual sequence coordinated the AHB master and the UART driver. The reference model predicted register contents and bus responses from the serial samples. A scoreboard compared those predictions against the AHB and APB monitors and checked outgoing UART frames.

One sequence in `test_error_recovery` exercised both rejection and recovery.

| Step | Stimulus | What I checked |
| --- | --- | --- |
| 1 | Send `0xCD` with stop bits `0, 1` | RX remembers the first error through the second sample and suppresses the buffer write. |
| 2 | Poll `STATUS` and read `RX_DATA` | The host sees the framing flag and the bridge returns its framing-error response on the data read. |
| 3 | Send `0x34` with two valid stop bits | The next read returns `0x34` without a framing error. |

The poll finishes on data valid **or** an error flag. Waiting for data valid alone would time out when the receiver correctly drops a frame. The same test also exercised a bad second stop bit, two bad stop bits, simultaneous parity and framing errors, and a short glitch on RX.

## Regression and equivalence

All **12 RTL tests passed** with zero scoreboard mismatches or UVM errors. The regression covered AHB protocol handling, register accesses, serial modes, reset, concurrent traffic and error recovery.

| Scoreboard comparison | Matches |
| --- | ---: |
| AHB transactions | 6,844 |
| APB transactions | 6,809 |
| UART TX frames | 96 |
| **Total** | **13,749** |

The UART count covers transmitted frames. RX stimulus feeds the reference model, and its effects are checked on the bus. For example, the error-recovery test recorded 74 AHB and 72 APB matches without sending a TX frame.

I reviewed clock-domain crossings reported by Cadence HAL, synthesized the design in Genus and checked equivalence in Conformal. The December 2026 rerun reported **139 equivalent compare points** in the final comparison, with zero differences or aborts. The timing and power figures below come from that rerun.

## Timing across process, voltage and temperature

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

The first flip-flop launched data on the same clock edge used for the hold check. Increasing the PCLK period would leave that 47 ps shortfall unchanged. I would first confirm the constraints, then check the path again with a propagated clock and extracted routing delays. Any added delay between synchronizer stages would also need a review of the time available for metastability resolution.

## Area and power

Genus reported **688 cells** and **2,375.874 µm²** of cell area. This excludes routed interconnect and the physical overhead of a clock tree.

| Tempus estimate | Fast | Slow |
| --- | ---: | ---: |
| Internal power | 62.85 µW | 40.20 µW |
| Switching power | 39.35 µW | 25.66 µW |
| Leakage power | 0.15 µW | 0.05 µW |
| **Total** | **102.35 µW** | **65.92 µW** |

The fast view estimated more power despite having the better setup margin. The two views change process, voltage and temperature together, so the table cannot isolate the effect of voltage alone. Both used a primary input activity setting of 0.5 and no simulation activity file.

## Next check

The fast-corner hold violation remains open at the synthesis stage. In the [APB–SPI project](./APB-SPI.md#how-the-critical-path-changed), I followed a different hold problem through clock tree synthesis, routing and optimization.

---

[All projects](./README.md) · [UART controller](./UART-Verification.md) · [APB–SPI](./APB-SPI.md)

For questions or source code requests, please contact me at [truongkhaminh2005@gmail.com](mailto:truongkhaminh2005@gmail.com).
