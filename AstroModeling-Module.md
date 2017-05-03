The **AstroModeling** module is a C++ SlicerAstro wrapping of [**<sup>3D</sup>BAROLO**](http://editeodoro.github.io/Bbarolo/), a 3D algorithm to derive rotation curves of galaxies, developed by **Enrico di Teodoro** (Australian National University). In addition, SlicerAstro provides an easy and interactive interface for comparing the automated-generated models with the data. 





It is also possible to edit the value of each parameter for each ring of the tilted-ring model for refining the analysis of the kinematics of the galaxy in study. 

### Panels and their use
* Select the Inputs:
    ![](https://www.slicer.org/w/images/0/08/SlicerAstroWiki12.png)
* Modify and Visualize the model: 
    ![](https://www.slicer.org/w/images/6/62/SlicerAstroWiki13.png) 
    Illustration of the  HI data and model, fitted by <sup>3D</sup>BAROLO, of NGC2403 from the THINGS survey. 
    The galaxy is very well resolved. The top-left view is a 3-D view of NGC2403. The white labels represent the 
    four cardinal directions (_N_, _S_, _E_, _W_). The green arrow points along the line of sight. The white 
    segmentation (in the 3-D view) represents the model that fits the regular disk. The model has been fitted in 
    _automatic_ mode (i.e., no mask and no input parameters have been provided to <sup>3D</sup>BAROLO from the 
    graphical user interface. The dark green rendering of the data, from an intensity level of 3 times the 
    _rms_, clearly shows unsettled gas in the inner region. The top-right view has plotting capabilities and the 
    different parameters of the rings of the output model can be shown. The bottom views are slices of the data-
    cube: bottom-left, XY; bottom-middle, XZ; bottom-right, ZY. The blue and the pink segmentations (in the 2-D 
    views) are contours of the data and model, respectively, at the $rms$ value chosen 
    in the _Contour_ level widget.
