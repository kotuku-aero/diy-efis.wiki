Welcome to the DIY-EFIS source code repository.

The goal of DIY-EFIS is to provide a reference implementation of an electronic flight information system that a user can build for less than US$ 1000

A second goal and one which is more ambitious is to convince the experimental aviation community that a standardised avionics interconnect is in the interest of all parties including vendors.

This implementation is based on a number of free tools.

**For Linux:**

* Microchip MPLAB-X (v3.35 at present) which is the tool to edit, debug and program the PIC processors
* Eclipse Luna CDT which is the C++ development environment for the EFIS
* Eagle CAD for the hardware designs, however the free version cannot design most boards as they are too large.

**For Windows:**
* Microchip MPLAB-X (v3.35 at present) which is the tool to edit, debug and program the PIC processors
* Visual Studio 2010 which is the C++ development environment for the EFIS
* Eagle CAD for the hardware designs, however the free version cannot design most boards as they are too large.

Kotuku Aerospace is the sponsor and copyright holder of the code released into this repository.  This includes the hardware designs.  Kotuku will sell boards or kits in the folowing configurations:

* **Minimum** This is a blank PCB with any special components, a copy of the circuit diagram for the board, and a bill of materials.
* **Kit** All components, circuit diagram and instructions.  This includes a pre-programmed processor with the latest microcode if applicable.
* **Assembled** An assembled and tested product ready to go.

If you want to roll your own you **Will** need an Microchip ICD-3 to program the PIC processors on the boards.  A specialised ICD cable with a Hirose DF13 connector will be needed as well.  Contact Kotuku Aerospace if you want to buy one, or make your own.

The following pages should help.

[[Building the X11 EFIS on Linux]]

[[Building the Windows EFIS]]

[[Using Buildroot to build an operating system and toolchain for Raspberry-PI]]

[[Using the PI compiler to build the EFIS]]

[[Building the PI image]]

[[Assembling the AHRS]]

[[Assembling the EDU]]

[[Assembling the SLCAN]]

[[Assembling the PI-HAT]]

[[Programming the PIC processors]]

[[Debugging and general hacking]]

