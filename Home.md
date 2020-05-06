# Welcome to the StereoMate wiki!

StereoMate is a suite of ImageJ plugins designed to **perform automated stereological analysis on confocal image stacks**.  The StereoMate pipeline develops image segmentation protocols with rigorous validation, and extracts object-level multivariate data in an automated and stereological manner.

For a whistle-stop tour see [Quick start](Quick-start).

The software is freely [available in FIJI/ImageJ](Installing-StereoMate-into-ImageJ) comprises a common [file structure](StereoMate-File-System-Structure-and-Data-Input) for the batch processing of image stacks through the StereoMate pipeline. 

The StereoMate pipeline consists of:

1. Confocal image stack deconvolution with built-in PSFs ([StereoMate Deconvolution](StereoMate-Deconvolution)).
2. Delineation of Regions of Interest ([StereoMate ROI Manager](StereoMate-ROI-Manager)).
3. Development of image segmentation protocols ([StereoMate Threshold Manager](StereoMate-Threshold-Manager)).
4. Processing of segmented objects ([StereoMate Object Manager](StereoMate-Object-Manager)).
5. Assessment of segmented objects by ROI, using a novel stereological filter ([StereoMate Analyser](StereoMate-Analyser)).

Once installed, the StereoMate plugins can be found under the menu:  

`Plugins > StereoMate`

