## Module `neutron.h`

Neutron micro kernel definitions

### Brief content:

**Functions**:

> [`create_can_msg_int16(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int16_t data)`](#function-create_can_msg_int16canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-int16_t-data)

> [`create_can_msg_int16_2(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int16_t data1, int16_t data2)`](#function-create_can_msg_int16_2canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-int16_t-data1-int16_t-data2)

> [`create_can_msg_uint16(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint16_t data)`](#function-create_can_msg_uint16canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-uint16_t-data)

> [`create_can_msg_uint16_2(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint16_t data1, uint16_t data2)`](#function-create_can_msg_uint16_2canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-uint16_t-data1-uint16_t-data2)

> [`create_can_msg_int32(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int32_t data)`](#function-create_can_msg_int32canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-int32_t-data)

> [`create_can_msg_uint32(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint32_t data)`](#function-create_can_msg_uint32canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-uint32_t-data)

> [`create_can_msg_float(canmsg_t *msg, uint16_t message_id, uint8_t service_code, float data)`](#function-create_can_msg_floatcanmsg_t-msg-uint16_t-message_id-uint8_t-service_code-float-data)

> [`create_can_msg_int8(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int8_t data)`](#function-create_can_msg_int8canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-int8_t-data)

> [`create_can_msg_int8_2(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int8_t data1, int8_t data2)`](#function-create_can_msg_int8_2canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-int8_t-data1-int8_t-data2)

> [`create_can_msg_int8_3(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int8_t data1, int8_t data2, int8_t data3)`](#function-create_can_msg_int8_3canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-int8_t-data1-int8_t-data2-int8_t-data3)

> [`create_can_msg_int8_4(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int8_t data1, int8_t data2, int8_t data3, int8_t data4)`](#function-create_can_msg_int8_4canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-int8_t-data1-int8_t-data2-int8_t-data3-int8_t-data4)

> [`create_can_msg_uint8(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint8_t data)`](#function-create_can_msg_uint8canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-uint8_t-data)

> [`create_can_msg_uint8_2(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint8_t data1, uint8_t data2)`](#function-create_can_msg_uint8_2canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-uint8_t-data1-uint8_t-data2)

> [`create_can_msg_uint8_3(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint8_t data1, uint8_t data2, uint8_t data3)`](#function-create_can_msg_uint8_3canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-uint8_t-data1-uint8_t-data2-uint8_t-data3)

> [`create_can_msg_uint8_4(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint8_t data1, uint8_t data2, uint8_t data3, uint8_t data4)`](#function-create_can_msg_uint8_4canmsg_t-msg-uint16_t-message_id-uint8_t-service_code-uint8_t-data1-uint8_t-data2-uint8_t-data3-uint8_t-data4)

> [`get_param_float(const canmsg_t *msg, float *value)`](#function-get_param_floatconst-canmsg_t-msg-float-value)

> [`get_param_int8(const canmsg_t *msg, int8_t *value)`](#function-get_param_int8const-canmsg_t-msg-int8_t-value)

> [`get_param_uint8(const canmsg_t *msg, uint8_t *value)`](#function-get_param_uint8const-canmsg_t-msg-uint8_t-value)

> [`get_param_int16(const canmsg_t *msg, int16_t *value)`](#function-get_param_int16const-canmsg_t-msg-int16_t-value)

> [`get_param_uint16(const canmsg_t *msg, uint16_t *value)`](#function-get_param_uint16const-canmsg_t-msg-uint16_t-value)

> [`get_param_int32(const canmsg_t *msg, int32_t *value)`](#function-get_param_int32const-canmsg_t-msg-int32_t-value)

> [`get_param_uint32(const canmsg_t *msg, uint32_t *value)`](#function-get_param_uint32const-canmsg_t-msg-uint32_t-value)

> [`can_send(canmsg_t *)`](#function-can_sendcanmsg_t-)

> [`can_send(canmsg_t *)`](#function-can_sendcanmsg_t-)

> [`can_send(canmsg_t *)`](#function-can_sendcanmsg_t-)

> [`register_service(uint8_t service, msg_hook_fn handler)`](#function-register_serviceuint8_t-service-msg_hook_fn-handler)

> [`subscribe(msg_hook_t *handler)`](#function-subscribemsg_hook_t-handler)

> [`unsubscribe(msg_hook_t *handler)`](#function-unsubscribemsg_hook_t-handler)

> [`publish_float(uint16_t id, float value)`](#function-publish_floatuint16_t-id-float-value)

> [`publish_int8(uint16_t id, const int8_t *value, uint16_t len)`](#function-publish_int8uint16_t-id-const-int8_t-value-uint16_t-len)

> [`publish_uint8(uint16_t id, const uint8_t *value, uint16_t len)`](#function-publish_uint8uint16_t-id-const-uint8_t-value-uint16_t-len)

> [`publish_int16(uint16_t id, const int16_t *value, uint16_t len)`](#function-publish_int16uint16_t-id-const-int16_t-value-uint16_t-len)

> [`publish_uint16(uint16_t id, const uint16_t *value, uint16_t len)`](#function-publish_uint16uint16_t-id-const-uint16_t-value-uint16_t-len)

> [`publish_int32(uint16_t id, int32_t value)`](#function-publish_int32uint16_t-id-int32_t-value)

> [`publish_uint32(uint16_t id, uint32_t value)`](#function-publish_uint32uint16_t-id-uint32_t-value)

> [`get_datapoint_int8(uint16_t id, int8_t *value, uint16_t *len)`](#function-get_datapoint_int8uint16_t-id-int8_t-value-uint16_t-len)

> [`get_datapoint_uint8(uint16_t id, uint8_t *value, uint16_t *len)`](#function-get_datapoint_uint8uint16_t-id-uint8_t-value-uint16_t-len)

> [`get_datapoint_int16(uint16_t id, int16_t *value, uint16_t *len)`](#function-get_datapoint_int16uint16_t-id-int16_t-value-uint16_t-len)

> [`get_datapoint_uint16(uint16_t id, uint16_t *value, uint16_t *len)`](#function-get_datapoint_uint16uint16_t-id-uint16_t-value-uint16_t-len)

> [`get_datapoint_int32(uint16_t id, int32_t *value)`](#function-get_datapoint_int32uint16_t-id-int32_t-value)

> [`get_datapoint_uint32(uint16_t id, uint32_t *value)`](#function-get_datapoint_uint32uint16_t-id-uint32_t-value)

> [`get_datapoint_float(uint16_t id, float *value)`](#function-get_datapoint_floatuint16_t-id-float-value)

> [`kmalloc(size_t size)`](#function-kmallocsize_t-size)

> [`kfree(void *mem)`](#function-kfreevoid-mem)

> [`krealloc(void *mem, size_t new_size)`](#function-kreallocvoid-mem-size_t-new_size)

> [`kstrdup(const char *str)`](#function-kstrdupconst-char-str)

> [`semaphore_create(handle_t *semp)`](#function-semaphore_createhandle_t-semp)

> [`semaphore_close(handle_t hndl)`](#function-semaphore_closehandle_t-hndl)

> [`semaphore_signal(handle_t semaphore)`](#function-semaphore_signalhandle_t-semaphore)

> [`semaphore_wait(handle_t semaphore, uint32_t ticks)`](#function-semaphore_waithandle_t-semaphore-uint32_t-ticks)

> [`task_create(const char *name, uint16_t stack_size, task_callback callback, void *parg, uint8_t priority, handle_t *task)`](#function-task_createconst-char-name-uint16_t-stack_size-task_callback-callback-void-parg-uint8_t-priority-handle_t-task)

> [`set_task_priority(handle_t task, uint8_t priority)`](#function-set_task_priorityhandle_t-task-uint8_t-priority)

> [`get_task_priority(handle_t task, uint8_t *priority)`](#function-get_task_priorityhandle_t-task-uint8_t-priority)

> [`task_suspend(handle_t task)`](#function-task_suspendhandle_t-task)

> [`task_resume(handle_t task)`](#function-task_resumehandle_t-task)

> [`task_sleep(uint32_t n)`](#function-task_sleepuint32_t-n)

> [`close_task(handle_t h)`](#function-close_taskhandle_t-h)

> [`ticks()`](#function-ticks)

> [`yield()`](#function-yield)

> [`vector_create(uint16_t element_size, vector_t *hndl)`](#function-vector_createuint16_t-element_size-vector_t-hndl)

> [`vector_copy(uint16_t element_size, uint16_t length, const void *elements, vector_t *hndl)`](#function-vector_copyuint16_t-element_size-uint16_t-length-const-void-elements-vector_t-hndl)

> [`vector_close(vector_t hndl)`](#function-vector_closevector_t-hndl)

> [`vector_expand(vector_t vector, uint16_t size, incarnate_element_fn callback, void *parg)`](#function-vector_expandvector_t-vector-uint16_t-size-incarnate_element_fn-callback-void-parg)

> [`vector_push_back(vector_t hndl, const void *element)`](#function-vector_push_backvector_t-hndl-const-void-element)

> [`vector_pop_back(vector_t hndl, void *element)`](#function-vector_pop_backvector_t-hndl-void-element)

> [`vector_count(vector_t hndl, uint16_t *value)`](#function-vector_countvector_t-hndl-uint16_t-value)

> [`vector_at(vector_t hndl, uint16_t pos, void *element)`](#function-vector_atvector_t-hndl-uint16_t-pos-void-element)

> [`vector_set(vector_t hndl, uint16_t pos, const void *element)`](#function-vector_setvector_t-hndl-uint16_t-pos-const-void-element)

> [`vector_begin(vector_t hndl, void **it)`](#function-vector_beginvector_t-hndl-void-it)

> [`vector_end(vector_t hndl, void **it)`](#function-vector_endvector_t-hndl-void-it)

> [`vector_empty(vector_t hndl)`](#function-vector_emptyvector_t-hndl)

> [`vector_clear(vector_t hndl)`](#function-vector_clearvector_t-hndl)

> [`vector_insert(vector_t hndl, uint16_t at, const void *element)`](#function-vector_insertvector_t-hndl-uint16_t-at-const-void-element)

> [`vector_assign(vector_t hndl, uint16_t len, const void *elements)`](#function-vector_assignvector_t-hndl-uint16_t-len-const-void-elements)

> [`vector_erase(vector_t hndl, uint16_t at)`](#function-vector_erasevector_t-hndl-uint16_t-at)

> [`vector_append(vector_t hndl, uint16_t length, const void *elements)`](#function-vector_appendvector_t-hndl-uint16_t-length-const-void-elements)

> [`map_create(dup_fn copy_key, dup_fn copy_value, compare_key_fn comp_fn, destroy_key_fn destroy_key, destroy_value_fn destroy_value, handle_t *handle)`](#function-map_createdup_fn-copy_key-dup_fn-copy_value-compare_key_fn-comp_fn-destroy_key_fn-destroy_key-destroy_value_fn-destroy_value-handle_t-handle)

> [`map_create_nv(dup_fn copy_value, destroy_value_fn destroy_value, handle_t *handle)`](#function-map_create_nvdup_fn-copy_value-destroy_value_fn-destroy_value-handle_t-handle)

> [`map_add(handle_t map, const void *key, const void *value)`](#function-map_addhandle_t-map-const-void-key-const-void-value)

> [`map_remove(handle_t map, const void *key)`](#function-map_removehandle_t-map-const-void-key)

> [`map_close(handle_t map)`](#function-map_closehandle_t-map)

> [`map_find(handle_t map, const void *key, void **value)`](#function-map_findhandle_t-map-const-void-key-void-value)

> [`deque_create(uint16_t element_size, uint16_t length, handle_t *deque)`](#function-deque_createuint16_t-element_size-uint16_t-length-handle_t-deque)

> [`deque_close(handle_t deque)`](#function-deque_closehandle_t-deque)

> [`can_pop(handle_t deque)`](#function-can_pophandle_t-deque)

> [`count(handle_t deque, uint16_t *value)`](#function-counthandle_t-deque-uint16_t-value)

> [`push_back(handle_t deque, const void *item, uint32_t max_wait)`](#function-push_backhandle_t-deque-const-void-item-uint32_t-max_wait)

> [`pop_front(handle_t deque, void *item, uint32_t max_wait)`](#function-pop_fronthandle_t-deque-void-item-uint32_t-max_wait)

> [`capacity(handle_t deque, uint16_t *value)`](#function-capacityhandle_t-deque-uint16_t-value)

> [`reg_create_key(memid_t parent, const char *name, memid_t *key)`](#function-reg_create_keymemid_t-parent-const-char-name-memid_t-key)

> [`reg_open_key(memid_t parent, const char *name, memid_t *key)`](#function-reg_open_keymemid_t-parent-const-char-name-memid_t-key)

> [`reg_enum_key(memid_t key, field_datatype *type, uint16_t *length, void *data, uint16_t len, char *name, memid_t *child)`](#function-reg_enum_keymemid_t-key-field_datatype-type-uint16_t-length-void-data-uint16_t-len-char-name-memid_t-child)

> [`reg_delete_key(memid_t key)`](#function-reg_delete_keymemid_t-key)

> [`reg_delete_value(memid_t parent, const char *name)`](#function-reg_delete_valuememid_t-parent-const-char-name)

> [`reg_query_memid(memid_t entry, field_datatype *type, char *name, uint16_t *length, memid_t *parent)`](#function-reg_query_memidmemid_t-entry-field_datatype-type-char-name-uint16_t-length-memid_t-parent)

> [`reg_query_child(memid_t key, const char *entry, memid_t *memid, field_datatype *type, uint16_t *length)`](#function-reg_query_childmemid_t-key-const-char-entry-memid_t-memid-field_datatype-type-uint16_t-length)

> [`reg_rename_value(memid_t parent, const char *name, const char *new_name)`](#function-reg_rename_valuememid_t-parent-const-char-name-const-char-new_name)

> [`reg_get_int8(memid_t parent, const char *name, int8_t *result)`](#function-reg_get_int8memid_t-parent-const-char-name-int8_t-result)

> [`reg_set_int8(memid_t parent, const char *name, int8_t value)`](#function-reg_set_int8memid_t-parent-const-char-name-int8_t-value)

> [`reg_get_uint8(memid_t parent, const char *name, uint8_t *result)`](#function-reg_get_uint8memid_t-parent-const-char-name-uint8_t-result)

> [`reg_set_uint8(memid_t parent, const char *name, uint8_t value)`](#function-reg_set_uint8memid_t-parent-const-char-name-uint8_t-value)

> [`reg_get_int16(memid_t parent, const char *name, int16_t *result)`](#function-reg_get_int16memid_t-parent-const-char-name-int16_t-result)

> [`reg_set_int16(memid_t parent, const char *name, int16_t value)`](#function-reg_set_int16memid_t-parent-const-char-name-int16_t-value)

> [`reg_get_uint16(memid_t parent, const char *name, uint16_t *result)`](#function-reg_get_uint16memid_t-parent-const-char-name-uint16_t-result)

> [`reg_set_uint16(memid_t parent, const char *name, uint16_t value)`](#function-reg_set_uint16memid_t-parent-const-char-name-uint16_t-value)

> [`reg_get_int32(memid_t parent, const char *name, int32_t *result)`](#function-reg_get_int32memid_t-parent-const-char-name-int32_t-result)

> [`reg_set_int32(memid_t parent, const char *name, int32_t value)`](#function-reg_set_int32memid_t-parent-const-char-name-int32_t-value)

> [`reg_get_uint32(memid_t parent, const char *name, uint32_t *result)`](#function-reg_get_uint32memid_t-parent-const-char-name-uint32_t-result)

> [`reg_set_uint32(memid_t parent, const char *name, uint32_t value)`](#function-reg_set_uint32memid_t-parent-const-char-name-uint32_t-value)

> [`reg_get_lla(memid_t parent, const char *name, lla_t *result)`](#function-reg_get_llamemid_t-parent-const-char-name-lla_t-result)

> [`reg_set_lla(memid_t parent, const char *name, const lla_t *value)`](#function-reg_set_llamemid_t-parent-const-char-name-const-lla_t-value)

> [`reg_get_xyz(memid_t parent, const char *name, xyz_t *result)`](#function-reg_get_xyzmemid_t-parent-const-char-name-xyz_t-result)

> [`reg_set_xyz(memid_t parent, const char *name, const xyz_t *value)`](#function-reg_set_xyzmemid_t-parent-const-char-name-const-xyz_t-value)

> [`reg_get_matrix(memid_t parent, const char *name, matrix_t *result)`](#function-reg_get_matrixmemid_t-parent-const-char-name-matrix_t-result)

> [`reg_set_matrix(memid_t parent, const char *name, matrix_t *value)`](#function-reg_set_matrixmemid_t-parent-const-char-name-matrix_t-value)

> [`reg_get_qtn(memid_t parent, const char *name, qtn_t *result)`](#function-reg_get_qtnmemid_t-parent-const-char-name-qtn_t-result)

> [`reg_set_qtn(memid_t parent, const char *name, const qtn_t *value)`](#function-reg_set_qtnmemid_t-parent-const-char-name-const-qtn_t-value)

> [`reg_get_string(memid_t parent, const char *name, char *value, uint16_t *length)`](#function-reg_get_stringmemid_t-parent-const-char-name-char-value-uint16_t-length)

> [`reg_set_string(memid_t parent, const char *name, const char *value)`](#function-reg_set_stringmemid_t-parent-const-char-name-const-char-value)

> [`reg_get_float(memid_t parent, const char *name, float *result)`](#function-reg_get_floatmemid_t-parent-const-char-name-float-result)

> [`reg_set_float(memid_t parent, const char *name, float value)`](#function-reg_set_floatmemid_t-parent-const-char-name-float-value)

> [`reg_get_bool(memid_t parent, const char *name, bool *result)`](#function-reg_get_boolmemid_t-parent-const-char-name-bool-result)

> [`reg_set_bool(memid_t parent, const char *name, bool value)`](#function-reg_set_boolmemid_t-parent-const-char-name-bool-value)

> [`comm_create_device(memid_t key, handle_t *device)`](#function-comm_create_devicememid_t-key-handle_t-device)

> [`comm_close_device(handle_t device)`](#function-comm_close_devicehandle_t-device)

> [`comm_write(handle_t device, const byte_t *data, uint16_t len, uint32_t timeout)`](#function-comm_writehandle_t-device-const-byte_t-data-uint16_t-len-uint32_t-timeout)

> [`comm_read(handle_t device, byte_t *data, uint16_t len, uint16_t *bytes_read, uint32_t timeout)`](#function-comm_readhandle_t-device-byte_t-data-uint16_t-len-uint16_t-bytes_read-uint32_t-timeout)

> [`comm_ioctl(handle_t device, ioctl_type type, const void *in_buffer,`](#function-comm_ioctlhandle_t-device-ioctl_type-type-const-void-in_buffer)

> [`stream_open(memid_t parent, const char *path, handle_t *stream)`](#function-stream_openmemid_t-parent-const-char-path-handle_t-stream)

> [`stream_create(memid_t parent, const char *path, handle_t *stream)`](#function-stream_creatememid_t-parent-const-char-path-handle_t-stream)

> [`manifest_open(const char *path, handle_t *stream)`](#function-manifest_openconst-char-path-handle_t-stream)

> [`stream_close(handle_t stream)`](#function-stream_closehandle_t-stream)

> [`stream_delete(handle_t stream)`](#function-stream_deletehandle_t-stream)

> [`stream_eof(handle_t stream)`](#function-stream_eofhandle_t-stream)

> [`stream_read(handle_t stream, void *buffer, uint16_t size, uint16_t *read)`](#function-stream_readhandle_t-stream-void-buffer-uint16_t-size-uint16_t-read)

> [`stream_write(handle_t stream, const void *buffer, uint16_t size)`](#function-stream_writehandle_t-stream-const-void-buffer-uint16_t-size)

> [`stream_getpos(handle_t stream, uint16_t *pos)`](#function-stream_getposhandle_t-stream-uint16_t-pos)

> [`stream_setpos(handle_t stream, uint16_t pos)`](#function-stream_setposhandle_t-stream-uint16_t-pos)

> [`stream_length(handle_t stream, uint16_t *length)`](#function-stream_lengthhandle_t-stream-uint16_t-length)

> [`stream_truncate(handle_t stream, uint16_t length)`](#function-stream_truncatehandle_t-stream-uint16_t-length)

> [`stream_copy(handle_t from, handle_t to)`](#function-stream_copyhandle_t-from-handle_t-to)

> [`stream_path(handle_t stream, bool full_path, uint16_t path_length, char *path)`](#function-stream_pathhandle_t-stream-bool-full_path-uint16_t-path_length-char-path)

> [`strstream_create(const char *lit, handle_t *stream)`](#function-strstream_createconst-char-lit-handle_t-stream)

> [`strstream_get(handle_t stream, const char **lit)`](#function-strstream_gethandle_t-stream-const-char-lit)

> [`stream_printf(handle_t stream, const char *format, ...)`](#function-stream_printfhandle_t-stream-const-char-format-)

> [`stream_vprintf(handle_t stream, const char *fmt, va_list ap)`](#function-stream_vprintfhandle_t-stream-const-char-fmt-va_list-ap)

> [`get_arg_fn(uint16_t arg, void *argv, scan_type dt, void *value)`](#function-get_arg_fnuint16_t-arg-void-argv-scan_type-dt-void-value)

> [`stream_printf_cb(handle_t stream, const char *format, get_arg_fn cb, void *argv)`](#function-stream_printf_cbhandle_t-stream-const-char-format-get_arg_fn-cb-void-argv)

> [`stream_scanf_cb(handle_t stream, const char *format, get_arg_fn cb, void *argv)`](#function-stream_scanf_cbhandle_t-stream-const-char-format-get_arg_fn-cb-void-argv)

> [`stream_scanf(handle_t stream, const char *format, ...)`](#function-stream_scanfhandle_t-stream-const-char-format-)

> [`stream_vscanf(handle_t stream, const char *fmt, va_list ap)`](#function-stream_vscanfhandle_t-stream-const-char-fmt-va_list-ap)

> [`stream_getc(handle_t stream, char *ch)`](#function-stream_getchandle_t-stream-char-ch)

> [`stream_putc(handle_t stream, char ch)`](#function-stream_putchandle_t-stream-char-ch)

> [`stream_ungetc(handle_t stream, char ch`](#function-stream_ungetchandle_t-stream-char-ch)

> [`stream_gets(handle_t stream, char *buffer, uint16_t len)`](#function-stream_getshandle_t-stream-char-buffer-uint16_t-len)

> [`stream_puts(handle_t stream, const char *str)`](#function-stream_putshandle_t-stream-const-char-str)

> [`scheduler_init()`](#function-scheduler_init)

> [`neutron_run()`](#function-neutron_run)



**Structs**:

> [`canas_msg_t`](#struct-canas_msg_t)

> [`canmsg_t`](#struct-canmsg_t)

> [`lla_t`](#struct-lla_t)

> [`xyz_t`](#struct-xyz_t)

> [`qtn_t`](#struct-qtn_t)

> [`matrix_t`](#struct-matrix_t)

> [`msg_hook_t`](#struct-msg_hook_t)


## Functions

The module `neutron.h` defines the following functions.

### Function `create_can_msg_int16(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int16_t data)`

Create a can message sending a 16bit integer

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_int16_2(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int16_t data1, int16_t data2)`

Create a can message sending two 16bit integers

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data1`: Data to send         
- `data2`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_uint16(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint16_t data)`

Create a can message sending a 16bit unsigned integer

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_uint16_2(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint16_t data1, uint16_t data2)`

Create a can message sending two unsigned 16bit integers

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data1`: Data to send         
- `data2`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_int32(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int32_t data)`

Create a can message sending a 32bit integer

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_uint32(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint32_t data)`

Create a can message sending a 32bit unsigned integer

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_float(canmsg_t *msg, uint16_t message_id, uint8_t service_code, float data)`

Create a can message sending a floating point value

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_int8(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int8_t data)`

Create a can message sending an 8bit integer

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_int8_2(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int8_t data1, int8_t data2)`

Create a can message sending two 8bit integers

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data1`: Data to send         
- `data2`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_int8_3(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int8_t data1, int8_t data2, int8_t data3)`

Create a can message sending three 8bit integers

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data1`: Data to send         
- `data2`: Data to send         
- `data3`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_int8_4(canmsg_t *msg, uint16_t message_id, uint8_t service_code, int8_t data1, int8_t data2, int8_t data3, int8_t data4)`

Create a can message sending four 8bit integers

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data1`: Data to send         
- `data2`: Data to send         
- `data3`: Data to send         
- `data4`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_uint8(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint8_t data)`

Create a can message sending an 8bit unsigned integer

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_uint8_2(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint8_t data1, uint8_t data2)`

Create a can message sending two 8bit unsigned integers

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data1`: Data to send         
- `data2`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_uint8_3(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint8_t data1, uint8_t data2, uint8_t data3)`

Create a can message sending three 8bit unsigned integers

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data1`: Data to send         
- `data2`: Data to send         
- `data3`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `create_can_msg_uint8_4(canmsg_t *msg, uint16_t message_id, uint8_t service_code, uint8_t data1, uint8_t data2, uint8_t data3, uint8_t data4)`

Create a can message sending four 8bit unsigned integers

**Parameters:**

- `msg`: Message to construct
- `message_id`: 11 bit CANAerspace ID
- `service_code`: Message service code
- `data1`: Data to send         
- `data2`: Data to send         
- `data3`: Data to send         
- `data4`: Data to send         

**Returns:**

- pointer to message that is constructed.

Back to [module description](#module-neutronh).

### Function `get_param_float(const canmsg_t *msg, float *value)`



**Parameters:**

- `msg`: Message to extract parameter from
- `value`: extracted value

**Returns:**

- s_ok if the message can be coerced to a float, and the data is returned

Back to [module description](#module-neutronh).

### Function `get_param_int8(const canmsg_t *msg, int8_t *value)`



**Parameters:**

- `msg`: Message to extract parameter from
- `index`: Index of the value (0..3)
- `value`: extracted value

**Returns:**

- s_ok if the message can be coerced to an int8, and the data is returned

Back to [module description](#module-neutronh).

### Function `get_param_uint8(const canmsg_t *msg, uint8_t *value)`



**Parameters:**

- `msg`: Message to extract parameter from
- `index`: Index of the value (0..3)
- `value`: extracted value

**Returns:**

- s_ok if the message can be coerced to an uint8, and the data is returned

Back to [module description](#module-neutronh).

### Function `get_param_int16(const canmsg_t *msg, int16_t *value)`



**Parameters:**

- `msg`: Message to extract parameter from
- `index`: Index of the value (0..1)
- `value`: extracted value

**Returns:**

- s_ok if the message can be coerced to an int16, and the data is returned

Back to [module description](#module-neutronh).

### Function `get_param_uint16(const canmsg_t *msg, uint16_t *value)`



**Parameters:**

- `msg`: Message to extract parameter from
- `index`: Index of the value (0..1)
- `value`: extracted value

**Returns:**

- s_ok if the message can be coerced to an int, and the data is returned

Back to [module description](#module-neutronh).

### Function `get_param_int32(const canmsg_t *msg, int32_t *value)`



**Parameters:**

- `msg`: Message to extract parameter from
- `value`: extracted value

**Returns:**

- s_ok if the message can be coerced to an int32, and the data is returned

Back to [module description](#module-neutronh).

### Function `get_param_uint32(const canmsg_t *msg, uint32_t *value)`



**Parameters:**

- `msg`: Message to extract parameter from
- `value`: extracted value

**Returns:**

- s_ok if the message can be coerced to an uint32, and the data is returned

Back to [module description](#module-neutronh).

### Function `can_send(canmsg_t *)`

queue a can message to be sent.  Will update node_id and message_code to correct values

**Parameters:**

- `message`: to send

**Returns:**

- result_t s_ok if sent OK.

Back to [module description](#module-neutronh).

### Function `can_send(canmsg_t *)`

queue a can message to be sent.  Does not set node_id, message_code or service_code

**Parameters:**

- `message`: to send

**Returns:**

- result_t s_ok if sent OK.

Back to [module description](#module-neutronh).

### Function `can_send(canmsg_t *)`

queue a can message to be sent. Will only set the node_id

**Parameters:**

- `message`: to send

**Returns:**

- result_t s_ok if sent OK.

Back to [module description](#module-neutronh).

### Function `register_service(uint8_t service, msg_hook_fn handler)`

Register a service handler

**Parameters:**

- `service`: service ID, cannot be 0
- `handler`: handler

**Returns:**

- s_ok if the handler installed ok

Back to [module description](#module-neutronh).

### Function `subscribe(msg_hook_t *handler)`

register a call-back function to handle messages.

**Parameters:**

- `handler`: Handler to add to the hook chain

**Returns:**

- s_ok if the handler can be added

Back to [module description](#module-neutronh).

### Function `unsubscribe(msg_hook_t *handler)`

Remove the msg hook function

**Parameters:**

- `handler`: Handler to remove from the hook chain

**Returns:**

- s_ok if the handler can be removed

Back to [module description](#module-neutronh).

### Function `publish_float(uint16_t id, float value)`

Update the datapoint with a float value

**Parameters:**

- `id`: Can ID to publish
- `value`: value to publish

**Returns:**

- s_ok if the datapoint is registered with the publisher

Back to [module description](#module-neutronh).

### Function `publish_int8(uint16_t id, const int8_t *value, uint16_t len)`

Update the datapoint with a series of 8 bit integers

**Parameters:**

- `id`: Can ID to publish
- `value`: values to publish
- `len`: number to publish (1..4)

**Returns:**

- s_ok if the datapoint is registered with the publisher

Back to [module description](#module-neutronh).

### Function `publish_uint8(uint16_t id, const uint8_t *value, uint16_t len)`

Update the datapoint with a series of 8 bit unsigned integers

**Parameters:**

- `id`: Can ID to publish
- `value`: values to publish
- `len`: number to publish (1..4)

**Returns:**

- s_ok if the datapoint is registered with the publisher

Back to [module description](#module-neutronh).

### Function `publish_int16(uint16_t id, const int16_t *value, uint16_t len)`

Update the datapoint with a series of 16 bit integers

**Parameters:**

- `id`: Can ID to publish
- `value`: values to publish
- `len`: number to publish (1..2)

**Returns:**

- s_ok if the datapoint is registered with the publisher

Back to [module description](#module-neutronh).

### Function `publish_uint16(uint16_t id, const uint16_t *value, uint16_t len)`

Update the datapoint with a series of 16 bit unsigned integers

**Parameters:**

- `id`: Can ID to publish
- `value`: values to publish
- `len`: number to publish (1..2)

**Returns:**

- s_ok if the datapoint is registered with the publisher

Back to [module description](#module-neutronh).

### Function `publish_int32(uint16_t id, int32_t value)`

Update the datapoint with a 32bit value

**Parameters:**

- `id`: Can ID to publish
- `value`: values to publish

**Returns:**

- s_ok if the datapoint is registered with the publisher

Back to [module description](#module-neutronh).

### Function `publish_uint32(uint16_t id, uint32_t value)`

Update the datapoint with a 32bit value

**Parameters:**

- `id`: Can ID to publish
- `value`: values to publish

**Returns:**

- s_ok if the datapoint is registered with the publisher

Back to [module description](#module-neutronh).

### Function `get_datapoint_int8(uint16_t id, int8_t *value, uint16_t *len)`

Return the value of a datapoint as a int8_t

**Parameters:**

- `id`: The id to publish
- `value`: The value to get
- `len`: Size of value array when called, returned with actual number read

**Returns:**

- s_ok if the datapoint is found, e_not_found if not.

Back to [module description](#module-neutronh).

### Function `get_datapoint_uint8(uint16_t id, uint8_t *value, uint16_t *len)`

Return the value of a datapoint as a uint8_t

**Parameters:**

- `id`: The id to publish
- `value`: The value to get
- `len`: Size of value array when called, returned with actual number read

**Returns:**

- s_ok if the datapoint is found, e_not_found if not.

Back to [module description](#module-neutronh).

### Function `get_datapoint_int16(uint16_t id, int16_t *value, uint16_t *len)`

Return the value of a datapoint as a int16_t

**Parameters:**

- `id`: The id to publish
- `value`: The value to get
- `len`: Size of value array when called, returned with actual number read

**Returns:**

- s_ok if the datapoint is found, e_not_found if not.

Back to [module description](#module-neutronh).

### Function `get_datapoint_uint16(uint16_t id, uint16_t *value, uint16_t *len)`

Return the value of a datapoint as a uint16_t

**Parameters:**

- `id`: The id to publish
- `value`: The value to get
- `len`: Size of value array when called, returned with actual number read

**Returns:**

- s_ok if the datapoint is found, e_not_found if not.

Back to [module description](#module-neutronh).

### Function `get_datapoint_int32(uint16_t id, int32_t *value)`

Return the value of a datapoint as a int32_t

**Parameters:**

- `id`: The id to publish
- `value`: The value to get

**Returns:**

- s_ok if the datapoint is found, e_not_found if not.

Back to [module description](#module-neutronh).

### Function `get_datapoint_uint32(uint16_t id, uint32_t *value)`

Return the value of a datapoint as a uint32_t

**Parameters:**

- `id`: The id to publish
- `value`: The value to get

**Returns:**

- s_ok if the datapoint is found, e_not_found if not.

Back to [module description](#module-neutronh).

### Function `get_datapoint_float(uint16_t id, float *value)`

Return the value of a datapoint as a float

**Parameters:**

- `id`: The id to publish
- `value`: The value to get

**Returns:**

- s_ok if the datapoint is found, e_not_found if not.

Back to [module description](#module-neutronh).

### Function `kmalloc(size_t size)`

Allocate a block of memory, thread-safe

**Parameters:**

- `size`: size to allocate

**Returns:**

- pointer to memory, 0 if failed

Back to [module description](#module-neutronh).

### Function `kfree(void *mem)`

Free a kernel allocated block of memory, thread-safe

**Parameters:**

- `mem`: memory to free

**Returns:**

No return

Back to [module description](#module-neutronh).

### Function `krealloc(void *mem, size_t new_size)`

Resize the buffer to be new_size, thread-safe

**Parameters:**

- `mem`: pointer to the existing buffer
- `new_size`: new size of the buffer

**Returns:**

- pointer to the new buffer

Back to [module description](#module-neutronh).

### Function `kstrdup(const char *str)`

Thread safe string duplicate

**Parameters:**

- `str`: string to copy

**Returns:**

- the duplicated string, can be freed with kfree

Back to [module description](#module-neutronh).

### Function `semaphore_create(handle_t *semp)`

Create a new semaphore

**Parameters:**

- `semp`: newly constructed semaphore

**Returns:**

- s_ok if resources available to create the semaphore

Back to [module description](#module-neutronh).

### Function `semaphore_close(handle_t hndl)`

Close a semaphore and release all resources

**Parameters:**

- `hndl`: semaphore to close

**Returns:**

- s_ok if all closed

Back to [module description](#module-neutronh).

### Function `semaphore_signal(handle_t semaphore)`

signal that an event is set.  Should be called from an interrupt service
routine.

**Parameters:**

- `event_mask`: 

**Returns:**

- s_ok if signaled ok

Back to [module description](#module-neutronh).

### Function `semaphore_wait(handle_t semaphore, uint32_t ticks)`

Suspend the calling task, waiting for an event

**Parameters:**

- `event_mask`: event to wait on.

**Returns:**

- s s_ok if the event was signaled, s_false if timeout

Back to [module description](#module-neutronh).

### Function `task_create(const char *name, uint16_t stack_size, task_callback callback, void *parg, uint8_t priority, handle_t *task)`

Create a new scheduled task

**Parameters:**

- `name`: name of the task
- `stack_size`: size of stack to allocate (words)
- `callback`: task main routine
- `parg`: argument to pass to task
- `priority`: initial priority
- `task`: created task handle

**Returns:**

- s_ok if task created ok

Back to [module description](#module-neutronh).

### Function `set_task_priority(handle_t task, uint8_t priority)`

Change the priority of a scheduled task

**Parameters:**

- `task`: task to change
- `priority`: priority to set

**Returns:**

- s_ok if priority set

Back to [module description](#module-neutronh).

### Function `get_task_priority(handle_t task, uint8_t *priority)`

Return the priority for a task

**Parameters:**

- `task`: task to query
- `priority`: assigned priority

**Returns:**

- s_ok if task is valid

Back to [module description](#module-neutronh).

### Function `task_suspend(handle_t task)`

Suspend a task

**Parameters:**

- `task`: 

**Returns:**

- s_ok if suspended

Back to [module description](#module-neutronh).

### Function `task_resume(handle_t task)`

Resume a suspended task

**Parameters:**

- `task`: task to resume

**Returns:**

- s_ok if task resumed ok

Back to [module description](#module-neutronh).

### Function `task_sleep(uint32_t n)`

Suspend the current task

**Parameters:**

- `n`: milliseconds to suspend

**Returns:**

- s_ok after delay

Back to [module description](#module-neutronh).

### Function `close_task(handle_t h)`

Close a task

**Parameters:**

- `h`: Handle to the task

**Returns:**

- s_ok if task is closed

Back to [module description](#module-neutronh).

### Function `ticks()`

return the 1khz tick counter

**Parameters:**

No parameters

**Returns:**

- 

Back to [module description](#module-neutronh).

### Function `yield()`

This is used to force a context switch.

**Parameters:**

No parameters

**Returns:**

No return

Back to [module description](#module-neutronh).

### Function `vector_create(uint16_t element_size, vector_t *hndl)`

Create a dynamic vector

**Parameters:**

- `element_size`: size of the elements
- `length`: number of elements
- `vector`: resulting vector

**Returns:**

- s_ok if vector created ok

Back to [module description](#module-neutronh).

### Function `vector_copy(uint16_t element_size, uint16_t length, const void *elements, vector_t *hndl)`

Create a new vector and copy the elements into it

**Parameters:**

- `element_size`: size of the element
- `length`: number of elements
- `elements`: elements to create vector with
- `hndl`: resulting vector

**Returns:**

- s_ok if created ok

Back to [module description](#module-neutronh).

### Function `vector_close(vector_t hndl)`

Release a vector

**Parameters:**

- `hndl`: vector to release

**Returns:**

- s_ok if released ok

Back to [module description](#module-neutronh).

### Function `vector_expand(vector_t vector, uint16_t size, incarnate_element_fn callback, void *parg)`

Expand the vector to a minimum size and call-back to construct each element

**Parameters:**

- `vector`: vector to expand
- `size`: number of
- `callback`: constructor callback, if 0 then element filled with 0
- `parg`: optional argument

**Returns:**

- s_ok if expanded ok

Back to [module description](#module-neutronh).

### Function `vector_push_back(vector_t hndl, const void *element)`

Push an element to the back of the vector

**Parameters:**

- `hndl`: Vector to append to
- `element`: element to append

**Returns:**

- s_ok if appended ok

Back to [module description](#module-neutronh).

### Function `vector_pop_back(vector_t hndl, void *element)`

Return the last element from the vector and remove it

**Parameters:**

- `hndl`: Vector to change
- `element`: Element removed

**Returns:**

- s_ok if there is an element available

Back to [module description](#module-neutronh).

### Function `vector_count(vector_t hndl, uint16_t *value)`

Return the number of elements in the vector

**Parameters:**

- `hndl`: Vector to query
- `value`: Number of elements

**Returns:**

- s_ok if a valid vector

Back to [module description](#module-neutronh).

### Function `vector_at(vector_t hndl, uint16_t pos, void *element)`

Retrieve an element at a position

**Parameters:**

- `hndl`: Vector to query
- `pos`: Position to query
- `element`: Copy of element at a position

**Returns:**

- s_ok if a valid position and the element was copied

Back to [module description](#module-neutronh).

### Function `vector_set(vector_t hndl, uint16_t pos, const void *element)`

Set an element at a position

**Parameters:**

- `hndl`: Vector to query
- `pos`: Position to query
- `element`: Element at a position

**Returns:**

- s_ok if a valid position and the element was copied

Back to [module description](#module-neutronh).

### Function `vector_begin(vector_t hndl, void **it)`

Return a pointer to the start of the vector

**Parameters:**

- `hndl`: Vector to query
- `it`: Pointer to the start of the vector storage

**Returns:**

- s_ok if the vaector is valid

Back to [module description](#module-neutronh).

### Function `vector_end(vector_t hndl, void **it)`

Return a pointer to the end of the vector +1 i.e. vector_begin[vector_count]

**Parameters:**

- `hndl`: Vector to query
- `it`: Pointer to the start of the vector storage

**Returns:**

- s_ok if the vaector is valid

Back to [module description](#module-neutronh).

### Function `vector_empty(vector_t hndl)`

Return s_ok if the vector is empty (0 elements)

**Parameters:**

- `hndl`: Handle to the vector

**Returns:**

- s_ok if empty, s_false if not

Back to [module description](#module-neutronh).

### Function `vector_clear(vector_t hndl)`

Remove all elements from a vector

**Parameters:**

- `hndl`: Vector to clear

**Returns:**

- s_ok if a valid vector

Back to [module description](#module-neutronh).

### Function `vector_insert(vector_t hndl, uint16_t at, const void *element)`

Insert an element into a vector

**Parameters:**

- `hndl`: Vector to change
- `at`: position in the vector, must be less than vector_count
- `element`: element to copy into the vector

**Returns:**

- s_ok if copied ok

Back to [module description](#module-neutronh).

### Function `vector_assign(vector_t hndl, uint16_t len, const void *elements)`

Assign content as the vector

**Parameters:**

- `hndl`: Handle to a created contained
- `len`: Number of elements to assign
- `elements`: Elements

**Returns:**

- s_ok if assigned ok

Back to [module description](#module-neutronh).

### Function `vector_erase(vector_t hndl, uint16_t at)`

Remove an element from a vector

**Parameters:**

- `hndl`: Vector to change
- `at`: Element to remove

**Returns:**

- s_ok if removed ok

Back to [module description](#module-neutronh).

### Function `vector_append(vector_t hndl, uint16_t length, const void *elements)`

Append the elements to a vector

**Parameters:**

- `hndl`: Vector to change
- `at`: position in the vector
- `length`: Number of elements to append
- `elements`: Elements to add to the vector

**Returns:**

- s_ok if elements appended ok

Back to [module description](#module-neutronh).

### Function `map_create(dup_fn copy_key, dup_fn copy_value, compare_key_fn comp_fn, destroy_key_fn destroy_key, destroy_value_fn destroy_value, handle_t *handle)`

Create a map of key:value pairs

**Parameters:**

- `comp_fn`: Compare two keys
- `destroy_key`: Destroy a key
- `destroy_value`: Destroy a value
- `handle`: created map

**Returns:**

- s_ok if created ok

Back to [module description](#module-neutronh).

### Function `map_create_nv(dup_fn copy_value, destroy_value_fn destroy_value, handle_t *handle)`

Create a string:value map to store named values

**Parameters:**

- `value_size`: Size of value stored
- `destroy_value`: Function to destroy a value, can be 0
- `handle`: Created map

**Returns:**

- s_ok if map created ok

Back to [module description](#module-neutronh).

### Function `map_add(handle_t map, const void *key, const void *value)`

Add a value to a map

**Parameters:**

- `key`: key value
- `value`: data to store

**Returns:**

- s_ok if added

Back to [module description](#module-neutronh).

### Function `map_remove(handle_t map, const void *key)`

Remove and destroy an item from the map

**Parameters:**

- `map`: Map to remove from
- `key`: Key to use

**Returns:**

- s_ok if removed ok

Back to [module description](#module-neutronh).

### Function `map_close(handle_t map)`

Close and release all resources

**Parameters:**

- `map`: Map to release

**Returns:**

- s_ok if released ok

Back to [module description](#module-neutronh).

### Function `map_find(handle_t map, const void *key, void **value)`

Find an item in the map

**Parameters:**

- `map`: Map to lookup
- `key`: Key to match
- `value`: Value if found

**Returns:**

- s_ok if value found

Back to [module description](#module-neutronh).

### Function `deque_create(uint16_t element_size, uint16_t length, handle_t *deque)`

Create a queue and initialize it

**Parameters:**

- `element_size`: Size of elements in the deque
- `length`: Number of elements in the deque
- `deque`: handle to the deque

**Returns:**

- s_ok if created ok

Back to [module description](#module-neutronh).

### Function `deque_close(handle_t deque)`

Release a deque and return all resources

**Parameters:**

- `deque`: Deque to release

**Returns:**

- s_ok if released ok

Back to [module description](#module-neutronh).

### Function `can_pop(handle_t deque)`

return true if there is an item on the queue

**Parameters:**

- `queue`: to pop

**Returns:**

- s_true if an item available, s_false if not

Back to [module description](#module-neutronh).

### Function `count(handle_t deque, uint16_t *value)`

Number of items in the deque
@result s_ok if a valid queue

**Parameters:**

- `deque`: deque to query
- `value`: number of items in the deque

**Returns:**

No return

Back to [module description](#module-neutronh).

### Function `push_back(handle_t deque, const void *item, uint32_t max_wait)`

Push an item onto the deque.  will block if no space

**Parameters:**

- `deque`: queue to push onto
- `item`: item to copy onto queue

**Returns:**

No return

Back to [module description](#module-neutronh).

### Function `pop_front(handle_t deque, void *item, uint32_t max_wait)`

Remove an item from a queue

**Parameters:**

- `deque`: deque to pop from
- `item`: if non 0 copy of item

**Returns:**

No return

Back to [module description](#module-neutronh).

### Function `capacity(handle_t deque, uint16_t *value)`

Return the number of items that can be in a deque

**Parameters:**

- `deque`: Queue to query
- `value`: number of items that can be added to the queue

**Returns:**

- s_ok if a valid deque

Back to [module description](#module-neutronh).

### Function `reg_create_key(memid_t parent, const char *name, memid_t *key)`

Create a registry key
@remarks If the key exists, then is equivalent to an open call

**Parameters:**

- `parent`: Parent key to create within, 0 for root
- `name`: Path to the key
- `key`: Key created

**Returns:**

- s_ok if created ok

Back to [module description](#module-neutronh).

### Function `reg_open_key(memid_t parent, const char *name, memid_t *key)`

Open a registry key

**Parameters:**

- `parent`: parent to open relative to
- `name`: path to a key
- `key`: resulting key

**Returns:**

- 

Back to [module description](#module-neutronh).

### Function `reg_enum_key(memid_t key, field_datatype *type, uint16_t *length, void *data, uint16_t len, char *name, memid_t *child)`

Enumerate the children of a key


**Parameters:**

- `key`: Key to enumerate
- `type`: Type of child key, if not field_none then will restrict result
- `length`: Length of enumerated key, when called sets the size of the data area if non-0
- `data`: Data buffer for result if child is not field_key
- `len`: length of name buffer
- `name`: buffer for name
- `child`: Resulting child key, when called if non-0 then the next key is used

**Returns:**

- s_ok if key found ok

### Example:

~~~c
// example to enumerate keys:
char name[17];
field_datatype type = 0;
// must be 0 on first call
memid_t child = 0;
result_t result;

while(succeeded(result = reg_enum_key(0, &type, 0, 0, 17, name, &child)))
 *    {
// field_datatype has the field type, name is the child name
field_datatype = 0;
 *    }

~~~

Back to [module description](#module-neutronh).

### Function `reg_delete_key(memid_t key)`

Remove a key, all sub-keys and values

**Parameters:**

- `key`: Key to remove

**Returns:**

- s_ok if completed ok

Back to [module description](#module-neutronh).

### Function `reg_delete_value(memid_t parent, const char *name)`

Remove a value

**Parameters:**

- `parent`: Parent key to remove from
- `name`: Name of the value to remove

**Returns:**

- 

Back to [module description](#module-neutronh).

### Function `reg_query_memid(memid_t entry, field_datatype *type, char *name, uint16_t *length, memid_t *parent)`

Return the information about a memid

**Parameters:**

- `entry`: memid to query
- `type`: Returned type of the entry
- `name`: Name of the entry must be REG_NAME_MAX length
- `length`: Length of the entry
- `parent`: Memid of th parent of the key

**Returns:**

- s_ok if a valid memid.

Back to [module description](#module-neutronh).

### Function `reg_query_child(memid_t key, const char *entry, memid_t *memid, field_datatype *type, uint16_t *length)`

Return the information about a child

**Parameters:**

- `key`: parent key
- `entry`: name of entry to query
- `type`: Returned type of the entry
- `name`: Name of the entry
- `length`: Length of the entry
- `memid`: Memid of the child

**Returns:**

- s_ok if a valid memid.

Back to [module description](#module-neutronh).

### Function `reg_rename_value(memid_t parent, const char *name, const char *new_name)`

Rename a value

**Parameters:**

- `parent`: Parent key
- `name`: Value name
- `new_name`: New Name

**Returns:**

- s_ok if the value was renamed

Back to [module description](#module-neutronh).

### Function `reg_get_int8(memid_t parent, const char *name, int8_t *result)`

Read a int8_t setting from the registry

**Parameters:**

- `parent`: ID of the setting
- `result`: Where to put the word read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_int8(memid_t parent, const char *name, int8_t value)`

Write a int8_t setting

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_uint8(memid_t parent, const char *name, uint8_t *result)`

Read a uint8_t setting from the registry

**Parameters:**

- `memid`: ID of the setting
- `result`: Where to put the word read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_uint8(memid_t parent, const char *name, uint8_t value)`

Write a uint8_t setting

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_int16(memid_t parent, const char *name, int16_t *result)`

Read a int16_t setting from the registry

**Parameters:**

- `parent`: ID of the setting
- `result`: Where to put the word read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_int16(memid_t parent, const char *name, int16_t value)`

Write a int16_t setting

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_uint16(memid_t parent, const char *name, uint16_t *result)`

Read a uint16_t setting from the registry

**Parameters:**

- `memid`: ID of the setting
- `result`: Where to put the word read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_uint16(memid_t parent, const char *name, uint16_t value)`

Write a uint16_t setting

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_int32(memid_t parent, const char *name, int32_t *result)`

Read a int32_t setting from the registry

**Parameters:**

- `memid`: ID of the setting
- `result`: Where to put the word read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_int32(memid_t parent, const char *name, int32_t value)`

Write a int32_t setting

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_uint32(memid_t parent, const char *name, uint32_t *result)`

Read a uint32_t setting from the registry

**Parameters:**

- `memid`: ID of the setting
- `result`: Where to put the word read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_uint32(memid_t parent, const char *name, uint32_t value)`

Write a uint32_t setting

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_lla(memid_t parent, const char *name, lla_t *result)`

Read a lla_t setting from the registry

**Parameters:**

- `memid`: ID of the setting
- `result`: Where to put the word read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_lla(memid_t parent, const char *name, const lla_t *value)`

Write a lla_t setting

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_xyz(memid_t parent, const char *name, xyz_t *result)`

Read a xyz_t setting from the registry

**Parameters:**

- `memid`: ID of the setting
- `result`: Where to put the word read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_xyz(memid_t parent, const char *name, const xyz_t *value)`

Write a xyz_t setting

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_matrix(memid_t parent, const char *name, matrix_t *result)`

Read a matrix_t setting from the registry

**Parameters:**

- `memid`: ID of the setting
- `result`: Where to put the word read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_matrix(memid_t parent, const char *name, matrix_t *value)`

Write a matrix_t setting

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_qtn(memid_t parent, const char *name, qtn_t *result)`

Read a qtn_t setting from the registry

**Parameters:**

- `memid`: ID of the setting
- `result`: Where to put the word read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_qtn(memid_t parent, const char *name, const qtn_t *value)`

Write a qtn_t setting

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_string(memid_t parent, const char *name, char *value, uint16_t *length)`

Read a string from the registry

**Parameters:**

- `parent`: Parent key
- `name`: name of the setting
- `value`: buffer with the string, if 0 then actual length returned in length
- `length`: length of buffer if defined, otherwise where length returned

**Returns:**

- s_ok if string read

Back to [module description](#module-neutronh).

### Function `reg_set_string(memid_t parent, const char *name, const char *value)`

Write a string setting

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_float(memid_t parent, const char *name, float *result)`

Read a float from the registry

**Parameters:**

- `memid`: ID of the setting
- `result`: value to read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_float(memid_t parent, const char *name, float value)`

Write a float to the registry

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `reg_get_bool(memid_t parent, const char *name, bool *result)`

Read a bool from the registry

**Parameters:**

- `memid`: ID of the setting
- `result`: value to read

**Returns:**

- true if the setting can be read

Back to [module description](#module-neutronh).

### Function `reg_set_bool(memid_t parent, const char *name, bool value)`

Write a bool to the registry

**Parameters:**

- `memid`: ID of the setting
- `value`: value to write

**Returns:**

- true if the setting can be written

Back to [module description](#module-neutronh).

### Function `comm_create_device(memid_t key, handle_t *device)`

Open a new comms device

**Parameters:**

- `key`: Registry key that holds the setup information
- `worker`: Semaphore used to block calling thread on
- `device`: resulting comms device

**Returns:**

- s_ok if device is opened ok

Back to [module description](#module-neutronh).

### Function `comm_close_device(handle_t device)`

Close a communications device

**Parameters:**

- `device`: Device to close

**Returns:**

- s_ok if closed ok

Back to [module description](#module-neutronh).

### Function `comm_write(handle_t device, const byte_t *data, uint16_t len, uint32_t timeout)`

Write a string to the comms device
@remark this is a blocking call and will only return when the timeout is reached or
all characters are sent

**Parameters:**

- `device`: Device to write to
- `data`: Character string to write
- `len`: length of the buffer to write
- `timeout`: max milliseconds to wait to send each byte

**Returns:**

- s_ok if written ok

Back to [module description](#module-neutronh).

### Function `comm_read(handle_t device, byte_t *data, uint16_t len, uint16_t *bytes_read, uint32_t timeout)`

Read bytes from the comms device

**Parameters:**

- `device`: Device to read from
- `data`: Data to read
- `len`: Length of read buffer
- `bytes_read`: How many bytes read
- `timeout`: Max milliseconds to wait for each character

**Returns:**

- s_ok if bytes were read

Back to [module description](#module-neutronh).

### Function `comm_ioctl(handle_t device, ioctl_type type, const void *in_buffer,`

    uint16_t in_buffer_size, void *out_buffer, uint16_t out_buffer_size,
               uint16_t *size_returned)
Perform an IOCTL on the device

**Parameters:**

- `device`: Device to control
- `type`: Type of ioctl
- `in_buffer`: Data to be assigned
- `in_buffer_size`: Size of data
- `out_buffer`: Data to be received
- `out_buffer_size`: Size of out buffer
- `size_returned`: Actual result size

**Returns:**

- s_ok if IOCTL performed.

Back to [module description](#module-neutronh).

### Function `stream_open(memid_t parent, const char *path, handle_t *stream)`

Open a stream given a path.

**Parameters:**

- `parent`: registry key the path is relative to, 0 for root
- `path`: path to the stream
- `stream`: opened stream

**Returns:**

- s_ok if the stream exists.

Back to [module description](#module-neutronh).

### Function `stream_create(memid_t parent, const char *path, handle_t *stream)`

Create a new stream.

**Parameters:**

- `parent`: registry key the path is relative to.  The key path must exist
- `path`: path to the stream.
- `stream`: newly created stream

**Returns:**

- s_ok if the stream created ok.

Back to [module description](#module-neutronh).

### Function `manifest_open(const char *path, handle_t *stream)`

Open an implementation dependent manifest stream.
@remark The path to the manifest stream is dependent on the underlying
bsp support.  For linux the path is a regular file path.  For Windows
the path can have an optional drive letter.  With ION as the embedded
solution the path is a simple list of resource names

**Parameters:**

- `path`: Path to the stream. see remarks
- `stream`: opened stream

**Returns:**

- s_ok if the stream was opened ok

Back to [module description](#module-neutronh).

### Function `stream_close(handle_t stream)`

Close the stream handle and release all resources

**Parameters:**

- `stream`: stream

**Returns:**

- s_ok if closed.  The handle is no longer valid

Back to [module description](#module-neutronh).

### Function `stream_delete(handle_t stream)`

Close the stream, and delete the entire persistent state

**Parameters:**

- `stream`: stream to close

**Returns:**

- s_ok if closed ok.

Back to [module description](#module-neutronh).

### Function `stream_eof(handle_t stream)`

Detect end of read pointer on stream

**Parameters:**

- `stream`: stream to check

**Returns:**

- s_ok if at eof, s_false if not.

Back to [module description](#module-neutronh).

### Function `stream_read(handle_t stream, void *buffer, uint16_t size, uint16_t *read)`

Read from a stream

**Parameters:**

- `stream`: Stream to read from
- `buffer`: Buffer to read bytes into
- `size`: Size of read buffer
- `read`: Number of bytes read into the buffer

**Returns:**

- s_ok if read ok.

Back to [module description](#module-neutronh).

### Function `stream_write(handle_t stream, const void *buffer, uint16_t size)`

Write bytes to a stream

**Parameters:**

- `stream`: Stream to write to
- `buffer`: Buffer of bytes to write
- `size`: Number of bytes to write

**Returns:**

- s_ok if the buffer was written to the stream

Back to [module description](#module-neutronh).

### Function `stream_getpos(handle_t stream, uint16_t *pos)`

Get the position of the stream for the next operation

**Parameters:**

- `stream`: Stream to query
- `pos`: Position of the stream for the next read or write

**Returns:**

- s_ok if a valid stream

Back to [module description](#module-neutronh).

### Function `stream_setpos(handle_t stream, uint16_t pos)`

Move the stream offset
or within the stream.  setting to UINT16_MAX will move the pointer to the
end of the stream.

**Parameters:**

- `stream`: Stream to query
- `pos`: Position to set

**Returns:**

- s_ok if the position is valid.  This can at the end of the stream

Back to [module description](#module-neutronh).

### Function `stream_length(handle_t stream, uint16_t *length)`

Return the number of bytes in a stream

**Parameters:**

- `stream`: Stream to query
- `length`: Length of the stream, max is 32768

**Returns:**

- s+ok if the handle is a valid stream

Back to [module description](#module-neutronh).

### Function `stream_truncate(handle_t stream, uint16_t length)`

Set the stream length
stream length

**Parameters:**

- `stream`: Stream to set
- `length`: Length to truncate to.  This must be at or less than the

**Returns:**

- s_ok if truncated ok

Back to [module description](#module-neutronh).

### Function `stream_copy(handle_t from, handle_t to)`

Copy betrween two streams

**Parameters:**

- `from`: Stream to copy from
- `to`: Stream to copy to

**Returns:**

- s_ok if truncated ok

Back to [module description](#module-neutronh).

### Function `stream_path(handle_t stream, bool full_path, uint16_t path_length, char *path)`

Return the name of a stream

**Parameters:**

- `stream`: Stream to get name of
- `full_path`: True if the full path of the stream is needed
- `path`: Resulting path

**Returns:**

- s_ok if truncated ok

Back to [module description](#module-neutronh).

### Function `strstream_create(const char *lit, handle_t *stream)`

Create an in-memory stream.  Should be deleted when done.

**Parameters:**

- `lit`: Optional literal to copy into the stream
- `stream`: Resulting stream

**Returns:**

- s_ok if created ok

Back to [module description](#module-neutronh).

### Function `strstream_get(handle_t stream, const char **lit)`

Return the underlying character buffer of the stream

**Parameters:**

- `stream`: Stream to query
- `lit`: Resulting buffer

**Returns:**

- s_ok if stream is a string stream.

Back to [module description](#module-neutronh).

### Function `stream_printf(handle_t stream, const char *format, ...)`

Print a formatted string.

**Parameters:**

- `stream`: Stream to print to
- `format`: Format to print as
- `cb`: Callback to get an argument
- `argv`: Pointer to arguments

**Returns:**

- s_ok if printed ok

Back to [module description](#module-neutronh).

### Function `stream_vprintf(handle_t stream, const char *fmt, va_list ap)`

print a formatted stream

**Parameters:**

- `stream`: 
- `fmt`: 
- `ap`: 

**Returns:**

- 

Back to [module description](#module-neutronh).

### Function `get_arg_fn(uint16_t arg, void *argv, scan_type dt, void *value)`

Callback function for scanf/printf

**Parameters:**

- `arg`: Argument number 0..n
- `argv`: Callback parameter
- `dt`: Datatype scanned or requested
- `value`: Pointer to pointer to the value passed-on or returned

**Returns:**

- s_ok if a valid param

Back to [module description](#module-neutronh).

### Function `stream_printf_cb(handle_t stream, const char *format, get_arg_fn cb, void *argv)`

Print a formatted string.

**Parameters:**

- `stream`: Stream to print to
- `format`: Format to print as
- `cb`: Callback to get an argument
- `argv`: Pointer to arguments

**Returns:**

- s_ok if printed ok

Back to [module description](#module-neutronh).

### Function `stream_scanf_cb(handle_t stream, const char *format, get_arg_fn cb, void *argv)`

Scan arguments from a string.

**Parameters:**

- `stream`: Stream to scan from
- `format`: Format of the arguments
- `cb`: Callback to get an argument
- `argv`: Pointer to arguments

**Returns:**

- s_ok if scanned ok

Back to [module description](#module-neutronh).

### Function `stream_scanf(handle_t stream, const char *format, ...)`

Scan arguments from a stream.

**Parameters:**

- `stream`: Stream to scan from
- `format`: Format of the arguments
- `cb`: Callback to get an argument
- `argv`: Pointer to arguments

**Returns:**

- s_ok if scanned ok

Back to [module description](#module-neutronh).

### Function `stream_vscanf(handle_t stream, const char *fmt, va_list ap)`

Scan arguments from a stream

**Parameters:**

- `stream`: Stream to scan from
- `fmt`: Format of the arguments
- `ap`: Varargs list

**Returns:**

- s_ok if scanned ok

Back to [module description](#module-neutronh).

### Function `stream_getc(handle_t stream, char *ch)`

Read one character from the stream

**Parameters:**

- `stream`: Stream to read from
- `ch`: character read

**Returns:**

- s_ok if character available, or e_end_of_file if no characters

Back to [module description](#module-neutronh).

### Function `stream_putc(handle_t stream, char ch)`

Send one character to the stream

**Parameters:**

- `stream`: Stream to write to
- `ch`: character to write

**Returns:**

- s_ok if written ok

Back to [module description](#module-neutronh).

### Function `stream_ungetc(handle_t stream, char ch`

Push the character ch onto the end of the stream.

**Parameters:**

- `stream`: Stream to write to
- `ch`: character to append

**Returns:**

- s_ok if the stream position was rewound

Back to [module description](#module-neutronh).

### Function `stream_gets(handle_t stream, char *buffer, uint16_t len)`

Read an ascii line of characters from the stream.
This routine will wait for an EOL character or a buffer full, or EOF before
returning.  The end of line character is a \n character.  Depending on the
stream implementation this may be translated to a \r character
the bytes read will always be len-1 so the trailing \0 can be appended

**Parameters:**

- `stream`: Stream to read from
- `buffer`: Buffer to read into
- `len`: Length of read buffer

**Returns:**

- s_ok if read ok

Back to [module description](#module-neutronh).

### Function `stream_puts(handle_t stream, const char *str)`

Write a string to a stream

**Parameters:**

- `stream`: Stream to write to
- `str`: string to send

**Returns:**

- s_ok if written ok.

Back to [module description](#module-neutronh).

### Function `scheduler_init()`

Initialize the real-time scheduler

**Parameters:**

No parameters

**Returns:**

- s_ok if created ok

Back to [module description](#module-neutronh).

### Function `neutron_run()`

run the scheduler, never returns

**Parameters:**

No parameters

**Returns:**

No return

Back to [module description](#module-neutronh).


Back to [top](#).

