[All projects](./README.md) / UART controller

# UART controller verification

*Individual project · SiBridges Basic Design Verification · May 2026*

The UART converts parallel bytes to serial frames on TX and reconstructs bytes on RX. Each frame has a start bit, eight data bits, optional parity and one or two stop bits. The host sets the baud rate and can enable TX and RX independently.

I built a class-based SystemVerilog testbench to check data integrity, error reporting and the handshake between the receiver and the host. **I found a case where the receiver raised a framing error and still accepted the frame.**

## 1. Design behavior

The baud generator produces eight RX ticks for each TX bit period. A two-flop synchronizer samples the incoming line. The receiver looks for a falling edge and checks the start bit near its midpoint before collecting data. The host can read a buffered byte using a valid/ready handshake.

The key question was whether the error flags and the buffer agreed about the **same frame**. With two stop bits, the first can fail before the receiver reaches the point where it writes a byte to the buffer.

## 2. Verification method

I used a generator, driver, monitor and scoreboard around a shared virtual interface. The VCS run script compiles the controller and testbench. A compile-time `TESTCASE` selection determines which test class runs.

```mermaid
flowchart TD
    G["Generator"] -->|Mailbox| D["Driver"]
    D --> I["UART interface"]
    I <--> U["UART controller"]
    I --> M["Monitor"]
    M -->|Mailbox| S["Scoreboard"]
    I --> C["Assertions and functional coverage"]
```

I used directed error patterns with randomized payloads and reviewed functional coverage in Cadence IMC.

| Step | What I checked |
| --- | --- |
| Establish a baseline | Reset the controller, set the divider and frame format, then check normal TX, RX and loopback traffic. |
| Vary the stimulus | Change the parity and stop-bit count, run TX and RX concurrently and inject errors directly on the RX line. |
| Compare transactions | Reconstruct bytes at the monitor. Keep expected TX and RX data separate so simultaneous traffic can progress independently. |
| Check timing | Use 16 SVA checks for reset, enable controls, data acceptance, valid/ready timing and error flags. |
| Review coverage | Inspect frame format against baud rate and parity, then look for combinations of error flags and data valid in two-stop-bit mode. |

## 3. Framing failure

### Why the receiver accepted a bad frame

A normal loopback sends two high stop bits. To test how RX handles a partial framing error, I disabled parity and varied the two samples independently. The table shows the **serial levels at the receiver**, with the first sample on the left.

| First stop | Second stop | Expected action | Action from the RTL with an empty buffer |
| :---: | :---: | --- | --- |
| 1 | 1 | Accept | Accept |
| **0** | **1** | **Reject** | **Accept and clear the error** |
| 1 | 0 | Reject | Reject |
| 0 | 0 | Reject | Reject |

### The failing sequence

1. The receiver samples the first stop bit low and raises `o_frame_err`.
2. It samples the second stop bit high. In two-stop-bit mode, the buffer write decision depends only on this final sample.
3. With space in the buffer, the receiver stores the byte, asserts `o_data_valid` and clears the error.

This is why I checked both the error flag and the buffer write. A check for an error pulse alone would miss the invalid byte reaching the host.

### Reproducing the edge case

I selected `test_frame_err_2_stop_bit` to exercise two stop bits with parity disabled. It cycles through four error masks and repeats each selected mask three times with randomized data. For a valid frame, the driver waits for data valid. On an injected framing error, it attempts a read without that wait.

I used the `FRAME_ERR_NO_LOW_CHK` and `VALID_NO_RISE_ERR_CHK` assertions to separate two questions. Does the error indication persist, and does the receiver expose a new byte? The first-stop-only case is especially useful because the second sample looks completely valid.

## 4. Checking the same case at subsystem level

The [APB–UART receiver](./APB-UART.md#following-a-framing-error-from-rx-to-the-host) retains the first error until the final sample. Its UVM test sends a malformed frame followed by a valid one and checks the bus response to each. Those results apply to the integrated design. The standalone testbench documents the original failure.

---

[All projects](./README.md) · [APB–UART](./APB-UART.md) · [APB–SPI](./APB-SPI.md)

For questions or source code requests, please contact me at [truongkhaminh2005@gmail.com](mailto:truongkhaminh2005@gmail.com).
