#### Objective: general description

* [x] Proper visualization of astronomical data cubes: using data astronomical data formats, such as FITS, and astronomical world coordinates system (WCS);
* [ ] Quantification: visualization of the beam, generation of Histogram, flux density profiles, moment maps and position-velocity diagrams, statistics linked with the 3D view, masking volumes with segmentations;
* [x] Enabling interactive smoothing in all three dimensions;
* [x] Interactive HI data modeling coupled to visualization;
* [ ] Introduction of the SAMP protocol to enable interoperability with Topcat, and other VO tools and catalogs.
</div>

**SlicerAstro is a work in progress project. Below you can find a detailed list of the current status. Please, [report](https://github.com/Punzo/SlicerAstro/) any bug and error that you may encounter.**

#### Progress (1):

* [x] FITS reader and AstroVolume done;
* [x] WCS included in AstroVolume;
* [x] Added AstroLabelMapVolume (WCS compatible);
* [x] Generalization of qSlicerUnits;
* [x] Slicer dataProbe moduile overrided with AstroDataProbe one;
* [x] First desing of the AstroVolume interface done;
* [x] Added WCS axis in the 2D views;
* [x] Customization of 2D and 3D Views;
* [x] Welcoming to SlicerAstro and AstroSampleData modules implemented;
* [x] Done!

#### Progress (2):

* [x] Beam information:
  * [x] in 2D views;
  * [x] report beam values for the gaussian filter in the smoothing module;
  * [x] recovery from HISTORY fits keywords;
* [x] Histogram;
* [x] easy creation of contour plots;
* [x] global flux density profiles;
* [x] moment maps;
* [x] statistics in a ROI/segmentation;
* [x] module for cropping/masking volumes with ROI/segmentations;
* [x] PVSlice orientation preset and 2D PV WCS axis;
* [x] linking PVSlices with projected rotation curves from models;
* [x] tool to interactively visualize a PVSlice (linear selection with two points);
* [ ] tool to interactively create a PVDiagram (data saved in a fits file, multiple points, Slice from curvilinear selection).


#### Progress (3):

* [x] module created;
* [x] interface designed;
* [x] Logic methods implemented on CPU (OpenMP);
* [x] Logic methods implemented on GPU (OpenGL);
* [x] Done!

##### Progress (4):

* [x] implementing CloudLasso (3D Lasso) effect in the segmentation editor;
* [x] implementing interface for easy conversion of AstroLabelMapVolume to/from SegmentationNode;
* [x] adding tilted-ring model routine [(**<sup>3D</sup>Barolo**)](http://editeodoro.github.io/Bbarolo);
* [x] Done!

#### Progress (5):
* [ ] skill to overlay observations at different wavelength (i.e. different WCS and gridding);
* [ ] skill to load HI catalogs and overlay fiducials over optical images;
* [ ] implementing SAMP protocol in SlicerAstro;
* [ ] skill to add datacubes (e.g., add a galaxy from a simulation datacube over a noise datacube).

### Additional TO DO:
* [ ] Add Developer documentation;
* [ ] Improve SlicerAstro modules automated tests;
* [ ] Add 3D View linking (similar to the 2D) in the Slicer infrastructure;

### Additional TO DO from feedback SlicerAstro kapteyn tutorial (08/12/2017)
* [x] Add yt-3d color function preset;
* [x] Simple interface for contouring in AstroVolume widget.
* [x] Add Ronekers, Heat, Velocity field 2D color functions;
* [x] Add custom non-linear (log), inverted and reverse 2D color functions.

### General NOTE

* At the moment datacubes with NAXIS>3 are not supported (in case of NAXIS=4 and NAXIS4=1 are converted to NAXIS=3).
* In Slicer is possible to overley two datacube in the 2D Views or segmentation of a datacube over another one. However, at the moment, SlicerAstro does not 
perform any regridding and/or reprojection operations. This means that, at the moment, the user should take care to load datacubes with same gridding and same WCS if she/he desires to overlay them.
* At the moment the SlicerAstro is not aware of the CELLSCAL keyword.
* 3DSlicer, at the moment, uses Qt4.8.7. For example, using last versions of Ubuntu, it may happen to spot odd behaviour for the popup menus. This will be solved by the upgrade of [3DSlicer to Qt5](https://www.slicer.org/slicerWiki/index.php/Documentation/Labs/Qt5).
* OpenGL filters in the current binaries are disabled. They require Slicer_VTK_RENDERING_BACKEND set to OpenGL2 [(current 3DSlicer binaries use OpenGL)](https://www.slicer.org/wiki/Documentation/Labs/VTK7). If such features is required the user may try to [compile](https://www.slicer.org/wiki/Documentation/Nightly/Developers/Build_Instructions) 3DSlicer and setting in cmake Slicer_VTK_RENDERING_BACKEND=OpenGL2.