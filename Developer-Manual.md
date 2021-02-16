The SlicerAstro functionality is implemented as multiple plug-in modules, bundled as one downloadable extension as shown in the figure below:

![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/SlicerAstroDesign.PNG)

## SlicerAstro [Doxygen](https://codedocs.xyz/Punzo/SlicerAstro/index.html)
SlicerAstro Doxygen documentation.

## 3DSlicer [Doxygen](http://apidocs.slicer.org/master/index.html)
3DSlicer Doxygen documentation.

## 3DSlicer [Developer manual](https://www.slicer.org/wiki/Documentation/Nightly/Developers) 
Before starting developing software for SlicerAstro and 3DSlicer, it is advisable to consult the developer manual. This provides many resources such as tutorials and instructions (e.g., how's to use QtCreator and QtDesigner with 3DSlicer).

## 3DSlicer [Developer meetings](https://www.slicer.org/wiki/Documentation/Nightly/Developers/Meetings)
Slicer developer meetings are open to everyone, feel free to join.

## 3DSlicer [Discussion forum](https://discourse.slicer.org)
The most effective way to get help from the community.

## 3DSlicer [FAQ](https://www.slicer.org/wiki/Documentation/Nightly/Developers/FAQ)
Set of common development questions/answers.


## Build 3DSlicer and SlicerAstro
3DSlicer and SlicerAstro are built every day by Kitware on their factory machines (see [CDash](http://slicer.cdash.org/index.php?project=SlicerPreview)). Here we provide a guide (updated up to July 2018) how to compile 3DSlicer and SlicerAstro for people interested in developing SlicerAstro. However we advice people only interested in using SlicerAstro to not go through the effort to compile Slicer but instead use the binary [distribution](https://github.com/Punzo/SlicerAstro/releases/tag/v1.0.0).  

### Common Prerequisites
#### Ubuntu (tested on Ubuntu 20.04, gcc 9.3.0):
1. ```sudo apt install chrpath git-core make gcc g++ libxt-dev libgl1-mesa-dev libglu1-mesa-dev libfontconfig-dev libxrender-dev libncurses5-dev libosmesa6-dev bison build-essential gperf libasound2-dev libatkmm-1.6-dev libbz2-dev libcap-dev libcups2-dev libdrm-dev libegl1-mesa-dev libfontconfig1-dev libfreetype6-dev libgcrypt20-dev libglib2.0-0 libglib2.0-dev libglu1-mesa-dev libgstreamer1.0-dev libice6 libicu-dev libnss3-dev libpci-dev libpulse-dev libsm6 libxcb-sync0-dev libssl-dev libudev-dev libx11-dev libx11-xcb-dev libxcb-composite0 libxcb-composite0-dev libxcb-cursor-dev libxcb-cursor0 libxcb-damage0 libxcb-damage0-dev libxcb-dpms0 libxcb-dpms0-dev libxcb-dri2-0 libxcb-dri2-0-dev libxcb-dri3-0 libxcb-dri3-dev libxcb-ewmh-dev libxcb-ewmh2 libxcb-glx0 libxcb-glx0-dev libxcb-icccm4 libxcb-icccm4-dev libxcb-image0 libxcb-image0-dev libxcb-keysyms1 libxcb-keysyms1-dev libxcb-present-dev libxcb-present0 libxcb-randr0 libxcb-randr0-dev libxcb-record0 libxcb-record0-dev libxcb-render-util0 libxcb-render-util0-dev libxcb-render0 libxcb-render0-dev libxcb-res0 libxcb-res0-dev libxcb-screensaver0 libxcb-screensaver0-dev libxcb-shape0 libxcb-shape0-dev libxcb-shm0 libxcb-shm0-dev libxcb-sync-dev libxcb-sync-dev libxcb-sync1 libxcb-util-dev libxcb-util0-dev libxcb-util1 libxcb-xf86dri0 libxcb-xf86dri0-dev libxcb-xfixes0 libxcb-xfixes0-dev libxcb-xinerama0 libxcb-xinerama0-dev libxcb-xkb-dev libxcb-xkb1 libxcb-xtest0 libxcb-xtest0-dev libxcb-xv0 libxcb-xv0-dev libxcb-xvmc0 libxcb-xvmc0-dev libxcb1 libxcb1-dev libxcomposite-dev libxcursor-dev libxdamage-dev libxext-dev libxfixes-dev libxi-dev libxrandr-dev libxslt1-dev libxss-dev libxtst-dev libpthread-stubs0-dev libpthread-workqueue0 libpthread-workqueue-dev perl python ruby gyp ninja-build libwebp-dev libjsoncpp-dev libopus-dev libminizip-dev libavutil-dev libavformat-dev libavcodec-dev libevent-dev libwayland-dev libwayland-egl1-mesa libwayland-server0 libgles2-mesa-dev libxkbcommon-dev libsrtp2-dev``` NOTE: the majority of these prerequisities were needed to compile Qt from source, however now we can download it with the online installer. Anyway installing them, would not bring any issue.  
1. cmake minimum version has to be 3.17.3. If your system one is older, please download it from https://cmake.org/download/ and check [update-cmake](https://github.com/plampite/ibpark/blob/master/DeveloperGuide.md#update-cmake).
1. download the qt (version 5.15.1) online [installer](https://download.qt.io/official_releases/online_installers/qt-unified-linux-x64-online.run) and install the following: Desktop gcc 64-bit, Sources, Qt WebEngine, Qt Script, Qt Debug Information Files and Qt Creator (this last it is installed in default).

#### MacOS (tested on MacOS 10.13)
1. cmake minimum version has to be 3.17.3. If your system one is older, please download it from https://cmake.org/download/ and check [update-cmake](https://github.com/plampite/ibpark/blob/master/DeveloperGuide.md#update-cmake).
1. install qt (version 5.15.1) using the special package [qt-easy-build](https://github.com/jcfr/qt-easy-build/tree/5.15.1). 
1. Install Xcode: ```xcode-select --install ```

#### Windows
Currently SlicerAstro extension does not compile/work under Windows (because of specific libraries deps, e.g. wcslib).

### Configure and generate Slicer solution files
1. ```git clone https://github.com/Slicer/Slicer.git```
1. ```mkdir Slicer-SuperBuild-Debug``` (be aware that for MacOS the long building path can break the compilation; navigate to the following [link](https://discourse.slicer.org/t/macos-sierra-10-12-6-dynamic-linker-errors/2339) for further details)
1. ```cd Slicer-SuperBuild-Debug```
1. ```cmake -DCMAKE_BUILD_TYPE:STRING=Debug -DQt5_DIR=path-to-Qt/lib/cmake/Qt5 ../Slicer```
1. for setting the VTK version add: ```-DSlicer_VTK_VERSION_MAJOR=9``` (Note: at the moment vtk9 is not officially supported by 3DSlicer yet)
1. for MacOS add: ```-DCMAKE_OSX_DEPLOYMENT_TARGET=10.X where X is the OS version```
1. ```make -j 8``` (8 is the number of cores) 
1. ```git clone https://github.com/Punzo/SlicerAstro.git```
1. ```mkdir SlicerAstro-Build-Debug```
1. ```cd  SlicerAstro-Build-Debug```
1. ```cmake -DSlicer_DIR=/path/Slicer-SuperBuild-Debug/Slicer-build -DCMAKE_BUILD_TYPE:STRING=Debug ../SlicerAstro```
1. for MacOS add: ```-DCMAKE_OSX_DEPLOYMENT_TARGET=10.X where X is the OS version```
1. ```make -j 8```
1. Start SlicerAstro with the custom binaries (**SlicerWithSlicerAstro**) in the inner-build folder.

### Testing
It is possible to run automated tests by typing the following command in the inner-build folders (Slicer-SuperBuild-Debug/Slicer-build and SlicerAstro-SuperBuild-Debug/inner-build):

```
ctest -j8
``` 

### Packing
For generating binaries (again in the inner-build folder):

```
cpack -j8
```
**NOTE:** Use -DCMAKE_BUILD_TYPE:STRING=Release in compilation if you would like to release the software.

SlicerAstro is an extension of 3DSlicer. Therefore to incorporate SlicerAstro binaries in 3DSlicer, the files have to be moved inside the 3DSlicer package. The SlicerAstro binaries can be included in the 3DSlicer package using the following feature in the extension manager:
![](https://raw.githubusercontent.com/Punzo/SlicerAstroWikiImages/master/ExtensionManager3.png)

Full 3DSlicer customization is possible using the [SlicerAstroApp](https://github.com/Punzo/SlicerAstroApp).

### Continuous Integration
3DSlicer and SlicerAstro builds and tests are available every day at the following links:
1. 3DSlicer download [page](https://download.slicer.org/) and check [Get-SlicerAstro link](https://github.com/Punzo/SlicerAstro/wiki/Get-SlicerAstro);
1. 3DSlicer [CDash](http://slicer.cdash.org/index.php?project=SlicerPreview).

### Create Docker image with OpenGL
Slicer is an OpenGL application and the ssh protocol does not support running scripts on a server. To solve this problem one can run Slicer in a docker image on a server (e.g., for making videos of many sources).

How's to create an OpenGL docker image:
<br> 
[SlicerAstro-Docker-OpenGL](https://github.com/Punzo/docker-opengl/blob/master/README.rst)

TeamViewer can also be used to work remotely (the remote workstation still needs a connected graphical output, see [link](https://community.teamviewer.com/t5/General-Questions/Some-applications-does-not-show-content-white-window-Windows-10/td-p/10718) for more information). 

Finally Slicer (and therefore also SlicerAstro) can be used as a fully interactive jupyter notebook, see [link](https://discourse.slicer.org/t/run-slicer-in-your-web-browser-as-a-jupyter-notebook-or-as-a-full-application/11569).

### Additional build information 
Additional 3DSlicer build instructions are available at the following [link](https://www.slicer.org/wiki/Documentation/Nightly/Developers/Build_Instructions).