## Module `photon.h`

Photon GDI library definitions

### Brief content:

**Functions**:

> [`open_screen(uint16_t orientation, wndproc cb, uint16_t id, handle_t *hwnd)`](#function-open_screenuint16_t-orientation-wndproc-cb-uint16_t-id-handle_t-hwnd)

> [`create_window(handle_t parent, const rect_t *bounds, wndproc cb, uint16_t id, handle_t *hwnd)`](#function-create_windowhandle_t-parent-const-rect_t-bounds-wndproc-cb-uint16_t-id-handle_t-hwnd)

> [`create_child_window(handle_t parent, const rect_t *bounds, wndproc cb, uint16_t id, handle_t *hwnd)`](#function-create_child_windowhandle_t-parent-const-rect_t-bounds-wndproc-cb-uint16_t-id-handle_t-hwnd)

> [`get_window_rect(handle_t window, rect_t *rect)`](#function-get_window_recthandle_t-window-rect_t-rect)

> [`get_wnddata(handle_t window, void **wnd_data)`](#function-get_wnddatahandle_t-window-void-wnd_data)

> [`get_parent(handle_t window, handle_t *parent)`](#function-get_parenthandle_t-window-handle_t-parent)

> [`get_window_by_id(handle_t parent, uint16_t id, handle_t *child)`](#function-get_window_by_idhandle_t-parent-uint16_t-id-handle_t-child)

> [`get_first_child(handle_t parent, handle_t *child)`](#function-get_first_childhandle_t-parent-handle_t-child)

> [`get_next_sibling(handle_t wnd, handle_t *sibling)`](#function-get_next_siblinghandle_t-wnd-handle_t-sibling)

> [`get_previous_sibling(handle_t wnd, handle_t *sibling)`](#function-get_previous_siblinghandle_t-wnd-handle_t-sibling)

> [`insert_before(handle_t wnd, handle_t sibling)`](#function-insert_beforehandle_t-wnd-handle_t-sibling)

> [`insert_after(handle_t wnd, handle_t sibling)`](#function-insert_afterhandle_t-wnd-handle_t-sibling)

> [`get_z_order(handle_t wnd, uint8_t *z_order)`](#function-get_z_orderhandle_t-wnd-uint8_t-z_order)

> [`set_z_order(handle_t wnd, uint8_t z_order)`](#function-set_z_orderhandle_t-wnd-uint8_t-z_order)

> [`set_wnddata(handle_t window, void *wnd_data)`](#function-set_wnddatahandle_t-window-void-wnd_data)

> [`get_message(handle_t hwnd, window_msg_t *msg)`](#function-get_messagehandle_t-hwnd-window_msg_t-msg)

> [`dispatch_message(const window_msg_t *msg)`](#function-dispatch_messageconst-window_msg_t-msg)

> [`post_message(handle_t hwnd, const canmsg_t *msg, uint32_t max_wait)`](#function-post_messagehandle_t-hwnd-const-canmsg_t-msg-uint32_t-max_wait)

> [`send_message(handle_t hwnd, const canmsg_t *msg)`](#function-send_messagehandle_t-hwnd-const-canmsg_t-msg)

> [`defwndproc(const window_msg_t *msg)`](#function-defwndprocconst-window_msg_t-msg)

> [`canvas_close(handle_t hwnd)`](#function-canvas_closehandle_t-hwnd)

> [`create_rect_canvas(const extent_t *size, handle_t *hndl)`](#function-create_rect_canvasconst-extent_t-size-handle_t-hndl)

> [`create_bitmap_canvas(const bitmap_t *bitmap, handle_t *hndl)`](#function-create_bitmap_canvasconst-bitmap_t-bitmap-handle_t-hndl)

> [`get_orientation(handle_t hwnd, uint16_t *orientation)`](#function-get_orientationhandle_t-hwnd-uint16_t-orientation)

> [`set_orientation(handle_t hwnd, uint16_t orientation)`](#function-set_orientationhandle_t-hwnd-uint16_t-orientation)

> [`polyline(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, const point_t *points, uint16_t count)`](#function-polylinehandle_t-canvas-const-rect_t-clip_rect-const-pen_t-pen-const-point_t-points-uint16_t-count)

> [`ellipse(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, color_t color, const rect_t *area)`](#function-ellipsehandle_t-canvas-const-rect_t-clip_rect-const-pen_t-pen-color_t-color-const-rect_t-area)

> [`polygon(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, color_t color, const point_t *points, uint16_t count)`](#function-polygonhandle_t-canvas-const-rect_t-clip_rect-const-pen_t-pen-color_t-color-const-point_t-points-uint16_t-count)

> [`rectangle(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, color_t color, const rect_t *area)`](#function-rectanglehandle_t-canvas-const-rect_t-clip_rect-const-pen_t-pen-color_t-color-const-rect_t-area)

> [`round_rect(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, color_t color, const rect_t *area, gdi_dim_t radius)`](#function-round_recthandle_t-canvas-const-rect_t-clip_rect-const-pen_t-pen-color_t-color-const-rect_t-area-gdi_dim_t-radius)

> [`bit_blt(handle_t canvas, const rect_t *clip_rect, const rect_t *dest_rect, handle_t src_canvas, const rect_t *src_clip_rect, const point_t *src_pt)`](#function-bit_blthandle_t-canvas-const-rect_t-clip_rect-const-rect_t-dest_rect-handle_t-src_canvas-const-rect_t-src_clip_rect-const-point_t-src_pt)

> [`get_pixel(handle_t canvas, const rect_t *clip_rect, const point_t *pt, color_t *pixel)`](#function-get_pixelhandle_t-canvas-const-rect_t-clip_rect-const-point_t-pt-color_t-pixel)

> [`set_pixel(handle_t canvas, const rect_t *clip_rect, const point_t *pt, color_t c, color_t *pixel)`](#function-set_pixelhandle_t-canvas-const-rect_t-clip_rect-const-point_t-pt-color_t-c-color_t-pixel)

> [`arc(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, const point_t *pt, gdi_dim_t radius, int start, int end)`](#function-archandle_t-canvas-const-rect_t-clip_rect-const-pen_t-pen-const-point_t-pt-gdi_dim_t-radius-int-start-int-end)

> [`pie(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, color_t color, const point_t *pt, int start, int end, gdi_dim_t radii,vgdi_dim_t inner)`](#function-piehandle_t-canvas-const-rect_t-clip_rect-const-pen_t-pen-color_t-color-const-point_t-pt-int-start-int-end-gdi_dim_t-radiivgdi_dim_t-inner)

> [`create_font(const char *path, const point_t *char_metrics, const point_t *device_metrics, font_t *font)`](#function-create_fontconst-char-path-const-point_t-char_metrics-const-point_t-device_metrics-font_t-font)

> [`release_font(font_t font)`](#function-release_fontfont_t-font)

> [`draw_text(handle_t canvas, const rect_t *clip_rect, font_t font, color_t fg, color_t bg, const char *str, uint16_t count, const point_t *src_pt, const rect_t *txt_clip_rect, text_flags format, uint16_t *char_widths)`](#function-draw_texthandle_t-canvas-const-rect_t-clip_rect-font_t-font-color_t-fg-color_t-bg-const-char-str-uint16_t-count-const-point_t-src_pt-const-rect_t-txt_clip_rect-text_flags-format-uint16_t-char_widths)

> [`text_extent(handle_t canvas, font_t font, const char *str, uint16_t count, extent_t *extent)`](#function-text_extenthandle_t-canvas-font_t-font-const-char-str-uint16_t-count-extent_t-extent)

> [`invalidate_rect(handle_t hwnd, const rect_t *rect)`](#function-invalidate_recthandle_t-hwnd-const-rect_t-rect)

> [`is_invalid(handle_t hwnd)`](#function-is_invalidhandle_t-hwnd)

> [`begin_paint(handle_t hwnd)`](#function-begin_painthandle_t-hwnd)

> [`end_paint(handle_t hwnd)`](#function-end_painthandle_t-hwnd)

> [`rotate_point(const point_t *center, point_t *pt, int angle)`](#function-rotate_pointconst-point_t-center-point_t-pt-int-angle)

> [`point_in_rect(const point_t *pt, const rect_t *rect)`](#function-point_in_rectconst-point_t-pt-const-rect_t-rect)

> [`display_init(int orientation)`](#function-display_initint-orientation)

> [`get_display_orientation()`](#function-get_display_orientation)

> [`set_display_orientation(int orientation)`](#function-set_display_orientationint-orientation)

> [`canvas_open(handle_t *hndl)`](#function-canvas_openhandle_t-hndl)



**Structs**:

> [`point_t`](#struct-point_t)

> [`extent_t`](#struct-extent_t)

> [`rect_t`](#struct-rect_t)

> [`bitmap_t`](#struct-bitmap_t)

> [`pen_t`](#struct-pen_t)

> [`window_msg_t`](#struct-window_msg_t)


## Functions

The module `photon.h` defines the following functions.

### Function `open_screen(uint16_t orientation, wndproc cb, uint16_t id, handle_t *hwnd)`

Open the display screen and return the handle to the window

**Parameters:**

- `orientation`: Window rotation
- `cb`: window proceedure
- `id`: id to assign
- `hwnd`: created screen

**Returns:**

- s_ok if the screen was created ok

Back to [module description](#module-photonh).

### Function `create_window(handle_t parent, const rect_t *bounds, wndproc cb, uint16_t id, handle_t *hwnd)`

Create a window.  Will create a new canvas

**Parameters:**

- `parent`: Parent window.  if 0 then the top level window is created
- `bounds`: Bounds of window.  if parant != 0 then relative to parent window
- `cb`: Callback to receive messages
- `hwnd`: resulting handle

**Returns:**

- s_ok if window created ok

Back to [module description](#module-photonh).

### Function `create_child_window(handle_t parent, const rect_t *bounds, wndproc cb, uint16_t id, handle_t *hwnd)`

Create a window that is a child of another window.  The window will share the canvas
of the parent and paint on its canvas.  Also adds the window as a child of the parent

**Parameters:**

- `parent`: Parent window.  if 0 then the top level window is created
- `bounds`: Bounds of window.  if parant != 0 then relative to parent window
- `cb`: Callback to receive messages
- `hwnd`: resulting handle

**Returns:**

- s_ok if window created ok

Back to [module description](#module-photonh).

### Function `get_window_rect(handle_t window, rect_t *rect)`

Return the window rectangle in relation to the parent window

**Parameters:**

- `window`: Window to return
- `rect`: pointer to the rectable

**Returns:**

- s_ok if returned

Back to [module description](#module-photonh).

### Function `get_wnddata(handle_t window, void **wnd_data)`

Get data associated with a window

**Parameters:**

- `window`: handle to window
- `wnd_data`: data pointer associated with window

**Returns:**

- s_ok if received ok

Back to [module description](#module-photonh).

### Function `get_parent(handle_t window, handle_t *parent)`

Return the handle to the parent of this window

**Parameters:**

- `window`: window to query
- `parent`: parent window

**Returns:**

- s_ok if a valid window.

Back to [module description](#module-photonh).

### Function `get_window_by_id(handle_t parent, uint16_t id, handle_t *child)`

Find a child window with the given id

**Parameters:**

- `parent`: Parent window to search
- `id`: Id to find
- `child`: Found window

**Returns:**

- s_ok if the window exists as a child, or grandchild

Back to [module description](#module-photonh).

### Function `get_first_child(handle_t parent, handle_t *child)`

Get the first child of a parent

**Parameters:**

- `parent`: Parent window
- `child`: returned child

**Returns:**

- s_ok if the child exists

Back to [module description](#module-photonh).

### Function `get_next_sibling(handle_t wnd, handle_t *sibling)`

Return the next sibling of a window

**Parameters:**

- `wnd`: Window to query
- `sibling`: found sibling

**Returns:**

- s_ok if the sibling exists

Back to [module description](#module-photonh).

### Function `get_previous_sibling(handle_t wnd, handle_t *sibling)`

Return the previous sibling of a window

**Parameters:**

- `wnd`: Window to query
- `sibling`: Sibling window

**Returns:**

- s_ok if there is a previous sibling

Back to [module description](#module-photonh).

### Function `insert_before(handle_t wnd, handle_t sibling)`

Insert the window before the sibling in the chain of windows

**Parameters:**

- `wnd`: window to insert
- `sibling`: sibling to insert before

**Returns:**

- s_ok if inserted

Back to [module description](#module-photonh).

### Function `insert_after(handle_t wnd, handle_t sibling)`

Insert the window after the sibling in the chain of windows

**Parameters:**

- `wnd`: window to insert
- `sibling`: sibling to insert after

**Returns:**

- s_ok if inserted

Back to [module description](#module-photonh).

### Function `get_z_order(handle_t wnd, uint8_t *z_order)`

Set the z-order assigned to a window

**Parameters:**

- `wnd`: Window to set the z-order for
- `z_order`: order to draw in, default = 0

**Returns:**

- s_ok if changed

Back to [module description](#module-photonh).

### Function `set_z_order(handle_t wnd, uint8_t z_order)`

set the z-order of a window

**Parameters:**

- `wnd`: window to set z_order for
- `z_order`: z-order

**Returns:**

- s_ok if read ok.

Back to [module description](#module-photonh).

### Function `set_wnddata(handle_t window, void *wnd_data)`

Set window data

**Parameters:**

- `window`: Window to associate data with
- `wnd_data`: Data pointer

**Returns:**

- s_ok if set ok

Back to [module description](#module-photonh).

### Function `get_message(handle_t hwnd, window_msg_t *msg)`

Gets the next message from the message queue.  Will suspend the process until
a message is available.
if hwnd is 0, then all messages are retrieved

**Parameters:**

- `hwnd`: A handle to the window whose messages are to be retrieved.
- `msg`: pointer to a canmsg_t that received the message

**Returns:**

- s_ok if a message was retrieved.

Back to [module description](#module-photonh).

### Function `dispatch_message(const window_msg_t *msg)`

Dispatches a message to a window procedure. It is typically used to dispatch
a message retrieved by the get_message function.

**Parameters:**

- `msg`: Message to despatch

**Returns:**

- s_ok if despatched ok

Back to [module description](#module-photonh).

### Function `post_message(handle_t hwnd, const canmsg_t *msg, uint32_t max_wait)`

Places (posts) a message in the message queue associated with the specified
window and returns without waiting for the application to process the message.
receive the message.
If the handle is 0 then the message is posted to the
can-bus.  If the flags.loopback is set then the message
is posted to all windows as well.
If the handle is HWND_BROADCAST the message is only sent
to windows, not the can bus.
blocking calling task if the queue is full, 0 to return
immediately

**Parameters:**

- `hwnd`: A handle to the window whose window procedure is to
- `msg`: Message to post.
- `max_wait`: Maximum time to wait of queue is full.  INDEFINITE_WAIT for

**Returns:**

- s_ok if posted ok

Back to [module description](#module-photonh).

### Function `send_message(handle_t hwnd, const canmsg_t *msg)`

Sends the specified message to a window or windows. The SendMessage function
calls the window procedure for the specified window and does not return
until the window procedure has processed the message.
receive the message. If this parameter is HWND_BROADCAST
then the message is sent to all windows.

**Parameters:**

- `hwnd`: A handle to the window whose window procedure will
- `msg`: Message to send

**Returns:**

- s_ok if posted ok.

Back to [module description](#module-photonh).

### Function `defwndproc(const window_msg_t *msg)`

Perform default processing of messages

**Parameters:**

- `msg`: Message to process

**Returns:**

- s_ok if process, s_false if not handled

Back to [module description](#module-photonh).

### Function `canvas_close(handle_t hwnd)`

Close a canvas.

**Parameters:**

- `canvas`: to release

**Returns:**

- s_ok if all resources freed.

Back to [module description](#module-photonh).

### Function `create_rect_canvas(const extent_t *size, handle_t *hndl)`

Create an off screen canvas

**Parameters:**

- `size`: dimensions of the display context
- `hndl`: created handle

**Returns:**

- s_ok if enough memory for canvas

Back to [module description](#module-photonh).

### Function `create_bitmap_canvas(const bitmap_t *bitmap, handle_t *hndl)`

Create a canvas from the dimensions of the bitmap and select the pixels
into the canvas

**Parameters:**

- `bitmap`: bitmap to create from
- `hndl`: created canvas

**Returns:**

- s_ok if canvas created ok

Back to [module description](#module-photonh).

### Function `get_orientation(handle_t hwnd, uint16_t *orientation)`

Return the orientation of the window

**Parameters:**

- `hwnd`: window to query
- `orientation`: orientation applied

**Returns:**

- s_ok if the window supports rotation

Back to [module description](#module-photonh).

### Function `set_orientation(handle_t hwnd, uint16_t orientation)`

Set the orientation for the window

**Parameters:**

- `hwnd`: window to change
- `orientation`: 0, 90, 180 or 270 are supported

**Returns:**

- s_ok if the window supports orientation

Back to [module description](#module-photonh).

### Function `polyline(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, const point_t *points, uint16_t count)`

Draw a polyline

**Parameters:**

- `canvas`: canvas to draw on
- `clip_rect`: rectangle to clip to
- `pen`: pen to draw with
- `points`: points to draw
- `count`: number of points

**Returns:**

- s_ok if succeeded

Back to [module description](#module-photonh).

### Function `ellipse(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, color_t color, const rect_t *area)`

Draw an ellipse

**Parameters:**

- `canvas`: canvas to draw on
- `clip_rect`: rectangle to clip to
- `pen`: pen to draw ellipse with
- `color`: color to fill ellipse with
- `area`: area of the ellise

**Returns:**

- s_ok if succeeded

Back to [module description](#module-photonh).

### Function `polygon(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, color_t color, const point_t *points, uint16_t count)`

Draw a polygon and optionally fill it

**Parameters:**

- `canvas`: canvas to draw on
- `clip_rect`: rectangle to clip to
- `pen`: pen to draw lines with
- `color`: color to fill with
- `points`: points of the polygon
- `count`: number of points

**Returns:**

- s_ok if succeeded

Back to [module description](#module-photonh).

### Function `rectangle(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, color_t color, const rect_t *area)`

Draw a rectangle

**Parameters:**

- `canvas`: canvas to draw on
- `clip_rect`: rectangle to clip to
- `pen`: pen to outline with, can be 0
- `color`: color to fill with, can be color_hollow
- `area`: area of rectangle

**Returns:**

- s_ok if succeeded

Back to [module description](#module-photonh).

### Function `round_rect(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, color_t color, const rect_t *area, gdi_dim_t radius)`

Draw a rectangle with rounded corners

**Parameters:**

- `canvas`: canvas to draw on
- `clip_rect`: rectangle to clip to
- `pen`: pen to outline with
- `color`: color to fill with
- `area`: area of rectangle
- `corners`: radius of corners

**Returns:**

- s_ok if succeeded

Back to [module description](#module-photonh).

### Function `bit_blt(handle_t canvas, const rect_t *clip_rect, const rect_t *dest_rect, handle_t src_canvas, const rect_t *src_clip_rect, const point_t *src_pt)`

Copy pixels from one canvas to another

**Parameters:**

- `canvas`: canvas to draw on
- `clip_rect`: rectangle to clip to
- `dest_rect`: rectangle to draw into
- `src_canvas`: canvas to copy from
- `src_clip_rect`: area of canvas to copy from
- `src_pt`: top-left point of the source rectangle
- `operation`: raster operation

**Returns:**

- s_ok if succeeded

Back to [module description](#module-photonh).

### Function `get_pixel(handle_t canvas, const rect_t *clip_rect, const point_t *pt, color_t *pixel)`

Return pixel 

**Parameters:**

- `canvas`: canvas to query
- `clip_rect`: rectangle to clip to
- `pt`: point to get

**Returns:**

- pixel at point

Back to [module description](#module-photonh).

### Function `set_pixel(handle_t canvas, const rect_t *clip_rect, const point_t *pt, color_t c, color_t *pixel)`

Set a pixel

**Parameters:**

- `canvas`: canvas to write to
- `clip_rect`: rectangle to clip to
- `pt`: point to wite
- `c`: color to write
- `rop`: raster operation to perform

**Returns:**

- old pixel

Back to [module description](#module-photonh).

### Function `arc(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, const point_t *pt, gdi_dim_t radius, int start, int end)`

Draw an arc

**Parameters:**

- `canvas`: canvas to draw on
- `clip_rect`: rectangle to clip to
- `pen`: pen to use for line
- `pt`: center point
- `radius`: radius of arc
- `start`: start angle in degrees 0-359
- `end`: end angle in degress 0-359

**Returns:**

- s_ok if completed

Back to [module description](#module-photonh).

### Function `pie(handle_t canvas, const rect_t *clip_rect, const pen_t *pen, color_t color, const point_t *pt, int start, int end, gdi_dim_t radii,vgdi_dim_t inner)`

Draw a pie

**Parameters:**

- `canvas`: canvas to write to
- `clip_rect`: rectangle to clip to
- `pen`: pen to use for outline
- `color`: color to fill with
- `pt`: center point
- `start`: start angle in degrees 0-359
- `end`: end angle in degrees 0-359
- `radii`: pie radius
- `inner`: innert radius

**Returns:**

- s_ok if completed

Back to [module description](#module-photonh).

### Function `create_font(const char *path, const point_t *char_metrics, const point_t *device_metrics, font_t *font)`

Load a font.
@remark if either the char_widths are 0 then the corresponding value is
the value of the opposite axis.  If 0 then default values are used.
If either of the device_meterics are 0 then the corresponding value is the
value of the opposite index.  If 0 then default values are used


**Parameters:**

- `path`: Name of the font.  See remarks
- `char_metrics`: The ref char with in 1/64 points
- `device_metrics`: Width of the device in dots per inch
- `font`: resulting font

**Returns:**

- s_ok if the font is loaded

Back to [module description](#module-photonh).

### Function `release_font(font_t font)`

release a font and all the resources
@result s_ok if font released ok

**Parameters:**

- `font`: Font to release

**Returns:**

No return

Back to [module description](#module-photonh).

### Function `draw_text(handle_t canvas, const rect_t *clip_rect, font_t font, color_t fg, color_t bg, const char *str, uint16_t count, const point_t *src_pt, const rect_t *txt_clip_rect, text_flags format, uint16_t *char_widths)`

Draw text

**Parameters:**

- `canvas`: canvas to write to
- `clip_rect`: rectangle to clip to
- `font`: font to write
- `fg`: foreground color
- `bg`: background color
- `str`: text to write
- `count`: number of characters
- `src_pt`: top left point of text
- `txt_clip_rect`: area to clip text to
- `format`: text operation
- `char_widths`: optional array of widths of characters written

**Returns:**

- s_ok if completed

Back to [module description](#module-photonh).

### Function `text_extent(handle_t canvas, font_t font, const char *str, uint16_t count, extent_t *extent)`

Return the area text draws within

**Parameters:**

- `canvas`: canvas to write to
- `font`: font to use
- `str`: text to write
- `count`: number of characters
- `extent`: resulting extents

**Returns:**

- s_ok if completed

Back to [module description](#module-photonh).

### Function `invalidate_rect(handle_t hwnd, const rect_t *rect)`

Invalidate the area of the canvas.

**Parameters:**

- `hwnd`: window to invalidate
- `rect`: hint ast rectangle invalidated

**Returns:**

- s_ok if the window is inavlidated

Back to [module description](#module-photonh).

### Function `is_invalid(handle_t hwnd)`

Return true if the window is invalid

**Parameters:**

- `hwnd`: window to test

**Returns:**

- s_ok if the window has been invalidated and needs rendering

Back to [module description](#module-photonh).

### Function `begin_paint(handle_t hwnd)`

Notify the GDI a write operation is beginning

**Parameters:**

- `hwnd`: handle to notify

**Returns:**

- s_ok if the canvas can be painted on

Back to [module description](#module-photonh).

### Function `end_paint(handle_t hwnd)`

Notify the canvas that the update operation is complete and
clear the invalid flag

**Parameters:**

- `hwnd`: handle to notify

**Returns:**

- s_ok if the canvas was successfully updated.

Back to [module description](#module-photonh).

### Function `rotate_point(const point_t *center, point_t *pt, int angle)`

Rotate a point by a number of degrees

**Parameters:**

- `center`: Point to rotate around
- `pt`: Point to be rotated
- `angle`: degrees to rotate

**Returns:**

- pointer after rotation

Back to [module description](#module-photonh).

### Function `point_in_rect(const point_t *pt, const rect_t *rect)`

Determine if a point exists inside a rectangle

**Parameters:**

- `pt`: Point to test
- `rect`: Rectangle to test

**Returns:**

- true if the point is within the rectangle

Back to [module description](#module-photonh).

### Function `display_init(int orientation)`

Initialize the display.  Must be called before any other operations.

**Parameters:**

- `orientation`: orientation to use

**Returns:**

- s_ok if display can be used.

Back to [module description](#module-photonh).

### Function `get_display_orientation()`

Get the display orientation of the screen

**Parameters:**

No parameters

**Returns:**

- orientation

Back to [module description](#module-photonh).

### Function `set_display_orientation(int orientation)`

Set the screen orientation

**Parameters:**

- `orientation`: orientation to use

**Returns:**

- s_ok if can be switched, e_invalidarg if screens open

Back to [module description](#module-photonh).

### Function `canvas_open(handle_t *hndl)`

Open the root display canvas

**Parameters:**

- `name`: number of the screen to open
- `hndl`: canvas handle

**Returns:**

- s_ok if the screen can be opened.

Back to [module description](#module-photonh).


Back to [top](#).

