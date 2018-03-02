This is a page under construction with instruction how to install the SIRF SuperBuild on Mac OS. It is 
based on the [Gadgetron Wiki page on Mac OS installation](https://github.com/gadgetron/gadgetron/wiki/Mac-OS-X-Installation) and also uses XCode and Homebrew.

Please check also our pages with specific instructions for [SIRF and MATLAB](SIRF-and-MATLAB), and 
[SIRF and Python](SIRF-and-Python).

These instruction assume you install the SuperBuild in `~/Documents/devel`.

** These instructions have undergone limited testing. **

# Table of Contents
1. [Install XCode and Homebrew](#Install_XCode_and_Homebrew)
2. [Set environment variables](#Set_environment_variables)
3. [Add brew formulae](#Add_science_python)
4. [Install dependencies](#Install_dependencies)
5. [Install the SIRF SuperBuild](#Install_the_SuperBuild)
6. [Rename the example configuration file for Gadgetron](#Rename_config_file)
7. [Set SIRF pathnames](#Set_SIRF_pathnames)
8. [Optionally install ISMRMRD Python Tools](#Install_ISMRMRD)
9. [Debugging](#Debugging)
    1. ["Library not loaded"](#Library_not_loaded)
    2. [Boost](#Boost)
    3. [Mismatching python versions](#Python_versions)













# 1. Install XCode and Homebrew <a name="Install_XCode_and_Homebrew"></a>

Follow first three steps on the [Gadgetron Wiki](https://github.com/gadgetron/gadgetron/wiki/Mac-OS-X-Installation) to install Xcode and Homebrew.

# 2. Set environment variables in `~/.bash_profile` or its equivalent <a name="Set_environment_variables"></a>

    
    # Put homebrew paths first
    export PATH=/usr/local/bin:/usr/local/sbin:$PATH

    # Python
    export PYTHONHOME=/usr/local/Frameworks/Python.framework/Versions/2.7

    # possibly set something like this for MATLAB (might not be necessary on your system)
    export Matlab_ROOT_DIR=/Applications/MATLAB_R2015b.app
    export PATH=$Matlab_ROOT_DIR/bin:$PATH
    export DYLD_FALLBACK_LIBRARY_PATH=$DYLD_FALLBACK_LIBRARY_PATH:$Matlab_ROOT_DIR/bin/maci64

# 3. Add the brew science formulae and the python formulae <a name="Add_science_python"></a>

        brew tap homebrew/science
        brew tap Homebrew/python

# 4. Install dependencies <a name="Install_dependencies"></a>
If already installed, they can be upgraded by replacing `brew install` with `brew upgrade`.

        brew install wget cmake glew ace qt
        brew install python numpy scipy
        brew install matplotlib --with-pygtk --with-pyqt

Check if your CMake version is at least 3.7.2. Otherwise [download and install a recent version](https://cmake.org/download/).

The SuperBuild will compile many dependencies (which takes time). If you prefer, you can `brew install` some of these (faster) and then tell the SuperBuild to use these versions and not build them itself (see the [Advanced Installation](https://github.com/CCPPETMR/SIRF-SuperBuild/blob/master/README.md#advanced-installation-) instructions for more information on this):

        brew install fftw swig armadillo 
        brew install hdf5 --enable-cxx 

Optionally, you can install extra libraries that will give you more features for Gadgetron (but that are not currently used by SIRF):

        brew install libxml2 --with-python 
        brew install boost-python dcmtk doxygen docbook-xsl fop
        pip install h5py PyXB

Optionally install MKL, see our [separate page](https://github.com/CCPPETMR/SIRF/wiki/SIRF,-Gadgetron-and-MKL) including some info on harmless warnings you will get if you don't install MKL.

# 5. Install the SIRF SuperBuild <a name="Install_the_SuperBuild"></a>

        mkdir -p ~/Documents/devel
        cd ~/Documents/devel
        git clone https://github.com/CCPPETMR/SIRF-SuperBuild
        cd SIRF-SuperBuild
        cmake -DPYTHON_LIBRARY=<see_below> \
              -DPYTHON_INCLUDE_DIR=<see_below> .
        make

For help filling in the python options required by CMake (the two saying `<see_below>`), please refer to the [MacOS section of the SIRF and Python page](https://github.com/CCPPETMR/SIRF/wiki/SIRF-and-Python#macos).

Once this is done, things should run smoothly but will take a while.

As opposed to running CMake with default options, you could run `cmake-gui` to select some
options, for instance to use some brew packages. (If `cmake-gui` is not available, then try `brew cask install cmake` (with the `cask`), to allow `brew` to do this install, you may also need to remove the `Cmake.app` from your `/Applications` folder if CMake has been separately downloaded.)

Currently there is an issue with googletest (gtest) and installed libraries. Cmake results in an attempt to link with gtest libraries in your `/usr/local/lib/` if they exist. If you have previously followed the MacOS instructions for installing Gadgetron, you will have `libgtest.a` and `libgtest_main.a` from release 1.7 of gtest in your `/usr/local/lib/`. When linked with the gtest compiled as part of SIRF, you may get an error. A work around is to move `libgtest.a` and `libgtest_main.a` out of your `/usr/local/lib/`.

# 6. Rename the example configuration file for Gadgetron <a name="Rename_config_file"></a>
```
 mv INSTALL/share/gadgetron/config/gadgetron.xml.example INSTALL/share/gadgetron/config/gadgetron.xml
```
# 7. Set SIRF pathnames <a name="Set_SIRF_pathnames"></a>
(you want to add this to your .bashrc)
```
  source ~/Documents/devel/SIRF-SuperBuild/INSTALL/bin/env_ccppetmr.sh
```
# 8. Optionally install ISMRMRD Python Tools <a name="Install_ISMRMRD"></a>

        git clone https://github.com/ismrmrd/ismrmrd-python-tools
        cd ismrmrd-python-tools
        python setup.py --user install

# 9. Debugging <a name="Debugging"></a>

## 1. "Library not loaded" <a name="Library_not_loaded"></a>
Since El Capitan, Apple have introduced System Integrity Protection. This may mean that the `DYLD_LIBRARY_PATH` that was edited when `env_ccppetmr.sh` was sourced in Step 7 may not be used to find the necessary shared libraries. If this is the case, you may see an error along the lines of:

        dyld: Library not loaded: @rpath/<someLibraryName.dylib>

To avoid this error, enable the advanced CMake option `SHARED_LIBS_ABS_PATHS`. This will install the shared libraries with absolute paths (`@rpath` will be replaced with the absolute path).

## 2. Boost <a name="Boost"></a>
This is related to the previous point. If you decided to save time by using your system's version of boost, rather than letting the SuperBuild install it for you, you may run into trouble if you use Brew's installation of boost 1.65. This is because their installation of 1.65 uses rpaths (thus you might see the same problem as above). To solve this problem, simply upgrade to a newer version of boost (1.66 at the time of writing) with `brew upgrade boost`. 1.66 is installed with absolute paths to the shared libraries, so this should solve that problem.

## 3. Mismatching python versions <a name="Python_versions"></a>
It is important that you use the same version of python throughout the installation. This means that `pip install` installations should be done with the same version of python that will be used in the SuperBuild installation. You can specify the python executable that you want to use for pip by replacing the `pip install` command with `/path/to/desired/python/executable -m pip install`, where a typical path to your python executable might be here:

        /System/Library/Frameworks/Python.framework/Versions/2.7/bin/python2.7

If you are still running into python errors, try specifying all paths to your python executable, library and include directory during the CMake step. The CMake command in Step 5 might therefore look something like this:

        cmake -DPYTHON_EXECUTABLE=/System/Library/Frameworks/Python.framework/Versions/2.7/bin/python2.7
              -DPYTHON_LIBRARY=/System/Library/Frameworks/Python.framework/Versions/2.7/lib/libpython2.7.dylib
              -DPYTHON_INCLUDE_DIR=/System/Library/Frameworks/Python.framework/Versions/2.7/include/python2.7