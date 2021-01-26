The StereoMate Threshold Manager plugin defines an image segmentation pipeline on input confocal image stacks.  The segmentation pipeline assigns all voxels in each image into objects and background.

Any object-level image analysis depends on the accuracy of this process, therefore once a segmentation pipeline has been established with this plugin, the accuracy of the segmentation is checked across a series of segmented objects in the [StereoMate Object Manager](StereoMate-Object-Manager) plugin.

The segmentation pipeline is then used by the [Stereo Processor](StereoMate-Analyser) plugin to segment objects for stereological filtering.



### Setup:

The Threshold Manager plugin requires the selection of input data, and the desired bit depth at which the data will be processed.  

The StereoMate Threshold Manager plugin is activated in FIJI/ImageJ through the menu:

`Plugins > StereoMate > Threshold Manager`

This presents the initial dialog:

<p align="center">
  <img width="714" height="466" src="images/03_SM_Threshold_Manager/SM_Threshold_Manager_dialog_714x466.gif">
</p>


_Threshold Manager dialog: Select input directory, constrain to any sub-directory, and select data bit depth.  The output directory name is automatically set._


* First select the input directory with the [File Selector](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-File-System-Structure-and-Data-Input) - here `00_DATA/` directory is selected.  

    + OPTIONALLY constrain the input to a sub-directory - here the processing is constrained to the sub-directory `C_x63_NYQ/`

    + Note the output directory name is set based on the input directory name: `03_c_x63_NYQ_TM`

        - The SUFFIX `_TM` indicates this output directory contains output from the Threshold Manager plugin.


* Next select the `Bit Depth:`

    + This allows the input image bit depth to be adjusted in preparation for image segmentation:
    
        - Although it is good to acquire images at 16 bit or higher during acquisition to ensure a sufficient dynamic range in the data, to develop good segmentation pipelines it is often **more effective to work with a lower bit depth of 8 bit:**

            - Image segmentation algorithms generally perform better when the image histogram is well filled, with each bin containing values.
            
            - When using 16 bit or higher (65536 bins+), although the dynamic range is higher, often the histogram is sparsely filled, with blank bins containing 0 pixel counts: This can confuse image segmentation algorithms, that often use the shape of the histogram to compute a threshold value.
            
            - Therefore, the recommended workflow in StereoMate is to acquire data at 16 bit, and to then resample the image to 8 bit prior to the application of the segmentation pipeline.
            
                - This has the added bonus of ensuring the image data is *perfectly sampled* at 8 bit, by using all the available dynamic range, which is impossible to achieve when imaging and acquiring at 8 bit (as when approaching the detector exposure limits during acquisition, typically some pixels will be over-exposed).
            
        + The Threshold Manager plugin can automatically convert images to the desired bit depth, correctly mapping pixels from the old bit depth to the new bit depth using the stack histogram.  To perform the conversion, select the desired output bit depth in the dialog.

            - RECOMMEND selecting `8 bit` (the default): however it may be desirable to median filter the images before performing the bit conversion (for example, if there are one or two very high pixel values that would skew the conversion to 8-bit to under-sample the data).


* Press `PROCESS` to begin the Threshold Manager plugin:

    + Once valid values are set to the File Selector(s), the `PROCESS` button becomes active.
    
    + This will open an *Image Window with Panel* for establishing an image segmentation pipeline.



### Establishing Image Segmentation Pipeline:


<p align="center">
  <img width="700" height="395" src="images/03_SM_Threshold_Manager/SM_Threshold_Manager_segmentation_700x395.gif">
</p>


_Setup a segmentation pipeline. Select different image filters from the main panel - here 3D median filter and then OTSU segmentation is selected.  Run the image filters on the input image by toggling them on, to display the results in the Active Channel (shown with a white LUT). Save the segmentation pipeline to xml file via the Save button on the right, and give the pipeline a descriptive name._


* An Image Window with Panel will now open, with tools for establishing an image segmentation pipeline displayed below the image stack:

    + On the far left of the Panel are checkboxes for turning on and off the image channels, and `First` and `Last` numeric fields for setting the Z Projection, common for all Image Window with Panel objects - see [Image Window with Panel](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Image-Window-with-Panel) for more details.

        - The image is displayed as a max Z Projection by default - change this by editing the numbers in the `First` and `Last` numeric fields.


The initial Threshold Manager Main Panel contains the following tools:


<p align="center">
  <img width="800" height="81" src="images/03_SM_Threshold_Manager/SM_Threshold_Manager_main-panel-crop-anno.png">
