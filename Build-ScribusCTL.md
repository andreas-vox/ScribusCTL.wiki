## How to build ScribusCTL 

### General 
clone to the local disk, then run cmake, then make

#### Installation Issues
cmake requires Qt5 with several libraries. If an error such as the following appears:
```
Could not find a package configuration file provided by "Qt5Quick" with any
  of the following names:

    Qt5QuickConfig.cmake
    qt5quick-config.cmake

  Add the installation prefix of "Qt5Quick" to CMAKE_PREFIX_PATH or set
  "Qt5Quick_DIR" to a directory containing one of the above files.  If
  "Qt5Quick" provides a separate development package or SDK, be sure it has
  been installed.
```
You may need to search for the necessary files and install them. On Ubuntu, this can be done using, for example:
```
apt-find search Qt5QuickConfig.cmake
```
to find the correct package to install, and then, in this case:
```
apt-get install qtdeclarative5-dev
```
to install the missing dependency.

Also, see this article on the scribus wiki for library dependencies:
https://wiki.scribus.net/canvas/Debian_Ubuntu_Building_From_Source

### MacOSX
Several ways to install for OSX.
For now the easiest is via Homebrew, the OSX Package Manager.  
1. Install [Homebrew](http://brew.sh/)  
2. Install ScribusCTL via the custom homebrew formula  
``brew install --HEAD https://gist.githubusercontent.com/luzpaz/fb545af64089940f66c7/raw/scribusctl.rb --verbose``

#### Successfully builds:
* [Commit 14/July 19](https://github.com/andreas-vox/ScribusCTL/commit/6716d9f19cc57251bb294491290d8aa241f0eda4)