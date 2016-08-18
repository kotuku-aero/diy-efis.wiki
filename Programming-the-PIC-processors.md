The projects are built using MPLAB X IDE which is free from Microchip.  The XC16 compiler needs to be installed.
At present we use the ICD3 programmer from Microchip with a custom 6 pin cable to interface between the ICD3:



Once installed the projects need to be loaded into the compiler.  The following projects are needed:

ahrs
raspberry-pi (loads as diy-efis in the project window)
dspic33f-lib
dspiclib
edu
scan

Once these are loaded a bug will appear when compiling where the files p33EP512GP504.gld and p33EP512GP606.gld report:

`c:\program files (x86)\microchip\xc16\v1.26\bin\bin\..\bin/elf-ld.exe:p33EP512GP504.gld:94: ignoring invalid character '#' in script`

`c:\program files (x86)\microchip\xc16\v1.26\bin\bin\..\bin/elf-ld.exe:p33EP512GP504.gld:94: syntax error`

or something similar (the above messages are for windows).

To fix this we need to remove some lines from each file.  The files are located at %XC16_HOME%/support/dsPIC33E/gld

The first section to edit is:

** `#if !defined(__CORESIDENT) || defined(__DEFINE_RESET)` **

`  /*`

`  ** Reset Instruction`

`  */`

`  .reset :`

`  {`

`        SHORT(ABSOLUTE(__reset));`

`        SHORT(0x04);`

`        SHORT((ABSOLUTE(__reset) >> 16) & 0x7F);`

`        SHORT(0);`

`  } >reset`

** `#endif` **

Comment out the **BOLD** lines.  Do not remove the code, or you will not be able to debug the code!

The next sections start with:

`/*`

`** ================= End of Section Map ================`

`*/`


`#if __XC16_VERSION < 1026`

`/*`

`** These definitions are not required for XC16 versions`

`** later than XC16 v1.25 as the linker defines the addresses.`

`**`

`** These definitons will cause a link error on a newer compiler`

`**`

`*/`

I just remove all of this definitions which refer to the ivt.  I have no idea why Microchip ships the compiler with these code blocks in place as it prevents you from linking a project!

Once these changes are made, compile the code.  Plug in the board and set the main project.  You can then build or debug the code as you please.

