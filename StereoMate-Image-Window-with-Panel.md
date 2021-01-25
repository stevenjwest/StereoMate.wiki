The StereoMate Image Window is invoked with interactive plugins, where the user must interact with the image.  The Image Window consists of a large Image Panel with a Tool Panel set below it.  The Image Panel acts like a conventional image window in ImageJ:


* **ZOOM**: The image can be zoomed in (`+ key`) and out (`- key`):

    + The Image Panel can zoom out further than the full screen, to help view larger structures.


* **SCROLL**: The zoomed image can be navigated (hold `SPACE BAR` and `left-click + drag` the mouse).

    + ALTERNATIVELY - navigate to ImageJ main window, and select the Scrolling tool.

<p align="center">
  <img width="600" height="338" src="images/00_IWP/IWP_zoom_scroll_600x338.gif">
</p>

*Image Window - Examples of zoom and scroll functions.*


Below the Image Panel is the Tool Panel.  This contains a set of common tools for all images, followed by tools specific to the current plugin.  Common tools include **Channel Navigation** and **Slice Navigation**.

## Channel Navigation

Any image possessing more than one channel will have a Channel Navigation tool.  The channels are displayed as **checkboxes**, and can be activated and de-activated by a `left-mouse click`, or by pressing the respective numbers on the keyboard (e.g. `1`, `2`, etc.).

<p align="center">
  <img width="600" height="338" src="images/00_IWP/IWP_channels_600x338.gif">
</p>

*Image Window - Example of channel navigation.*


## Slice Navigation

Images containing more than one slice will have a Slice Navigation tool.  Images are initialised as a maximum intensity projection of all slices.  

The Slice Navigation tool has two boxes - indicating the `First Slice` and `Last Slice` of the projection.  These boxes can be edited manually to set the projection to the desired z location and thickness.  

* **SINGLE SLICE**:  To set a single z-slice, set First and Last to the same value.  

* **TRAVERSE Z STACK**:  The Left and Right Arrow Keys on the keyboard can be used to move the whole projection higher (Right) or lower (Left) through the stack.  

* **INCREASE Z PROJECTION THICKNESS**: By holding the `ctrl` key, the **projection thickness** can be increased by increasing the Last slice (`ctrl + Right Arrow Key`) or the First slice (`ctrl + Left Arrow Key`).

* **DECREASE Z PROJECTION THICKNESS**: By holding the `alt` key, the **projection thickness** can be increased by increasing the Last slice (`alt + Right Arrow Key`) or the First slice (`alt + Left Arrow Key`).

<p align="center">
  <img width="600" height="340" src="images/00_IWP/IWP_slices_600x340.gif">
</p>

*Image Window - Example of slice navigation.*


The remainder of the Tool Panel is filled with plugin-specific tools, which are explained under each plugin section:  Roi Manager, Threshold Manager, Object Manager.