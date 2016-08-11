[Buildroot](https://buildroot.org/) is a series of scripts that will build a linux image for embedded systems on a host environment.  The raspberry Pi comes with NOOBS as the distribution operating system.  This includes X11 as the GDI.

DIY-EFIS uses a framebuffer in its embedded platform to maximize performance.  As such a basic linux system is required.

We are working on a buildroot config that will meet this requirement.  The work comes from [RPI Buildroot](https://github.com/gamaral/rpi-buildroot) and will probably just combine patches for the diy-efis startup scripts.

Check back soon for updates on the project