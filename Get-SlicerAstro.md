## Quick and easy install from the SlicerAstro GitHub repository
SlicerAstro is an official 3DSlicer extension. SlicerAstro stable binaries are available at the following [link](https://github.com/Punzo/SlicerAstro/releases). This version of 3DSlicer is already customized including the installation of SlicerAstro. Please note that these binaries use an old version of 3DSlicer and Python (2.7). Newer versions of 3DSlicer use Python3 and provide many perfomances improvements. To use newer versions of 3DSlicer, please read the instructions in the next section. 

## Get SlicerAstro from the 3DSlicer website
For downloading the latest developments of 3DSlicer (**NOTE**: latest tested version is  from 23/01/2020) follow the instructions below (**NOTE**: In August 2018 financial support (ERC Grant Agreement nr. 291-531) for SlicerAstro development has ended. The software will be maintained at the Kapteyn Astronomical Institute of the University of Groningen, but further development is currently on hold. If you have any query, pull request and/or ideas you can still contact [us](https://github.com/Punzo/SlicerAstro/wiki#contacts) or submit a [ticket](https://github.com/Punzo/SlicerAstro/issues)):

1. Download [3DSlicer](http://download.slicer.org/).

1. Donwload SlicerAstro (available for Linux and Mac) using the [**3DSlicer extension manager tool**](http://wiki.slicer.org/slicerWiki/index.php/Documentation/Nightly/SlicerApplication/ExtensionsManager).
    * Open the extension manager tool:
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/ExtensionManager.png)
    * Find the SlicerAstro logo under category Astronomy:
    ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/ExtensionManager2.png)
    * Click **INSTALL**
    * If SlicerAstro is not showing up, it may be possible that the binaries are still not ready. The binaries are compiled every night/morning and their status can be checked at the following [link](http://slicer.cdash.org/index.php?project=SlicerPreview).
    * The MacOS libraries are based on Clang which does not offer OpenMP capabilities (i.e., OpenMP libraries are not available on a "clean" MacOS distribution) and from point of view of redistribution is not possible to ship software with OpenMP. Therefore, some modules such as the smoothing or the modeling may suffer a considerable loss in performance. If you desire OpenMP CPU acceleration, you may try to build 3DSlicer and SlicerAstro (instructions at the following [link](https://github.com/Punzo/SlicerAstro/wiki/Developer-Manual#build-3dslicer-and-slicerastro)) on your machine using a different compiler (llvm or gcc) respect to the one used to compile the current SlicerAstro binaries (Xcode 8, Clang 8.0.0) on the [Kitware factory machines](http://slicer.cdash.org/index.php?project=SlicerPreview). 

1. After the first installation, please configure the settings for the categories Volume Rendering and Modules using the following instructions (open the setting interface by pressing ctrl+2 / Command ⌘ 2):
    * Volume Rendering: 
        * Choose VTK GPU Ray Casting;
        
        * Set the default quality, interactive speed and surface smoothing settings according to your GPU specs (e.g., NVIDIA GeForce GTX970: quality to maximum, speed to 8 fps, surface smoothing on);

        * Set the amount of your DRAM (e.g., NVIDIA GeForce GTX970: 4 GB). The GPU memory is usually reported in the system info. For linux, launch one of these commands in the terminal: ```nvidia-smi``` (only NVIDIA gpu) or ```glxinfo | grep "Total available memory"```. For MacOS, navigate to **System Information** window from **About This Mac**.
     
        * Setting the volume rendering settings is **necessary**.

    * Modules: 
        * Toggle _Skip loading of any_ for the _command-line plugins_ :
        ![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/wiki9.png)

        * Restart;
 
        * Remove all the remaining medical modules by untoggling all the modules which are not included in the 
          following list: **Annotations, Astro Masking, Astro Modeling, Astro MomentMaps, Astro PVDiagram, 
          Astro PVSlice, Astro Profiles, Astro Sample Data, Astro Smoothing, Astro Volume, Cameras, Colors, 
          Data, DataProbe, DataStore, DoubleArrays, Markups, Models, Plots, Reformat, Scene Views, 
          Screen Capture, Segment Editor, Segmentations, SlicerAstro Data Probe, Subject Hierarchy, Tables, 
          Terminologies, Transforms, Units, View Controllers, Volume Rendering, Volumes, 
          Welcome to SlicerAstro**.
        * Set the default startup module: [**AstroVolume**](https://github.com/Punzo/SlicerAstro/wiki/AstroVolume-Module);
        * Set as favourite modules the **Astro** modules;
        * Restart;
        * Changing the module settings is not necessary, but strongly advised; settings are stored in a local 
file and remain active after subsequent installations. Therefore, you have to do this only once.

1. First-time users are advised to visit the module **Welcome to SlicerAstro** and the online [User Manual](https://github.com/Punzo/SlicerAstro/wiki/The-SlicerAstro-User-Manual).

1. To install additional Python packages visit [Python interactor](https://github.com/Punzo/SlicerAstro/wiki/Python-interactor).