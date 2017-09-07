## Module `proton.h`

Proton widget library definitions

### Brief content:

**Functions**:

> [`run_proton(void *parg)`](#function-run_protonvoid-parg)

> [`load_layout(handle_t canvas, memid_t hive)`](#function-load_layouthandle_t-canvas-memid_t-hive)


## Functions

The module `proton.h` defines the following functions.

### Function `run_proton(void *parg)`

Run the main window application loop

**Parameters:**

- `parg`: Argument to pass

**Returns:**

No return

Back to [module description](#module-protonh).

### Function `load_layout(handle_t canvas, memid_t hive)`

Load a registry hive that describes a series of windows

**Parameters:**

- `canvas`: Parent window to create child windows within
- `hive`: list of keys that describe each window

**Returns:**

- s_ok if loaded ok

Back to [module description](#module-protonh).


Back to [top](#).

