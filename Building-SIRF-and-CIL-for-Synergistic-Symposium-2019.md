These are instructions to build SIRF, CIL and all prerequisites on a Linux system. These instructions are not absolutely comprehensive (e.g. you need proper development toolchain with `gcc` >=6, `cmake`, etc.).

A full list of system prerequisites for Ubuntu 22.04 can be found at [this](https://github.com/SyneRBI/SIRF/wiki/SIRF-SuperBuild-Ubuntu) page.

To install both SIRF & CIL with prerequisites I suggest to follow these instructions (**ONLY Linux**).

First, install [miniconda](https://docs.conda.io/en/latest/miniconda.html) -- a widely-used Python package manager.

Then follow these steps:

```bash
mkdir ~/devel
cd ~/devel
git clone https://github.com/SyneRBI/SIRF-SuperBuild
mkdir buildVM
cd buildVM

conda create --name cilsirfbuild python=3 numpy=1.15 cmake scipy python-wget cython six pillow nose h5py matplotlib -c conda-forge

conda activate cilsirfbuild

cmake ../SIRF-SuperBuild/ -DBUILD_CIL=ON -DUSE_SYSTEM_ACE=OFF -DUSE_SYSTEM_Boost=OFF -DUSE_SYSTEM_HDF5=OFF -DUSE_ITK=ON -DCMAKE_INSTALL_PREFIX=../install

make
```

This will download, build, & install all CIL & SIRF dependencies in `~/devel/install`.

You will need to create a config file for Gadgetron:

```bash
export SIRF_INSTALL_PATH=~/devel/install
cp ${SIRF_INSTALL_PATH}/share/gadgetron/config/gadgetron.xml.example ${SIRF_INSTALL_PATH}/share/gadgetron/config/gadgetron.xml
```

To run SIRF+CIL you need to create a shell script like the following and `source` it:

```bash
# activate conda environment
conda activate cilsirfbuild
# source the SIRF environment file
source ~/devel/install/bin/env_ccppetmr.sh
# add CONDA_PREFIX/lib to LD_LIBRARY_PATH
export LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH
```
