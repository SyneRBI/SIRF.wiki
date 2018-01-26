# Table of Contents

1. [Installing SIRF](#Installing_SIRF)
2. [SuperBuild Installation](#SuperBuild_Installation)
3. [Manual Installation](#Manual_Installation)
    1. [General Notes](#General_notes)
    2. [Steps on Linux](#Steps_on_Linux)
    3. [Updating](#Updating)
    4. [Steps on MacOS](#Steps_on_MacOS)
    5. [Steps on Windows](#Steps_on_Windows)
    6. [Advanced installation](#Advanced_installation)
        1. [SIRF and MATLAB](#SIRF_and_MATLAB)
        2. [Compiling against your own packages](#Compiling_own_packages)

# Installing SIRF <a name="Installing_SIRF"></a>

These instructions are for building SIRF under various scenarios. Please add or amend.

A strength of SIRF is that it uses the expertise of other well-developed Open Source packages for medical image reconstruction. A downside is that these external packages and their dependencies need to be installed. Within SIRF, there are various components that need to be built. 

Currently we have 2 ways of installing SIRF: **manually** and using the so called **SuperBuild**.

The [SuperBuild](https://github.com/CCPPETMR/SIRF-SuperBuild) handles the compilation of most of the required software _automagically_. 

# SuperBuild Installation <a name="SuperBuild_Installation"></a>

To proceed with the SuperBuild, one should clone the project [SuperBuild](https://github.com/CCPPETMR/SIRF-SuperBuild) and follow the instructions on the website. The SuperBuild has been **tested on Linux and MacOS**. Work is in progress for the Windows platform.

Although the SuperBuild is intended to save the user the pain of installing all the dependencies, we pragmatically still require the user to install a few packages: a C/C++ compiler, make and [Cmake](http://cmake.org). Refer to the [SuperBuild's README.md](https://github.com/CCPPETMR/SIRF-SuperBuild) (scroll down to see it) for general instructions and specifics for:
- [Ubuntu](SIRF-SuperBuild-Ubuntu-16.04)
- [MacOS](SIRF-SuperBuild-on-MacOS)

Please also check our pages with specific instructions for [SIRF and MATLAB](SIRF-and-MATLAB), and 
[SIRF and Python](SIRF-and-Python).

# Manual Installation <a name="Manual_Installation"></a>

## General Notes  <a name="General_notes"></a>

Currently installation requires two steps - first the external packages and second the components of SIRF.


**First steps:** SIRF relies on external projects which we have forked so that you can build against versions we have tested. The forks are located here: https://github.com/CCPPETMR
* [[STIR|http://stir.sourceforge.net]] required for PET reconstruction,
* [[ISMRMRD|https://ismrmrd.github.io/]] required for handling of MRI data in ISMRMRD format,
* [[Gadgetron|http://gadgetron.github.io/]] required for the reconstruction of MR data.

Installation instructions for ISMRMRD and Gadgetron can be found on the [[Gadgetron Wiki|https://github.com/gadgetron/gadgetron/wiki]] (expand menu on right hand side), but steps for Linux are given below.

If you have manufacturer's MR raw data, it will need to be converted to ISMRMRD format using tools such as `siemens_to_ismrmrd` available from the [[ISMRMRD Git site|https://github.com/ismrmrd]], or the SIRF [[siemens_to_ismrmrd clone|https://github.com/CCPPETMR/siemens_to_ismrmrd]] .
 
**Second Steps:** SIRF needs to be built using CMake. 

For most people it's probably easiest to use `cmake-gui` to get a GUI. You can also use `cmake` from the command line but this doesn't allow you to adjust variables so easily.
 
We recommend building all projects in a folder called build, and installing these all in a folder called install (set `CMAKE_INSTALL_PREFIX`). You also need [SWIG](http://swig.org) and of course either Python or MATLAB (or both).

See below for specific caveats when you want to use MATLAB.

## Steps on Linux <a name="Steps_on_Linux"></a>
Please note that we recommend to use the SuperBuild on Linux. Steps below are for more adventurous people!

First install required dependencies, see 
https://github.com/CCPPETMR/CCPPETMR_VM/blob/master/scripts/INSTALL_prerequisites_with_apt-get.sh

The following lines are an example how you could build.

First create environment variables. This wiki currently uses csh syntax, but bash will look similar (remove `set`, and replace `setenv A B` with `export A=B`). You would want to add them to your .cshrc (or .bashrc)

    # set locations according to your preference
    set BUILD_PATH=~/devel/build/
    set INSTALL_PATH=$BUILD_PATH/install
    set SRC_PATH=~/devel
    # set run-time paths for later
    setenv PYTHONPATH $INSTALL_PATH/python:$SRC_PATH/ismrmrd-python-tools
    setenv LD_LIBRARY_PATH $INSTALL_PATH/lib:$LD_LIBRARY_PATH
    setenv SIRF_PATH $SRC_PATH/SIRF
    set path=( $INSTALL_PATH/bin $path )

Please check also our pages with specific instructions for [SIRF and MATLAB](SIRF-and-MATLAB), and 
[SIRF and Python](SIRF-and-Python).

Now download and install

    # create variable that uses ccmake and above variables
    # you could use cmake or cmake-gui
    set CCMAKE="ccmake -DCMAKE_PREFIX_PATH:PATH=$INSTALL_PATH/lib/cmake -DCMAKE_INSTALL_PREFIX=$INSTALL_PATH"
    
    mkdir -p $SRC_PATH
    mkdir -p $BUILD_PATH
    cd $SRC_PATH
    git clone --recursive https://github.com/CCPPETMR/STIR
    git clone --recursive https://github.com/CCPPETMR/ismrmrd
    git clone --recursive https://github.com/CCPPETMR/gadgetron
    git clone --recursive https://github.com/CCPPETMR/SIRF

    cd $BUILD_PATH
    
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

    mkdir gadgetron
    cd gadgetron
    $CCMAKE $SRC_PATH/gadgetron
    make install
    cd ..    

    mkdir SIRF
    cd SIRF
    $CCMAKE $SRC_PATH/SIRF
    make install
    cd ..

## Updating <a name="Updating"></a>

If you want to try the latest version of SIRF, do update as follows:

    cd $SRC_PATH/SIRF
    git pull
    cd $BUILD_PATH/SIRF
    $CCMAKE $SRC_PATH/SIRF
    make install

## Steps on MacOS <a name="Steps_on_MacOS"></a>

The above instructions using CMake are likely to work on MacOS (you will have to use the bash syntax most likely). Information on the dependencies can be found on the
[SuperBuild page for MacOS](SIRF-SuperBuild-on-MacOS). Note that as opposed to using `make` you could let `CMake` generate an XCode project.

## Steps on Windows <a name="Steps_on_Windows"></a>

Building SIRF on Windows Work in Progress and painful. Note that these instructions are for using Win64. You could try to use the 32-bit tools but it's probably not worth it. 

When running CMake, it is important to select the correct 'generator'. This page is written for Visual Studio 2015 with
64bit development, so be careful to **use the "Visual Studio 14 2015 Win64" generator** (if you insist on running
CMake from the command line, use `cmake -DCMAKE_GENERATOR_PLATFORM=x64` for all the projects built with CMake).

**Please use a very recent CMake (at least 3.10.1) on Windows**. Otherwise you will have trouble with HDF5.

**You cannot currently [create a `Debug` build of SIRF] (https://github.com/CCPPETMR/SIRF/issues/42). You would want `Release` mode anyway to get faster performance.

These are steps that KT followed (note: most of this will become obsolete soon by using the SuperBuild):

1. Get Visual Studio Community Edition 2015 (free). Install with custom options and select C++ and "Python Tools for Visual Studio". You probably also want to select the git and github add-ons such that you don't need to install these separately.

2. Get HDF5 libraries from https://support.hdfgroup.org/HDF5/release/obtain518.html (use the 64-bit, VS2015 version) and install (please use version 1.8.18). You could create an environment variable `HDF5_ROOT` to point to the folder where you extracted it, e.g. `C:/Program Files/HDF_Group/HDF5/1.8.18/`.

3. Install [[Anaconda|https://www.continuum.io/downloads#windows]], use the 64-bit version. After this, you probably want to open a command prompt and type
    ```
    conda update conda
    conda update --all
    conda install docopt
    pip install sphinx_bootstrap_theme
    ```
4. Install [[Boost|http://www.boost.org]]. KT got it from https://sourceforge.net/projects/boost/files/boost-binaries/1.63.0/boost_1_63_0-msvc-14.0-64.exe/download. It might be easiest to install in c:\boost for CMake to find it. Otherwise
you could create an environment variable `BOOST_ROOT` that points to the folder where you installed it, e.g. `C:/Users/krisf/Documents/devel/boost_1_63_0`. Of course, you can set `BOOST_ROOT` also from in CMake.

5. Install [[FFTW|http://www.fftw.org/]]. KT got it from ftp://ftp.fftw.org/pub/fftw/fftw-3.3.5-dll64.zip. Unzip this file
in a separate folder. Open your "Developer Command Prompt for VS2015". cd to the folder and execute
    ```
    lib /machine:x64 /def:libfftw3f-3.def
    lib /machine:x64 /def:libfftw3-3.def
    lib /machine:x64 /def:libfftw3l-3.def
    ```
You could create an environment variable `FFTW3_ROOT_DIR` to point to the folder where you extracted it.

6. Compile ismrmrd and optionally Gadgetron. Instructions are [[here|https://github.com/gadgetron/gadgetron/wiki/Windows-Installation-VS2013]] but we recommend the following
   * ismrmrd can be built using normal CMake (see also below for some info on setting relevant variables). If it doesn't find your HDF5 libraries, either set an environment variable `HDF5_ROOT` as above, or add a CMake variable in the GUI called `HDF5_ROOT` of type `Path` and set it.

     Sadly there seems to be a bug in the CMake files for HDF5 which causes linking errors. Here are some alternative solutions how to fix this in CMake after configuring:
        - set `HDF5_hdf5_LIBRARY_RELEASE` to `C:/Program Files/HDF_Group/HDF5/1.8.18/lib/libhdf5.lib;C:/Program Files/HDF_Group/HDF5/1.8.18/lib/zlib.lib;C:/Program Files/HDF_Group/HDF5/1.8.18/lib/szip.lib`
        - Or you can use `C:/Program Files/HDF_Group/HDF5/1.8.18/lib/hdf5.lib` but then add `-DH5_BUILT_AS_DYNAMIC_LIB=1` to your `CMAKE_C_FLAGS` and `CMAKE_CXX_FLAGS`.

     You can probably use the files from Anaconda2 as well, but have to use the same fixes.
   * Compiling Gadgetron on Windows is currently quite hard. As an alternative, we normally run Gadgetron on our VM, and let SIRF communicate to that by forwarding port 9002 to the VM. Instructions are in xGadgetron\INSTALL.txt.

6. Get SWIG. KT used http://prdownloads.sourceforge.net/swig/swigwin-3.0.11.zip and extracted it. You could add this folder to your PATH, or set `SWIG_EXECUTABLE` when running CMake.

7. git clone SIRF

8. Run CMake with SIRF as source, and build/SIRF as destination. Make sure CMake finds everything by setting `STIR_DIR`, `BOOST_ROOT`, `HDF5_DIR` etc etc. First run Configure and hope for the best. If bits are missing, set the variables
appropriately. Some examples for the local settings used by KT that might help you:
  - Best to set `CMAKE_INSTALL_PREFIX` first and then Configure again. This configure might find more stuff. KT used `C:/Users/krisf/Documents/devel/install-VC`.
  - set `BOOST_ROOT` to something like `C:/Users/krisf/Documents/devel/boost_1_63_0` if that is where you installed it. Note that if you don't see the `BOOST_ROOT` variable, you have to tick the "Advanced" box.
  - set `FFTW3F_LIBRARY` to `C:/Users/krisf/Documents/devel/fftw-3.3.5-dll64/libfftw3f-3.lib` and  `FFTW3_INCLUDE_DIR` to `C:/Users/krisf/Documents/devel/fftw-3.3.5-dll64/`  (you will have to tick the "Advanced" box).
  - set `ISMRMRD_DIR` to `C:/Users/krisf/Documents/devel/install-VC/lib/cmake/ISMRMRD`
  - set `STIR_DIR` to `C:/Users/krisf/Documents/devel/install-VC/lib/cmake`
9. Run Visual Studio, open the SIRF solution. Build the default target (probably in Release mode), and then the INSTALL target.
10. Before you can run anything, you need to tell Windows where the DLLs are, which means adjusting your PATH.
KT had to do
   ```
   PATH=C:\Users\krisf\Documents\devel\fftw-3.3.5-dll64;C:\Users\krisf\Documents\devel\install-VC\bin;C:\Users\krisf\Documents\devel\boost_1_63_0\lib64-msvc-14.0;%PATH%
   ```
11. Somehow tell Python where everything is (sorry, no `pip install` yet). For instance in your command prompt, before running Python, first do
   ```
   Set PYTHONPATH=C:\Users\krisf\Documents\devel\install-VC\python;%PYTHONPATH%
   ```
12. Obviously you will have to set your MATLAB path as well.

13. To try the latest version of SIRF, pull from GitHub, run CMake, press Configure, then Generate, then Open Project, build the default target (click on Build in the toolbar) and build target INSTALL (right-click on it and select Build).

## Advanced installation <a name="Advanced_installation"></a>

### SIRF and MATLAB <a name="SIRF_and_MATLAB"></a>
SIRF can be used from MATLAB. For more information on this, see our [SIRF and MATLAB page](SIRF-and-MATLAB).

### Compiling against your own packages <a name="Compiling_own_packages"></a>
SIRF depends on many packages. By default, these packages are installed by the Superbuild. However, the user can decide to compile SIRF against their own versions of certain packages. This can be done via the `USE_SYSTEM_*` options in `CMake`. For example, if you wish to compile SIRF against a version of Boost that is already on your machine, you could set `USE_SYSTEM_BOOST` to `ON`.

This `USE_SYSTEM_*` function can be used for as many or as few packages as desired. Advantages to building against your own version of certain packages are decreased compilation times and the potential to use newer versions of these packages. 

However, we have only tested SIRF with the versions of the required dependencies that are built by default in the Superbuild. If you decide to compile SIRF using system versions of the dependencies, you run a greater risk of something going wrong. 

For this reason, we advise new SIRF users to compile with all the `USE_SYSTEM_*` options disabled. If you decide to use system versions of certain packages, we would be interested to hear about it any compatibility issues that you may run into.