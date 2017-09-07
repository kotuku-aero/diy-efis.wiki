Ion is a wrapper around the [Duktape](http://duktape.org) ECMA Script interpreter.  It provides a scriptable interface to the operating system, and is intended to be used to customise the devices.

**It is ONLY available on 32 bit devices** These are the Kotuku products and the Raspberry PI.  It is provided as part of the reference implementation to allow any other designs that have a reasonable hardware baseline to provide compatible services.

CanFly devices generally have some form of analog I/O that will generate raw data. This data is sent the Neutron Publisher that if configured will filter and publish the raw data.  Note that if the publisher does not have a published parameter defined by the [cli] then the samples are ignored.

**WARNING** each script that is created will be quite a large impost on the kernel.  Particularly in embedded devices it is strongly recommended that only 1 script be created with multiple functions within that script.  Approximately 16k bytes of ram is assigned to each script engine.  Running multiple scripts will quickly exhaust all available memory.

Assuming the publisher is correctly configured, an ECMA script can be created to handle the published events.  The Ion library includes a cli application to manage the registration of the scripts.

	#include "../muon/cli/neutron.cli"

	ion
	#submode script
		add <ENUM:can_ids:id> <STRING:name> <STRING:msg_handler>
		del <ENUM:can_ids:id> <STRING:name>
		cat <STRING:name>
		edit <STRING:name>
		create <STRING:name> { <STRING:content> }
		rm <STRING:name>
		ls { <STRING:name> }
		debug { <STRING:name> }
		exec { <STRING:name> }
		exit
	#endsubmode

The commands are as follows:
### add

Adds a new event handler to the registered handlers in the Ion layer

**Parameters**

`<ENUM:can_ids:id>`   Either a numeric can ID, or one of the enumerations.  Press ? for help

`<STRING:name>` Name of the script that holds the handler for the message

`<STRING:msg_handler>`  Name of the ECMA Script function that is called when the id is received from the publisher

### del

