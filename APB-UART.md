[Portfolio](./README.md) / APB–UART

# APB–UART integration and timing analysis

**June – September 2026 · Individual project · RTL through post-synthesis STA**

I built a memory-mapped UART subsystem so a processor could configure serial transfers and read data and error flags through a bus interface. My main question was whether the bus, clock crossing and UART agreed on the outcome of a transaction, including when the incoming frame was invalid.

**Results** — 12/12 RTL tests passed. Conformal reported equivalent logic at 139 compare points. At the fast corner, the path between the two stages of the APB reset synchronizer missed its hold requirement by **47 ps**.

## From a bus write to a serial transfer

```mermaid
flowchart LR
    H["AHB host"] <-->|"HCLK 100 MHz"| B["AHB to APB bridge"]
    B <-->|"PCLK 10 MHz"| R["Data, control and status"]
    R <--> U["UART TX and RX"]
    U <-->|"Serial lines"| P["External peer"]
```

The bridge uses synchronized request and acknowledgment signals to move transactions across two clock domains. I reviewed the clock crossings flagged by Cadence HAL and checked how reset was released in each domain.

In a standalone UART test, I could drive a serial frame and inspect the receiver directly. Here I also had to check how software would see that frame. For example, an error test starts at the serial input and ends with a bus read of the status register.

## Verification results

| Question | Test or tool | Result |
| --- | --- | --- |
| Do register accesses and protocol responses behave as expected? | AHB protocol, configuration, read/write and status tests | 4/4 passed |
| Do serial transfers work across modes and data patterns? | Baud rate, UART modes, concurrent traffic and corner data | 4/4 passed |
| Can the subsystem recover after a state change or error? | Reset, enable, error recovery and combined scenarios | 4/4 passed |
| Did synthesis preserve the logic? | Genus synthesis and Conformal equivalence checking | 139 compare points, 0 differences, 0 aborts |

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

The data arrived too early for the modeled hold check. A longer PCLK period would not change this same-edge requirement. I would first confirm the constraints, then check the path again with a propagated clock and extracted routing delays. Any added delay between synchronizer stages would also need a review of the time available for metastability resolution.

## Area and power

Genus reported **688 cells** and **2,375.874 µm²** of cell area. This excludes routed interconnect and the physical overhead of a clock tree.

| Tempus estimate | Fast | Slow |
| --- | ---: | ---: |
| Internal power | 62.85 µW | 40.20 µW |
| Switching power | 39.35 µW | 25.66 µW |
| Leakage power | 0.15 µW | 0.05 µW |
| **Total** | **102.35 µW** | **65.92 µW** |

The fast view estimated more power despite having the better setup margin. The two views change process, voltage and temperature together, so the table cannot isolate the effect of voltage alone. Both used a primary input activity setting of 0.5 and no simulation activity file.

## Scope

These figures come from the December rerun of the individual project. The flow stops at post-synthesis analysis. The hold result remains open. For a routed example, see how I investigated a different hold path in the [APB–SPI implementation](./APB-SPI.md).

---

[All projects](./README.md)
