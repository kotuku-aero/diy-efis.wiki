# General concepts

All modules that implement the canfly specification that are provided by Kotuku implement a configuration console.  The console is a command line interface that interacts with the configuration database.

When the diy-efis emulator is running the [CDB](https://github.com/kotuku-aero/diy-efis/blob/master/tools/vscode/out/diy-efis.cdb) exists within the extension as loaded.  If you need the default CBD the link above is the one that is checked into the repository.

The CDB is hierarchical and allows for many types of configuration settings.  Pressing the ? key at the command prompt will show what commands are available.

For example at the root of the CDB when the diy-efis emulator is running, the commands are are:

`
uint16  

int16  
 
uint32  

int32  
 
xyz   
  
matrix  

string  

script  

bool   
 
float   

edit   
 
cat     

rm      

mkdir   

rmdir   

cd      

ls      

neutron 

send_can

debug   

recv_can

exit    
`

The debug option should not be used, except in very special circumstances.  It invokes the low level debugger that shows the machine code that the interpreter runs.

When a command is being entered pressing the Tab key will expand the current command.  For example typing `ls . r` and then the tab key will expand the command to `ls . recursive` and all of the sub-configuration hives (conveniently called a directory) under the current hive.

# Navigating the configuration database

This is done using the familiar directory structure and the `cd` command.  With the provided CDB the `ls .` command yields:

`/> ls .

script dmesg

dir    neutron

dir    ion

dir    krypton

dir    debug

dir    proton

/>
`

To navigate into the proton key the command `cd proton` is made.  Listing that will give:

`/> cd proton

/proton> ls .

string layout "pfd"

uint16 screen-x 320

uint16 screen-y 240

dir    pfd

dir    edu

/proton>
`

And so on through the complete database.

The types of items stored are very dependent on the code.  With the previous versions of diy-efis being written in C this was the only way to configure the system.  As the code base is being converted to C# there will be less reliance on the CDB but good programming means storing important information in this resource.

