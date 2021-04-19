Diy_efis is a C# application.  On the Raspberry-Pi and Kotuku devices there is a built-in C# interpreter.

The code has 3 libraries that are not used if the system is ported to another .net framework.  They are

* CoreLibrary - this is built as mscorlib and has the interfaces to the operating system
* System.Math - this will be provided by the target library (nanoFramework, .net Framework, .net Core etc).
* System.Text - this will be provided by the target library (nanoFramework, .net Framework, .net Core etc).

The diy-efis CoreLibrary however has a number of structures (value types) declared in the CanFly Namespace, and these need to be provided as part of the port to the new runtime.  With the Kotuku implementation they are basic types managed in the operating system.

* CanFlyMsg.cs - Encapsulates the CanAerospace message.  Depending on the port this will be a class or other object.
* Extent.cs - Is a GDI distance.
* Font.cs - A handle to a system font of some sort.
* Pen.cs - A handle to a system pen used to draw lines.
* Point.cs - A GDI coordinate.
* Rect.cs - A GDI rectangle
* Stream.cs - An operating system binary stream.
* Thread.cs - A system thread.

In addition there are a number of static methods in the Syscall.cs file that need to be implemented.  They are the basic GDI, Thread, and Filesystem calls needed by diy-efis.  On the Kotuku operating system these are all wrappers around primitive calls.

You can also email kotuku at support@kotuku.freshdesk.com and we will discuss porting CanFly to your hardware.
