# Digital Frequency Counter

**A DIY digital frequency counter designed, developed and fabricated using discrete logic ICs and timer circuits.**

![Final Project](images/Frequency_counter_working.jpg)

## Overview

This project involves the design and development of a digital frequency counter capable of measuring the frequency of an input signal and displaying the result using seven-segment displays.

The counter was developed from an initial breadboard prototype into a custom-fabricated PCB.

## Hardware Architecture

The project uses the following integrated circuits:

| IC | Function |
|---|---|
| NE555 | Clock generation |
| LM393 | Input signal conditioning |
| CD4093 | Logic and control |
| CD4026 | Decade counting and display driving |
| CD4060 | Timing and frequency division |

## Development Process

### 1. Breadboard Prototype

![Prototype](images/Prototype.jpg)

Initial circuit development and testing.

### 2. PCB Design

![PCB Design](images/PCB_layout.png)

PCB layout and routing using KiCad.

### 3. PCB Fabrication

![PCB Fabrication](images/Toner_Transfer.png)
![PCB Fabrication](images/Etching.png)
![PCB Fabrication](images/Soldering.png)
![PCB Fabrication](images/Drilling.png)

PCB fabrication, drilling and soldering.

### 4. Final Assembly

![Final Build](images/Final_PCB.jpg)
![Final Build](images/Back_Side_of_the_board.jpg)

The completed frequency counter.

## Design Files

The KiCad project files are available in the `hardware/` directory.

- Schematic: `.kicad_sch`
- PCB layout: `.kicad_pcb`
- Project configuration: `.kicad_pro`

## Challenges and Learning

This project provided practical experience in:

- Digital electronics.
- Comparator-based signal conditioning.
- Timer and counter circuits.
- PCB design using KiCad.
- PCB fabrication and soldering.
- Hardware debugging using an oscilloscope and multimeter.

## Future Improvements

- Improve measurement accuracy.
- Extend the measurable frequency range.
- Improve input signal conditioning.
- Develop a more compact PCB.

## Author

Designed, developed and assembled as a personal electronics engineering project.
