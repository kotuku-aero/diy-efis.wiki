The [[Proton]] widget library is used to load a layout window and create a [[Muon]] interpreter for graphical based applications.  The library documentation is located [[here|proton.doc]].

The library is very simple and is generally called from the main program of the application.  All layouts are defined in the registry.

The diy-efis main code is composed of the following code:



	int main(int argc, char **argv)
		{
		// The command line can pass in the name of the registry used to set us up.  In any
		// case we need to implement some code
		const char *ini_path;
		if(argc > 1)
			ini_path = argv[1];
		else
			ini_path = "diy-efis.reg";

		// TODO: handle this better
		bool factory_reset = false;

		app_cli_root = &photon_cli_root;
		electron_init(ini_path, factory_reset);


		uint16_t node_id;
		if(failed(reg_get_uint16(0, "node-id", &node_id)))
			node_id = mfd_node_id;

		nuetron_parameters_t init_params;
		init_params.node_id = (uint8_t) node_id;
		init_params.node_type = unit_pi;
		init_params.hardware_revision = 0x11;
		init_params.software_revision = 0x10;

		// register the muon command line handler
		muon_initialize_cli();
		// start the canbus stuff working
		neutron_init(&init_params, factory_reset);

		run_proton(0);

		return 0;
		}

The default run_proton code will then perform the following:


	void run_proton(void *parg)
		{
		result_t result;
		memid_t key;

		if(succeeded(reg_open_key(0, "proton", &key)))
			{
			// create the root window
			uint16_t orientation;

			if(failed(reg_get_uint16(key, "orientation", &orientation)))
				orientation = 0;

			char layout_name[REG_STRING_MAX];

			memid_t layout_key;

			if(succeeded(result = reg_get_string(key, "layout", layout_name, 0)) &&
				 succeeded(result = open_screen( orientation, defwndproc, 0, &main_window)) &&
				 succeeded(result = reg_open_key(0, layout_name, &layout_key)))
				load_layout(main_window, layout_key);
			
			}
		
		// run the message queue
		// despatch messages
		window_msg_t msg;
		// returns s_false to stop the queue
		while (true)
			if(succeeded(get_message(main_window, &msg)))
				dispatch_message(&msg);
		}


To create a Photon application the CLI is used to perform the following:
1. create registry key called 'layout' that holds the path to the layout hive
2. create a series of window descriptions for each window in that is displayed

** MORE INFO TO COME ON THE LAYOUT SEQUENCE **

## Menu
The menu is located as a path in the layout window

string root-menu <path to root menu>

The default is to place all menu's in a folder called menu

The menu is described in the [[Menu]] document