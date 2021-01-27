The StereoMate Object Manager plugin provides a user interface to **validate an image segmentation pipeline** on confocal image stacks:


* Assessment of segmented objects by the user.


* Development of object filters based on object properties to extract objects of interest.


Accurate 3D segmentation of objects is essential for high quality object-level assessment, therefore careful assessment and validation of segmentation at the object-level is necessary.  Through careful assessment of a sample of objects, the level of error in segmentation can be established, and the image segmentation procedure can be adjusted (via the [Threshold Manager plugin](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Threshold-Manager)) as necessary to help reduce these errors.

The validated segmentation pipeline is finally used by the [StereoMate Analyser plugin](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Analyser) to assess objects following 3D stereological filtering.


### Setup:

Setup of the Object Manager plugin requires the selection of input data, plus a Segmentation Stack, and parameters that dictate how segmented objects will be assessed.

The StereoMate Object Manager plugin is activated in FIJI/ImageJ through the menu:

`Plugins > StereoMate > Object Manager`

This presents the initial dialog:

<p align="center">
  <img width="600" height="426" src="images/04_SM_Object_Manager/SM_Object_Manager_dialog_600x426.gif">
</p>


* First select the input directory with the [File Selector](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-File-System-Structure-and-Data-Input) - here `00_DATA/` directory is selected.  

    + OPTIONALLY constrain the input to a sub-directory - here the processing is constrained to the sub-directory `A_x63wd_1um_0-5AU_TDP43_DRG/`

    + Note the output directory name is set based on the input directory name: `02_A_x63wd_1um_0-5AU_TDP43_DRG_OM`

        - The SUFFIX `_OM` indicates this output directory contains output from the Object Manager plugin.


* Next select the `Threshold Procedure:`

    + Threshold Procedures are established by the [Threshold Manager plugin](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Threshold-Manager).  Threshold Procedures are saved in this plugin as xml files.

    + Above, a Threshold Procedure is selected from a previous run of the Threshold Manager plugin.  The `C1_8bit_M3D_HPG_Multi-OTSU-Seg.xml` Threshold Procedure file is selected:

        - This file has a descriptive name indicating what procedures it applies:  It uses channel 1 (C1), converts the stack to 8-bit (8bit), and then applies Median 3D filter (M3D), High-Pass Gaussian filter (HPG), and Multi-OTSU Segmentation (Multi-OTSU-Seg).


Next are options on object assessment:

* **Object Assessment Mode:**  Objects can be assessed in different modes: 

    - `Whole Object Assessment` : where objects must be fully reconstructed to be analysed.  In this mode only objects fully reconstructed in the image stack are included.  All objects that touch any image edge are removed from the segmented image stacks.

    - `Object Fragment Assessment` : where object fragments are assessed.  In this mode all object fragments in the image stack are included.  Objects that are cut-off at the image edge are not removed from the segmented image stacks.

    - The decision on which mode depends on the nature of the objects under analysis:

        - It is desirable to assess whole objects where this is practical.  This offers the most comprehensive data as all data will be from whole objects.  However, this is not always practical - for example when assessing axonal projections or other elongated objects that are impractical to fully capture.  Note that stereological filtering of object samples is only possible on while objects.

       - Where its not practical to reconstruct and assess whole objects, object fragments can still provide useful data.  Analyses with object fragments are more limited, as data does not relate to whole objects, and it can be unclear how the fragments relate to whole objects.  For example, two fragments in the image may be two branches from the same original object!  However, fragments do still provide some insight to object morphology and information on occupancy of image regions, and can be used for such analyses.


