# Kha Minh Truong

I’m a final-year **Computer Engineering** student at **Can Tho University**. I’ve completed my coursework and graduation thesis. I’m now seeking a **Physical Design internship** as part of my degree and expect to graduate in 2027.

My main interests are static timing analysis and physical implementation. I also work on design verification, especially when a test passes but leaves part of the design unchecked.

## From RTL to post-route timing

For my team’s graduation thesis, we built a dual-clock **AHB-Lite to APB subsystem with an SPI master**. I ran our team’s Tcl scripts for synthesis in Cadence Genus and for placement, clock tree synthesis (CTS) and routing in Innovus.

| Engineering question | What I checked |
| --- | --- |
| How did I check hold timing after CTS? | I traced the violations to the SPI output paths, reviewed their output delay constraints and confirmed that post-CTS hold optimization cleared them. |
| Why check timing again after routing? | New hold and maximum transition violations appeared once the nets were routed. I verified in Innovus that post-route optimization fixed both. |
| Which timing checks actually ran? | I compared the timing summary with the analysis coverage report in Tempus to separate passing checks from untested ones. |
| Why did cell area increase? | I compared power, performance and area (PPA) reports across stages and traced the increase to clock buffers and timing fixes. |

I also compared gate-level simulations with minimum and maximum SDF delays. The host read the same status value in both runs, even though the data arrived at different times.

## Debugging a gap in UVM coverage

One register error case stayed uncovered. I traced the transaction through the AHB-Lite to APB bridge and found that the bridge rejected misaligned accesses before they reached the register block. More random traffic through that bridge would miss the same case. To exercise the register block’s own error response, the test needed to drive APB directly.

My verification work included SystemVerilog, UVM, assertions (SVA), functional coverage and waveform analysis in SimVision.

## Peer tutoring

In an APB–UART project, I walked classmates through register writes to configure UART bit timing and reads to interpret status flags.

[Contact me on LinkedIn](https://www.linkedin.com/in/kha-minh-truong-90bb39289/) for a technical walkthrough. The team’s source code is private.
