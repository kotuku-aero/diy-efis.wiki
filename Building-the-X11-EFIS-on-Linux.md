To build the EFIS you need to check out the whole diy-efis repository.

If you want to check out the repository to your home run a terminal and type:

`cd ~`

`git clone https://github.com/kotuku-aero/diy-efis.git diy-efis`

Run eclipse and set your workspace to the directory`~/diy-efis`

Create a project and add the following projects:

`~/diy-efis/gdi-lib` This is the root libraries

`~/diy-efis/widgets` These are the specific display widgets

`~/diy-efis/linux-hal`  This is the hardware abstraction for linux.

`~/diy-efus/X11-efis`  This is the startup code and X11 Based video drivers.

You can then build X11-efis but before you run it make a debug configuration and put `../configs/efis.ini` as the startup parameter.  Otherwise the efis will start without a configuration and you will get a blank screen.

The efis uses the built in CAN support in linux and will open a can network device called can0 To get this running you need to start the can drivers.  If you are using a serial can device running on 57600 baud (default for Lawicel CANUSB/CAN232 and SLCAN) there is a script at `~/diy-efis/scipts/start-slcan.sh`.

It takes 2 arguments, the first is the device name of the serial port, the second is the can device.  Assuming you are connecting using a USB serial addapter the following command is typical:

`cd ~/diy-efis/scripts`

`./start-slcan /dev/ttyUSB0 can0`

On some systems the time taken for the can daemon can exceed the script time and you will get an error, if so just run it again.  if you type `ifconfig` can0 should be the first device.

You can type `candump can0` to see the data being sent by the devices.

If the can command are not installed then instal the `can-utils` package