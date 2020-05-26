The StereoMate ROI Manager plugin provides an interface for users to define Regions of Interest on input images.  User-defined ROIs can be used to assess objects by region.


### Setup

Setup of the ROI Manager plugin only requires the selection of input data.  The StereoMate ROI Manager plugin is activated in FIJI/ImageJ through the menu:

`Plugins > StereoMate > ROI Manager`

This presents the initial dialog:

[[images/02_SM_ROI_Manager/SM_ROI_Manager_dialog_682x438.gif]]

* First select the input directory with the [File Selector](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-File-System-Structure-and-Data-Input) - here `00_DATA/` directory is selected.  

    + OPTIONALLY constrain the input to a sub-directory - here to `B_x63_Ref/` (note the output directory name is set based on the input directory name).  

* OPTIONALLY select `Use Calibration Image(s):`.  

    + The input images in this example are reference images containing vital anatomical information, and so their size must be CALIBRATED to the image stacks that contain the data for segmentation.  So, this checkbox is selected.

    + See the [Calibration Images](#Calibration-Images) section below for more details.

    + If the `Use Calibration Image(s):` checkbox is selected, a second directory containing images must be selected on the second File Selector.

        - The selected directory must contain the same number of images as the first, and have the same name.

        - Here, the directory `00_DATA/03_x63_NYQ/` directory is selected - that meets these requirements.

* Press `PROCESS` to begin the ROI Manager plugin.

    + Once valid values are set to the File Selector(s), the `PROCESS` button becomes active.


### ROI Selection

Once the PROCESSING begins, each image is opened in turn for ROI selection.  ROI selection occurs in two steps:

1. ROI *BOUNDARIES* are sketched onto the image and added to the ROI Boundaries Store.

2. ROIs are then selected from the sketched boundaries and added to the ROI Store.

Once complete, the ROIs are saved to the ROI Manager output directory.


#### Sketch ROI Boundaries:

[[images/02_SM_ROI_Manager/SM_ROI_Manager_internal_external_roi_600x340.gif]]

* ROI Boundaries can be sketched with two tools:

    + The FREEHAND Selection Tool - shown above drawing an oval ROI Boundary.

    + The SEGMENTED Selection Tool - shown above drawing a horizontal line ROI Boundary.


* If an ROI boundary exists entirely within the image, often the ROI boundary must be sealed to form the enclosed ROI and allow correct ROI selection with the Wand tool.  ROI boundaries can be connected end-to-end with the Roi Linker tool button:

    + This links the start and end of a sketched ROI boundary to form a connected boundary.

    + This is used to sketch ROI boundaries that do not touch the image edge.

    + This is demonstrated in the animation above with the connection of the FREEHAND oval ROI selection.


* If an ROI boundary reaches the image edge, often the ROI boundary must be extended to the edge, to form the enclosed ROI, and allow correct ROI selection with the Wand tool.  ROI Boundaries that reach the image edge can be extended to the edge boundary with the Roi Extender tool button:

    + This links the start and end of a sketched ROI boundary to the nearest image edge.

    + This is used to sketch ROI boundaries that touch the image edge.

    + This is demonstrated in the animation above with with extension of the SEGMENTED horizontal line ROI selection.


#### Select ROIs:

[[images/02_SM_ROI_Manager/SM_ROI_Manager_delin_select_rois_600x340.gif]]

* Here the entire process of sketching ROI boundaries and then selecting the subsequent ROI is demonstrated.


* First, the SEGMENTED Selection Tool is used to select two horizontal ROI boundaries.  

    + The Roi Extender tool button is used to extend each horizontal line ROI boundary to the image edges.

    + Once each ROI boundary has been sketched and extended, it is added to the ROI Store, by pressing the (+) Button.


* The ROI Store can be used to manage sketched ROI boundaries and ROIs:

    + The (+) button will add the currently sketched ROI.

    + The (-) button will remove the currently selected ROI.

    + The (<<) and (>>) buttons will move the selected ROI forward or backward through the selection.

    + Note:  Yellow lines are sketches, white lines are added ROI boundaries and blue lines are selected ROI boundaries.

        - To un-select an ROI boundary, click the left-mouse button on the image canvas.

        - This is necessary to draw the next ROI boundary.

* Once all ROI boundaries have been added, press the Enter Button - this will move to the next step - ROI Selection.

* ROI Selection is performed with the Wand tool:

    + This tool is automatically selected in the new Image Window with Panel.

    + To select an ROI, click inside its boundaries.  The selection is apparent as a yellow border all around the area of the ROI.

    + To add the selected ROI to the ROI Store, use the (+) button.

        - See above (ROI Store) for details on how to manage ROIs.

* Once all ROIs have been selected and added to the ROI Store, press the Enter button - this will close the image window, and save the selected ROIs to a file in the output directory:

    + This file is given the same name as the input image.

    + It can be opened with native ImageJ, where it will appear in the ROI Manager window.


## Calibration Images

It is often desirable to have anatomical markers included within the image stacks for the determination of tissue region borders.  However, including anatomical markers in full z stacks will consume extra imaging time and disk space.  Therefore, one solution is to acquire one or a small number of full resolution z slices from the tissue containing the anatomical marker for ROI delineation, and then acquire the full z stack containing only the object markers for analysis.

A second problem arises with this setup.  In theory the two images should always overlap perfectly, but in practice, if the acquired images are tile scans and are stitched together using an [image stitching algorithm](https://en.wikipedia.org/wiki/Image_stitching#Image_stitching_algorithms), often the image widths and heights will not match.  This causes


