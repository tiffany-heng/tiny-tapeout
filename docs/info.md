<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project generates a 640×480 VGA animation based on the “Drop” demo. A sync generator tracks the current pixel position, while a frame counter switches between eight visual scenes, including moving circles, tunnels, fractals, and the “Drop” title. The graphics are calculated as each pixel is drawn. This workshop version does not include the original demo’s music.

## How to test

Open the project in VGA Playground and run it. The display should cycle through the eight scenes. On hardware, connect a TinyVGA PMOD and a VGA monitor, then reset the design by briefly setting rst_n low. The ui_in buttons are unused.

## External hardware

- TinyVGA PMOD
- VGA monitor
