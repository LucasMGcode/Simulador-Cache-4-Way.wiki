# Cache Datapath

The datapath below illustrates the flow of a read operation in the `4-way` set-associative cache.

**Visual Representation:**
-   Editable SVG in Inkscape: [`assets/cache4way_datapath.svg`](https://github.com/LucasMGcode/Simulador-Cache-4-Way/blob/main/assets/cache4way_datapath.svg).
-   Documentation for dynamic markers: [`Inkscape-Drawing`](../Development-Notes/Inkscape-Drawing).

```mermaid
flowchart LR
    A[Address] --> SPLIT[Split fields]
    SPLIT --> TAG[tag]
    SPLIT --> LINE[line]
    SPLIT --> BLK[block offset]

    TAG --> C0[Comparator way0]
    TAG --> C1[Comparator way1]
    TAG --> C2[Comparator way2]
    TAG --> C3[Comparator way3]

    LINE --> T0[Tag way0]
    LINE --> T1[Tag way1]
    LINE --> T2[Tag way2]
    LINE --> T3[Tag way3]
    LINE --> V0[Valid way0]
    LINE --> V1[Valid way1]
    LINE --> V2[Valid way2]
    LINE --> V3[Valid way3]
    LINE --> D0[Data way0]
    LINE --> D1[Data way1]
    LINE --> D2[Data way2]
    LINE --> D3[Data way3]
    LINE --> LRU[LRU per line]

    T0 --> C0
    T1 --> C1
    T2 --> C2
    T3 --> C3
    V0 --> H0[hit0]
    V1 --> H1[hit1]
    V2 --> H2[hit2]
    V3 --> H3[hit3]
    C0 --> H0
    C1 --> H1
    C2 --> H2
    C3 --> H3

    H0 --> ENC[Hit Encoder]
    H1 --> ENC
    H2 --> ENC
    H3 --> ENC
    ENC --> SEL[Selected Way]

    BLK --> D0
    BLK --> D1
    BLK --> D2
    BLK --> D3
    D0 --> MUX[Mux 4:1]
    D1 --> MUX
    D2 --> MUX
    D3 --> MUX
    SEL --> MUX
    MUX --> OUT[Output Data]

    ENC --> FSM[Main FSM]
    LRU --> FSM
    FSM --> DEC[Decoder 2:4]
    FSM --> RAM[RAM]
    RAM --> D0
    RAM --> D1
    RAM --> D2
    RAM --> D3
    DEC --> D0
    DEC --> D1
    DEC --> D2
    DEC --> D3
    FSM --> LRU
```

### Hit Flow

1.  The incoming address is split into `tag`, `line`, and `block offset` fields.
2.  The `line` field selects a specific set, and its corresponding position in each of the four ways is accessed.
3.  The `tag` from the address is compared in parallel with the stored tags in all four ways.
4.  `hit_bits[i] = comparator[i] & valid[i]` determines if a hit occurred in each way.
5.  A hit encoder identifies the way that resulted in a `hit`.
6.  A 4:1 multiplexer selects the data from the chosen way.
7.  The LRU policy is updated for the accessed way.

### Miss Flow

1.  The FSM detects that no `hit_bit` is active, indicating a cache `miss`.
2.  The cache first attempts to select an invalid way, if available.
3.  If all ways are valid, the cache selects the way with the highest LRU age (least recently used) for replacement.
4.  The main RAM provides all bytes of the requested block.
5.  The cache writes the new data, tag, valid bit, and updates the LRU metadata for the selected way.
