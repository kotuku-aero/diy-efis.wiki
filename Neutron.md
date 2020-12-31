Neutron is a Real-Time kernel that is intended to provide an abstract layer for all of the CanFly modules.  Some of the rules used when Neutron was designed is:

* All routines should return a result_t type to show success/failure.
* Simple primitives are preferred over complex methods.
* The kernel supports a single process, with multiple worker threads.
* Synchronization primitives are provided (Semaphore with Signal/Wait).
* Vectors are provided.
* Queues are provided (really a combination of a vector and semaphore).
* Interrupt safe calls are provided.
* Multitasking kernel, on Windows and Linux native threads are used.

There are a number pf abstraction layers that support executing Neutron on differing hardware platforms.
* [[Krypton]] for Windows
* [[Electron]] for Linux
* [[Atom]] for Embedded devices.  Currently ported to dsPIC33 and pic32MZ processors.

The documentation for the Neutron kernel is located [[here|neutron.doc]]