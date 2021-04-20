Welcome to the DIY-EFIS source code repository.

The goal of DIY-EFIS is to provide a reference implementation of an electronic flight information system.

Kotuku Aerospace is the sponsor and copyright holder of the code released into this repository.  Kotuku provides low cost hardware that can run diy-efis, and a free download of images for the Raspberry-PI

Installing and running diy-efis on Windows.

* Download [GNU Make for Windows](http://gnuwin32.sourceforge.net/downlinks/make.php)
* Add the path to Make to the environment.  This defaults to: C:\Program Files (x86)\GnuWin32\bin
* Download and install [Visual Studio Code](https://code.visualstudio.com/download)
* If you don't have Visual Studio 2019 install download and install the [Roslyn compiler](https://www.microsoft.com/en-us/download/details.aspx?id=48159)
* You may have to put the path to the compiler in your PATH veriable.  This is currently C:\Windows\Microsoft.NET\Framework\v4.0.30319
* Clone the diy-efis repository using the url https://github.com/kotuku-aero/diy-efis.git
* Run VSCode and open the framework folder.
* Ensure VSCode has the C# extension enabled
* The diy-efis project uses the ms-vscode.makefile-tools extension as a build system.  This needs to be installed as well.

The diy-efis debugger extension is not yet in the extension repository, it is however part of the diy-efis repository.  Select the Install from VSIX... action.

![Install vsix](https://github.com/kotuku-aero/diy-efis/blob/master/resources/InstallVsix.PNG)

Navigate to the /tools/vscode directory and install the vsix:

![VSIX path](https://github.com/kotuku-aero/diy-efis/blob/master/resources/vsix-path.png)

Once installed you should be able to build, launch, and debug the diy-efis project




