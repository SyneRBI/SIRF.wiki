This is a page under construction with instruction how to install the SIRF SuperBuild on Mac OS. It is 
based on the [Gadgetron Wiki page on Mac OS installation](https://github.com/gadgetron/gadgetron/wiki/Mac-OS-X-Installation) and also uses XCode and Homebrew.

Please check also our pages with specific instructions for [SIRF and MATLAB](SIRF-and-MATLAB), and 
[SIRF and Python](SIRF-and-Python).

These instruction assume you install the SuperBuild in `~/Documents/devel`.

** These instructions have undergone limited testing. **

# 1. Install XCode and Homebrew 

Follow first three steps on the [Gadgetron Wiki](https://github.com/gadgetron/gadgetron/wiki/Mac-OS-X-Installation) to install Xcode and Homebrew.

# 2. Set environment variables in `~/.bash_profile` or its equivalent

    
    # Put homebrew paths first
    export PATH=/usr/local/bin:/usr/local/sbin:$PATH

    # Python
    export PYTHONHOME=/usr/local/Frameworks/Python.framework/Versions/2.7

    # MATLAB
    export MATLAB_ROOT=/Applications/MATLAB_R2015b.app
    export PATH=$MATLAB_ROOT/bin:$PATH
    export DYLD_FALLBACK_LIBRARY_PATH=$DYLD_FALLBACK_LIBRARY_PATH:$MATLAB_ROOT/bin/maci64

    # SIRF paths
    export PYTHONPATH=$PYTHONPATH:~/Documents/devel/SIRF-SuperBuild/INSTALL/python
    export DYLD_FALLBACK_LIBRARY_PATH=$DYLD_FALLBACK_LIBRARY_PATH:~/Documents/devel/SIRF-SuperBuild/INSTALL/lib
    export SIRF_PATH=~/Documents/devel/SIRF-SuperBuild/SIRF
    PATH=~/Documents/devel/SIRF-SuperBuild/INSTALL/bin:$PATH
  

# 3. Add the brew science formulae and the python formulae

        brew tap homebrew/science
        brew tap Homebrew/python

# 4. Install dependencies
If already installed, they can be upgraded by replacing `brew install` with `brew upgrade`.

        brew install wget cmake glew ace qt
        brew install python boost-python numpy scipy
        brew install matplotlib --with-pygtk --with-pyqt

Check if your CMake version is at least 3.7.2. Otherwise [download and install a recent version](https://cmake.org/download/).

Optionally install some dependencies via brew, you can then disable building these
in the SuperBuild

        brew install fftw swig armadillo 
        brew install hdf5 --enable-cxx 

Optionally install extra libraries that will give you more features for Gadgetron (but are currently not used by SIRF)

        brew install libxml2 --with-python 
        brew install dcmtk doxygen docbook-xsl fop
        pip install h5py PyXB

Optionally install MKL, see our [separate page](https://github.com/CCPPETMR/SIRF/wiki/SIRF,-Gadgetron-and-MKL) including some info on harmless warnings you will get if you don't install MKL.

# 5.  Install the SIRF SuperBuild:

        mkdir -p ~/Documents/devel
        cd ~/Documents/devel
        git clone https://github.com/CCPPETMR/SIRF-SuperBuild
        cd SIRF-SuperBuild
        cmake -DPYTHON_LIBRARY=$(python-config --prefix)/lib/libpython2.7.dylib \
              -DPYTHON_INCLUDE_DIR=$(python-config --prefix)/include/python2.7 .
        make

This should run smoothly but will take a while.

As opposed to running CMake with default options, you could run `cmake-gui` to select some
options, for instance to use some brew packages. (If `cmake-gui` is not available, then try `brew cask install cmake` (with the `cask`), to allow `brew` to do this install, you may also need to remove the `Cmake.app` from your `/Applications` folder if CMake has been separately downloaded.)

Currently there is an issue with googletest (gtest) and installed libraries. Cmake results in an attempt to link with gtest libraries in your `/usr/local/lib/` if they exist. If you have previously followed the MacOS instructions for installing Gadgetron, you will have `libgtest.a` and `libgtest_main.a` from release 1.7 of gtest in your `/usr/local/lib/`. When linked with the gtest compiled as part of SIRF, you may get an error. A work around is to move `libgtest.a` and `libgtest_main.a` out of your `/usr/local/lib/`.

# 6. Rename the example configuration file for Gadgetron
```
 mv INSTALL/share/gadgetron/config/gadgetron.xml.example INSTALL/share/gadgetron/config/gadgetron.xml
```
# 7. Set SIRF pathnames 
(you want to add this to your .bashrc)
```
  source ~/Documents/devel/SIRF-SuperBuild/INSTALL/bin/env_ccppetmr.sh
```
# 8. Optionally Install ISMRMRD Python Tools

        git clone https://github.com/ismrmrd/ismrmrd-python-tools
        cd ismrmrd-python-tools
        python setup.py --user install