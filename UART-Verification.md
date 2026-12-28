[All projects](./README.md) / UART controller

# UART controller verification

*Individual project · SiBridges Basic Design Verification · May 2026*

The UART converts parallel bytes to serial frames on TX and reconstructs bytes on RX. Each frame has a start bit, eight data bits, optional parity and one or two stop bits. The host sets the baud rate and can enable TX and RX independently.

I built a class-based SystemVerilog testbench to check data integrity, error reporting and the handshake between the receiver and the host. **I found a case where the receiver raised a framing error and still accepted the frame.**

## Testbench

The simulation script compiles the controller and testbench with Synopsys VCS.

```mermaid
flowchart TD
    G["Generator"] -->|Mailbox| D["Driver"]
    D --> I["UART interface"]
    I <--> U["UART controller"]
    I --> M["Monitor"]
    M -->|Mailbox| S["Scoreboard"]
    I --> C["Assertions and functional coverage"]
```

- **Stimulus.** I randomized payloads and varied the baud rate, parity and frame format. I also exercised reset, disabled channels, loopback and simultaneous TX/RX traffic. The serial driver could force either stop bit low independently.
- **Checking.** The scoreboard tracked expected TX and RX bytes in separate queues. SystemVerilog assertions checked when `o_data_valid` could rise, how long it had to stay high and when `o_frame_err` could clear.
- **Coverage.** I reviewed the crosses in Cadence IMC for baud rate, parity and frame format, and for frame mode, error flags and data valid.

## Why the receiver accepted a bad frame

A normal loopback sends two high stop bits. To test how RX handles a partial framing error, I disabled parity and varied the two samples independently. The table shows the **serial levels at the receiver**, with the first sample on the left.

| First stop | Second stop | Expected action | Action from the RTL with an empty buffer |
| :---: | :---: | --- | --- |
| 1 | 1 | Accept | Accept |
| **0** | **1** | **Reject** | **Accept and clear the error** |
| 1 | 0 | Reject | Reject |
| 0 | 0 | Reject | Reject |

The test attempts a read after a malformed frame without waiting indefinitely for `o_data_valid`. A correct receiver can discard that frame without ever raising the signal.

### The failing sequence

1. The receiver samples the first stop bit low and raises `o_frame_err`.
2. It samples the second stop bit high. In two-stop-bit mode, the buffer write decision depends only on this final sample.
3. With space in the buffer, the receiver stores the byte, asserts `o_data_valid` and clears the error.

This is why I checked both the error flag and the buffer write. A check for an error pulse alone would miss the invalid byte reaching the host.

## Checking the same case at subsystem level

The [APB–UART receiver](./APB-UART.md#following-a-framing-error-from-rx-to-the-host) retains the first error until the final sample. Its UVM test sends a malformed frame followed by a valid one and checks the bus response to each. Those results apply to the integrated design. The standalone testbench documents the original failure.

---

[All projects](./README.md) · [APB–UART](./APB-UART.md) · [APB–SPI](./APB-SPI.md)

For questions or source code requests, please contact me at [truongkhaminh2005@gmail.com](mailto:truongkhaminh2005@gmail.com).
