The windows build is quite simple and is targeted at VS2017.  The following shows the project structure:

![Win32 Shell Project](https://github.com/kotuku-aero/diy-efis/blob/RELEASE_2017/resources/msh-win32.PNG)

The project location is at <Project Root>\tools\msh\msh.sln

Just run it!

If you want to test a GUI then you need to have a couple of CLI registry values (CLI script)

`mkdir proton`

`cd proton`

`uint16 screen-x 320`

`uint16 screen-y 240`

`exit`


This will exit MSH.  Restart and you should then get the GUI screen running.

I will do some more docs about configuring a layout when I can.

