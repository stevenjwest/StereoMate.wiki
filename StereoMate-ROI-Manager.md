The StereoMate ROI Manager plugin provides an interface for users to define Regions of Interest (ROIs) on input images.  User-defined ROIs can be used to assess objects by region in the StereoMate Analyser plugin.


### Setup

Setup of the ROI Manager plugin only requires the selection of input data.  The StereoMate ROI Manager plugin is activated in FIJI/ImageJ through the menu:

`Plugins > StereoMate > ROI Manager`

This presents the initial dialog:

<p align="center">
  <img width="682" height="438" src="images/02_SM_ROI_Manager/SM_ROI_Manager_dialog_682x438.gif">
</p>

* First select the input directory with the [File Selector](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-File-System-Structure-and-Data-Input) - here `00_DATA/` directory is selected.  

    + OPTIONALLY constrain the input to a sub-directory - here to `B_x63_Ref/` 

    + NOTE: The output directory name is set based on the input directory name: `02_B_x63_Ref_ROI/`  

* OPTIONALLY select `Use Calibration Image(s):`

    + The input images selected in this example are not the image stacks to be analysed, but are **reference images**, which capture the important anatomical information in a single z slice. So their size must be CALIBRATED to the image stacks that contain the data for segmentation.

    + This ensures the user-generated ROIs fit the image stacks used for analysis - see the [Calibration Images](#Calibration-Images) section below for more details.

    + If the `Use Calibration Image(s):` checkbox is selected, a second directory containing image stack to calibrate to must be selected on the second File Selector.

        - The selected directory must contain the same number of images as the first, and the files within the selected directory must match the number and names in the first.

        - Here, the directory `00_DATA/03_x63_NYQ/` directory is selected - that meets these requirements.

* Press `PROCESS` to begin the ROI Manager plugin.

    + Once valid values are set to the File Selector(s), the `PROCESS` button becomes active.


### ROI Selection

Once the processing begins, each image is opened in turn for ROI selection.  ROI selection occurs in two steps:

1. ROI *BOUNDARIES* are drawn onto the image and added to the ROI Boundaries Store.

2. ROIs are then selected from the boundaries and added to the ROI Store.

Once complete, the ROIs are saved to the ROI Manager output directory.


#### Draw ROI Boundaries:


<p align="center">
  <img width="600" height="340" src="images/02_SM_ROI_Manager/SM_ROI_Manager_internal_external_roi_600x340.gif">
</p>


* ROI Boundaries can be drawn with two tools:

    + The FREEHAND Selection Tool - demonstrated in the above animation, drawing an oval ROI Boundary.

    + The SEGMENTED Selection Tool - demonstrated in the above animation, drawing a horizontal line ROI Boundary.


* If an ROI boundary **exists entirely within the image**, the ROI boundary must be sealed to form the enclosed ROI and enable correct ROI selection with the Wand tool.  ROI boundaries can be connected end-to-end with the **ROI Linker tool button**:

    + This links the start and end of a sketched ROI boundary to form a continuous boundary.

    + This is used to draw internal ROI boundaries that do not touch the image edge.

    + This is **demonstrated in the animation above with the connection of the FREEHAND oval ROI selection.**


* If an ROI boundary **reaches the image edge**, often the ROI boundary must be extended to the edge, to form the enclosed ROI, and allow correct ROI selection with the Wand tool.  ROI Boundaries that reach the image edge can be extended to the edge boundary with the **ROI Extender tool button**:

    + This links the start and end of an ROI boundary to the nearest image edge.

    + This is used to ensure ROI boundaries touch the image edge.

    + This is **demonstrated in the animation above with with extension of the SEGMENTED horizontal line ROI selection.**


#### Select ROIs:


<p align="center">
  <img width="600" height="340" src="images/02_SM_ROI_Manager/SM_ROI_Manager_delin_select_rois_600x340.gif">
</p>


* Here the entire process of sketching ROI boundaries and then selecting the subsequent ROI is demonstrated.


* In the first step - ROI boundary drawing - the SEGMENTED Selection Tool is used to select two horizontal ROI boundaries:

    + The Roi Extender tool button is used to extend each horizontal line ROI boundary to the image edges.

    + Once each ROI boundary has been drawn and extended, it is added to the ROI Store, by pressing the (+) Button.


* The **ROI Store** can be used to manage drawn ROI boundaries and ROIs:

    + The `(+)` button will add the currently drawn ROI.

    + The `(-)` button will remove the currently selected ROI.

    + The `(<<)` and `(>>)` buttons will move the selected ROI forward or backward through the selection.

    + Note:  Yellow lines are drawn ROI boundaries, white lines are added ROI boundaries and blue lines are selected ROI boundaries.

        - To un-select an ROI boundary, click the left-mouse button on the image canvas: this is necessary to draw the next ROI boundary.

* Once all ROI boundaries have been added, press the Next Button to the right of the image window - this will move to the next step - ROI Selection.

* ROI Selection is performed with the Wand tool:

    + This tool is automatically selected in the new image window.

    + To select an ROI, click inside its boundaries.  The selection is apparent as a yellow border all around the border of the selected ROI.

    + To add the selected ROI to the ROI Store, use the (+) button.

        - See above (ROI Store) for details on how to manage ROIs.

* Once all ROIs have been selected and added to the ROI Store, press the Next button - this will close the image window, and save the selected ROIs to a file in the output directory:

    + This file is given the same name as the input image.

    + It can be opened with native ImageJ, where it will appear in the ROI Manager window.


* This process is repeated for all images in the input directory.


## Calibration Images

It is often desirable to have anatomical markers included within the image stacks to determine tissue region borders.  However, including anatomical markers that are not used for stereological analysis in full z stacks will consume extra imaging time and data storage space.  Therefore, one solution is to acquire one or a small number of full resolution z slices from the tissue containing the anatomical marker for ROI selection (the *reference image*), and then acquire in the same location a full z stack containing only the object markers for analysis (the *image stack*).

* For example: In the above images there is GFP (green) and Synapsin1 (red), both of which will be analysed with StereoMate, and IB4 (blue), an ANATOMICAL MARKER only labelled to help delineate ROI boundaries (this is from the spinal cord - IB4 marks lamina 2 in the dorsal horn).  Therefore, for each sample an **image stack** was taken of GFP and Synapsin1, and a single Z slice in the centre of this stack was taken containing GFP Synapsin1 and IB4 as the **reference image**.

A second problem arises with this setup.  In theory the reference image and image stack should always overlap in XY, but in practice, if they are tile scans and are stitched together using an [image stitching algorithm](https://en.wikipedia.org/wiki/Image_stitching#Image_stitching_algorithms), often the image widths and heights will be slightly different, due to variance in the stitching process.

This causes a problem with ROI Selection - if the ROIs are selected in the reference image, and this image is smaller in XY than the image stack, any ROI regions that contact the right or bottom edges in the reference image will not reach these edges in the image stack.  The ROIs will then be interpreted by the Stereological Filter as ending in the image, and this will significantly impact on automated stereological assessment.  This is overcome by ensuring the reference image is the same width and height as the image stack.

Therefore, to ensure ROIs selected from the reference image data are valid for the image stack, each reference image can be CALIBRATED to each corresponding image stack by resizing its width and height.  This is performed by selecting the `Use Calibration Image(s):` checkbox, and choosing the image stack directory from the file system.

The reference image directory and image stack directory must have the same number of files, and each corresponding reference
image and image stack must have the same file name for this processing to work.
