# Block Counter

The `block_counter` module is a simple synchronous counter used primarily during the `FILL_BLOCK` state of the FSM. Its purpose is to generate sequential block offsets to read/write data from/to the main RAM or cache data arrays.

## Parameters

| Parameter | Description |
|---|---|
| `BLOCK_BITS` | Number of bits required to represent the block offset. |
| `BLOCK_SIZE` | The total size of a block in terms of addressable units (e.g., bytes). |

## Ports

| Port | Type | Description |
|---|---|---|
| `clk` | Input | Clock signal. |
| `reset` | Input | Asynchronous reset signal. When high, `out` is reset to 0. |
| `enable` | Input | When high, the counter increments on the positive edge of `clk`. |
| `out` | Output (`reg`) | The current count, representing the block offset. |
| `done` | Output | Active when the counter reaches `BLOCK_SIZE - 1`, indicating the end of a block transfer. |

## Functionality

-   The counter is reset to 0 when `reset` is high.
-   It increments its `out` value on the positive edge of `clk` when `enable` is high.
-   The `done` signal becomes active when `out` equals `BLOCK_SIZE - 1`, signifying that all elements within a block have been processed (e.g., read from RAM or written to cache).
