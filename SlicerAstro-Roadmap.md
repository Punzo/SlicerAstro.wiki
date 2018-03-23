#### Objective: general description

* [x] 1) Proper visualization of astronomical data cubes: using data astronomical data formats, such as FITS, and astronomical world coordinates system (WCS);
* [x] 2) Quantification: visualization of the beam, interactive histograms, statistics linked with the 2d/3D views, masking volumes with segmentations, flux density profiles, moment maps and position-velocity diagrams;
* [x] 3) Enabling interactive smoothing in all three dimensions;
* [x] 4) Interactive HI data modeling coupled to visualization;
* [ ] 5) Skill to overlay observations at different wavelength and to plot catalogs info on data;
* [ ] 6) Interoperability with Topcat, and other virtual observatory (VO) tools and catalogs.
</div>

**SlicerAstro is a work in progress project. Below you can find a detailed list of the current status. Please, [report](https://github.com/Punzo/SlicerAstro/) any bug and error that you may encounter.**

#### Progress (1):

* [x] FITS reader and AstroVolume done;
* [x] WCS included in AstroVolume;
* [x] Added AstroLabelMapVolume (WCS compatible) for reading Masks;
* [x] Generalization of qSlicerUnits;
* [x] Slicer dataProbe module overridden with the AstroDataProbe one;
* [x] First design of the AstroVolume interface done;
* [x] Added WCS axis in the 2D views;
* [x] Customization of 2D and 3D Views;
* [x] Welcoming to SlicerAstro and AstroSampleData modules implemented;
* [x] Done!

#### Progress (2):

* [x] Beam information:
  * [x] visualization in 2D views (XY);
  * [x] report beam values for the gaussian filter in the smoothing module;
  * [x] recovery from HISTORY fits keywords;
* [x] Interactive Histogram;
* [x] easy creation of contours over 2D and 3D Views;
* [x] global flux density profiles;
* [x] moment maps;
* [x] statistics in a ROI/segmentation;
* [x] module for cropping/masking volumes with ROI/segmentations;
* [x] PVSlice orientation preset and 2D PV WCS axis;
* [x] linking PVSlices with projected rotation curves from models;
* [x] tool to interactively visualize a PVSlice (linear selection with two points);
* [x] tool to interactively create a PVDiagram (data saved in a fits file, multiple points, Slice from curvilinear selection).
* [x] Done!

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
* [ ] skill to load catalogs (e.g., HI sources info) and overlay markups fiducials over data (e.g., optical images).

#### Progress (6):
* [ ] implementing SAMP protocol in SlicerAstro;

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

* Datacubes with NAXIS>3 are not supported (in case of NAXIS=4 and NAXIS4=1 are converted to NAXIS=3).
* SlicerAstro is not aware of the CELLSCAL keyword.
* In Slicer, it is possible to overlay two datacubes in the 2D views, or a segmentation of a datacube over another datacube (both in 2D and 3D views). However, at the moment, SlicerAstro does not 
perform any regridding and/or reprojection operations. This means that, at the moment, the user should take care to load datacubes with same gridding and same WCS if she/he desires to overlay them. This issue will be addressed in the implementation of point (5).