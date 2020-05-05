# Welcome to StereoMate

Here is a Quick Start guide:


## Install StereoMate

Via FIJI/ImageJ: `Help > Update...`
  + `Manage update sites`, add StereoMate Update, `update`.


# Use StereoMate Plugins

The Plugins are designed to work together to move from raw pixel data to unbiased object-level data.


## StereoMate Deconvolution

For deconvolution of confocal image stacks.  Images must be acquired at NYQUIST sampling rate (40nm XY, 100nm Z) - PSFs are defined for 1.4NA oil immersion objectives for 488nm 546nm and 647nm excitation wavelengths.

1. Select file/directory input containing the high resolution confocal stacks for deconvolution - the output directory is automatically set, and can be edited.
2. Select the number of channels in each image - and select PSFs for each channel.
3. OPTIONALLY adjust the iterations and threads (these are pre-set for optimal deconvolution speed and quality).
4. Process - as images are deconvolved a log of the processing is seen.


## StereoMate ROI Manager

For defining Regions of Interest in input images.  Will assess the defined objects in each defined ROI.

1. Select