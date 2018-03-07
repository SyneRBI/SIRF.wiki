This manual explains how to install the SIRF-SuperBuild and its dependencies on a clean Ubuntu 16.04 system and run a simple MR and PET image reconstruction using Python. 

Note that these instructions should also work for most recent Ubuntu versions. We have tried Lubuntu 15.10 and Ubuntu 17.04. In principle, this might work for other Debian-based systems as well but we have not tested this.

The installation is done in a new folder devel in ~/Documents
```
    cd ~/Documents
    mkdir devel
    cd devel
```
# 1. Install dependencies for SIRF
```
 sudo apt-get install build-essential git g++
```
You probably want Python support
```
 sudo apt-get install python-matplotlib python-dev python-docopt 
```
One of the PET Python demos (steepest_ascent.py) requires scipy. If you want to run it, you need to install python-scipy
```
 sudo apt-get install python-scipy
```
Please check also our pages with specific instructions for [SIRF and MATLAB](SIRF-and-MATLAB), and 
[SIRF and Python](SIRF-and-Python).
# 2. Install dependencies for Gadgetron
```
 sudo apt-get install \
    h5utils \ 
    liblapack-dev \
    libace-dev 
```
With the SIRF SuperBuild also the [siemens_to_ismrmrd](https://github.com/ismrmrd/siemens_to_ismrmrd) package can be installed. This package allows for the transformation of Siemens MR raw data to the [ISMRMRD](http://ismrmrd.github.io/) raw data format, which is the format used by SIRF for MR raw and image data. Siemens_to_ismrmrd requires the following dependencies:
```
    libxml2-dev \     
    libxslt-dev 
```
Installing the following will add extra functionality to Gadgetron which you might want (but are currently
not used by SIRF).
```
    python-h5py \
    python-libxml2 \
    python-psutil \
    libplplot-dev 
```
Optionally install CUDA suport if you have a NVidia GPU
```
  sudo apt-get install nvidia-cuda-toolkit 
```
Optionally install MKL, see our [separate page](https://github.com/CCPPETMR/SIRF/wiki/SIRF,-Gadgetron-and-MKL) including some info on harmless warnings you will get if you don't install MKL.

# 3.  Install SIRF-SuperBuild
Follow [README.md](https://github.com/CCPPETMR/SIRF-SuperBuild/blob/master/README.md) to install the SIRF-SuperBuild.

Note that if you want to use MATLAB, you need to use (and specify) a compiler supported by MATLAB
and might have to tell CMake where MATLAB is located. Please
check our [SIRF and MATLAB page](SIRF-and-MATLAB).

As opposed to running CMake with default options, you could run `cmake-gui` or `ccmake` to select some
options. You could for instance decide to use Ubuntu packages for some of the dependencies after installing
```
    sudo apt-get install libfftw3-dev libboost-all-dev libhdf5-serial-dev \
       libarmadillo-dev libgtest-dev swig
```
More detail on this is out-of-scope for this page can be found [here](https://github.com/CCPPETMR/SIRF/wiki/Installation-instructions#advanced-installation).

# 4. Install Ismrmrd-python-tools
```
 git clone https://github.com/ismrmrd/ismrmrd-python-tools.git
 cd ismrmrd-python-tools/
 python setup.py install --user
```
(or use `python3` of course if that's your version)
# 5. Open a terminal and start Gadgetron
If you didn't add the PATH statement to your .bashrc, you will have to repeat them in this terminal first
```
 gadgetron
```
# 6. Run Python examples for MR and PET image reconstructions
Run this in your original terminal (assuming you have sourced `env_ccppetmr.*sh` as suggested above)
```
  cd  $SIRF_PATH/examples/Python/MR
  python fully_sampled_recon.py 

  cd $SIRF_PATH/examples/Python/PET
  python osem_reconstruction.py
```
or any of the other demos, or use MATLAB of course.