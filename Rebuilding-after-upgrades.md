You may need to re-build if things go wrong during installation, after an operating system upgrade, or when newer versions become available. It can be difficult to know what shortcuts are safe when re-building and it can overall be faster to start from the beginning. General tips include:
* Finish any OS updates first.
* Update from the Git repositories.
* Remove your old `install` directory, or at least `install/include/`. (This is due to https://github.com/SyneRBI/SIRF/issues/659)
* If a repository has not changed, you don't need to update from it, but you probably should clear the build folder and redo the `cmake` and `make` (because libraries that it uses might have changed).
* For Mac OS users using `brew`, run `brew update` then run `brew doctor` and act on its suggestions if necessary. For the ISMRMRD and Gadgetron dependencies that were installed using `brew`, you can use `brew upgrade` instead of `brew install` to update.
* Empty the `build` directories for the various stages to force a proper re-build. Otherwise, not all changes and dependencies may be detected, leading later to inconsistencies. 

### Rebuild with new versions of dependencies

When you want to rebuild SIRF using a different version of a dependency you must:

  1. modify the `version_config.cmake` to match the version you want
  2.  issue `cmake` forcing it to [remove cached variables](https://cmake.org/cmake/help/v3.7/manual/cmake.1.html#options) using `-U<variable_name>`


For instance, the following is the command used in the creation of the VM:
```
cmake ../SIRF-SuperBuild -DCMAKE_INSTALL_PREFIX=${SIRF_INSTALL_PATH} -USIRF_URL -USIRF_TAG -USTIR_URL -USTIR_TAG -UGadgetron_URL -UGadgetron_TAG -UISMRMRD_URL -UISMRMRD_TAG -DUSE_SYSTEM_SWIG=On -DUSE_SYSTEM_Boost=On -DUSE_SYSTEM_Armadillo=On -DUSE_SYSTEM_FFTW3=On -DUSE_SYSTEM_HDF5=ON
```

### Upgrading Boost versions
Generally, if you have upgraded your version of boost, you will need to rebuild all of your SIRF/SIRF-Superbuild. If this is still causing problems, you may find it easiest to simply create a new binary directory and start afresh from there.