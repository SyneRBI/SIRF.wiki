This manual explains how to install the SIRF-SuperBuild and its dependencies on a clean Ubuntu system and run a simple MR and PET image reconstruction using Python. 

***Currently recommended version is Ubuntu 18.04***. This is largely due to requirements by Gadgetron. It is possible
to use older Ubuntu versions, but you will need to install gcc 6 or more recent and use that. You can also use newer Ubuntu versions, but
you will currently have to use install `gcc8` and [use that](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/README.md#use-a-different-compiler-than-the-system-default), see #413 for up-to-date info.

Note that these instructions should also work for other Debian-based systems but we have not tested this.

# 1. Install dependencies
Step-by-step instructions are [here](Step-by-step-installation-of-dependencies-on-Ubuntu). However, we recommend using our installation scripts (used on docker, the VM and GitHub Actions). You might want to check them first of they don't do anything unexpected. This would go as follows:
```sh
git clone https://github.com/SyneRBI/SIRF-SuperBuild
cd SIRF-SuperBuild/docker
```
then copy-paste lines from [here](https://github.com/SyneRBI/SIRF-SuperBuild/blob/cab1ce7c4534bb63c5055e55fcff3c16760350d2/.github/workflows/c-cpp.yml#L74-L78)

If you have an NVidia GPU, optionally do
```
  sudo apt install nvidia-cuda-toolkit 
```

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