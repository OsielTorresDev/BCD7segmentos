<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This circuit converts a Binary-Coded Decimal (BCD) input into the signals needed to display a decimal digit on a seven-segment display.

BCD uses four bits with weights of 8, 4, 2, and 1. Input combinations from 0000 to 1001 represent decimal digits 0 through 9. The decoder activates the segments required to form each digit.

The inputs are labeled A0 through A7, and the outputs are labeled SUM0 through SUM7. Refer to the RTL source code for the assignment of the four BCD input bits, the mapping of outputs to segments a through g, and whether the outputs are active-high or active-low.

Any decimal-point output or unused signals must follow the assignments defined in the RTL.

Input combinations from 1010 to 1111 are invalid BCD codes. Their output patterns depend on the implemented logic; do not assume that they turn off the display unless the RTL explicitly defines this behavior.

## How to test

Check the RTL for the BCD input assignment, bit order, segment mapping, and output polarity.

Connect four switches to the assigned BCD inputs. Ensure that each input has a defined logic level compatible with the board.

Connect a compatible seven-segment display to the assigned outputs through individual current-limiting resistors.

Apply each valid BCD combination, written from the most significant bit to the least significant bit:
- 0000 → 0
- 0001 → 1
- 0010 → 2
- Continue through 1001 → 9.

Verify that each displayed digit has the correct segments illuminated. For example, digit 1 uses segments b and c, while digit 8 uses all seven segments.

Apply inputs from 1010 to 1111 and verify that the outputs match the behavior defined in the RTL.

## External hardware

The following components are required:
- A seven-segment display, either common-cathode or common-anode, compatible with the output polarity.
- One current-limiting resistor per connected segment, including the decimal point if used. Select resistor values according to the supply voltage, LED forward voltage, and permitted output current.
- Four switches or digital input signals to provide the BCD code.
- Connecting wires and a shared ground reference.
Connect each assigned segment output to its corresponding display segment through a separate resistor. Connect the display’s common terminal to ground for a common-cathode display or to the compatible supply voltage for a common-anode display.

Use an external driver stage if the display requires more current than the outputs can provide.

The bidirectional pins are unused and should remain unconnected.
