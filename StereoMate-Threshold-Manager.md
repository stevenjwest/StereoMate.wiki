The StereoMate Threshold Manager plugin provides an interface for users to **define an image segmentation pipeline** on input confocal image stacks.  The segmentation pipeline is used to define which voxels constitute the objects of interest in the confocal image stacks.  

It is vital this segmentation pipeline accurately segments objects of interest. Therefore once one or more segmentation pipelines have been established in this plugin, the accuracy of these segmentation pipelines are checked across a series of objects in the StereoMate Object Manager plugin.

The validated segmentation pipeline is finally used by the StereoMate Analyser plugin to extract objects for stereological filtering.


### Setup:

Setup of the Threshold Manager plugin requires the selection of input data, plus the desired bit depth at which the data will be presented.  

The StereoMate Threshold Manager plugin is activated in FIJI/ImageJ through the menu:

`Plugins > StereoMate > Threshold Manager`

This presents the initial dialog:

[[images/03_SM_Threshold_Manager/SM_Threshold_Manager_dialog_714x466.gif]]


* First select the input directory with the [File Selector](https://github.com/stevenjwest/StereoMate/wiki/StereoMate-File-System-Structure-and-Data-Input) - here `00_DATA/` directory is selected.  

    + OPTIONALLY constrain the input to a sub-directory - here to `C_x63_NYQ/` 

    + NOTE: The output directory name is set based on the input directory name - `03_C_x63_NYQ_TM/`


* Next select the `Bit Depth:`

    + This allows the input image bit depth to be adjusted in preparation for image segmentation:
    
        - Although it is good to acquire images at 16 bit or higher during acquisition to ensure a sufficient dynamic range in the data, to develop good segmentation pipelines it is often more effective to work with a lower bit depth of 8 bit:
        
            - Image segmentation algorithms generally perform better when the image histogram is well filled, with each bin containing values.
            
            - When using 16 bit or higher, although the dynamic range is higher, often the histogram is sparsely filled within the range it covers, with many blank bins containing 0 pixels: This can confuse image segmentation algorithms, that often use the shape of the histogram derived from its bins to compute a threshold value.
            
            - Therefore, the recommended workflow is to acquire data at 16 bit, and to then adjust the image to 8 bit prior to the application of the segmentation pipeline.
            
            - This has the added bonus of ensuring the image data is perfectly sampled at 8 bit, using all the available dynamic range - which otherwise is essentially impossible to achieve if acquiring at 8 bit (if approaching the detector exposure limits during acquisition, typically some pixels will be over-exposed).
            
        + RECOMMEND selecting `8 bit`.


* Press `PROCESS` to begin the Threshold Manager plugin.

    + Once valid values are set to the File Selector(s), the `PROCESS` button becomes active.
    
    + This will open an Image Window with Panel for establishing an image segmentation pipeline.



### Establishing Image Segmentation Pipeline:



[[images/03_SM_Threshold_Manager/SM_Threshold_Manager_segmentation_700x395.gif]]

Segmentation Stack




### Image Segmentation Tips:


Optimal image segmentation is dependent on the input image, yet some common principles can be applied for consistently good segmentation:


* First, it is important to understand that an image is a composite of several SIGNALS which possess different PROPERTIES:

    + Signals include: 
    
    + Properties include: intensity and frequency.
    
    + It is possible to SELECTIVELY FILTER images to 

* Optimal segmentation depends on the types of signals that exist in the input image:  the object signals are often obscured by noise, including detector noise and background signal.


* Fluorescent image stacks are ameniable to segmentation as these greyscale images represent pure fluroescent signal against a dark or no-signal background.  Therefore fluorescent images provide the clearest signals for image segmentation.


* Confocal fluorescent image stacks are further adapted to segmenting 3D objects, as out of focus light is rejected, removing a significant proportion of erroneous signal at a given focal plane.


* Prior to applying image segmentation algorithms, the best results are often achieved with the application of appropriate image filters:

    + Image filters allow the filtering of specific frequency bands within the image.
    
    + Good results are often achieved by filtering frequencies above and below those that represent the objects of interest:
    
        - High frequency noise is often present in the image due to detector noise: this represents pixel-to-pixel variance in the data.  This is effectively removed with a small radius (high frequency) median filter (typically 3x3x3 box filter works well for isotropic data).
        
        - Low frequency noise is often present as a low level of tissue fluorescence in confocal image stacks: this represents a pervasive and low level "hum" of signal throughout the image.  This is effectively removed by subtracting a large radius (low frequency) gaussian filtered image from the original image (therefore acting as a "high-pass gaussian" filter):
        
            - The selected radius depends on the relative size of objects of interest in the image: A gaussian filter will remove all details below the square root of its radius (for an introduction, see [Gaussian Filter](https://en.wikipedia.org/wiki/Gaussian_filter) and [Scale Space](https://en.wikipedia.org/wiki/Scale_space)).
            
            - Therefore, a radius should be chosen that sufficiently blurs and removes the objects of interest, to leave only the low frequency background fluroescence data - which is then subtracted from the original image.
            
    + Applying these two filters prior to segmentation consistently results in superior segmentations than approaches which do not remove image noise:
    
        - This is even evident in confocal image stacks which appear to have little or no noise!
        

* Optimal image segmentation requires EVEN ILLUMINATION:

    + For high quality segmentation throughout the image stack, the signals should be **consistent in all dimensions**.
    
    + Causes of uneven signals include gradients in labelling intensity (principally a problem with the histological labelling strategy), and problems in image acquisition that cause signal loss (the most common problem is signal loss due to spherical aberration as images are acquired deeper into the tissue).
    
    + Following the tissue clearing and imaging protocols outlined in the StereoMate paper should produce data relatively free of gradients.


* Optimal image segmentation should take into account MULTIPLE LEVELS of Object Signal:

    + 
