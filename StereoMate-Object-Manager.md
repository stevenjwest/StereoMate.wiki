The StereoMate Object Manager plugin provides a user interface to **validate an image segmentation pipeline** on confocal image stacks:


* Assess segmented objects.


* Develop object filters based on object properties to extract objects of interest.


Accurate 3D segmentation of objects is essential for high quality object-level assessment, therefore careful assessment and validation of segmentation at the object-level is necessary.  Through careful assessment of a sample of objects, the level of error in segmentation can be established, and the image segmentation procedure can be adjusted (via the [Threshold Manager plugin](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Threshold-Manager)) as necessary to help reduce these errors.

Furthermore, objects can be classified into separate classes, to provide data to help establish object filters.  These object filters will divide the population of segmented objects into separate sub-groups, and enable separate analyses of these sub-groups.

The validated segmentation pipeline, including any developed object filter, is finally used by the [StereoMate Analyser plugin](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Analyser) to apply the 3D stereological filter and extract object measurements.


This wiki page will:


* Explain the [Setup](#Setup) of the Object Manager plugin via its dialog window.


* Detail the components and tools on the [Object Manager Panel](#Object-Manager-Panel) for assessing and classifying objects, and establishing object filters.


* Review the process of [Object Assessment](#Object-Assessment) with example of object selections and user classification.


* Detail the process of [Building a basic Object Filter](#Building-an-Object-Filter) - filtering objects based on the values of one attribute.


* Detail the process of [Building a machine learning classifier](#Building-a-Classifier) - exporting data to the machine learning workbench [Weka](https://www.cs.waikato.ac.nz/ml/weka/), building a classifier in Weka, and importing this classifier into the Object Manager plugin.

    - The process of BOOSTING will also be detailed, achieved by performing rounds of object selection for classification and using the classifier to bias object selection towards objects of uncertain classification.



## Setup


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

    + Threshold Procedures are established by the [Threshold Manager plugin](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Threshold-Manager).  Threshold Procedures are saved in this plugin as `.xml` files.

    + Above, a Threshold Procedure is selected from a previous run of the Threshold Manager plugin.  The `C1_8bit_M3D_HPG_Multi-OTSU-Seg.xml` Threshold Procedure file is selected:

        - This file has a descriptive name indicating what procedures it applies:  It uses channel 1 (`C1`), converts the stack to 8-bit (`8bit`), and then applies Median 3D filter (`M3D`), High-Pass Gaussian filter (`HPG`), and Multi-OTSU Segmentation (`Multi-OTSU-Seg`).


Next are options on object assessment:

* **Object Assessment Mode:**  Objects can be assessed in different modes: 

    - `Whole Object Assessment` : where objects must be fully reconstructed to be analysed.  In this mode, only objects fully reconstructed in the image stack are included.  All objects that touch any image edge are removed from the segmented image stacks.

    - `Object Fragment Assessment` : where object fragments are assessed.  In this mode, all objects in the image stack are included in the object data, including fragments that are cut off by image edges.

    - The decision on which mode depends on the nature of the objects under analysis:

        - It is desirable to assess whole objects where this is practical.  This offers the most comprehensive data as all data will be from whole objects.  Furthermore, the stereological filter can be applied to whole objects, but this is impossible for object fragments - meaning unbiased analysis with object fragments is limited to assessing occupancy and related measures of image regions by object fragments.  However, it is not always practical to assess fully reconstructed objects - for example when assessing axonal projections or other elongated objects that are impractical to fully capture in a single z stack.

       - Where its not practical to reconstruct and assess whole objects, object fragments can still provide useful data.  Analyses with object fragments are more limited, as data does not relate to whole objects, and it can be unclear how the fragments relate to whole objects.  For example, two fragments in the image may be two branches from the same original object!  However, fragments do still provide some insight to object morphology and information on occupancy of image regions, and can be used for such analyses.


* **Object Connectivity:**  Objects can be defined using different connectivity:

    - For discussion see [wikipedia: pixel connectivity](https://en.wikipedia.org/wiki/Pixel_connectivity#3-dimensional)

    - 3D objects can be defined with 6- 18- 26- connectivity.

        - **RECOMMEND using 6-connected for 3D objects.**

        - Using 26-connected often results in objects which are separate in image stacks becoming connected during segmentation.  This is especially apparent when relatively low resolution images are used.  If 6-connected is not connecting all the parts of objects in an image stack, then the resolution of the images during acquisition should be increased.  This increased resolution will increase the number of voxels per object, and enable enough signal voxels to cluster together to connect objects fully using a 6-connected scheme.  The increased resolution will also increase the number of pixels BETWEEN objects, thus minimising the probability of two separate objects becoming connected.


* Finally, the `Save Segmented Images` checkbox will save images after segmentation to the output directory:

    - This makes loading images during assessment much faster, as the segmentation procedure does not need to run with each loaded image.

    - The saved segmented images essentially act as a cache for the segmented channel.  These can be deleted from the output `_OM` directory after the Object Manager processing is complete to conserve storage disk space.


* Press `PROCESS` to begin the Object Manager plugin.

    + Once valid values are set to the File Selector, and a threshold procedure has been selected, the `PROCESS` button becomes active.
    
    + The plugin will:

        - Open each image, apply the segmentation procedure, and extract morphological, intensity and geometrical measures across all objects (the objects as defined by the Object Assessment Mode and Object Connectivity).  This data is saved to the output directory as `.arff` files for use in the Weka workbench.

            - See the [StereoMate Object Manager object measures](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-OM-object-measures) wiki page for a list and description of all measures extracted.

        - After all images have had all segmented objects mapped, the first image stack is opened in an [Image Window with Panel](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Image-Window-with-Panel), and the Object Manager tools are provided on the panel for object assessment and for establishing object filters.



## Object Manager Panel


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



### Object Annotation:


* Objects can be selected, their data viewed, and classified into different classes: FEATURE, NON-FEATURE, CONNECTED

    - Any segmented object in the image window can be selected:

        - The user can click on any segmented object in the image window to select it.  Selected UNCLASSIFIED objects are highlighted in pink.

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



### Object View tools:


* The View tools enable the user to toggle between views:

    - Three views are available: Filter view, Classifier view, Manual view

        - Filter view: This colour codes objects based on any applied Object Filter.  See [Building a basic Object Filter](#Building-an-Object-Filter) below.  This view is only available when an object filter is applied.

        - Classifier view: This colour codes objects based on any imported Object Classifier.  See [Building a machine learning classifier](#Building-a-Classifier) below.  This view is only available when an object classifier has been imported.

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



### Object Sample Selection:


<p align="center">
  <img width="350" height="620" src="images/04_SM_Object_Manager/SM_OM_object-selection-crop-anno-984x1741.jpg">
</p>


_Object Sample Selection: The class of object for biased selection can be set in the dropdown box - here it is set to `Feature`.  Random object selection can be made with the top button.  Biased object selection can be made with the bottom button.  The OPTIONS button opens the options panel - here the High and Low probability interval can be set for biased selection, the number of objects and random number generator seed for random selection set, and the Selection String for biased object selection set._


* Selections of objects can be made for assessment and classification.

    - The Object Sample Selection panel is used to make selections of samples of objects.

    - The dropdown box allows the user to select an object class for biased selection:

        - Can choose to bias the selection of objects towards one of the three manual classification classes: Feature, Non-Feature, Connected.

    - The two buttons enable Random and Biased selections of objects:

        - Random Selection:

            - A random selection of objects is made from all objects using a random number generator.  The number of objects selected in random selection is set in the OPTIONS panel.  The random number generator seed can also be set here, to ensure reproducible selections of objects.

        - The following options are available for Random Selection via the OPTIONS button:
            
            - Number:  The number of objects selected with a Random Selection.

            - Seed: The random number generator seed - setting this ensures reproducible selections of random objects can be made.  It is set by default at 100.

        - Biased Selection: 

            - A biased selection of objects is biased towards one of the object classes - Feature, Non-Feature, Connected.  This can only be used when a weka-based Object Classifier has been imported and applied to all objects.  The biased selection then selects objects based on the probability of it belonging to the selected object class.  

            - For example, if biasing towards Feature objects, the object selection will follow the distribution of objects as indicated in the Selection String in OPTIONS to bias its selection relative to the classifiers probability of the object being a Feature object.  

            - The default Selection String is set to [1,2,4,2,1] and fits a gaussian, and the High and Low values are set to 1.0 and 0.0, respectively.  This means that object selection using a classifier will select 1 object with probability 0-0.2 of being Feature, 2 objects with probability 0.2-0.4 of being Feature, 4 objects with probability of 0.4-0.6 of being Feature, etc.  

            - Biased object selection allows BOOSTING of object selection towards decision boundaries of any object class, to quickly improve an object classifier with successive rounds of object selection.

    - The following options are available for Biased Selection via the OPTIONS button:

        - High: This represents as a decimal the highest probability of an object belonging to the object selection category when making a biased selection.

        - Low: This represents as a decimal the lowest probability of an object belonging to the object selection category when making a biased selection.

        - Selection String: This determines the number and distribution of objects selected with biased selection.  The sum of the values is the number of objects selected.  The number of comma-separate values indicates how the High and Low probability interval is distributed among the selection.  For example the default 1,2,4,2,1 String indicates (1+2+4+2+1) 10 objects are selected, and the default probability interval (0.0-1.0) is distributed into 0.0-0.2, 0.2-0.4, 0.4-0.6, 0.6-0.8, 0.8-1.0 intervals (5 intervals as there are 5 comma-separated values).  In each interval the respective number of objects is selected - 1 in 0.0-2, 2 in 0.2-0.4, 4 in 0.4-0.6, 2 in 0.6-0.8, 1 in 0.8-1.0.


* Once a selection of objects has been made, the Object Manager enters into Object Selection Mode:

    - The first object in the sample is selected - highlighted in pink (if unclassified), and the image projection is set around the object.

    - Objects in the selection can be navigated via the `>` and `<` keys

    - The z projection can be navigated with the LEFT and RIGHT arrow keys: hold SHIFT to decrease z stack, hold alt to increase z stack
    
        - See [Image Window with Panel](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-Image-Window-with-Panel) for further details on navigating the image stack.


<p align="center">
  <img width="700" height="427" src="images/04_SM_Object_Manager/SM_OM_obj-sel-mode-1476x901.jpg">
</p>


_Object Selection Mode is entered once a random or biased object selection is made.  The number of objects and object number selected are shown in the object view panel - here the first object of 10 is selected (`Obj. selection: 1/10`).  The first object is selected, and highlighted in pink (indicating it is currently unclassified).  The object can be assessed by navigating the z stack with the `left` and `right` arrow keys (plus `alt` and `shift`), the channels with the number keys (`1`, `2`).  Objects can be assigned to a class with the keyboard shortcuts `f` (feature), `d` (non-feature), `c` (connected), `s` (unclassified), or set via the object manager panel. Objects can be navigated in the selection with `<` and `>` keys._



### Object Selection by Attribute:


* Select a set of objects based on an attribute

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



### Set Object Filter:


* Set an object filter based on one attribute of the objects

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
 When the Object Filter is set, the View is automatically set to Filter View.  This colour codes all objects based on the Object Filter - RED for objects that do not pass the filter, and WHITE for objects that do pass the filter.  The View can be moved from Filter View to Manual View on the View Panel._



### Import Object Classifier:


* Import a weka-based object classifier to visualise its classification on objects in the image:

    - Weka-based classifiers can be generated from the manually classified objects in the Object Manager plugin.

    - Once a weka-based classifier has been generated, the file describing this classifier can be imported:

        - This will classify all objects using this classifier in the current image

        - Objects will be colour coded based on the class the classifier classifies them as belonging

        - This colour coding will exist in the Classifier View.

    - To import a classifier, the `Classifier` checkbox must be checked.

    - This will activate the `Select` button: Pressing the select button will open a dialog to select the classifier file.

    - A classifier can be selected, and it will be used to classify all objects in the current image

        - The image View will automatically change to Classifier View, and this will colour code objects based on the class the classifier classifies them as belonging.


<p align="center">
  <img width="700" height="571" src="images/04_SM_Object_Manager/SM_OM_import-classifier-crop-anno-1181x964.jpg">
</p>


_A weka-based classifier that classifies the objects in the input image can be imported from the file system.  The `Classifier` checkbox must be checked to allow classifier selection.  The `Select` button will open a dialog to choose a classifier file.  Once a classifier file has been selected and opened, the classifier will classify all objects in the current image.  These will be colour coded based on the class the classifier classifies them as, and this will be represented in the Classifier View._


Further details and examples of this will be given in the [Object Filtering and Classification](#Object-Filtering-and-Classification) section below.



### Navigate Sample Images and Utilities:


* Input images can be navigated with the arrow buttons:

    - This navigates the images in alphabetical order

    - The index of the current image and total number of images is shown in the Header to the Image Window with Panel.


<p align="center">
  <img width="267" height="144" src="images/04_SM_Object_Manager/SM_Object_Manager_nav-534x288.jpg">
</p>


_Images can be navigated with the arrow buttons._


* The `Export` button will export all OM data:

    - This includes all Manual classification data, any Object Filter applied, any Classifier that has been imported, and the Segmentation Stack.

    - When the `_OM` output directory is used for input to the Stereo Processor plugin, the Object Filter, Classifier and Segmentation Stack will be read from this directory.


* The `SAVE` button will save the current image as it appears in the Image Window:

    - The Z projection will be saved as a PNG file by default

    - If the `Save Z Stack` checkbox is checked, the whole Z stack is saved - with all currently displayed channels exported with the current View.

        - This is useful for showing an Object Filter and/or a Classifier applied to the segmented objects in the image.


<p align="center">
  <img width="400" height="245" src="images/04_SM_Object_Manager/SM_OM_save-img-800x490.jpg">
</p>


_The `SAVE` button allows the current z projection to be saved to the `_OM` output directory.  If `Save Z Stack` is checked, the whole z stack with all active channels is exported._



## Object Assessment


There are two key reasons to assess objects:

1. To check the accuracy of the segmentation - does the segmentation effectively capture the morphology of the objects implied by the greyscale data?

2. To classify objects - samples of object can be classified into three generic classes (FEATURE, NON-FEATURE, CONNECTED), and this data used to build a classifier for all objects.  This can be used to refine the analysis to a subset of objects of interest based on their morphological and geometrical features.


* Any segmented object can be selected in the image by clicking on it.  Initially, under the Manual View, all unclassified objects are white, and when selected, the object will turn pink.  


* Objects can be assessed through the z stack - checking the segmentation matches the morphology of the underlying greyscale pixels throughout the z stack - and then classified according to this assessment.


In order to assess a fair sample of segmented objects, the Object Manager provides tools for making random selections of objects from across the input image.  This can be used for object assessment and/or object classification.  The Object Selection panel can be used to make random object selections, as shown below.


<p align="center">
  <img width="700" height="427" src="images/04_SM_Object_Manager/OM_random_selection-700x427.gif">
</p>


_Random object selection.  First the `OPTIONS` button is selected to set the number of random objects to be selected for the current image. Next, the Random Selection button is pressed to make the random selection.  The first object is selected, and highlighted in pink. This object is assess by moving through the z stack (using the left and right arrows plus SHIFT and alt keys), and switching the channels (1, 2 number keys).  Once satisfied this object is a FEATURE object, it is classified as such by using the `f` key shortcut.  The next object is moved to by pressing the `>` button.  The Manual Classification data is saved to the output directory by pressing the `Export` button on the far right of the OM panel._


* Once a number of randomly selected objects have been classified, the Manual Classification dataset must be saved by pressing the `Export` button to the far right of the OM panel.  

* If a set of images are to be processed, the next image should be moved to with the right arrow button on the far right of the OM panel.  This will automatically save the Manual Classification dataset.


* The Manual Classification dataset is saved to the Object Manager output directory in the `OM_MetaData` sub-directory:  `OM_MetaData/ManualClassificationData.arff`

    - The data is saved as an arff file - this format is used by the weka machine learning platform.

    - There are tools in other platforms for opening these files - including R.

    - This data can then be assessed and used for [designing an object filter](#Building-an-Object-Filter) or [building a classifier](#Building-a-Classifier).



## Building an Object Filter


An object filter provides a simple mechanism for filtering objects based on on attribute.  The high-pass and low-pass values for a filter can be derived from the manual classification data derived from object assessment above:

* For example, once a sample of objects has been assessed, the attribute and values which separates FEATURE from NON-FEATURE objects can be used to build an object filter of objects.


The building of an object filter is shown in the figure below.


<p align="center">
  <img width="700" height="425" src="images/04_SM_Object_Manager/SM_OM_obj-filter-set-1400x850.jpg">
</p>


_The Object Filter is set on `VolVoxels` using a `Low Pass` of 50 voxels and a `High Pass` of 927 (the maximum object size in this dataset). 
 When the Object Filter is set, the View is automatically set to Filter View.  This colour codes all objects based on the Object Filter - RED for objects that do not pass the filter, and WHITE for objects that do pass the filter.  The View can be moved from Filter View to Manual View on the View Panel._


* A filter can be applied on top of a classifier by checking the `ON class.` checkbox.



## Building a Classifier


A more advanced method for filtering objects can be achieved using weka-based object classifiers.  The principles behind selecting and building a classifier are beyond the scope of this wiki page, but a great introduction to these concepts as well as an excellent guide to the Weka workbench can be found in the textbook [DATA MINING: Practical Machine Learning Tools and Techniques](https://www.cs.waikato.ac.nz/ml/weka/book.html).


Here an instructional overview of building and validating a KStar classifier will be given.  The classifier will be built using the attributes of size (`VolVoxels`) and `Sphericity` from object data, and based on their manual classification into FEATURE, NON-FEATURE and CONNECTED classes.



### Build a Classifier using Boosting


An effective strategy for quickly building an accurate classifier is to use [boosting](https://towardsdatascience.com/boosting-algorithms-explained-d38f56ef3f30).  This is where a classifier is refined through rounds of learning, with the first classifier built using data from a random selection of objects, and subsequent classifiers built using a selection of objects that the previous classifier is uncertain which class they belong.  In this way, difficult objects along the decision boundary of the previous classifier can be selectively extracted from the population of objects available, iteratively building a stronger classifier.


This mechanism is built into the Object Manager plugin, and is demonstrated below.



#### Random Object Classification to build First Classifier


First, a random selection of objects (typically 100 across all input images) are classified into FEATURE, NON-FEATURE and CONNECTED:


<p align="center">
  <img width="700" height="700" src="images/04_SM_Object_Manager/SM_OM_random-selection-crop-1400x1400.jpg">
</p>


_A random selection of objects is made - recommend to start with a selection of 100 objects.  Selecting the `Options` button under the `Object Selection` panel, 20 objects will be randomly selected, across 5 images (total image count is shown in the title bar of the window).  Objects are classified as demonstrated in the [Object Assessment](#Object-Assessment) section above._


This data is used to build an initial classifier in weka from the `OM_MetaData/ManualClassificationData.arff` file:


<p align="center">
  <img width="500" height="374" src="images/04_SM_Object_Manager/SM_OM_weka-import-arff-1000x748.jpg">
</p>


_Importing the data into weka. In the Weka Explorer, first import the arff dataset.  Open the arff via `Open file...` from the `_OM/OM_MetaData/ManualClassification.arff` file. This will show all the variables in the ARFF file, which can be reduced to build a more reliable classifier.  Here the `VolVoxels`, `Sphericity`, and `ManualClass` attributes are kept to build the classifier. The classifier is built in a 2D feature space (`VolVoxels` x `Sphericity`), with the `ManualClass` attribute indicating which class each data point belongs to: FEATURE, NON-FEATURE and CONNECTED._


<p align="center">
  <img width="500" height="373" src="images/04_SM_Object_Manager/SM_OM_weka-build-KStar-1000x745.jpg">
</p>


_Building the classifier. On the `Classify` tab, first select the classifier - here the KStar classifier is used (under `lazy/KStar`) is built using the default settings. The test is performed using the training set, which will not produce a robust test of the classifier. The classifier is trained and tested by pressing `Start`, and the classifier is saved to disk by right-clicking and selecting `Save Model`._


The KStar classifier forms a cloud map of certainty for any region in feature space belonging to each attribute from the class variable (here, `ManualClass`).  This can be visualised using Weka's BoundaryVisualiser:


<p align="center">
  <img width="500" height="566" src="images/04_SM_Object_Manager/SM_OM_weka-BoundaryVisualiser-1000x1131.jpg">
</p>


_Visualising the classifier boundary.  Here the KStar boundary is visualised in the BoundaryVisualiser tool in Weka.  KStar classifiers form clouds of probability for the different possible classes, enabling accurate classification in feature space._


Once a classifier has been built and saved to disk, it can be imported into the Object Manager plugin:


<p align="center">
  <img width="700" height="428" src="images/04_SM_Object_Manager/SM_OM_random-classifier-1400x855.jpg">
</p>


_Importing the classifier into Object Manager. Weka classifiers can be imported into the Object Manager plugin to visualise the classifier on the segmented objects. A classifier is imported under the `Import Object Classifier` panel in Object Manager - checking the `classifier` checkbox, and selecting the classifier file via the `Select` button. Here a classifier `KStar01.model` has been selected. The classifier is loaded and will colour code all segmented objects under the Classifier View: Feature - green, Non-Feature - red, Connected - blue._



#### Biased Object Classification to building more refined Classifiers


Further refined classifiers can be built using the previous classifier to help select ambiguously classified objects.  Biased selections of objects (still selecting ~100 across all input images) can be made using the previous classifier:


<p align="center">
  <img width="700" height="700" src="images/04_SM_Object_Manager/SM_OM_biased-selection-crop-1400x1400.jpg">
</p>


_A biased selection of objects is made - recommend to start with a selection of 100 objects.  Selecting the `Options` button under the `Object Selection` panel, 20 objects will be randomly selected, across 5 images (total image count is shown in the title bar of the window) this will be 100 total objects classified.  Objects are classified as demonstrated in the [Object Assessment](#Object-Assessment) section above._


This data is used to build a further classifier in weka from the `OM_MetaData/ManualClassificationData.arff`:


<p align="center">
  <img width="500" height="374" src="images/04_SM_Object_Manager/SM_OM_weka-import-arff-2-1000x748.jpg">
</p>


_Importing the data into weka. In the Weka Explorer, first import the arff dataset.  Open the arff via `Open file...` from the `_OM/OM_MetaData/ManualClassification.arff` file. This will show all the variables in the ARFF file, which can be reduced to build a more reliable classifier.  Here the `VolVoxels`, `Sphericity`, and `ManualClass` attributes are kept to build the classifier. The `ManualClass` must be kept as the nominal variable to classify objects into FEATURE, NON-FEATURE and CONNECTED classes._



<p align="center">
  <img width="500" height="377" src="images/04_SM_Object_Manager/SM_OM_weka-build-KStar-2-1000x753.jpg">
</p>


_Build the classifier. On the `Classify` tab, first select the classifier - here the KStar classifier is used (under `lazy/KStar`) is built using the default settings. The test is performed using the training set, which will not produce a robust test of the classifier. The classifier is trained and tested by pressing `Start`, and the classifier is saved to disk by right-clicking and selecting `Save Model`._




