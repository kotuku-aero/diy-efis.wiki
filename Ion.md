This page is updated for v2 which will be released January 2021

Ion is a wrapper around the [Nano Framework](https://www.nanoframework.net) .Net interpreter.

**It is ONLY available on 32 bit devices** These are the Kotuku products and the Raspberry PI.  It is provided as part of the reference implementation to allow any other designs that have a reasonable hardware baseline to provide compatible services.

This implementation differs from v1 in that there is a development environment required to write code to run on the diy-efis systems.  Rather than uploading code (Javascript) and then running the systems, the nanoFramework is used to run a pre-compiled assemblies developed using tools such as Rider (what we use), VS 2019 or VS Code.  Once tested the assemblies are uploaded to the device and hopefully run as expected.
This technology is used in the video devices, rather than the embedded devices.  The embedded devices will continue to be developed in C and are very optimised and hardware dependent.

The nano framework is not fully implemented on CanFly.  Our architecture is a message passing using CanAerospace messages, while the nano framework base implementation is a lower level that allows access to hardware interfaces.  Not really useful in a distributed component based system.  We use the corelib, System.Text, System.Threading and System.IO libraries.


Since diy-efis is modular we have defined two new interfaces called CanFly.Neutron and CanFly.Photon that expose the low level interface to CanFly.


diy-efis used to have an library called proton that used photon to implement high level widget and window functions.  This is now moved to C# and provided to implement the diy-efis GUI.


Ion has moved to supporting this architecture and this page explains how it works.

**Neutron**

This library defines a set of services to support very small (16 bit, 512k memory devices) to reasonably sized (32 bit, 2m devices  + video) devices and of course the Raspberry Pi.

For the embedded devices we now provide a port of Yaffs to support on the 32 bit devices a 1 mbyte flash file system.  On Linux this is not required and all calls defer to the operating system.

This is to support a CanAerospace service to upload .net assemblies.

A key part of the Neutron library is the registry which exposes a hierarchical storage of data.  This is used to store the equivalent of the .net GAC (Global Assembly Cache).

Otherwise Neutron is unchanged.

**Ion**

Ion has been re-written and the cli (muon) has been changed to support loading assemblies into Flash memory and supporting the nanoFramework.  CanFly requires the assemblies to be stored as compressed images.  Normally a .net dll file is stored in binary image form but on a small device, compressing the image is very important.  Secondly the nanoFramework assumes an execute in place format for a DLL.  With yaffs managing the file storage there is no requirement for the image to be consecutive.

Given this ion will load a DLL into free memory ready for execution.  On the small Kotuku pic32MZ devices this expansion is loaded into the 32mb framebuffer memory.  Since the interpreter runs at full speed and as a n:1 ratio for CLR opcodes the performance impact is acceptable.
The functions provided by ION are:

* Loading the initial assembly defined in the registry.
* Looking up assemblies using the GAC defined in the registry.
* Decompressing assemblies into low latency RAM ready to be interpreted.
* Providing a service to allow debugging of the executing instance.
* Implementation of the Canfly.Neutron and CanFly.Photon interfaces used by the application.
* Restarting failed applications if an un-handled exception is raised.  Writes the failure to the dmesg in the registry.
* Muon application to manage the hosted CLR environment.

**Development and Debugger Plugins**

Kotuku is providing a debugger and deployment plugin for VS Code.

The code must be provided in a compressed file format very similar to a .png image.

The image has the following form
***
|Values (hex)|Purpose|
|------------|-------|
|89|Has the high bit set to detect transmission systems that do not support 8-bit data and to reduce the chance that a text file is mistakenly interpreted as a PNG, or vice versa.|
|43 4c 52|In ASCII, the letters CLR, allowing a person to identify the format easily if it is viewed in a text editor.|
|0D 0A|A DOS-style line ending (CRLF) to detect DOS-Unix line ending conversion of the data.|
|1A|A byte that stops display of the file under DOS when the command type has been used—the end-of-file character.|
|0A|A Unix-style line ending (LF) to detect Unix-DOS line ending conversion.|
***
After this there is 1 chunk.  It is the form:
***
|Length|Chunk Type|Chunk Data|CRC|
|------|----------|----------|---|
|4bytes|4bytes|length bytes|4 bytes|
***
The contents of the chunk are compressed using the [Deflate](https://en.wikipedia.org/wiki/Deflate) algorithm.

This format allows for optimal storage of the CLR image in valuable Flash memory.

The chunk type is stored as nDLL (for nanoDLL).

The content must be a (PE)[https://en.wikipedia.org/wiki/Portable_Executable] image;

The reason for using a modified PE format is that CanFly has a very efficient png and decompress expander for PNG files.

** Tools **

Canfly v2 has two extra tools that can be used to develop applications
* msh This is a shell that on the operating system loads a complete diy-efis emulator.  This includes ion v2.  Applications can be uploaded and debugged locally using the canfly debugger which uses a tcp socket to emulate the can bus.
* canfly-publish  This command uses the CanAerospace flash file system service to compress and transmit a diy-efis application to a target device.
