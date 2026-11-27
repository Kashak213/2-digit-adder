<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

The 2-Digit Keypad Adding Calculator lets you press numbers from 0 to 9 and keeps a running sum from 00 to 99. Each button press sends a 4-bit binary number into inputs 0 through 3 and triggers input 4. Inside the chip, an edge detector makes sure each press only adds once, a 4-bit adder with decimal correction updates the ones digit, and a counter increments the tens digit whenever the ones digit passes 9. The chip outputs the ones digit on outputs 0 through 3 and the tens digit on outputs 4 through 7.

## How to test

Run the clock at 100 Hz and press the red CLR button to reset the display to 00. Press any number button from 0 to 9 to add it to the total on the two 7-segment displays. For example, pressing 7, then 8, then 9 should show 07, 15, and 24. Press CLR at any time to go back to 00.

## External hardware

0 to 9 keypad buttons and a CLR reset button

2 seven-segment displays (for the tens and ones digits)

Pull-up resistors and wires for connecting the buttons and displays

The calculator logic (edge detector, adder, BCD correction, and registers) is printed on the chip
