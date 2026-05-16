# Main FSM (Finite State Machine)

The main FSM controls the lifecycle of a read access in the `4-way` cache. Its responsibilities include tag comparison, hit detection, miss handling, block fetching from RAM, and updating metadata.

## States

| State | Purpose |
|---|---|
| `COMPARE` | Compares the incoming tag against the four stored tags for the selected line and computes `hit_bits`. |
| `HIT` | Returns the requested byte, asserts `done`, and updates LRU. |
| `MISS` | Selects an invalid way; if all ways are valid, selects the way with `LRU = 3` (least recently used). |
| `FILL_BLOCK` | Copies every byte in the block from RAM to the selected way. |
| `UPDATE_TAG` | Writes the tag, marks the way as valid, updates LRU, and asserts `done`. |

## Main Signals

| Signal | Active when | Role |
|---|---|---|
| `fill_active` | `FILL_BLOCK` | Enables writes to the data array. |
| `write_tag_valid` | `UPDATE_TAG` | Writes the selected way's tag and valid bit. |
| `update_lru` | `HIT` or `UPDATE_TAG` | Updates LRU ages. |
| `done` | `HIT` or `UPDATE_TAG` | Indicates that output data is available. |
| `use_counter_addr` | `FILL_BLOCK` | Uses the block counter as the block offset. |
| `counter_reset` | outside `FILL_BLOCK` | Keeps the block counter reset. |

## Logical Flow

The FSM transitions between states as follows:

```text
COMPARE -> HIT -> COMPARE
COMPARE -> MISS -> FILL_BLOCK -> UPDATE_TAG -> COMPARE
```