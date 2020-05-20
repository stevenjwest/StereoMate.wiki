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


### ROI Delineation

Once the PROCESSING begins, each image is opened in turn for ROI Delineation.  ROI Delineation occurs in two steps:

1. ROI Boundaries are sketched onto the image and added to the ROI Boundaries Store.

2. ROIs are selected from the sketched boundaries and added to the ROI Store.

Once complete, the ROIs are saved to the ROI Manager output directory.

This process is illustrated:

[[images/02_SM_ROI_Manager/SM_ROI_Manager_delineation.gif]]

* The first window 





## Calibration Images

It is often desirable to have anatomical markers included within the image stacks for the determination of tissue region borders.  However, including anatomical markers in full z stacks will consume extra imaging time and disk space.  Therefore, one solution is to acquire one or a small number of full resolution z slices from the tissue containing the anatomical marker for ROI delineation, and then acquire the full z stack containing only the object markers for analysis.

A second problem arises with this setup.  In theory the two images should always overlap perfectly, but in practice, if the acquired images are tile scans and are stitched together using an [image stitching algorithm](https://en.wikipedia.org/wiki/Image_stitching#Image_stitching_algorithms), often the image widths and heights will not match.  This causes


