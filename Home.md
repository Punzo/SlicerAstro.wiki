
***
# Welcome to the SlicerAstro wiki!

***

## Intro: SlicerAstro, an Astronomy (HI) extension for 3-D Slicer

Upcoming HI (neutral Hydrogen) surveys will deliver large datasets, and automated processing using the full 3-D information (two positional dimensions and one spectral dimension) to find and characterize HI objects is imperative. In this context, visualization is an essential tool for enabling qualitative and quantitative human control on an automated source finding and analysis pipeline. Visual Analytics, the combination of automated data processing and human reasoning, creativity and intuition, supported by interactive visualization, enables flexible and fast interaction with the 3-D data, helping the astronomer to deal with the analysis of complex sources. 3-D visualization, coupled to modeling, provides additional capabilities helping the discovery and analysis of subtle structures in the 3-D domain.

Check also:  https://www.slicer.org/slicerWiki/index.php/Documentation/Nightly/Extensions/SlicerAstro

<h3> Objective: general description</h3>
* [x] 1) proper visualization of astronomical data cubes: using data astronomical data formats, such as FITS, and astronomical world coordinates system (WCS);
* [ ] 2) Quantification: generation of Histogram, flux density profiles, moment maps and position-velocity diagrams, statistics linked with the 3-D view;
* [x] 3) enabling interactive smoothing in all three dimensions;
* [ ] 4) interactive HI data modeling coupled to visualization;
* [ ] 5) introduction of the SAMP protocol to enable interoperability with Topcat, and other VO tools and catalogs.
</div>

<h3> Progress (1):  </h3>
* [x] FITS reader and AstroVolume done;
* [x] WCS included in AstroVolume;
* [x] Added AstroLabelMapVolume (WCS compatible);
* [x] Generalization of qSlicerUnits;
* [x] Slicer dataProbe moduile overrided with AstroDataProbe one;
* [x] First desing of the AstroVolume interface done;
* [x] Added WCS axis in the 2-D views;
* [x] Customization of 2-D and 3-D Views;
* [x] Welcoming to SlicerAstro and AstroSampleData modules implemented;
* [x] Done!
</div>

<h3> Progress (2):  </h3>
* [ ] Histogram;
* [ ] flux density profiles;
* [ ] moment maps;
* [ ] position-velocity diagrams;
* [ ] statistics;
</div>

<h3> Progress (3):  </h3>
* [x] module created;
* [x] interface designed;
* [x] Logic methods implemented on CPU (OpenMP);
* [x] Logic methods implemented on GPU (OpenGL);
* [x] Done!
</div>

<h3> Progress (4):  </h3>
* [ ] implementing CloudLasso (3-D Lasso) effect in the segmentation editor;
* [ ] enabling AstroWCSDisplay for SegmentationNodes (AstroSegmentationNode);
* [ ] adding tilted-ring model routines (3DBarolo, Tirific);
* [ ] visualziation: use segmentation for models, implement 3-D Views link;
</div>

<h3> Progress (5):  </h3>
* [ ] implementing SAMP protocol in SlicerAstro;
</div>

<h3> General NOTE  </h3>
* at the moment datacubes NAXIS>3 not supported (NAXIS=4 and NAXIS4=1 -> NAXIS=3).
* In Slicer is possible to overley two datacube in the 2-D Views. However, at the moment, SlicerAstro does not perform any regridding and/or reprojection operations. This means that, at the moment, the user should take care to load datacubes with same gridding and and same WCS if she/he desires to overlay them on the 2-D Views.
* at the moment the SlicerAstro is not aware of the CELLSCAL keyword.
* 3-DSlicer, at the moment, uses Qt4.8.5. For example, using last versions of Ubuntu, it may happen to spot odd behaviour for the popup menus. This will be solved by the upgrade of 3-DSlicer to Qt5 (see https://www.slicer.org/slicerWiki/index.php/Documentation/Labs/Qt5).

## Get SlicerAstro

SlicerAstro is an official 3-DSlicer extension. Please, download 3-DSlicer:
</div>
http://download.slicer.org/
</div>

donwload SlicerAstro using the 3-DSlicer extension manager tool (available for Linux and MAC):
http://wiki.slicer.org/slicerWiki/index.php/Documentation/Nightly/SlicerApplication/ExtensionsManager

**At the moment, SlicerAstro is not available in the ExtesionManager (01/June/2016). Please recheck in few weeks using the last version of the nightly build of 3-DSlicer.**

After the installation, please configure the settings with the following instruction (to open the setting interface, you may press ctrl+2):
* Volume Rendering: setup if the default rendering pipeline runs on CPU or GPU.
* Modules: A) toggle command-line plugins under the line Skip loading of any
           B) Remove all the remaining medical modules by untoggling all the modules which are not included in 
              the following list: Annotations, AstroDataProbe, AstroDataSample, AstroVolume, Cameras, Charting, 
              Colors, Compare Volumes, Data, DataProbe, DataStore, DoubleArrays, Event Broker, Markups,  
              Reformat, Scene Views, Smooth Volume, Subject Hierarchy, Tables, Transforms, Volume Rendering, 
              Volumes, Welcome to Slicer, Welcome to SlicerAstro.
* Set the default startup module: Welcome to SlicerAstro.

This procedure will be soon implemented as an automatic routine during the instalaltion (see http://na-mic.org/Mantis/view.php?id=2920#c13958);

For general information about 3-DSlicer and tutorials we refer to 
* http://www.slicer.org/ 
* http://slicer.org/slicerWiki/index.php/Main_Page
* http://slicer.org/slicerWiki/index.php/Documentation/Nightly/Training

## The interface
For information about the GUI and the navigation, we refer to the Slicer documentation:
* http://slicer.org/slicerWiki/index.php/Documentation/Nightly/SlicerApplication/MainApplicationGUI
* http://www.na-mic.org/Wiki/images/7/71/3DDataLoadingandVisualization_SoniaPujol_slicer4.4.pdf
* and Welcome module (see the picture below) 

Markups and crosshair are also very useful tools. Please, check the following links: 
* http://www.slicer.org/slicerWiki/index.php/Documentation/Nightly/SlicerApplication/MouseandKeyboardShortcuts
* http://www.slicer.org/slicerWiki/index.php/Documentation/Nightly/Modules/Markups

![Welcome module](https://github.com/Punzo/SlicerAstroWikiImages/blob/master/wiki1.png)



## The SlicerAstro's Modules 
Check https://www.slicer.org/slicerWiki/index.php/Documentation/Nightly/Extensions/SlicerAstro

## Python interactor

It is a very useful util to access run-time the Slicer classes (e.g. the data of the fits file are stored in the AstroVolume class). Python script can also be runned typing on termianl Slicer --python ...

See:
* https://www.slicer.org/slicerWiki/index.php/Documentation/Nightly/Developers/Python_scripting
* http://www.slicer.org/slicerWiki/images/d/d7/Slicer4_ProgrammingTutorial_SPujol-SPieper_slicer4.4.pdf

![](https://github.com/Punzo/SlicerAstroWikiImages/blob/master/wiki7.png)