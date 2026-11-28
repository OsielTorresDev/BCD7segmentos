## How it works

This combinational circuit decodes a four-bit BCD digit on `ui_in[3:0]`. Bit 0 has weight 1 and bit 3 has weight 8. Outputs `uo_out[0]` through `uo_out[6]` drive segments A through G, respectively. The outputs are active high. For input codes 10 through 15, all segments are off. `uo_out[7]` is held low; the decimal point is unused. The upper four dedicated inputs, the bidirectional pins, the clock and reset are unused.

## How to test

In Wokwi, start the simulation and use DIP switches 1 through 4 for input weights 1, 2, 4 and 8. Apply the codes below. Hex values represent the complete byte `uo_out[7:0]`.

| BCD (MSB first) | Expected output |
| --- | --- |
| `0000` | `0x3F` |
| `0001` | `0x06` |
| `0010` | `0x5B` |
| `0011` | `0x4F` |
| `0100` | `0x66` |
| `0101` | `0x6D` |
| `0110` | `0x7D` |
| `0111` | `0x07` |
| `1000` | `0x7F` |
| `1001` | `0x6F` |
| `1010` | `0x00` |
| `1011` | `0x00` |
| `1100` | `0x00` |
| `1101` | `0x00` |
| `1110` | `0x00` |
| `1111` | `0x00` |

## External hardware

Use a common-cathode seven-segment display and a current-limiting resistor on each connected segment. Use a buffer if the display current exceeds the board's GPIO rating. Provide four switches or other compatible digital sources with defined high and low levels and a shared ground.
