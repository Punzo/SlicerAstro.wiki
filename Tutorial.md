1. Downaload **SlicerAstro** following the [instructions](https://github.com/Punzo/SlicerAstro/wiki/Get-SlicerAstro).

1. Download **WEIN069** datacube from the **Astro Sample Data** module:
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/AstroDataSampleMenu.png) 

1. Navigate to the **Data** module to [**inspect**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module#mrml-nodes-that-store-the-data-cube-and-the-fits-keywords-in-the-3dslicer-object-tree-data-module) the 3DSlicer data structure and the **WEIN069** keywords. 
(https://www.slicer.org/wiki/Documentation/Nightly/Modules/Data))
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Data.png)


1. Information regarding the navigation and the [GUI](https://www.slicer.org/wiki/Documentation/Nightly/SlicerApplication/MainApplicationGUI)
are given in the **Welcome to Slicer** module (e.g., zomming, rotate 3D View, etc...):
    ![](https://github.com/Punzo/SlicerAstroWikiImages/blob/master/wiki1.png)

1. [Enable](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module#the-display-of-the-astronomical-world-coordinate-wcs-and-data-probing-for-2d-views) Astronomical World Coordinates display in the 2D Views.  
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/wiki3.png)

1. Navigate to the [**AstroVolume**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module) module. 

1. [**Change**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module#the-control-of-the-display-coordinates) the display coordinates from the widgets.
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/wiki4.png)

1. [**Change**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module#the-control-of-the-2d-color-transfer-function) the 2D color transfer function from the widgets and directly from the 2D Views. Navigate also through the 2D Views (info on shortcuts are available in the **Welcome** module and [here](https://www.slicer.org/wiki/Documentation/Nightly/Modules/Welcome)).
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/wiki5.png)

1. [**Change**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module#the-control-of-the-3d-color-transfer-function) the 3D color transfer function and navigate the 3D View.
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/wiki6.png)

1. Download **WEIN069 mask** from the **Astro Sample Data** module and [**convert**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module#tools-to-convert-mask-from-fits-files-eg-generated-by-sofia-into-segmentations-objects-and-viceversa) it to a segmentations object in the **AstroVolume** module.
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/SlicerAstroWiki10.png)

1. Navigate to the [**AstroSmoothing**](https://github.com/Punzo/SlicerAstro/wiki/AstroSmoothing-Module) Module and smooth the **WEIN069** volume with the Intensity-Driven Gradient and default parameters.
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Smoothing.png)

1. Click on the eye to visualize the automated generated, 3 _rms_, selections provided by the smoothing algorithm:
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/MaskFromFilter.png)

1. Run the Gaussian filter with different parameters and check the differences with the Gradient filter (e.g., overlaying the segmentations on the rendering of the filtered data-cube).

1. Navigate the **Segmentation Editor** Module and [**modify**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module#cloudlasso-tool-to-operate-3d-selections-segmentations-objects) the segmentation provided by the smoothing module.
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/SlicerAstroWiki11.png)

1. Download **NGC2403** data-cube from the **Astro Sample Data** module.

1. Navigate to the [**AstroModeling**](https://github.com/Punzo/SlicerAstro/wiki/AstroModeling-Module) Module and create a model with **<sup>3D</sup>BAROLO**. 
    ![](https://www.slicer.org/w/images/0/08/SlicerAstroWiki12.png)

1. [Modify and visualize](https://github.com/Punzo/SlicerAstro/wiki/AstroModeling-Module#panels-and-their-use) the model.
    ![](https://www.slicer.org/w/images/6/62/SlicerAstroWiki13.png) 

1. Save the scene:
    ![](https://www.slicer.org/w/images/d/d9/MRB-dialog-option-Screen_Shot_2013-11-19_at_11.27.31_AM.png)

1. Reload the scene. The full session (data, widgets, etc...) will be automatically restored as left. 