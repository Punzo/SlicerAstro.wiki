1. Downaload **SlicerAstro** following the [**instructions**](https://github.com/Punzo/SlicerAstro/wiki/Get-SlicerAstro).

1. Download **WEIN069** datacube from the **Astro Sample Data** module:
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/AstroDataSampleMenu.png) 

1. Navigate to the [**Data**](https://www.slicer.org/wiki/Documentation/Nightly/Modules/Data) module to inspect the 3DSlicer data structure and the **WEIN069** FITS keywords. 
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Data.png)

1. Information regarding the navigation and the [**GUI**](https://www.slicer.org/wiki/Documentation/Nightly/SlicerApplication/MainApplicationGUI)
are given in the **Welcome to Slicer** module (e.g., zomming, rotate 3D View, etc...):
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Welcome.png)

1. Navigate to the [**AstroVolume**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module) module. 

1. Change the display coordinates from the widget **Volume Information**.
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/VolumeInformation.png)

1. Change the 2D color transfer function from the widget **Display** . Navigate also through the 2D Views (info on shortcuts are available in the **Welcome** module and [**here**](https://www.slicer.org/wiki/Documentation/Nightly/Modules/Welcome)).
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Display.png)

1. Enable Astronomical World Coordinates display in the 2D Views.  
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/2Daxes.png)

1. Change the 3D color transfer function from the widget **Rendering** and navigate the 3D View.
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Rendering.png)

1. Download **WEIN069 mask** from the **Astro Sample Data** module.
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Mask.png)

1. Convert **WEIN069 mask** to a segmentations object in the **AstroVolume** module.
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Mask2.png)

1. Navigate to the **Segmentation Editor** Module and modify the segmentations.
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Mask3.png)
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Mask4.png)

1. Navigate back to the **AstroVolume** and convert the modified Segmentation back to a labelMap Volume. Finally, save it as a FITS file (ctrl+S; ⌘ S).
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Mask6.png)

1. Navigate to the [**AstroSmoothing**](https://github.com/Punzo/SlicerAstro/wiki/AstroSmoothing-Module) Module 
   and smooth the **WEIN069** volume with the Intensity-Driven Gradient and default parameters.
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/Smoothing.png)

1. Click on the eye to visualize the automated generated, 3 _rms_, selections provided by the smoothing 
   algorithm:
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/MaskFromFilter.png)

1. Navigate to the **AstroMomentMaps** Module and generate the 0th, 1st and 2nd Moment Maps providing as input 
   the segmentation provided by the smoothing module (in this tutorial, the segmentation WEIN069_Filtered_Gradient_1_3RMS has been refined by using the AstroCloudLasso selection tool in erase mode). 
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/MomentMaps.png)

1. Save the scene:
    ![](https://www.slicer.org/w/images/d/d9/MRB-dialog-option-Screen_Shot_2013-11-19_at_11.27.31_AM.png)

1. Reload the scene. The full session (data, widgets, etc...) will be automatically restored as left. 