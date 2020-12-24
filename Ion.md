This page is updated for v2 which will be released January 2021

Ion is a wrapper around the [Nano Framework](https://www.nanoframework.net) .Net interpreter.

**It is ONLY available on 32 bit devices** These are the Kotuku products and the Raspberry PI.  It is provided as part of the reference implementation to allow any other designs that have a reasonable hardware baseline to provide compatible services.

This implementation differs from v1 in that there is a development environment required to write code to run on the diy-efis systems.  Rather than uploading code (Javascript) and then running the systems, the nanoFramework is used to run a pre-compiled assemblies developed using tools such as Rider (what we use), VS 2019 or VS Code.  Once tested the assemblies are uploaded to the device and hopefully run as expected.
This technology is used in the video devices, rather than the embedded devices.  They will continue to be developed in C and are very optimised and hardware dependent.
The nano framework is not fully implemented on CanFly.  Our architecture is a message passing using CanAerospace messages, while the nano framework base implementation is a lower level that allows access to hardware interfaces.  Not really useful in a distributed component based system.  We use the corelib, System.Text, System.Threading and System.IO libraries.
Since diy-efis is modular we have defined two new interfaces called CanFly.Neutron and CanFly.Photon that expose the low level interface to CanFly.