</p>


* **Active Channel:**  Highlighted in RED above. This is used to select which channel the image segmentation pipeline will be applied to.  

    - By default the first channel is selected; to develop an image segmentation pipeline for another channel, it should be selected here first.  

    - The Active Channel is a COPY of the selected channel, and the image segmentation pipeline will be applied to this copy, displayed separately with a white look-up table. The Active Channel can be viewed by activating the checkbox below the Active Channel numeric field.


* **Pre-Processing, Thresholding, Post-Processing Buttons:**  Highlighted in YELLOW above.  These three buttons allow the user to set a series of filters on the Active Channel:

    - Pressing one of these buttons activates a new panel for filter selection.  Filter Selection involves selecting an option in a dropdown box, and then setting the parameters for this filter.  Once selected, the filter can be previewed by checking the preview checkbox, and added to the image segmentation pipeline by pressing the Add Algorithm button (or the selection cancelled via the Cancel Button).  The user is then returned to the Threshold Manager Main Panel.

    - Each button has the same filter selection panel, but with different pre-set filters available, described next:

    - **Pre-Processing:**  This section contains pre-set filters (2D and 3D options) for smoothing greyscale images, including mean, median, gaussian blur, unsharp mask, and the option to add a custom image filter.  These are utilised prior to applying image thresholding filters, with the aim of reducing noise and enhancing image signal of interest (signal from the objects to be segmented).  Their usage is discussed below in [Image Segmentation Tips](StereoMate-Threshold-Manager#Image-Segmentation-Tips).

    - **Thresholding:**  This section contains pre-set filters for thresholding greyscale images, including the built-in Auto-Threshold algorithms in ImageJ (Otsu, isodata, etc), and the option to add a custom image segmentation step.  Their usage is discussed below in [Image Segmentation Tips](StereoMate-Threshold-Manager#Image-Segmentation-Tips).

    - **Post-Processing:** This section contains pre-set filters for binary images, including erode, dilate, fill holes, and skeletonise.  These may be useful to help clean up an image segmentation pipeline - although are rarely used in practice.


* **List Panel:** Highlighted in GREEN above. As image processing steps are added to the segmentation pipeline, they will appear in the Main Panel in the list panel:

    - As each image processing step is added, it is initially INACTIVE.  Each step can be turned on by pressing the Toggle Item button to the top right of the list.  When an image processing step is toggled on, the Active Channel is processed using the selected filter, and its result is displayed in the image panel.

        - A set of the same processing step with different settings can be added, and sequentially toggled to test different image filter parameters on image segmentation.  Only the ACTIVE image processing steps will be saved to the output Segmentation Pipeline.

    - Any image processing steps can be selected in the list panel, which will show the parameters of this processing step in the settings panel to the right.  The selected step can be edited or deleted with the buttons to the middle right and bottom right of the panel.

        - Editing the image processing step will re-activate the filter selection panel for this step.  The parameters can be adjusted, and the image processing step re-added to the segmentation pipeline as before.

        - Deleting the image processing step will remove it from the segmentation pipeline.

    - The ORDER of the image processing steps can be modified with the up and down arrows to the left of the list panel: These will move any selected processing step up and down the list.


* **Filter Parameters Panel:**  Highlighted in BLUE above. 

    - This provides an overview of the parameters for each filter listed in the List Panel.

    - Selecting an image filter in the list panel will display its parameters in the filter parameters panel.


* Once a set of image filters have been selected and activated, an initial visual assessment of the accuracy of the segmentation pipeline can be viewed in the image panel:

    - The Active Channel can be toggled on and off, along with the raw greyscale channel(s) to compare the segmentation result with the raw greyscale data.

    - The Z projection can be edited, and the image can be zoomed and panned to view the segmentation results in more detail as described in the [Image Window with Panel](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Image-Window-with-Panel) page.

    - The segmentation pipeline can be viewed on other image stacks in the input directory via the large LEFT and RIGHT ARROW buttons on the far right of the threshold manager main panel:

        - This will open the previous/next image in the directory, and apply the segmentation pipeline to it for viewing.


* **Image Navigation and Save Segmentation buttons:** Highlighted in MAGENTA above.  Other images in the input directory can be opened by navigating with the LEFT and RIGHT arrow buttons.  When a segmentation pipeline has been established that offers good segmentation results with this initial assessment, it can be saved to disk for use in the subsequent StereoMate plugins:

    - The **Save Segmentation Procedure button** (far bottom right) will open a dialog to save the current segmentation pipeline to xml file.  The default title incorporates each image filter title for easy identification, but this can be altered by the user as desired.  Pressing OK on this dialog will save this XML file to the output directory of this plugin (Cancel will cancel the saving).

    - Previously saved segmentation pipelines can be loaded with the **Load Segmentation Procedure button** (to the left of the Save button).



### Image Filters


Image filters can be selected from three panels; each is covered below in more detail.


#### Pre-Processing panel


The pre-processing panel contains a set of filters used before the image thresholding is applied.  


<p align="center">
  <img width="700" height="197" src="images/03_SM_Threshold_Manager/SM_Threshold_Manager_pre-processing-top-crop.png">
</p>


_The Pre-Processing Panel.  A range of image filters can be selected that will act on the raw pixel data._



The image filter can be selected, its options set, and it can be previewed in the pre-processing button by checking the preview checkbox on the right:


<p align="center">
  <img width="700" height="224" src="images/03_SM_Threshold_Manager/SM_Threshold_Manager_pre-processing-preview-crop.png">
</p>


_Image filters can be selected from the list, and parameters set for them.  A preview of the image filtering can be seen by checking the preview checkbox on the right.  Once a filter and its parameters have been selected, the filter can be added to the procedure list by pressing the `Add Algorithm` button._


The pre-processing panel also includes a CUSTOM filter option, where any custom image filter can be applied to the image - with the following constraints:


<p align="center">
  <img width="700" height="209" src="images/03_SM_Threshold_Manager/SM_Threshold_Manager_pre-processing-bottom-crop.png">
</p>


_At the bottom of the pre-processing list of filters is the CUSTOM image filter.  This option can be used to add any ImageJ plugin to the procedure list._


* The image filter must edit the original image, and it must work on image stacks.

    - Two custom image filters have been implemented for use in StereoMate, see their source code and comments for further details:

        - [High-Pass Gaussian filter](https://github.com/stevenjwest/High_Pass_Gaussian_Filter)

        - [Multi-OTSU segmentation filter](https://github.com/stevenjwest/Multi_OTSU_Segmentation)


Any imagej plugin can be added as long as it is recordable. Any plugin can be recorded in ImageJ using the `plugins > Macro > Record` window in ImageJ.  This will record all actions in ImageJ.  The plugin to be used can be recorded in ImageJ by running the plugin on a sample image.


<p align="center">
  <img width="700" height="170" src="images/03_SM_Threshold_Manager/SM_Threshold_Manager_record-custom-crop.png">
</p>


_The ImageJ recorder window allows ImageJ plugins to be recorded.  By recording a Java Plugin the `command` (first String after `imp`) and `options` (second String after `imp`) values can be recorded.  These can be entered into the `custom` image filter under pre-processing to add the plugin to the segmentation stack.  Here, the High-Pass Gaussian Filter plugin and the Multi-OTSU Segmentation plugin were recorded via the recorder to retrieve their `command` and `options` values._



Under the `custom` option in pre-processing panel, any plugin can be added by adding its `command` and `options` Strings from the recorder:


<p align="center">
  <img width="700" height="159" src="images/03_SM_Threshold_Manager/SM_Threshold_Manager_pre-processing-custom-crop.png">
</p>


_Here the Multi-OTSU Segmentation plugin is being added with command: 'Multi-OTSU Segmentation' and options: 'numlevels=5 background=1 stack'._



#### Thresholding panel


The Thresholding Panel provides access to ImageJ's auto-threshold algorithms.


<p align="center">
  <img width="700" height="164" src="images/03_SM_Threshold_Manager/SM_Threshold_Manager_threshold-crop-808x189.png">
</p>


_The Thresholding panel provides access to ImageJ's auto-thresholding algorithms.  Once selected, the user can choose any of the built-in image segmentation plugins to run on the image stack._



#### Post-Processing panel


The Post-Processing Panel provides access to binary filters that are available in ImageJ:


<p align="center">
  <img width="700" height="214" src="images/03_SM_Threshold_Manager/SM_Threshold_Manager_post-processing-crop-800x245.png">
</p>



_The post-processing panel provides access to all binary filters in ImageJ._



#### Main Panel - Toggling Image Filters


The image filters added to the list can be toggled on and off with the toggle button:


<p align="center">
  <img width="700" height="377" src="images/03_SM_Threshold_Manager/SM_Threshold_Manager_main-seg-stack-crop-800x431.png">
</p>


_The list panel provides options to move items up and down the list, and to save a snapshot of the current image slice (left hand panel).  Each item can be selected in the list, and toggled on/off, edited and deleted (right hand panel).  On the far right, the filter parameters panel shows the parameters for the currently selected item._




### Image Segmentation Tips:

* **SUMMARY:**

    + *Apply a small-radius (1 or 2 pixels) Median 3D filter to remove high-frequency detector noise.*

    + *Apply a [High-Pass Gaussian filter](https://github.com/stevenjwest/High_Pass_Gaussian_Filter) with a large-radius (that effectively blurs objects of interest) to remove low-frequency auto-fluorescence noise.*

    + *Apply a [Multi-OTSU segmentation algorithm](https://github.com/stevenjwest/Multi_OTSU_Segmentation) to effectively extract the pixel intensities that constitute objects of interest in the histogram.*

Below explains the rationale for using this image segmentation stack:


Optimal image segmentation is dependent on the input image, yet some common principles can be applied for consistently good segmentation:

* First, it is important to understand that a confocal fluorescence image is a composite of several SIGNALS which possess different PROPERTIES:

    + High frequency noise, typically caused by detector noise.

    + Low frequency noise, typically caused by low level auto-fluorescence of the tissue or of low level ubiquitous background binding of the label.

    + Medium frequency signal of biological objects - this is the signal of interest, and may be compose of several different types of objects with different intensity profiles.  Ideally this will be of very high signal intensity, relative to the key noise sources (detector noise and auto-fluorescence).
 
       
* It is therefore possible to SELECTIVELY FILTER images to enhance the extraction of the medium frequency signal of biological objects over the high- and low- frequency noise components: 
   
    - High frequency noise is often present in the image due to detector noise: this represents pixel-to-pixel variance in the data.  This is effectively removed with a small radius (high frequency) median filter (typically 3x3x3 box filter works well for isotropic data).
        
    - Low frequency noise is often present as a low level of tissue fluorescence in confocal image stacks: this represents a pervasive and low level "hum" of signal throughout the image.  This is effectively removed by subtracting a large radius (low frequency) gaussian filtered image from the original image (therefore acting as a "high-pass gaussian" filter) - A "High-Pass Gaussian" filter that can be added as a custom filter to the Threshold Manager has been written as a separate plugin - see https://github.com/stevenjwest/High_Pass_Gaussian_Filter:
        
        - The selected radius depends on the relative size of objects of interest in the image: A gaussian filter will remove all details below the square root of its radius (for an introduction, see [Gaussian Filter](https://en.wikipedia.org/wiki/Gaussian_filter) and [Scale Space](https://en.wikipedia.org/wiki/Scale_space)).
            
        - Therefore, a radius should be chosen that sufficiently blurs and removes the objects of interest, to leave only the low frequency background fluorescence data - which is then subtracted from the original image.
            

* Applying these two filters prior to segmentation consistently results in superior segmentations than approaches which do not remove image noise:

    - This is even evident in confocal image stacks which appear to have little or no noise!
        

* Optimal global image segmentation requires EVEN ILLUMINATION:

    + For high quality segmentation throughout the image stack, the signals should be **consistent in all dimensions**.
    
    + Causes of uneven signals include *gradients in labelling intensity* (principally a problem with the histological labelling strategy), and *problems in image acquisition* that cause signal loss (the most common problem is signal loss due to spherical aberration as images are acquired deeper into the tissue).
    
    + Following the tissue clearing and imaging protocols outlined in the StereoMate paper should produce data relatively free of gradients.

    + Even with good labelling and minimal aberration, signal loss is still apparent when traversing the Z-stack, as excitation light is lost with greater depth due to its absorption by fluorophores in the preceding tissue.  

        - This can only be overcome by compensating for this loss of excitation light by ramping up the laser power as the Z stack is traversed.


* Optimal image segmentation should take into account MULTIPLE LEVELS of Object Signal:

    + For a given population of objects, the amount of antigen present will vary, which can result in object signal occupying several distinct populations of pixel values in the image histogram.

    + Most standard image segmentation algorithms assume the signal of interest and background signal occupy single pixel intensity populations, and so will perform poorly if the image is composed of background and object signal that occupy several pixel intensity populations.

    + The [Multi-OTSU segmentation algorithm](https://github.com/stevenjwest/Multi_OTSU_Segmentation) can effectively segment these more complex pixel intensity distributions, and is recommended for establishing a more reliable threshold across an image.
