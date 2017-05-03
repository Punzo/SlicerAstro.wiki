The SlicerAstro functionality is implemented as multiple plug-in modules, bundled as one downloadable extension as shown in figure:

![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/SlicerAstroDesign.PNG)

SlicerAstro development focuses on HI datasets. Therefore, we currently provide modules which are mainly aimed for the 
analysis of HI data-cubes: the [**AstroVolume**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module) component is the core module; [**AstroSmoothing**](https://github.com/Punzo/SlicerAstro/wiki/AstroSmoothing-Module) and [**AstroModeling**](https://github.com/Punzo/SlicerAstro/wiki/AstroModeling-Module) modules take care of specific operations (smoothing and modeling respectively), with their own interface widgets for user interaction.

However, SlicerAstro can potentially enhance also the inspection of other datasets such as mm/submm molecular line data and optical integral field spectroscopic data. For any idea and feedback, the user is welcome to share any idea and feedback in the [issue tracker](https://github.com/Punzo/SlicerAstro/issues).