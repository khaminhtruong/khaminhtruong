[Portfolio](./README.md) / UART verification

# UART receiver verification in SystemVerilog

**May 2026 · SiBridges Basic Design Verification · Individual project**

I built a class-based testbench for a UART controller. The transmitter serializes bytes and the receiver reconstructs them, checks parity and framing, and tells the host when a byte is ready to read. I tested reset, enable and disable behavior, baud rate selection, parity, framing and concurrent transmit and receive traffic.

**The most useful failure came from changing one bit.** In two-stop-bit mode, a frame with a bad first stop bit and a good second stop bit could still reach the receive buffer. A nominal loopback test would miss this case.

## Testbench architecture

```mermaid
flowchart LR
    G["Generator"] -->|"Transactions"| D["Driver"]
    D --> I["UART interface"]
    I <--> U["UART controller"]
    I --> M["Monitor"]
    M --> S["Scoreboard"]
    I --> C["Coverage and SVA"]
```

I used mailboxes between the generator and driver, and between the monitor and scoreboard. The scoreboard keeps transmit and receive data in separate queues. Assertions check the timing of status signals, including whether a frame error can cause a new data-valid indication.

## Isolating the framing bug

I configured the receiver for two stop bits with parity disabled. A stop bit should sample high. I varied the two samples independently, using a valid frame as the control.

| First sample | Second sample | Expected behavior | Purpose |
| :---: | :---: | --- | --- |
| 1 | 1 | Accept the byte | Establish normal reception |
| **0** | **1** | **Flag an error and discard the byte** | **Expose acceptance after an earlier error** |
| 1 | 0 | Flag an error and discard the byte | Isolate the final sample |
| 0 | 0 | Flag an error and discard the byte | Exercise both error conditions |

For malformed frames, the test attempts a read without waiting indefinitely for data valid. A receiver that correctly rejects the frame may never assert it.

### What happened in the failing case

```mermaid
sequenceDiagram
    participant Driver
    participant RX as Receiver
    participant Host
    Driver->>RX: First stop bit is low
    RX->>RX: Detect framing error
    Driver->>RX: Second stop bit is high
    RX->>RX: Accept frame and clear error
    RX-->>Host: Data valid rises if buffer was empty
```

I traced the problem to the decision to commit the byte. In two-stop-bit mode, the receiver checked the second sample without qualifying it against the first error. With an empty buffer, the final high sample could both clear the error and make the byte readable.

A check that looked only for a framing error pulse could therefore pass while the receiver still exposed a corrupted byte. I checked both the error indication and the absence of a new valid byte.

## Coverage and follow-up

I reviewed functional coverage in Cadence IMC, including crosses for baud rate, parity and frame format, and for frame mode, error flags and data valid. The four directed cases above identify which stop bit was corrupted. The coverage crosses describe the receiver's response.

**Proposed fix.** Retain the framing error until the end of the frame and allow a buffer write only if both samples are valid. I would rerun all four combinations, then send a valid frame immediately after each malformed one to check that the receiver recovers. A corrected RTL regression is outside the results reported here.

---

[All projects](./README.md) · [UART integration and timing analysis](./APB-UART.md)
