Welcome to the DIY-EFIS source code repository.

The goal of DIY-EFIS is to provide a reference implementation of an electronic flight information system.

Kotuku Aerospace is the sponsor and copyright holder of the code released into this repository.  Kotuku provides low cost hardware that can run diy-efis, and a free download of images for the Raspberry-PI

Installing and running diy-efis on Windows.

* Download and install [GNU Make for Windows](http://gnuwin32.sourceforge.net/downlinks/make.php)
* Download and install the [GNU Core Utils for Windows](http://gnuwin32.sourceforge.net/packages/coreutils.htm)
* Add the path to Make to the environment.  This defaults to: C:\Program Files (x86)\GnuWin32\bin
* Download and install [Visual Studio Code](https://code.visualstudio.com/download)
* If you don't have Visual Studio 2019 install download and install the [Community Edition](https://visualstudio.microsoft.com/downloads/).  This is to get the latest Roslyn Compiler. The MS Build tools are too old and don't have the correct version of the compiler.  We will probably bundle some sort of Roslyn Fork eventually.  Select .Net desktop development to get the minimum tools.
* Clone the diy-efis repository using the url https://github.com/kotuku-aero/diy-efis.git
* Run VSCode and open the framework folder.
* Ensure VSCode has the C# extension enabled
* The diy-efis project uses the ms-vscode.makefile-tools extension as a build system.  This needs to be installed as well.

The diy-efis debugger extension is not yet in the extension repository, it is however part of the diy-efis repository.  Select the Install from VSIX... action.

![Install vsix](https://github.com/kotuku-aero/diy-efis/blob/master/resources/InstallVsix.PNG)

Navigate to the /tools/vscode directory and install the vsix:

![VSIX path](https://github.com/kotuku-aero/diy-efis/blob/master/resources/vsix-path.png)

Once installed you should be able to build, launch, and debug the diy-efis project

After the project is built you should be able to launch the MFD3 version.  This is the small Kotuku 320x240 screen:

![MFD3](https://github.com/kotuku-aero/diy-efis/blob/master/resources/launch-mfd3.png)

The debugger is functional and breakpoints can be set as needed.

![Debugger attached](https://github.com/kotuku-aero/diy-efis/blob/master/resources/diy-efis-running.png)

If the application runs the PFD should then display




