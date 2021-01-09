Welcome to the DIY-EFIS source code repository.

The goal of DIY-EFIS is to provide a reference implementation of an electronic flight information system that a user can build for less than US$ 1000

This can be done 2 ways:
* Download the designs and code, get boards made and program them using the reference implementation in this repository
* Buy a device from [Kotuku Aerospace](https://www.kotuku.aero) and start customizing the devices from the [[CLI|Muon]] interface.
* **(New)** v2 supports the development and deployment of [.net nanoFramework](https://www.nanoframework.net) assemblies onto the display devices.  All of the widgets are provided in source code and can be customized. I have started a page with [[Implementation Notes]]

A second goal and one which is more ambitious is to convince the experimental aviation community that a standardized avionics interconnect is in the interest of all parties including vendors.

Kotuku Aerospace is the sponsor and copyright holder of the code released into this repository.  This includes the hardware designs.

The hardware designs in this repository are for simple 16bit implementations of the AHRS, EDU and serial CAN adapter for the Raspberry PI.  All of these designs are based on the Kotuku Molecule CanFly kernel.  Molecule is made of a number of public and private components. The following modules are part of the system:

* [[Neutron]] - A real time kernel that abstracts an underlying platform
* [[Photon]] - A framebuffer GDI that allows for building graphical displays
* [[Ion]] - A wrapper around the [.net nanoFramework](https://www.nanoframework.net).
* [[Muon]] - A command line interface that allows all CanFly devices to be configured using a friendly interface
* [[Electron]] - A port layer for Linux that uses pthreads as the native thread library.  Also provides a framebuffer.
* [[Krypton]] - A port layer for Windows that uses windows threads.  Provides a framebuffer emulator

Here is a block diagram of the architecture of the 2021 release of CanFly showing the system interactions.

![Architecture](https://github.com/kotuku-aero/diy-efis/blob/master/presentations/Architecture.png)

There are also a couple of tools used to build and test diy-efis:

* [[CLI]] - A command line compiler that creates the shell interface.
* [[MSH]] - An emulation shell.  Allows for the development and testing of diy-efis applications.

If you want to roll your own hardware based on the public projects you **Will** need an Microchip ICD-3 to program the PIC processors on the boards.  A specialised ICD cable with a Hirose DF13 connector will be needed as well.  Contact Kotuku Aerospace if you want to buy one, or make your own.

The following pages should help.

[[CanFly Architecture]]

[[Building the EFIS forLinux]]

[[Building the Windows MSH]]

[[Downloading and Flashing the DIYEFIS image for the PI]]

[[Programming the PIC processors]]

[[Debugging and general hacking]]

[[Licensing]]

[[CanFly Id Register]]


