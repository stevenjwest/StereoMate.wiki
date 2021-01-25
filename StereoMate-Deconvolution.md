The StereoMate Deconvolution plugin uses the [Parallel Iterative Deconvolution](https://github.com/stevenjwest/iterativedeconv) algorithm written by Piotr Wendykier, based on an earlier non-parallel implementation called [Iterative Deconvolution 3D](https://www.optinav.info/Iterative-Deconvolve-3D.htm) by Peter Dougherty at Opti Nav.

First, an [overview](StereoMate-Deconvolution#Overview) of plugin usage is given, then a description of the plugin's [built-in PSFs](StereoMate-Deconvolution#Built-in-Point-Spread-Functions) provided, followed by a detailed description of plugin [setup](StereoMate-Deconvolution#Setup)


## Overview

Start the StereoMate Deconvolution plugin, in ImageJ:

`Plugins > StereoMate > SM Deconvolution`

This presents the initial dialog:

<p align="center">
  <img width="712" height="480" src="images/01_SM_DEC_screenshots/SM_DEC_dialog_712x480.gif">
</p>


* First **select the input directory** with the [File Selector](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-File-System-Structure-and-Data-Input) - here `00_DATA/` directory is selected.  

    + OPTIONALLY **constrain the input** to a sub-directory - here input is constrained to `C_x63_NYQ/` 

    + Note the output directory name is set based on the input directory name: `01_C_x63_NYQ_DEC`

        - The SUFFIX `_DEC` indicates this directory contains the output of SM Deconvolution.

* Choose the **number of channels** the input images have; this must match the input images exactly.  

    + Input images in this example contain a green and a red channel, so two channels are selected.  

* Select **appropriate PSFs** for each channel - PSFs are available in two resolutions, and for blue, green, red and far red fluorescence signal.  

    + Input images in this example were acquired at 40x40x100nm resolution and with Ch1 green (488nm) and Ch2 red (546nm), and so the respective PSFs are selected for each channel.

* OPTIONALLY adjust the `Max. Iterations` and `No. of Threads`.  

    + These are already set for optimal performance on the current system.

* Press `PROCESS` to begin deconvolution.

    + Deconvolution processing is non-interactive, and runs headless within the ImageJ program.  

    + A log of the deconvolution processing will appear, and will indicate when the deconvolution is complete.

    + A copy of the deconvolution settings and all log information is written to the output directory in a file named `deconvolution_log.txt`, for future reference.

See below for a more detailed description of the plugin and its setup.


## Built-in Point Spread Functions

This plugin also contains pre-formed theoretical Point Spread Functions (PSFs) for the confocal microscope.  Currently, only excitation PSFs for the oil-immersion 1.4NA objective exist, with the following properties:

* Excitation Wavelengths:  405nm, 488nm, 546nm, 647nm
* XY spacing: 0.04um (40nm), 0.06um (60nm)
* Z spacing: 0.1um (100nm)
* Pinhole: 1AU
* Immersion, coverglass, mountant RI:  1.518
* Size: 5 x 5 x 5.5um (XYZ)

<p align="center">
  <img width="600" height="343" src="images/01_SM_DEC_screenshots/00_PSF.png">
</p>

_Figure 1: Example of built-in PSF from StereoMate Deconvolution plugin.  This shows the 488nm excitation PSF in two views: the Z slice with the maximum pixel value (XY) and the Y slice with the maximum pixel value (XZ).  The data has been pseudo-coloured with the displayed look-up table to make the PSFs full structure visible._

The PSFs were built with [PSF Lab](https://www.onemolecule.com), which provide realistic theoretical PSFs for the confocal microscope.  Theoretical PSFs are advantageous in that they provide robust and noise-free data at regions where the signal is very low, which is important for accurate deconvolution.  It is extremely difficult to build reliable and low-noise experimental PSFs by imaging small fluorescent beads (mainly because smaller beads are very dim, hard to find and image, often bleach easily, and finally many beads need to be aligned and averaged to form a PSF), and so it is **recommended to utilise these built-in PSFs**.  However, the PSFs only model the excitation wavelength, and therefore will never fully reconstruct a fluorescent signal - and this fact is likely to cause more error than any slight mis-match in certain acquisition settings (wavelength, NA, light path RI).

The confocal image stacks **must be appropriately sampled for deconvolution to work**.  The Nyquist Rate for 405nm excitation is 40x40x100nm XYZ resolution, and for four-colour imaging (405nm 488nm 546nm 647nm excitation) this resolution must be used.  Some argue that the [Nyquist Rate can be eased for confocal microscopy](https://svi.nl/NyquistRate#Confocal_case), and for this purpose the PSFs are also presented at 60x60x100nm XYZ resolution.  It is important to always use the same resolution in the confocal image stack as the PSF used for deconvolution.

As deconvolution requires high resolution images, and almost every confocal microscope comes with an oil-immersion 1.4NA objective lens, PSFs have only been made for this highly resolving objective.  Where possible use the 1.4NA oil-immersion objective, although if a 1.45NA oil-immersion is all that is available, the PSFs will likely be extremely similar to the ones provided in the StereoMate Deconvolution plugin.

Note that **the objective must be oil-immersion**, as the light path configured for building the PSF used a consistent refractive index of 1.518 (through immersion medium, coverglass, and mountant/tissue).  It is further essential that tissue be dehydrated and mounted in an organic mounting medium (DPX, or BABB), as this will closely match this refractive index.  If an organic mountant is employed, a cover glass thinner than the standard 170um (Number 1.5) can be used.  Please contact me with any questions about this.

If the excitation wavelength is not perfectly aligned with the ones listed here (405nm, 488nm, 546nm, 647nm), then choose the closest wavelength.  For example the 546nm PSF will work for 555nm excitation.

The key message here is that the **deconvolution will not be perfect, but it will significantly improve signal to noise**, in appropriately sampled images, even if the RI, wavelength, or NA are only slightly out.

## Setup


### ImageJ Memory


Deconvolution is a memory-intensive image processing technique, therefore it is recommended to set ImageJ to utilise the maximum amount of RAM in your computer system as possible.

* To adjust the available memory to ImageJ/FIJI:

    + `Edit > Options > Memory & Threads...`

    + Set `Maximum Memory:` to -1 GB of the level of RAM in your system:

        - E.g. for 8 GB RAM system, set to 7000 MB

### Running SM Deconvolution

The StereoMate Deconvolution plugin is activated in FIJI/ImageJ through the menu: 

`plugins > StereoMate > SM Deconvolution`

This will bring up the initial dialog window:

<p align="center">
  <img width="600" height="281" src="images/01_SM_DEC_screenshots/01_initial_dialog.png">
</p>

_Figure 2: The StereoMate Deconvolution initial dialog window.  This provides a file selector for the user to select an input directory and set their output directory (see [File System Structure](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-File-System-Structure-and-Data-Input)).  The user must also specify how many fluorescent channels exist in the image stacks, and then select appropriate PSFs for each via the PSF button.  Finally, the User can select the number of iterations and threads - these are set to optimal values for the system.  The `Process` button will become active when the inputs are set to valid values._


First, the user must select an input directory containing the confocal image stacks for deconvolution via the file selector.  Once selected, details of this directory's structure are given on the right text box, its path is displayed in the combo box, and an output directory name is automatically generated.

<p align="center">
  <img width="600" height="281" src="images/01_SM_DEC_screenshots/02_data_selection.png">
</p>

_Figure 3: Data input selection.  Once an input directory is set, the directory's structural information is given in the right textbook (this directory is "compound" [it has sub-directories inside], and has a minimum depth to files of 2 directories, and a maximum depth to files of 2 directories). The `Constrain:` checkbox becomes active, allowing the restriction of the processing to a certain sub-directory.  The Output directory name is automatically generated, prefixed with a number to order it, and suffixed with `_DEC` to indicate what data the directory contains._


The user may constrain the processing to a sub-directory inside the input directory - as shown below:

<p align="center">
  <img width="600" height="281" src="images/01_SM_DEC_screenshots/03_constrain_analysis-confine-restrict.png">
</p>

_Figure 4: Constraining data processing to a sub-directory. If the `Constrain:` checkbox is checked, one of the sub-directories inside the input can be selected in the combobox.  The plugin will only process data files in this directory, and the output directory is suitably renamed._

Next, the user must select the number of fluorescent channels inside the confocal image stacks.  StereoMate Deconvolution can process up to four separate fluorescent channels.  This will activate the `PSFs` button.


<p align="center">
  <img width="600" height="280" src="images/01_SM_DEC_screenshots/04_channel_number_selection.png">
</p>

_Figure 5: Selecting number of fluorescent channels. The user selects the number of fluorescent channels from the combobox - here 2 channels is selected.  This activates the `PSFs` button, which provides access to selecting the PSF for each fluorescent channel._


Once the number of fluorescent channels has been specified, a PSF must be selected for each channel.  This is achieved by pressing the `PSFs` button, which presents a combobox to select a PSF for each fluorescent channel:

<p align="center">
  <img width="600" height="301" src="images/01_SM_DEC_screenshots/05_PSF_initial_dialog.png">
</p>

_Figure 6: Selecting PSFs for each fluorescent channel. As 2 channels were specified, 2 comboboxes are specified - one for each channel._


<p align="center">
  <img width="600" height="301" src="images/01_SM_DEC_screenshots/06_PSF_selection.png">
</p>

_Figure 7: PSF options for each fluorescent channel. A range of PSFs are available, over wavelength (405nm 488nm 546nm 647nm), and resolution (40nm XY, 60nm XY)._

<p align="center">
  <img width="600" height="301" src="images/01_SM_DEC_screenshots/07_PSF_selection_complete.png">
</p>

_Figure 8: Selected PSFs. Take care to select the correct PSF (excitation wavelength, NA, resolution) for each channel.  Once a PSF is selected for each channel, the `OK` button will activate, to return to the main dialog window._


Once the PSFs are selected, the plugin is ready to run.  The user may optionally adjust the `Max. Iterations` and the `No. of Threads`:

* `Max. Iterations`:  Specifies how many cycles of the deconvolution algorithm will run.  As deconvolution is an ill-posed problem, a solution can only be approximated through several iterations of processing.  Deconvolution is a complex computational problem, and requires a great deal of computational effort to solve.  Experiments with fluorescent beads and with immunofluorescence signals has revealed that the maximum gain in resolution is achieved with 40 iterations - no further improvement has been seen after 40 iterations with any signal.  But, to speed up the processing, it is possible to achieve good results with less iterations.  Try 5, 10, 20, 40 with a pilot image in the first instance to find the desired signal improvement.

* `No. of Threads`:  This is set to use the CPU on the system in the most efficient manner, and its recommended to keep the default value here.


Once the inputs are valid, the `Process` button will become active.  Press to run the deconvolution.

<p align="center">
  <img width="600" height="280" src="images/01_SM_DEC_screenshots/08_SM_DEC_ready-to-process.png">
</p>

_Figure 9: Completed StereoMate Deconvolution dialog.  The number of channels and the PSFs have been selected.  The `Process` button is now active, and can be pressed to start the deconvolution._


Once the deconvolution starts, the processing will run in FIJI/ImageJ without any further interactions.  As images are processed, information will be written to the FIJI/ImageJ log window.  This provides a convenient update to its progress.  This log is written to the output directory for future reference.

<p align="center">
  <img width="600" height="327" src="images/01_SM_DEC_screenshots/10_DEC_log_small.png">
</p>

_Figure 10: StereoMate Deconvolution log._


The StereoMate Deconvolution plugin settings can be configured in the StereoMate Settings plugin.  This can be accessed through the FIJI/ImageJ menu:

`Plugins > StereoMate > SM Settings`

The StereoMate Deconvolution settings can be edited on the `SM Deconvolution` tab:

<p align="center">
  <img width="600" height="679" src="images/01_SM_DEC_screenshots/09_SM_DEC_options.png">
</p>

_Figure 11: StereoMate Deconvolution settings.  Access these from the `SM Settings` plugin, under the SM Deconvolution tab._


Details of configuring these options can be found on [the Parallel Iterative Deconvolution page](https://imagej.net/Parallel_Iterative_Deconvolution).  The default settings have been found to be optimal for confocal stacks and the built-in PSFs.

