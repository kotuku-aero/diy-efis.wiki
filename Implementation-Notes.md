This page is a random collection of notes that I make as the port of the nanoFramework is made to the CanFly Atom operating system.

** NOTE: The code is not complete.  This page will be updated as more notes are added, but if you want to check the code it is on branch RELEASE_2021 **

**Major Changes**

* The Proton library which was developed on in C is now in a C# assembly called CanFly.Proton
* The ion library has had all javascript references removed and now acts as a platform interface for nano

**Nano Framework**

The nano library is a port of the nanoFramework.  CanFly does not implement any hardware dependencies in its port.  The nano implementation is a pure message passing system.  The section [CanFly Messages](#canfly-messages) describes this.

The Drawing, GPIO and Networking components of the nanoFramework have been removed.  This is because all code uses the Atom operating system.

The only C# libraries that are supported are
* System - Reflection is not supported so the nuget package is nanoFramework.CoreLibrary.NoReflection.  Don't use the standard one for nanoFramework as it will not load onto a device.
* System.Math
* System.Text
* System.Collections

In the respository there is a sample application called CanFly.DiyEfis which is a complete port of the C code that is configured from the registry.
This is the packages.config:

    <?xml version="1.0" encoding="utf-8"?>
    <packages>
      <package id="nanoFramework.CoreLibrary" version="1.7.3" targetFramework="netnanoframework10" />
      <package id="nanoFramework.CoreLibrary.NoReflection" version="1.7.3" targetFramework="netnanoframework10" />
      <package id="nanoFramework.System.Collections" version="1.1.0" targetFramework="netnanoframework10" />
      <package id="nanoFramework.System.Math" version="1.3.0" targetFramework="netnanoframework10" />
      <package id="nanoFramework.System.Text" version="1.1.0" targetFramework="netnanoframework10" />
    </packages>

**CanFly.CoreLibrary**

This implements all of the API to talk to Neutron for low level registry and file system access, and Photon which is the 2D GDI.

### CanFly Messages

Any CanFly application must use this library.  The messages from the CanFly bus are all routed through the CanFlyEventSink which as a delegate callback that allows for code to select what CanFly ID's are to be listened to.  Here is a sample:

      // hook the canbus messages
      CanFlyMsgSink.AddEventListener(CanFlyID.id_indicated_airspeed, OnIndicatedAirspeed);

    private void OnIndicatedAirspeed(CanFlyMsg msg)
    {
      // airspeed is in m/s convert to display value (knots, km, m/h etc.)
      float v = msg.GetFloat();
      

Makes for a very simple API to handle messages.

**CanFly.Proton**

This is a port of the C code to C# is still very much a work in progress.

**Building an App**

the nanoFramework assumes a flash based model where a complete application is programmed into flash.  We have changed this slightly.

* Atom now includes a file system.  This is pluggable and supports things such as sd-card mounting of FAT32 file systems.  This file system is based on the linux style file system.  All files are rooted at / and are lower case names.
* When ion starts it looks in the registry for a startup application at the path /ion/start which is a string.  This string is the name of an application to load.  Note that the registry paths are separate to the flash file system as on embedded systems this is usually a small EEPROM with settings.
* The file is a standard .zip file with some assumptions.  The file structure is ignored and all contained streams are decoded and are assumed to be .net assemblies.  The file name is not used.  This allows a CanFly application to be packaged using the standard windows create compressed file functions then uploaded to a CanFly device.
* On Windows and Linux the startup code is passed a path to the local file system that is mounted as the root of the CanFly file system.  Makes for very easy debugging, and use on a Raspberry PI system.  On embedded devices from Kotuku the Flash is 1 mByte.

Note that the nanoFramework VS2019 plugin creates .pe files which is what needs to be in the .zip file (not the .dll which is a Windows/Mono assembly)

Generally the C# assemblies are very small. The complete diy-efis project is only 40kb in size as a zip file.

This architecture is to allow uploading custom assemblies with applications to run on display devices.  One day an application switcher will be available to allow swapping running apps.  nanoFramework calls this a soft reset.

