## Module `neutron.h`

Neutron micro kernel definitions

### Brief content:

**Functions**:

> [`create_can_msg_int16  Create a can message`](#function-create_can_msg_int16-create-a-can-message)

> [`can_send(canmsg_t *)`](#function-can_sendcanmsg_t-)



**Structs**:

> [`canas_msg_t`](#struct-canas_msg_t)

> [`canmsg_t`](#struct-canmsg_t)

> [`lla_t`](#struct-lla_t)

> [`xyz_t`](#struct-xyz_t)

> [`qtn_t`](#struct-qtn_t)

> [`matrix_t`](#struct-matrix_t)


## Functions

The module `neutron.h` defines the following functions.

### Function `create_can_msg_int16  Create a can message`



**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data`: Data to send

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `can_send(canmsg_t *)`

queue a can message to be sent.  Will update node_id and message_code to correct values

**Parameters:**

- `message`: to send

**Returns:**

- result_t s_ok if sent OK.

Back to [module description](#module-neutronh).


Back to [top](#).