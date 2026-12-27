[Portfolio](./README.md) / APB–SPI

# APB–SPI subsystem from RTL to GDSII

**September – December 2026 · Can Tho University · Team of three · Cadence GPDK 45 nm**

Our subsystem lets a processor on a 100 MHz AHB-Lite bus control an SPI peripheral through a 10 MHz APB register interface. The SPI master supports all four clock modes, 8-, 16- and 32-bit words, and transfers of up to 16 words per frame.

**My role** was physical implementation and static timing analysis. I synthesized the RTL in Genus, wrote Tcl scripts for Innovus on Linux, and checked the layout and timing reports after each stage. I also contributed to the verification plan, assertions and test sequences.

| Result | What I checked |
| --- | --- |
| +611 ps setup, +2 ps hold | Critical paths in Tempus with extracted parasitics |
| 19/19 tests passed in each SDF run | Post-route gate-level simulation at minimum and maximum delays |
| 14,996 µm² of core cells | Change in cell area from synthesis to routing |
| DRC passed and LVS matched | Pegasus results for the final layout |

## Architecture

```mermaid
flowchart LR
    H["AHB-Lite host"] <-->|"100 MHz"| B["Dual-clock bridge"]
    B <-->|"APB 10 MHz"| R["Control and status registers"]
    R <-->|"Data and control"| S["SPI master"]
    S <-->|"SPI"| D["External device"]
```

The bridge transfers requests and acknowledgments between the clock domains. The register block holds the configuration and reports completion and error status. A software-visible read therefore exercises the bridge as well as the peripheral. I used that end-to-end path again during gate-level simulation.

## Implementation and timing

My Innovus flow covered design import, floorplanning and I/O pad placement, power planning, standard cell placement, clock tree synthesis (CTS), routing and export. I checked setup and hold at each stage where the clock model supported the check.

### How the critical path changed

The four hold violations after CTS were on SPI outputs. I reviewed the output delay constraints, checked the results of hold optimization, and repeated STA after routing. One output then missed its hold requirement by 4 ps.

| Innovus stage | Worst setup slack | Worst hold slack | Failing hold paths |
| --- | ---: | ---: | ---: |
| After CTS | +670 ps | −1,073 ps | 4 |
| After hold optimization | +700 ps | +2 ps | 0 |
| After routing | +614 ps | −4 ps | 1 |
| After post-route optimization | +613 ps | +2 ps | 0 |

**The chip-select path recovered 20 ps.** On the rising transition of `CS_n`, the required time stayed at 2.050 ns. The arrival time moved from 2.046 ns to 2.066 ns, taking that path from **−4 ps to +16 ps**.

The design-wide minimum improved by only 6 ps because another path became critical. The two flip-flops in the acknowledgment synchronizer had just **+2 ps** of hold slack. Looking only at the two worst-slack values would have hidden the change in endpoint.

### Independent timing check in Tempus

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

Clock tree buffers and timing fixes added cells during implementation. I compared the same core hierarchy at both stages to keep the I/O pad ring out of the area comparison. The 100 MHz and 10 MHz clocks were the design targets. I did not run a maximum-frequency sweep.

### Why the power reports differ

| Estimated power | Innovus | Tempus |
| --- | ---: | ---: |
| Internal | 88.80 µW | 95.18 µW |
| Switching | 297.22 µW | 165.24 µW |
| Leakage | 0.33 µW | 0.33 µW |
| **Total** | **386.36 µW** | **260.75 µW** |

Switching accounts for most of the gap. Innovus reports a separate 2.5 V I/O rail contributing about 142 µW, while the Tempus rail summary lists a single 0.9 V supply. Both estimates use assumed activity. A meaningful comparison would require matching supply coverage, loads and switching stimulus across tools. The difference between the totals does not establish a power saving.

## Verification and remaining checks

- **RTL and gate-level simulation.** The RTL runs passed 22 block tests and 19 system tests. I compared the system tests after routing with SDF MIN and MAX. In one status read, the bus returned the same value after 0.99 ns and 2.97 ns respectively.
- **STA coverage.** Tempus evaluated 10,971 of 11,386 checks with zero reported violations. The 415 untested checks included 358 pulse-width, 47 hold, 2 setup and 8 recovery/removal checks. I would review their constraints and exceptions before closing coverage.
- **Clock quality.** PCLK skew measured 15 ps. HCLK skew measured 58 ps against a 50 ps target. This remains an implementation issue even with positive setup and hold slack.

The project used an academic process kit. Crosstalk, IR drop and metal density were outside the completed checks.

---

[All projects](./README.md)
