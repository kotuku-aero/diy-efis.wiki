Muon is a library that allows for a connected canfly device to access a simple command line.  Muon provides support for using the arrow keys for command-line editing. Up and Down arrows will cycle through the command history, and Left & Right can be used for editing the current command line.  Muon also works out the shortest way of entering a command, so if you have a command "ls event grep 200" then typing "l event g 200" if that is the shortest possible way of doing it.

Enter "?" at the command line to get a list of options for a command or parameter.

Muon is intended to be embedded in all platforms (including 16 bit devices) and the canfly service:

    #define id_ccs_service                16    // command line config service

is defined in nuetron.h and the handler for it is in the muon library.

There is a compiler called [[cli]] that will compile a file into the necessary 'C' files.

In the muon project there is a file called [neutron.cli|https://github.com/kotuku-aero/diy-efis/libs/muon/cli/neutron.cli] that defines the interface for the nuetron kernel:

		uint16 <STRING:name> <UINT16:value>
		int16 <STRING:name> <INT16:value>
		uint32 <STRING:name> <UINT32:value>
		int32 <STRING:name> <INT32:value>
		xyz <STRING:name> <XYZ:value>
		matrix <STRING:name> <MATRIX:value>
		string <STRING:name> <STRING:value>
		bool <STRING:name> <ENUM:booleans:value>
		float <STRING:name> <FLOAT:value>
		edit <STRING:name>
		cat <STRING:name>
		rm <STRING:name>
		mkdir <STRING:path>
		rmdir <STRING:path>
		cd <STRING:path>
		ls <STRING:path> { recursive }

		neutron
		#submode publisher
			ls { <ENUM:can_ids:id> }
			rm <ENUM:can_ids:id>
			publish <ENUM:can_ids:id>
			#submode publish
				rate <UINT16:rate>
				type <ENUM:publish_types:type>
				sample <ENUM:sample_types:sample>
				publish <BOOL:is_published>
				loopback <BOOL:loopback>

				filter <ENUM:filter_types:filter_type>
				#submode filter
					length <UINT16:value>
					coeff <UINT16:index> <FLOAT:value>
					gain <FLOAT:value>
					exit
				#endsubmode
				
				alarm <UINT16:alarm_id>
				#submode alarm
					type <ENUM:alarm_types:alarm_type>
					period <UINT16:length>
					max <FLOAT:max_value>
					min <FLOAT:min_value>
					reset <ENUM:can_ids:reset_id>
					exit
				#endsubmode
				exit
			#endsubmode
			exit
		#endsubmode

		send_can <ENUM:can_ids:id> <ENUM:can_types:type> <UINT16:session> { <STRING:val1> { <STRING:val2> { <STRING:val3> { <STRING:val4> } } } }
		exit

From this fragement you can see that the base level command are:
* uint16
* int16
* ...

The registry is hierarchical so the system will allow you to drill down into the structure of the registry.

Muon also has the concept of applications, which are marked by a #submode.  The applications will allow the user to more easily enter registry values.

In the above CLI there is a submode called netron which allows us to manage the [[Publisher]] that filters and publishes CanFly parameters.

A sample of a configuration script using the cli (part of the Kotuku AHRS config).

	mkdir node
	uint16 id 101
	uint32 rate 125000
	cd ..

	uint32 airtime 0
	uint16 qnh 1013
	uint16 hdg 0
	uint16 vsi-rate 1

	neutron
	publish id_heading_angle
	rate 200
	type int16
	sample fifo
	loopback true
	publish true
	exit

	publish id_qnh
	rate 1000
	type int16
	sample fifo
	loopback false
	publish true
	exit
		
	publish id_baro_corrected_altitude
	rate 200
	type int16
	sample avg
	loopback true
	publish true
	exit

	publish id_pressure_altitude
	rate 200
	type int16
	sample avg
	loopback true
	publish true
	exit


To access the Muon CLI a device/program that implements the CLI service protocol is needed.  That is beyond this Wiki page, however the Kotuku CanUSB device has a built in CLI interface.  The CanUSB connects a standard USB device (PC etc) to the CanFly bus.  There is a built-in command x<id> that will connect to a CanFly device.

Assuming the user will use [Putty|www.putty.org] as the terminal, and the CanFly USB registers as COM5 (typical but by no means will be the same on all workstations) a serial terminal is opened.  The baud rate selected is not relevant.

Once running the user can type xahrs or from the above config file x101 to connect to the device that has a node id of 101.

The configuration commands can then be entered as above or pasted from the clipboard

