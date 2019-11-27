These are some instructions to be able to build SIRF and CIL with all prerequisites on a Linux system. It must be said that this instructions are not to be considered absolutely comprehensive and that, for instance, it is required to have a proper development toolchain with GCC >=6, cmake and so forth. 

A full list of system prerequisites for Ubuntu 18.04 can be found at [this](https://github.com/CCPPETMR/SIRF/wiki/SIRF-SuperBuild-Ubuntu) page. 


To install both SIRF and CIL with prerequisites I suggest to follow these instructions (**ONLY Linux**).

First of all install [miniconda](https://docs.conda.io/en/latest/miniconda.html). This will allow to install python packages without polluting your system Python. 

Then follow these steps:
 
```bash 
cd ~
mkdir devel
cd devel
git clone https://github.com/ccppetmr/SIRF-SuperBuild
mkdir buildVM
cd buildVM
 
conda create --name cilsirfbuild python=2.7 numpy=1.15 cmake scipy python-wget cython six pillow nose h5py matplotlib -c conda-forge
 
conda activate cilsirfbuild

cmake ../SIRF-SuperBuild/ -DBUILD_CIL=ON -DUSE_SYSTEM_ACE=OFF -DUSE_SYSTEM_Boost=OFF -DUSE_SYSTEM_HDF5=OFF -DUSE_ITK=ON -DSIRF_TAG=origin/add_to_sirf_classes -DCMAKE_INSTALL_PREFIX=../install
make
``` 
This will download, build and install all CIL+SIRF dependencies. 

It will install in `~/devel/install`. 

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
