This manual explains how to install the SIRF-SuperBuild and its dependencies on a clean Ubuntu system and run a simple MR and PET image reconstruction using Python. 

***Currently recommended version is Ubuntu 18.04***. This is largely due to requirements by Gadgetron. It is possible
to use older Ubuntu versions, but you will need to install gcc 6 or more recent and use that. You can also use newer Ubuntu versions, but
you will currently have to use install `gcc8` and [use that](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/README.md#use-a-different-compiler-than-the-system-default), see #413 for up-to-date info.

Note that these instructions should also work for other Debian-based systems but we have not tested this.

# 1. Install dependencies for SIRF
```
 sudo apt install build-essential git g++
```
You probably want Python support
```sh
sudo apt install python3-dev python3-pip python3-tk 
python3 -m pip install --upgrade pip wheel setuptools
python3 -m pip install --only-binary=numpy,scipy,matplotlib numpy matplotlib nose coverage docopt
```
One of the PET Python demos (steepest_ascent.py) requires scipy.
```
python3 -m pip install scipy
```
Please check also our pages with specific instructions for [SIRF and MATLAB](SIRF-and-MATLAB), and 
[SIRF and Python](SIRF-and-Python).
# 2. Install dependencies for Gadgetron
```
 sudo apt install \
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
    python3-h5py \
    python3-libxml2 \
    python3-psutil \
    libplplot-dev 
```
Optionally install CUDA suport if you have a NVidia GPU
```
  sudo apt install nvidia-cuda-toolkit 
```
Optionally install MKL, see our [separate page](https://github.com/SyneRBI/SIRF/wiki/SIRF,-Gadgetron-and-MKL) including some info on harmless warnings you will get if you don't install MKL.

# 3.  Install SIRF-SuperBuild
Follow [the SuperBuild README.md](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/README.md) to install the SIRF-SuperBuild.

As opposed to running CMake with default options, you could run `cmake-gui` or `ccmake` to select some
options. You could for instance decide to use Ubuntu packages for some of the dependencies
as opposed to building them via the SuperBuild [as discussed here](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/README.md#advanced-installation-). You would then install the following first
```
    sudo apt install libfftw3-dev libboost-all-dev libhdf5-serial-dev \
       libarmadillo-dev libgtest-dev swig
```
# 4. Install Ismrmrd-python-tools
```
 git clone https://github.com/ismrmrd/ismrmrd-python-tools.git
 cd ismrmrd-python-tools/
 python3 setup.py install --user
```
(or use `python3` of course if that's your version)
# 5. Open a terminal and start Gadgetron
If you didn't add the PATH statement to your .bashrc, you will have to repeat them in this terminal first
```
 gadgetron
```
# 6. Run Python examples for MR and PET image reconstructions
Run this in your original terminal (assuming you have sourced `env_sirf.*sh` as suggested on the install instructions)
```
  cd  $SIRF_PATH/examples/Python/MR
  python3 fully_sampled_recon.py 

  cd $SIRF_PATH/examples/Python/PET
  python3 osem_reconstruction.py
```
or any of the other demos, or use MATLAB of course.