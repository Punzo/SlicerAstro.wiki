This editor effect can create multiple segmentation (2D/3D contours) of the input volume. 


### Panels and their use
![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/ContourEffect.png)

<br>
<br>
The Contour Levels can be specified using the following format: 
<br>
<br>
'FISRT:LAST+SPACING' for linear spacing or 'FISRT:LAST*SPACING' for non linear spacing. 
<br>
<br>
The levels can also be specified as a list (e.g., 'VALUE1;VALUE2;VALUE3'). In the case of a list, it is possible also to specify for each contour
both the MIN and MAX intensity values of the level (e.g., 'CONTOUR1MIN,CONTOUR1MAX;CONTOUR2MIN,CONTOUR2MAX'). 
<br>
<br>
If the string is preceded by '3DDisplayThreshold', the levels are evaluated in units of the value of 3DDisplayThreshold of the dataset.                                          
<br>
<br>
If the Histogram is active in the plot view and a selection is made, by typing the string 'Histogram' will create a segmentation around the selection.
<br>
<br>
The contours in SlicerAstro are a full 3D segmentation. Therefore it can be computationally heavy to segment 
(marching cubes algorithm) and visualize around the noise range [-2, 2] RMS for large datacubes.
For the same reason contours bigger than 10^7 voxels will be displayed as binary label and not as a smoothed line. The settings can be changed (after creating the contours) in the segmentations module by choosing closed surface as representations in the 2DViews:
https://www.slicer.org/wiki/Documentation/Nightly/Modules/Segmentations
<br>
<br>
