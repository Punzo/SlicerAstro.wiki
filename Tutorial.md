1. Downaload **SlicerAstro** following the [instructions](https://github.com/Punzo/SlicerAstro/wiki/Get-SlicerAstro)

1. Download **WEIN069** datacube from the **Astro Sample Data** module:
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/AstroDataSampleMenu.png) 

1. Navigate the ![interface](https://www.slicer.org/wiki/Documentation/Nightly/SlicerApplication/MainApplicationGUI) and the [**AstroVolume**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module) module (this controls the color functions and the displays).

1. Download **WEIN069 mask** from the **Astro Sample Data** module and convert it to a segmentations object in the [**AstroVolume**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module) module.

1. Navigate to the [**AstroSmoothing**](https://github.com/Punzo/SlicerAstro/wiki/AstroSmoothing-Module) Module and smooth the **WEIN069** volume.

1. Navigate the **Segmentation Editor** Module and modify the segmentation done by the smoothing module.

1. Download **NGC2403** data-cube from the **Astro Sample Data** module.

1. Navigate to the [**AstroModeling**](https://github.com/Punzo/SlicerAstro/wiki/AstroModeling-Module) Module and create a model with **<sup>3D</sup>BAROLO**.