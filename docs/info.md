<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

The circuit is a 4-input, 7-output decoder that displays numbers using a seven-segment display. It works by receiving four binary signals (W, X, Y, and Z), which are processed through a combination of logic gates to generate seven output signals (A, B, C, D, E, F, and G). Each output controls one segment of the display, turning it on or off depending on the input combination. In this way, the circuit converts a binary signal into a visual number representation on the display.

## How to test

To test the circuit, the switches connected to the four inputs (W, X, Y, and Z) must be changed to generate the different binary combinations, from 0000 to 1111. Then, the seven-segment display is observed to check whether the outputs (A, B, C, D, E, F, and G) turn the corresponding segments on or off. LEDs can also be used to visualize the output signals. If each combination produces the expected result, it means the circuit is working correctly.

## External hardware

The external hardware used in this project consists of a seven-segment display, which allows numbers to be visualized through light signals. Switches are also used to control the four binary inputs (W, X, Y, and Z), along with connecting wires and a power supply to operate the circuit.
