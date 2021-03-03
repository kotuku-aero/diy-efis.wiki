This page is a random collection of notes that I make as the port of the nanoFramework is made to the CanFly Atom operating system.

** NOTE: The code is not complete.  This page will be updated as more notes are added, but if you want to check the code it is on branch RELEASE_2021 **

**Major Changes**

* The Proton library which was developed on in C is now in a C# assembly called CanFly.Proton
* The ion library has had all javascript references removed and now acts as a platform interface for nano

**C# Interpreter**

The CanFly operating system includes a small and very efficient C# interpreter.  While the initial concept for the 2021 port included the nanoFramework the implementation on top of the base CanFly system was too heavy.  Kotuku has developed their own interpreter that will be packaged as part of the MSH shell, images for the Raspberry PI system, and embedded in the CanFly based devices.

There are a number of changes and restrictions that makes the interpreter work efficiently.  Most are around memory management.  On host operating systems, like .NET the implementation team decided to use a memory allocation scheme called garbage collection.  Meaning the developer could in theory forget about good development style and the base interpreter would eventually recover lost memory.  This works ok on large systems but on very small systems it has a number of drawbacks.  The problem with garbage collection is that the system has to stop when memory runs out and all of the compute resources are then allocated to recovering memory.  Does not work on real-time small devices which cannot afford to stop working while the system catches up.  The second issue is performance.  A .NET garbage collector will also do compaction, which means moving everything in memory to get rid of pesky small allocations and returning large blocks back to the free pool.  Sounds good except the runtime can no longer rely on addresses of anything.  The compactor has to find every reference and move them when a block is compacted.  At best it means every access to a variable takes 2 more instructions than is necessary.

Given these issues, the C# interpreter has opted to implement reference counting and disposal as the memory management technique.  For CanFly systems it brings the following advantages and caveats:

* It is deterministic in performance.  Once a block is allocated, it never moves in memory.  When a block is released it is immediately returned to the pool and the time taken is finite.
* If the system runs out of memory, it is a hard error.  The complexity of the application must be reduced, there is no second chance.
* The system can fail with what is called a **deadly embrace** that is an object is created that holds a reference to its parent so neither can be returned to the pool.  This can be solved using good programming and 2 tools; A weak reference from the child to the parent can be used.  If the parent is released, the weak reference becomes invalid and the child will then be released, Implementing IDisposable on the child object and parent.  The parent should call the child Dispose method then set the reference to null when the parent is disposed.
* No generics.  Too complex and of little value in a small implementation.  CanFly uses an interpreter, not a JIT compiler so compiling generics to code at runtime is not practical.

Other than that the C# in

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

* Atom now includes a file system.  This is pluggable and supports things such as sd-card mounting of FAT32 file systems.  This file system is based on the linux style file system.  All files are rooted at / and are lower case names.
* When ion starts it looks in the registry for a startup application at the path /ion/start which is a string.  This string is the name of an application to load.  Note that the registry paths are separate to the flash file system as on embedded systems this is usually a small EEPROM with settings.
* The file is a standard .zip file with some assumptions.  The file structure is ignored and all contained streams are decoded and are assumed to be .net assemblies.  The file name is not used.  This allows a CanFly application to be packaged using the standard windows create compressed file functions then uploaded to a CanFly device.
* On Windows and Linux the startup code is passed a path to the local file system that is mounted as the root of the CanFly file system.  Makes for very easy debugging, and use on a Raspberry PI system.  On embedded devices from Kotuku the Flash is 1 mByte.

Generally the C# assemblies are very small. The complete diy-efis project is only 40kb in size as a zip file.

This architecture is to allow uploading custom assemblies with applications to run on display devices.  One day an application switcher will be available to allow swapping running apps.
