# 2-Digit Keypad Adding Calculator

A Tapeout digital logic project by Michael Vert and Aniket Dixit.

Wokwi Project: https://wokwi.com/projects/481734548627973121

3D Chip Layout (GDS Viewer): https://gds-viewer.tinytapeout.com/?pdk=sky130A&model=https%3A%2F%2Fkashak213.github.io%2F2-digit-adder%2F%2Ftinytapeout.oas

## Overview

The 2-Digit Keypad Adding Calculator is a decimal adding chip designed at the gate level in Wokwi for silicon fabrication through Tiny Tapeout. It lets you press digits from 1 to 8 on a keypad and keeps a running sum from 00 to 99 across two 7-segment displays, with a clear button to reset the total back to 00.

## Circuit Design

All of the logic is built inside the chip and runs on a 100 Hz clock. When you press a button from 1 to 8 on inputs ui[0] through ui[7], an internal encoder converts it into a 4-bit binary number and triggers a key-pressed signal. A pair of flip-flops detects the start of each press so holding a button down only adds the number once. A 4-bit adder adds the new digit to the stored ones digit, and if the total reaches 10 or more, a decimal correction stage wraps the ones digit back into 0 through 9 and sends a carry to a tens counter. Both digits are saved in flip-flop registers that reset to 00 when the clear button (rst_n) is pressed. Finally, two built-in 7-segment decoders drive the ones display on uo[0] through uo[6] and the tens display on uio[0] through uio[6].

## Pinout

ui[0] to ui[7]: Keypad Buttons 1 through 8 (active low)

uo[0] to uo[6]: Ones 7-Segment Display (Segments A through G)

uio[0] to uio[6]: Tens 7-Segment Display (Segments A through G, configured as outputs)

clk: 100 Hz System Clock

rst_n: Clear Button (active low, resets total to 00)

## Testing

Open the Wokwi project link above and start the simulation. Press the red CLR button (or key C) to reset the two 7-segment displays to 00. Click any blue number button from 1 to 8 (or press keys 1 through 8 on your keyboard) and confirm that the running total updates on the displays. For example, pressing 7, then 8, then 6 should display 07, 15, and 21. Pressing CLR at any time resets the total back to 00.

## Repository Files

info.yaml contains the Tiny Tapeout project metadata, Wokwi ID, clock frequency, and pinout configuration.

docs/info.md contains the project datasheet documentation.
