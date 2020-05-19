# Welcome to StereoMate!

Here is a Quick Start guide:


## Installing StereoMate

Via FIJI/ImageJ: `Help > Update...`
  + `Manage update sites`, add StereoMate Update, `update`.

The StereoMate Plugins are then available via the FIJI/ImageJ menu: 

`Plugins > StereoMate`

# Using StereoMate Plugins

The Plugins are designed to work together to move from raw pixel data to unbiased object-level information (object size, shape, intensity, location).


## StereoMate Deconvolution

For deconvolution of confocal image stacks.  Images must be acquired at NYQUIST sampling rate (_40nm or 60nm XY, 100nm Z_) - built-in PSFs are available for 1.4NA oil immersion objectives for 405nm 488nm 546nm and 647nm excitation wavelengths.

`Plugins > StereoMate > SM Deconvolution`

### Setup:

[[images/01_SM_DEC_screenshots/SM_DEC_dialog_712x480.gif]]

1. Select directory input containing the high resolution confocal stacks for deconvolution - the output directory is automatically set, and can be edited.
2. Select the number of channels in each image - and select PSFs for each channel.
3. OPTIONALLY adjust the iterations and threads (these are pre-set for optimal deconvolution speed and quality).
4. Press `Process` - as images are deconvolved a log of the processing is seen.


## StereoMate ROI Manager

For defining Regions of Interest in input images.  Will enable assessment of the segmented objects in each defined ROI.

### Setup:

[[images/02_SM_ROI_Manager/SM_ROI_Manager_dialog_682x438.gif]]

1. Select directory input containing the confocal images for ROI selection - the output directory is automatically set, and can be edited. 
2. OPTIONALLY check and select Calibration Images - to use if reference image slices with anatomical information were taken along with image stacks.  See Plugin for more details.
3. Press `Process`.

### ROI Delineation:

1. Draw boundaries of ROIs onto the image with the freehand or segmented line tools - select Next.
2. Select each ROI with the flood fill tool and add each to the ROI list - select Finish.
3. Repeat for each image.


## StereoMate Threshold Manager

For establishing an image segmentation procedure that defines image objects.  May need refining through round of threshold selection and object assessment (via the Object Manager plugin).

### Setup:

1. 

### Establishing Image Threshold Procedure 

1. 


## StereoMate Object Manager

For assessing image segmentation quality, and defining object filters.  If object assessment reveals unacceptable level of errors in object definition, can adjust the image segmentation procedure (via the Threshold Manager plugin) to reduce errors.


### Setup:

1. 

### Assessing Objects:

1. 

### Setup Object Filter:

1. 


## StereoMate Analyser

For analysing image objects within each ROI, according to an optimised image segmentation procedure, refined by any object filter and stereological filter as necessary.  This analysis extracts information from each object, including size, shape data, fluorescence intensity data, and location data.
### Setup:

1. 

