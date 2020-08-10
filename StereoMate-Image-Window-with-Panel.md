The StereoMate Image Window is invoked with interactive plugins, where the user must interact with the image.  The Image Window consists of a large Image Panel with a Tool Panel set below it.  The Image Panel acts like a conventional image window in ImageJ:


* **ZOOM**: The image can be zoomed in (+ key) and out (- key):

    + The Image Panel can zoom out further than the full screen, to help view larger structures.


* **SCROLL**: The zoomed image can be navigated (hold SPACE BAR and left-click + drag the mouse).

[[images/00_IWP/IWP_zoom_scroll_600x338.gif]]

Image Window - Examples of zoom and scroll functions.


Below the Image Panel is the Tool Panel.  This contains a set of common tools for all images, followed by tools specific to the current plugin.  Common tools include Channel Navigation and Slice Navigation.

Any image possessing more than one channel will have a Channel Navigation tool.  The channels are displayed as checkboxes, and can be activated and de-activated by a left mouse click, or by pressing the respective numbers on the keyboard.

[[images/00_IWP/IWP_channels_600x338.gif]]

Image Window - Example of channel navigation.


Images containing more than one slice will have a Slice Navigation tool.  Images are initialised as a maximum intensity projection of all slices.  The Slice Navigation tool has two boxes - indicating the First and Last slices of the projection.  These boxes can be edited manually to set the projection to the desired z location and thickness.  To set a single z-slice, set First and Last to the same value.  The Left and Right Arrow Keys on the keyboard can be used to move the whole projection higher (Right) or lower (Left) through the stack.  By holding the Ctrl key, the projection thickness can be increased by increasing the Last slice (Ctrl + Right Arrow Key) or the First slice (Ctrl + Left Arrow Key).

[[images/00_IWP/IWP_slices_600x340.gif]]

Image Window - Example of slice navigation.


The remainder of the Tool Panel is filled with plugin-specific tools, which are explained under each plugin section:  Roi Manager, Threshold Manager, Object Manager.