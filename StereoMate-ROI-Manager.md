The StereoMate ROI Manager plugin provides an interface for users to define Regions of Interest on input images.  User-defined ROIs can be used to assess objects by region.


## Overview

Start the ROI Manager plugin:

`Plugins > StereoMate > ROI Manager`

This presents the initial dialog:

[[images/02_SM_ROI_Manager/SM_ROI_Manager_dialog_682x438.gif]]

* First select the input directory with the [File Selector](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-File-System-Structure-and-Data-Input) - here `00_DATA/` directory is selected.  

    + OPTIONALLY constrain the input to a sub-directory - here to `B_x63_Ref/` (note the output directory name is set based on the input directory name).  

* OPTIONALLY select `Use Calibration Image(s):`.  

    + The input images in this example are reference images containing vital anatomical information, and so their size must be CALIBRATED to the image stacks that contain the data for segmentation.  So, this checkbox is selected.

    + See the [Calibration](#Calibration) section below for more details.

    + If the `Use Calibration Image(s):` checkbox is selected, a second directory containing images must be selected on the second File Selector.

        - The selected directory must contain the same number of images as the first, and have the same name.

        - Here, the directory `00_DATA/03_x63_NYQ/` directory is selected - that meets these requirements.

* Press `PROCESS` to begin the ROI Manager plugin.

    + Once valid values are set to the File Selector(s), the `PROCESS` button becomes active.

Once the PROCESSING begins, each image is opened in turn for ROI Delineation:

[[images/02_SM_ROI_Manager/SM_ROI_Manager_delineation.gif]]



See below for more details on the plugin and its setup.


### Setup

Setup of the ROI Manager plugin only requires the selection of input data.  The StereoMate ROI Manager plugin is activated in FIJI/ImageJ through the menu:

`Plugins > StereoMate > ROI Manager`

This will bring up the initial dialog window:

### ROI Delineation


