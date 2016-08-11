The Windows build is one of the simplest except for the fact that it builds 2 projects:

* CANFLY - Browser used to configure the embedded devices at runtime.
* Win32-EFIS - port of the diy-efis code with a Windows API as the drivers.

Both projects use a serial port to communicate with the SLCAN device and from there the canbus peripherals.

The win32 efis is useful for core widget debugging as the Microsoft IDE is a great debugger under windows.  To build and debug, download the free VS2015 IDE along with the C# and C++ languages.

The base solution is at /win32-efis/pfd.sln

The browser can be built using monodevelop on linux but no work has been done around porting to the linux comm port structure as yet.
