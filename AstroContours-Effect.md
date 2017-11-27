This editor effect can create multiple segmentation (full 3D contours) of the input volume. 


### Panels and their use
![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/ContourEffect.png)

**Contour Levels info**: 

The Levels can be specified as a list (e.g., 'VALUE1;VALUE2;VALUE3')
or in the following format 'FISRT:LAST:SPACING'. 
In the case of a list, it is possible also to specify for each Contour both the MIN and MAX intensity values of the level (e.g., 'CONTOUR1MIN,CONTOUR1MAX;CONTOUR2MIN,CONTOUR2MAX').                                           
If the string is preceded by 'RMS', the levels are evaluated in units of RMS of the datacube. 

The contours in SlicerAstro are a full 3D segmentation. Therefore it can be computationally heavy
to segment (marching cubes algorithm) and visualize around the noise range [-2, 2] RMS for large datacubes.