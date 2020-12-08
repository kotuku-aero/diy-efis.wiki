Canfly is based on the CanAerospace defined by Stock Flight Systems in 2009 and used widely by the Rotax 912is engine.
CanFly adds a standard connector pinout using a low cost 9 pin D connector and is designed to use low cost USB Screened cable with power and ground.  Although the USB nominal impedance is nominally 90 ohms, the short distances and low data rate (125 khz) of CanFly means the losses are insignificant.  Cable sizes as small as 5mm are available.

While CanFly can power most instruments, the total power cannot exceed 3A for all devices.  In practical terms this allows for at least 2 displays and 2 instruments.  Any more will require partitioned power wiring along the bus.

Internally the same CanAerospace packet format is used by the software.  All of the Canfly libraries are message passing and the filtering, alarms and configuration protocols are all built on the same message format.