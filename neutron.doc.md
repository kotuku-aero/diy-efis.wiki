## Module `neutron.h`

Neutron micro kernel definitions

### Brief content:

**Functions**:

> [`can_send(canmsg_t *)`](#function-can_sendcanmsg_t-)



**Structs**:

> [`canas_msg_t`](#struct-canas_msg_t)

> [`canmsg_t`](#struct-canmsg_t)


## Functions

The module `neutron.h` defines the following functions.

### Function `can_send(canmsg_t *)`

queue a can message to be sent.  Will update node_id and message_code to correct values

**Parameters:**

- `message`: to send

**Returns:**

- result_t s_ok if sent OK.

Back to [module description](#module-neutronh).


Back to [top](#).
