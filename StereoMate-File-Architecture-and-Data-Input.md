The StereoMate pipeline employs a consistent file architecture to allow the plugins to process a batch of data files.  This is applied through dialog windows that are presented with the activation of any StereoMate plugin.  These contain one or more file selector components to select a file or directory of files for processing.

[[images/00_Input_Output_Framework/FileSelectors_SM_Analyser_labelled.png]]
_FIGURE: Example StereoMate DialogWindow (StereoMate Analyser plugin) with FileSelectors._

File selectors are used to set the image and associated data input for a plugin.  The first file selector also dictates where the output of the plugin will be saved - a new directory is created in the first file selector's parent directory.  The output directory is always ordered by numbering it, which ensures the order of StereoMate processing is clearly indicated in the file system.

Occasionally more than one file selector is needed (for example, in the StereoMate Analyser plugin - to input images and ROIs associated with those images), and this will be detailed with instructions to plugin's where this occurs.

Dialog windows often also include further settings data required for the plugin to run.  These are set to sensible defaults, and are explained with documentation for each plugin.  A more comprehensive list of settings can be found and adjusted by activating the StereoMate Settings plugin.