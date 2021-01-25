The StereoMate Crop Stacks plugin provides a convenience method for cropping a series of Z Stacks that contain a stitching artefact on their tile scans.

First, an overview of plugin usage is given, followed by an explanation of the tile stitching artefact problem.


## Overview

Start the StereoMate Crop Stacks plugin:

`Plugins > StereoMate > SM Crop Stacks`

This presents the initial dialog:

<p align="center">
  <img width="704" height="452" src="images/01_SM_Crop_Stacks/SM_Crop_Stacks_dialog_704x452.gif">
</p>


* First select the input directory with the [File Selector](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-File-System-Structure-and-Data-Input) - here `01_C_x63_NYQ_DEC/` directory is selected.  Note the output directory name is set based on the input directory name.

    + OPTIONALLY constrain the input to a sub-directory 

        - as the output from this example is to be saved alongside the input directory, there is no need to constrain the analysis to a sub-dir.  

        - See [File Selector](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-File-System-Structure-and-Data-Input) for further information.

* Enter the original number of slices acquired in the image stacks:

    + All input images in this example were originally acquired with 60 z slices, which is set in the textbox.  

* OPTIONALLY check the overwrite checkbox: 

    + This will cause the images to overwrite the original data in the input directory.  There is no undo for this option.  The log file for Crop Stacks processing will be written into the input directory.

    + In this example, the data is written to a separate output directory, so the overwrite checkbox is left un-checked.

* Press `PROCESS` to begin SM Crop Stacks.

    + SM Crop Stacks processing is non-interactive, and runs in the ImageJ program.  

<p align="center">
  <img width="600" height="237" src="images/01_SM_Crop_Stacks/SM_Crop_Stacks_log.png">
</p>

A log of the processing will appear, as shown above, and will indicate when SM Crop Stacks is complete.

A copy of the SM Crop Stacks settings and all log information is written to the output directory in a file named `crop_log.txt`, for future reference.

See below for more details on the problem this plugin solves.


## Tile Stitching Artefact

When acquiring image stacks at high resolution (such as for deconvolution), often the image stitching algorithm will find the best fit between adjacent tiles does not perfectly align in the z plane.  This results in a z stack with apparently more z slices in it and some of the tiles blank on the top and bottom of the stack.

<p align="center">
  <img width="600" height="239" src="images/01_SM_Crop_Stacks/SM_Crop_Stacks_tile_stitch-artefact.png">
</p>

_Example of mis-alignment of the z stack during image stitching.  This schematic represents two sets of adjacent tile scans (pink rectangles), viewed from the side of the Z stack (Z plane is the vertical plane.  Here, the left tiles align with the right tiles with an offset of two tiles, resulting in a larger z stack in the stitched image, and blank tiles appearing at the top and bottom of the image._

This artefact must be removed from the z stacks for proper stereological processing with StereoMate:  The key problem is objects which otherwise would be seen to touch the top/bottom edge of the images, due to the blank tile(s) introduced into the z stack, will now end abruptly before reaching the image edge.  This will significantly impact on the stereological filtering of objects.

The problem can be easily corrected by cropping the stacks.  This artefact will have the same number of extra slices at the top and bottom of the z stack, so the cropping of the stack is easily computed - the FIRST complete slice will be (zACTUAL - zPLANNED) and the LAST complete slice will be (zPLANNED).

Note, this will result in the z stacks having a different number of slices, depending on the extent of this artefact.  For z stacks with a big mis-alignment, more of the stack must be cropped and removed.  If this problem results in a significant difference in z stack sizes between groups for comparison, this must be corrected.  SM Crop Stacks can be used to perform this correction, by re-running on the image stacks and setting the number of slices to the mid-point between the actual original number, and the smallest image stacks' z slice number.
