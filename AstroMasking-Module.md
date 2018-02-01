Blank or Crop a datacube given either a segmentation or a region of interest.

### Panels and their use 
Two masking operations are available:
* **Blank**:
![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/AstroBlankingSegmentation1.png)
![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/AstroBlankingSegmentation2.png)
* **Crop**:
![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/AstroCroppingROI1.png)
![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/AstroCroppingROI2.png)

In the case of cropping with a segmentation, it will be performed a blanking with NaN outside the selection as well.