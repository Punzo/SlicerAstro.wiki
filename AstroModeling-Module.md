The **AstroModeling** module is a C++ SlicerAstro wrapping of [**<sup>3D</sup>BAROLO**](http://editeodoro.github.io/Bbarolo/), a 3D algorithm to derive rotation curves of galaxies, developed by [**Enrico di Teodoro**](https://github.com/editeodoro). In addition, SlicerAstro provides an easy and interactive interface for comparing the models with the data. 





It is also possible to edit the value of each parameter for each ring of the tilted-ring model for refining the analysis of the kinematics of the object under study. 

### Panels and their use
* Select the Inputs:
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/ModelingInput.png)
* Modify and visualize the model: 
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/ModelingOutput.png) 

    Illustration of the HI data, and the model fit by <sup>3D</sup>BAROLO, of NGC2403. The data have been 
    taken from the THINGS survey. 
    The galaxy is very well resolved. The top-left view is a 3D view of NGC2403. The white labels represent the 
    four cardinal directions (_N_, _S_, _E_, _W_). The yellow 
    segmentation (in the 3D view) represents the model that fits the regular disk. The model has been fit in 
    _automatic_ mode (i.e., no mask and no input parameters have been provided to <sup>3D</sup>BAROLO from the 
    graphical user interface). The green rendering of the data, from an intensity level of 3 times the 
    _rms_, clearly shows unsettled gas in the inner region. The top-right view has plotting capabilities and the 
    different parameters of the rings of the output model can be shown and edited. The bottom views are slices of the 
    data-cube: bottom-left, XY; bottom-middle, PV-Major; bottom-right, PV-Minor. The green and the blue segmentations (in 
    the 2D views) are contours of the data and model, respectively, at the _rms_ value chosen in the _Contour_ 
    level widget.
