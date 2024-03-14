This explains how to install the SIRF-SuperBuild and its dependencies on a clean Ubuntu system, and how to run a simple MR & PET image reconstruction using Python.

***Currently recommended version is Ubuntu 22.04***. Other versions may require manual installation of [`gcc-9` or more recent](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/README.md#use-a-different-compiler-than-the-system-default), see #413 for up-to-date info.

Note that these instructions should also work for other Debian-based systems.

# 1. Install dependencies

Step-by-step instructions are [here](Step-by-step-installation-of-dependencies-on-Ubuntu). However, we recommend using our installation scripts (used on docker, the VM and GitHub Actions). You might want to check them first of they don't do anything unexpected. This would go as follows:

```sh
git clone https://github.com/SyneRBI/SIRF-SuperBuild
cd SIRF-SuperBuild/docker
```

then copy-paste lines from [here](https://github.com/SyneRBI/SIRF-SuperBuild/blob/cab1ce7c4534bb63c5055e55fcff3c16760350d2/.github/workflows/c-cpp.yml#L74-L78)

If you have an NVidia GPU, optionally do

```sh
sudo apt install nvidia-cuda-toolkit
```

# 2. Install SIRF-SuperBuild

Follow [the SuperBuild README.md](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/README.md) to install the SIRF-SuperBuild.

As opposed to running CMake with default options, you could run `cmake-gui` or `ccmake` to select some
options. You could for instance decide to use Ubuntu packages for some of the dependencies
as opposed to building them via the SuperBuild [as discussed here](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/README.md#advanced-installation-). You would then install the following first

```sh
sudo apt install libfftw3-dev libboost-all-dev libhdf5-serial-dev \
  libarmadillo-dev libgtest-dev swig
```

# 3. Install `ismrmrd-python-tools`

```sh
pip install --user 'git+https://github.com/ismrmrd/ismrmrd-python-tools.git@master#egg=ismrmrd-python-tools'
```

# 4. Open a terminal and start Gadgetron

If you didn't add the PATH statement to your .bashrc, you will have to repeat them in this terminal first

```sh
gadgetron
```

# 5. Run Python examples for MR and PET image reconstructions

Run this in your original terminal (assuming you have sourced `env_sirf.*sh` as suggested on the install instructions)

```sh
cd $SIRF_PATH/examples/Python/MR
python3 fully_sampled_recon.py

cd $SIRF_PATH/examples/Python/PET
python3 osem_reconstruction.py
```

or any of the other demos (or use MATLAB).
