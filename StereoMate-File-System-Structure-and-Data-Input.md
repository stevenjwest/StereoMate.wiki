The StereoMate plugins enforce a file system structure to consistently handle data through the pipeline.  This is implemented by user selection of input and output directories in dialog windows at the start of each StereoMate plugin.  Each dialog window contains one or more file selector components to select a directory of files for processing.

<p align="center">
  <img width="600" height="495" src="images/00_Input_Output_Framework/FileSelectors_SM_Analyser_labelled.png">
</p>



_Figure 1: Example StereoMate DialogWindow (StereoMate Analyser plugin) with FileSelectors highlighted (red, green, blue boxes).  Input is selected in the file system by clicking on the square button (highlighted in yellow).  The FIRST file selector is highlighted in red, and has a `Constrain:` checkbox and combo selector to constrain the analysis to a particular sub-directory, and also an editable `Output:` text field that is automatically set to a numbered output directory name.  Subsequent file selectors (green, blue) allow input files or directories to be selected.  These may have validation rules concerning their contents for a particular plugin to run._

File selectors are used to set the image and data input for a plugin.  The FIRST file selector is special, as it also dictates where the output of the plugin will be saved.  A new output directory is created in the **parent directory** of this first file selector's path (i.e. the output directory will exist NEXT TO the input directory in the file system).  The output directory is automatically named in the `Output:` text field when the input directory is set. The output directory is automatically ordered in the file system by numbering it, ensuring the order of StereoMate processing is clearly listed in the file system.

The FIRST file selector also has a `Constrain:` option.  If the checkbox is selected, the processing can be constrained to one of the sub-directories inside the selected input directory.  This is useful for organising the layout of data in the file system: raw data files can be organised into sub-directories inside an initial `00_DATA` directory, and StereoMate plugin outputs can appear next to `00_DATA` as a numbered series of directories: `01_confocal_stacks_DEC`, `02_confocal_ref_ROI`, `03_confocal_stacks_OM`, etc (the suffixes here indicate which plugin was run to generate the output data).

This file system layout is recommended to organise the data and its processing & analysis.

<p align="center">
  <img width="496" height="348" src="images/00_Input_Output_Framework/filesystem_structure_example.png">
</p>


_Figure 2: Example of file system structure created with StereoMate plugins.  Raw data files are stored into sub-directories in the initial `00_DATA` directory.  StereoMate plugins are run, with the `00_DATA` directory selected as input on the first file selector.  The plugin input is constrained to the appropriate sub-directory containing data to be processed, and the output is written in new directories created next to `00_DATA` : 01 `_DEC` - SM Deconvolution plugin output, 02 `_ROI` - ROI Manager plugin output, 03 `_TM` - Threshold Manager plugin output, 04 `_OM` - Object Manager plugin output, 05 `_ANALYSER` - SM Analyser plugin output_

Occasionally more than one file selector is needed (as is shown in Figure 1 above), which may require specific input conditions to work.  These are explained with each plugin's instructions.

Dialog windows often also include further options for the plugin to run.  These are set to sensible defaults, and are explained with documentation for each plugin.  A more comprehensive list of settings can be found and adjusted through the [StereoMate Settings](StereoMate-Settings) plugin.


