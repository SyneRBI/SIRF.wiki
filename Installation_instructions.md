This page can be used to document how to build SIRF under various scenarios. Please add yours.

We are trying to move to CMake. Building SIRF assumes that you have put iUtilities, xGadgetron and xSTIR as sub-folders of STIR. This will happen automatically soon. If it doesn't yet, you can always symbolically link your iUtilities etc folders into SIRF

    cd SIRF
    ln -s ../iUtilities

etc

We are trying to make the isntallation easier by making a "super-build", but as this is not yet available, you have to work a bit harder.

First steps include installing a number of packages including [[STIR|http://stir.sourceforge.net]], [[ismrmrd|https://ismrmrd.github.io/]], [[gadgetron|http://gadgetron.github.io/]], etc. Please get their source
by cloning from https://github.com/CCPPETMR. Each of these packages has its own installation instructions which you will need to follow. We recommend building these all in a folder called build, and installing these all in a folder called install (set <CMAKE_INSTALL_PREFIX>). You also need [[SWIG||http://www.swig.org]] and of course either Python or MATLAB (or both).

# Steps on Linux

The following lines are an example how you could build (I’ve actually not tested the exact lines below!). Obviously you will need to change paths. The first lines use csh syntax, but bash will look similar.

    set BUILD_DIR=/slms/inm/research/tools/kris-build/
    set INSTALL_DIR=/slms/inm/research/tools/kris-build/install
    setenv SRC_PATH ~/devel
    # set run-time paths for later
    setenv PYTHONPATH $INSTALL_DIR/python:$SRC_PATH/ismrmrd-python-tools
    setenv LD_LIBRARY_PATH $INSTALL_DIR/lib:$LD_LIBRARY_PATH
    # create variable that uses ccmake and above variables
    # you could use cmake or cmake-gui
    set CCMAKE="ccmake -DCMAKE_PREFIX_PATH:PATH=$INSTALL_DIR/lib/cmake -DCMAKE_INSTALL_PREFIX=$INSTALL_DIR"
    
    cd $BUILD_DIR
    
    mkdir STIR
    cd STIR
    $CCMAKE -DGRAPHICS=None -DBUILD_EXECUTABLES=OFF -DCMAKE_POSITION_INDEPENDENT_CODE=ON $SRC_PATH/STIR
    make install
    cd ..
    
    mkdir ismrmrd
    cd ismrmrd
    $CCMAKE $SRC_PATH/ismrmrd
    make install
    cd ..
    
    mkdir SIRF
    cd SIRF
    $CCMAKE $SRC_PATH/SIRF
    make install
    cd ..


# Steps on MacOS

Probably the above works as well.

# Steps on Windows

This is Work in Progress and painful. These are steps that KT followed (currently still trying):

1. Get Visual Studio Community Edition 2015 (free). Install with custom options and select C++ and "Python Tools for Visual Studio". You probably also want to select the git and github add-ons such that you don't need to install these separately.

2. Get HDF5 libraries from https://support.hdfgroup.org/HDF5/release/obtain518.html (use the 64-bit, VS2015 version) and install

3. Install [[Anaconda|https://www.continuum.io/downloads#windows]], use the 64-bit version.

4. Install [[Boost|http://www.boost.org]]. KT got it from https://sourceforge.net/projects/boost/files/boost-binaries/1.63.0/boost_1_63_0-msvc-14.0-64.exe/download

5. Instal [[FFTW|http://www.fftw.org/]]. KT got it from ftp://ftp.fftw.org/pub/fftw/fftw-3.3.5-dll64.zip

6. git clone SIRF etc

7. Run CMake with SIRF as source, and build/SIRF as destination. Make sure CMake finds everything by setting <STIR_DIR>, <BOOST_ROOT>, <HDF5_DIR> etc etc.

8. Run Visual Studio, open the SIRF solution. Build the default target (probably in Release mode), and then the INSTALL target.

9. Somehow tell Python where everything is.