* **Object Connectivity:**  Objects can be defined using different connectivity:

    - For discussion see [wikipedia: pixel connectivity](https://en.wikipedia.org/wiki/Pixel_connectivity#3-dimensional)

    - 3D objects can be defined with 6- 18- 26- connectivity.

        - RECOMMEND using 6-connected for 3D objects.

        - Using 26-connected often results in objects which are separate in image stacks becoming connected during segmentation.  This is especially apparent when relatively low resolution images are used.  If 6-connected is not connecting all the parts of objects in an image stack, then the resolution of the images during acquisition should be increased.  This increased resolution will increase the number of voxels per object, and enable enough signal voxels to cluster together to connect objects fully.  The increased resolution will also increase the number of pixels BETWEEN objects, thus minimising the probability of two separate objects becoming connected.


* Finally, the `Save Segmented Images` checkbox will save images after segmentation to the output directory:

    - This makes loading images during assessment much faster, as the segmentation procedure does not need to run with each loaded image.

    - The saved segmented images essentially act as a cache for the segmented channel.  These can be deleted from the output `_OM` directory after the Object Manager processing is complete to conserve disk space.


* Press `PROCESS` to begin the Object Manager plugin.

    + Once valid values are set to the File Selector, and a threshold procedure has been selected, the `PROCESS` button becomes active.
    
    + The plugin will:

        - Open each image, apply the segmentation procedure, and extract measures across all objects (the objects as defined by the Object Assessment Mode and Object Connectivity).  This data is saved to the output directory as `.arff` files for use in the Weka workbench.

        - After all images have had all segmented objects mapped, the first image stack is opened in an [Image Window with Panel](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Image-Window-with-Panel), and the Object Manager tools are provided on the panel for object assessment and for establishing object filters.



### Object Manager Panel


The Object Manager presents the user with a series of tools:


<p align="center">
  <img width="700" height="427" src="images/04_SM_Object_Manager/SM_Object_Manager_IWP-anno-738x450.png">
</p>


_The Object Manager presents an Image Window with Panel with the following tools: Object Annotation (red), view Object Data (yellow), Object Sample Selection (green), Object Selection by Attribute (cyan), Set Object Filter (magenta), Import Object Classifier (orange), Navigation and Utilities (blue)._


The Object Manager presents the image data in an [Image Window with Panel](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Image-Window-with-Panel) - see its wiki page for further details on manipulating the image stack.


<p align="center">
  <img width="700" height="628" src="images/04_SM_Object_Manager/SM_Object_Manager_manual-selection-crop-anno-1181x1060.jpg">
</p>


_Objects can be manually selected and their data viewed. Here an object is selected (highlighted in pink, red box), and data on this object is shown in the Object Annotation panel (green box)._


* **Object Annotation:** Objects can be selected, their data viewed, and classified into different classes: FEATURE, NON-FEATURE, CONNECTED

    - Any segmented object in the image window can be selected:

        - The user can click on any segmented object in the image window to select it.  Selected UNCLASSIFIES objects are highlighted in pink.

    - Data on selected objects is presented in the Object Annotation text box:

        - By default this shows the object number, its size (in pixels),  its measure of sphericity, and its classification.

    - Selected objects can be classified into one of four preset classes:

        - UNCLASSIFIED objects:  All objects are initially unclassified.  They are colour coded WHITE, and are coloured PINK when selected.

        - FEATURE objects: Objects can be classified as FEATURE if they are of interest to any further analysis.  Objects classified as FEATURE are colour coded GREEN.

        - NON-FEATURE objects: Objects can be classified as NON-FEATURE if they should be excluded from any further analysis.  Objects classified as NON-FEATURE are colour coded RED.

        - CONNECTED objects:  This class is used to mark segmentation errors where two or more FEATURE objects have become connected.  This class allows the tracking of these objects, and the possibility of classifying similar objects through a Weka-based machine learning classifier.  Objects classified as CONNECTED are colour coded BLUE.


<p align="center">
  <img width="700" height="427" src="images/04_SM_Object_Manager/SM_OM_obj-class-1500x915.jpg">
</p>


_Object classification.  Objects can be selected and classified.  When classified manually, the objects are colour coded in the Manual View: 
 FEATURE - Green, NON-FEATURE - Red, CONNECTED - Blue._



* **Object View tools**

    - The View tools enable the user to toggle between views:

        - Three views are available: Filter view, Classifier view, Manual view

        - Filter view: This colour codes objects based on any applied Object Filter.  See *Set Object Filter* below.  This view is only available when an object filter is applied.

        - Classifier view: This colour codes objects based on any imported Object Classifier.  See *Import Object Classifier below.  This view is only available when an object classifier has been imported.

        - Manual view:  The default.  This colour codes objects based on user classification.  Any object can be selected by the user and classified into one of four standard classes:  UNCLASSIFIED (default), FEATURE, NON-FEATURE, CONNECTED.


The buttons on the right of the Object Annotation panel allow the user to view object measurement data:

* **Plot of all data:**

    - A weka-based visualisation window is opened showing a scatterplot of all object data from the current image.

    - The different attributes can be visualised on the X and Y axes by selecting in the top dropdown boxes or on the right panel.

    - Object points can be colour coded based on an attribute by selecting in the top dropdown box.


<p align="center">
  <img width="700" height="427" src="images/04_SM_Object_Manager/SM_OM_plot-all-1200x733.jpg">
</p>


_A weka-based window shows a plot of all object data for visualisation in parameter space._



* **Plot of manually classified data only:**

    - A weka-based visualisation window is opened showing a scatterplot only manually classified object data across all images assessed.

    - The different attributes can be visualised on the X and Y axes by selecting in the top dropdown boxes or on the right panel.

    - Object points can be colour coded based on an attribute by selecting in the top dropdown box: This is set to the Manual Classification by default (FEATURE, NON-FEATURE, CONNECTED object classes as manually classified by the user).


<p align="center">
  <img width="700" height="427" src="images/04_SM_Object_Manager/SM_OM_plot-man-1200x732.jpg">
</p>


_A weka-based window shows a plot of manually classified object data for visualisation in parameter space._



* **Table of all data:**

    - A weka-based table window is opened showing all object data from the current image.

    - The table data can be sorted by clicking on the column headings.


<p align="center">
  <img width="700" height="427" src="images/04_SM_Object_Manager/SM_OM_table-all-1200x734.jpg">
</p>


_A weka-based window shows a table of all object data for viewing._


* **Object Sample Selection:**  Selections of objects can be made for assessment and classification.

    - The Object Sample Selection panel is used to make selections of samples of objects.

    - The dropdown box allows the user to select an object class for biased selection:

        - Can choose to bias the selection of objects towards one of the three manual classification classes: Feature, Non-Feature, Connected.

    - The two buttons enable Random and Biased selections of objects:

        - Random Selection: A random selection of objects is made from all objects using a random number generator.  The number of objects selected in random selection is set in the OPTIONS panel - explained below.  The random number generator seed can also be set here, to ensure reproducible selections of objects.

        - Biased Selection: 

            - A biased selection of objects is biased towards one of the object classes - Feature, Non-Feature, Connected.  This can only be used when a weka-based Object Classifier has been imported and applied to all objects.  The biased selection then selects objects based on the probability of it belonging to the selected object class.  

            - For example, if biasing towards Feature objects, the object selection will follow the distribution of objects as indicated in the Selection String in OPTIONS to bias its selection relative to the classifiers probability of the object being a Feature object.  

            - The default Selection String is set to [1,2,4,2,1] and fits a gaussian, and the High and Low values are set to 1.0 and 0.0, respectively.  This means that object selection using a classifier will select 1 object with probability 0-0.2 of being Feature, 2 objects with probability 0.2-0.4 of being Feature, 4 objects with probability of 0.4-0.6 of being Feature, etc.  

            - Biased object selection allows BOOSTING of object selection towards decision boundaries of any object class, to quickly improve an object classifier with successive rounds of object selection.

    - The OPTIONS button bring up some options for object selection:

        - High: This represents as a decimal the highest probability of an object belonging to the object selection category when making a biased selection.

        - Low: This represents as a decimal the lowest probability of an object belonging to the object selection category when making a biased selection.

        - Number:  The number of objects selected with a Random Selection.

        - Seed: The random number generator seed - setting this ensures reproducible selections of random objects can be made.  It is set by default at 100.

        - Selection String: This determines the number and distribution of objects selected with biased selection.  The sum of the values is the number of objects selected.  The number of comma-separate values indicates how the High and Low probability interval is distributed among the selection.  For example the default 1,2,4,2,1 String indicates (1+2+4+2+1) 10 objects are selected, and the default probability interval (0.0-1.0) is distributed into 0.0-0.2, 0.2-0.4, 0.4-0.6, 0.6-0.8, 0.8-1.0 intervals (5 intervals as there are 5 comma-separated values).  In each interval the respective number of objects is selected - 1 in 0.0-2, 2 in 0.2-0.4, 4 in 0.4-0.6, 2 in 0.6-0.8, 1 in 0.8-1.0.


<p align="center">
  <img width="350" height="620" src="images/04_SM_Object_Manager/SM_OM_object-selection-crop-anno-984x1741.jpg">
</p>


_Object Sample Selection: The class of object for biased selection can be set in the dropdown box - here it is set to `Feature`.  Random object selection can be made with the top button.  Biased object selection can be made with the bottom button.  The OPTIONS button opens the options panel - here the High and Low probability interval can be set for biased selection, the number of objects and random number generator seed for random selection set, and the Selection String for biased object selection set._


* Once a selection of objects has been made, the Object Manager enters into Object Selection Mode:

    - The first object in the sample is selected - highlighted in pink (if unclassified), and the image projection is set around the object.

    - Objects in the selection can be navigated via the `>` and `<` keys

    - The z projection can be navigated with the LEFT and RIGHT arrow keys: hold SHIFT to decrease z stack, hold alt to increase z stack
    
        - See [Image Window with Panel](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Image-Window-with-Panel) for further details on navigating the image stack.


<p align="center">
  <img width="700" height="427" src="images/04_SM_Object_Manager/SM_OM_obj-sel-mode-1476x901.jpg">
</p>


_Object Selection Mode is entered once a random or biased object selection is made.  The number of objects and object number selected are shown in the object view panel - here the first object of 10 is selected (`Obj. selection: 1/10`).  The first object is selected, and highlighted in pink (indicating it is currently unclassified).  The object can be assessed by navigating the z stack with the `left` and `right` arrow keys (plus `alt` and `shift`), the channels with the number keys (`1`, `2`).  Objects can be assigned to a class with the keyboard shortcuts `f` (feature), `d` (non-feature), `c` (connected), `s` (unclassified), or set via the object manager panel. Objects can be navigated in the selection with `<` and `>` keys._



* **Object Selection by Attribute:** Select a set of objects based on an attribute

    - Objects can be selected based on their values of an attribute.

    - The dropdown box allows the selection of an attribute to select objects on.

    - Once an attribute is selected, its minimum and maximum values will fill the `Min.` and `Max.` values.

        - The minimum and maximum values can be adjusted to select a subset of objects with attributes between these values.

    - The `ALL` checkbox decides between selecting either just UNCLASSIFIED objects (checked off) or selecting all objects (checked on).

    - The `SELECT` button will make the object selection:

        - The object selection is indicated in the Object View panel, and objects can be navigated with the `<` and `>` keys.


<p align="center">
  <img width="350" height="382" src="images/04_SM_Object_Manager/SM_OM_object-attr-sel-crop-anno-1001x1092.jpg">
</p>


_Object selection based on an attribute.  The dropdown box is used to select an attribute to select objects on - here ObjNum (the object number) is chosen.  The `Min.` and `Max.` values are filled with the minimum and maximum values of the attribute by default, and can be modified to restrict the selection.  The `ALL` checkbox selects between only UNCLASSIFIED objects or all objects.  The `SELECT` button makes the object selection._


* **Set Object Filter:**  Set an object filter based on one attribute of the objects

    - Any applied object filter will exclude objects that are outside the filter in further analysis.

    - The Object Filter is activated by checking the `Filter` checkbox to ON.

    - This activates the dropdown box, where an attribute can be selected.

    - Once an attribute is selected, its minimum and maximum values will fill the `Low Pass` and `High Pass` values.

        - The minimum and maximum values can be adjusted to filter a subset of objects with attributes between these values.

    - The `ON class.` checkbox will apply the Object Filter to any imported object classifier

        - This means the classifier class for any object that is set to FEATURE by the classifier will be set to NON-FEATURE if the object does not pass the Object Filter 

        - This enables quick visualisation of an object filter applied over a classifier.


<p align="center">
  <img width="350" height="369" src="images/04_SM_Object_Manager/SM_OM_object-filter-crop-anno-1165x1229.jpg">
</p>


_The Object Filter is activated by checking the `Filter` checkbox.  The attribute to filter on is selected in the dropdown box - here VolVoxels (the number of voxels per object) is selected.  The `Low Pass` and `High Pass` values are filled with the minimum and maximum values of the attribute by default, and are modified to restrict the filter.  The `ON class.` will apply the filter over any classifier object selection, if a classifier is imported._


* Once an Object Filter is set, the View is altered from Manual to Filter:

    - The Filter View will colour code objects according to the Object Filter:

        - Objects that PASS the filter will be colour coded white.

        - Objects that do NOT PASS the filter will be colour coded red.

    - The Object Filter's result is stored in the FilterClass variable:

        - This can be seen by viewing the Data Table for all object data.

        - The FilterClass is set to `PASSED` or `NOT-PASSED` for each object.


<p align="center">
  <img width="700" height="425" src="images/04_SM_Object_Manager/SM_OM_obj-filter-set-1400x850.jpg">
</p>



_The Object Filter is set on `VolVoxels` using a `Low Pass` of 50 voxels and a `High Pass` of 927 (the maximum object size in this dataset). 
 When the Object Filter is set, the View is automatically set to Filter View.  This colour codes all objects based on the Object Filter - RED for objects that do not pass the filter, and WHITE for objects that do pass the filter.  The View can be moved from Filter View to Manual View on the View Panel. _



* **Import Object Classifier:**  Import a weka-based object classifier to visualise its classification on objects in the image.


* **Navigate Sample Images and Utilities:**


### Object Assessment



### Object Filters


[[images/03_SM_Threshold_Manager/SM_Threshold_Manager_segmentation_700x395.gif]]


* An Image Window with Panel will now open, with tools for establishing an image segmentation pipeline displayed below the image stack:

    + On the far left of the Panel are checkboxes for turning on and off the image channels, and `First` and `Last` numeric fields for setting the Z Projection, common for all Image Window with Panel objects - see [Image Window with Panel](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Image-Window-with-Panel) for more details.

        - The image is displayed as a max Z Projection by default - change this by editing the numbers in the `First` and `Last` numeric fields.

    + The initial Threshold Manager Main Panel contains the following tools:

        - **Active Channel:**  This is used to select which channel the image segmentation pipeline will be applied to.  By default the first channel is selected, and to develop an image segmentation pipeline for the second channel, it should be selected here first.  The Active Channel is a COPY of the channel selected, and the image segmentation pipeline will be applied to this copy, displayed separately with a white look-up table. The Active Channel can be viewed by activating the checkbox below the Active Channel numeric field.

        - **Pre-Processing, Thresholding, Post-Processing Buttons:**  These three buttons allow the user to set a series of filters on the Active Channel:

            - Pressing one of these buttons activates a new panel for filter selection.  Filter Selection involves selecting an option in a dropdown box, and then setting the parameters for this filter.  Once selected, the filter can be previewed by checking the preview checkbox, and added to the image segmentation pipeline by pressing the Add Algorithm button (or the selection cancelled via the Cancel Button).  The user is then returned to the Threshold Manager Main Panel.

            - Each button has the same filter selection panel, but with different pre-set filters available, described next:

            - **Pre-Processing:**  This section contains pre-set filters (2D and 3D options) for smoothing greyscale images, including mean, median, gaussian blur, unsharp mask, and the option to add a custom image filter.  These are utilised prior to applying image thresholding filters, with the aim of reducing noise and enhancing image signal of interest (signal from the objects to be segmented).  Their usage is discussed below in [Image Segmentation Tips](StereoMate-Threshold-Manager#Image-Segmentation-Tips).

            - **Thresholding:**  This section contains pre-set filters for thresholding greyscale images, including the built-in Auto-Threshold algorithms in ImageJ (Otsu, isodata, etc), and the option to add a custom image segmentation step.  Their usage is discussed below in [Image Segmentation Tips](StereoMate-Threshold-Manager#Image-Segmentation-Tips).

            - **Post-Processing:** This section contains pre-set filters for binary images, including erode, dilate, fill holes, and skeletonise.  These may be useful to help clean up an image segmentation pipeline - although are rarely used in practice.

    - As image processing steps are added to the segmentation pipeline, they will appear in the Main Panel in the list panel:

        - As each image processing step is added, it is initially INACTIVE.  Each step can be turned on by pressing the Toggle Item button to the top right of the list.  When an image processing step is toggled on, the Active Channel is processed using the selected filter, and its result is displayed in the image panel.

            - A set of the same processing step with different settings can be added, and sequentially toggled to test different image filter parameters on image segmentation.  Only the ACTIVE image processing steps will be saved to the output Segmentation Pipeline.

        - Any image processing steps can be selected in the list panel, which will show the parameters of this processing step in the settings panel to the right.  The selected step can be edited or deleted with the buttons to the middle right and bottom right of the panel.

            - Editing the image processing step will re-activate the filter selection panel for this step.  The parameters can be adjusted, and the image processing step re-added to the segmentation pipeline as before.

            - Deleting the image processing step will remove it from the segmentation pipeline.

        - The ORDER of the image processing steps can be modified with the up and down arrows to the left of the list panel: These will move any selected processing step up and down the list.

    - Once a set of image filters have been selected and activated, an initial visual assessment of the accuracy of the segmentation pipeline can be viewed in the image panel:

        - The Active Channel can be toggled on and off, along with the raw greyscale channel(s) to compare the segmentation result with the raw greyscale data.

        - The Z projection can be edited, and the image can be zoomed and panned to view the segmentation results in more detail as described in the [Image Window with Panel](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Image-Window-with-Panel) page.

        - The segmentation pipeline can be viewed on other image stacks in the input directory via the large LEFT and RIGHT ARROW buttons on the far right of the threshold manager main panel:

            - This will open the previous/next image in the directory, and apply the segmentation pipeline to it for viewing.

    - When a segmentation pipeline has been established that offers good segmentation results with this initial assessment, it can be saved to disk for use in the subsequent StereoMate plugins:

        - The **Save Segmentation Procedure button** (far bottom right) will open a dialog to save the current segmentation pipeline to xml file.  The default title incorporates each image filter title for easy identification, but this can be altered by the user as desired.  Pressing OK on this dialog will save this XML file to the output directory of this plugin (Cancel will cancel the saving).

        - Previously saved segmentation pipelines can be loaded with the **Load Segmentation Procedure button** (to the left of the Save button).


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
        

* Optimal image segmentation requires EVEN ILLUMINATION:

    + For high quality segmentation throughout the image stack, the signals should be **consistent in all dimensions**.
    
    + Causes of uneven signals include gradients in labelling intensity (principally a problem with the histological labelling strategy), and problems in image acquisition that cause signal loss (the most common problem is signal loss due to spherical aberration as images are acquired deeper into the tissue).
    
    + Following the tissue clearing and imaging protocols outlined in the StereoMate paper should produce data relatively free of gradients.

    + Even with good labelling and minimal aberration, signal loss is still apparent when traversing the Z-stack, as excitation light is lost with greater depth due to its absorption by fluorophores in the preceding tissue.  

        - This can only be overcome by compensating for this loss of excitation light by ramping up the laser power as the Z stack is traversed.


* Optimal image segmentation should take into account MULTIPLE LEVELS of Object Signal:

    + For a given population of objects, the amount of antigen present will vary, which can result in object signal occupying several distinct populations of pixel values in the image histogram.

    + Most standard image segmentation algorithms assume the signal of interest and background signal occupy single pixel intensity populations, and so will perform poorly if the image is composed of background and object signal that occupy several pixel intensity populations.

    + The [Multi-OTSU segmentation algorithm](https://github.com/stevenjwest/Multi_OTSU_Segmentation) can effectively segment these more complex pixel intensity distributions, and is recommended for establishing a more reliable threshold across an image.



### Setup:



### Assessing Objects:



### Setup Object Filter:


