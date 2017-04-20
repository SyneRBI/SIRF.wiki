**Note**: steps given below will work but we will update this text soon to simpplify the steps somewhat.

This manual explains how to install the SIRF-SuperBuild and its dependencies on a clean Ubuntu 16.04 system and run a simple MR and PET image reconstruction using Python. The installation is done in a new folder devel in ~/Documents

    cd ~/Documents
    mkdir devel
    cd devel

# 1. Install dependencies for SIRF
    sudo apt-get install python-dev python-docopt swig git

# 2. Install dependencies for ISMRMRD and Gadgetron
    sudo apt-get install libhdf5-serial-dev cmake git-core libboost-all-dev build-essential libfftw3-dev h5utils hdf5-tools python-dev python-numpy liblapack-dev libxml2-dev libxslt-dev libarmadillo-dev libace-dev python-h5py python-matplotlib python-libxml2 gcc-multilib python-psutil libgtest-dev nvidia-cuda-toolkit libplplot-dev 

    libhdf5-serial-dev 
    cmake 
    git-core 
    libboost-all-dev 
    build-essential 
    libfftw3-dev 
    h5utils 
    hdf5-tools 
    python-dev python-numpy 
    liblapack-dev 
    libxml2-dev 
    libxslt-dev 
    libarmadillo-dev 
    libace-dev 
    python-h5py 
    python-matplotlib 
    python-libxml2 
    gcc-multilib 
    python-psutil 
    libgtest-dev 
    nvidia-cuda-toolkit 
    libplplot-dev 

# 3. Install Ismrmrd
    git clone https://github.com/CCPPETMR/ismrmrd.git
    cd ismrmrd/
    mkdir build
    cd build
    cmake ../
    make
    sudo make install

The last command will install the library in /usr/local/.

# 4. Install Gadgetron
    git clone https://github.com/CCPPETMR/gadgetron.git

    cd gadgetron/
    mkdir build
    cd build
    cmake ../
    make
    sudo make install

The last command will install the library in /usr/local/.

# 5. Set Ismrmrd and Gadgetron pathnames
    export GADGETRON_HOME=/usr/local
    export ISMRMRD_HOME=/usr/local
    export PATH=$PATH:$GADGETRON_HOME/bin:$ISMRMRD_HOME/bin
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$GADGETRON_HOME/lib:$ISMRMRD_HOME/lib

Rename the example configuration file $GADGETRON_HOME/share/gadgetron/config/gadgetron.xml.example to $GADGETRON_HOME/share/gadgetron/config/gadgetron.xml

# 6. Install Ismrmrd-python-tools
    git clone https://github.com/ismrmrd/ismrmrd-python-tools.git
    cd ismrmrd-python-tools/
    sudo python setup.py install


# 7. Install SIRF-SuperBuild
Ensure the correct cmake version is installed

    wget https://cmake.org/files/v3.7/cmake-3.7.2-Linux-x86_64.sh
    sudo mkdir /opt/cmake
    sudo bash cmake-3.7.2-Linux-x86_64.sh --prefix=/opt/cmake
    export PATH=/opt/cmake/bin:$PATH

    git clone https://github.com/CCPPETMR/SIRF-SuperBuild
    cd SIRF-SuperBuild/
    cmake .
    make

# 8. Set SIRF pathnames
    export PYTHONPATH=$PYTHONPATH:~/Documents/devel/SIRF-SuperBuild/INSTALL/python
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:~/Documents/devel/SIRF-SuperBuild/INSTALL/lib
    export SIRF_PATH=~/Documents/devel/SIRF-SuperBuild/SIRF/

# 9. Open a terminal and start Gadgetron
    gadgetron

# 10. Run Python examples for MR and PET image reconstructions
    cd  ~/Documents/devel/SIRF-SuperBuild/SIRF/examples/Python/MR
    run python fully_sampled_recon.py 

    cd ~/Documents/devel/SIRF-SuperBuild/SIRF/examples/Python/PET
    python osem_reconstruction.py
