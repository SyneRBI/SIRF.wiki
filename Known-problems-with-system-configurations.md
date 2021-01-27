# Known problems with system configurations

Cross-platform development of software that relies on many other packages is challenging. Many of the packages are built with [CMake](http://cmake.org/) and test for dependencies and their versions. However, those tests are not always up-to-date or sufficient. We try to help by providing the [SIRF-SuperBuild](https://github.com/SyneRBI/SIRF-SuperBuild/). It tests a few other dependencies and allows you to build certain packages yourself. Nevertheless, there are some cases where all this isn't sufficient. This page is constructed to list a few cases with known problems that we're unlikely to fix.

## gcc-9 or later

Many dependencies still fail with gcc-9 [Jan 2021], see current status at [SIRF-Superbuild #413](https://github.com/SyneRBI/SIRF-SuperBuild/issues/413).
Unfortunately, Ubuntu 20.04 LTS and others use `gcc-9` as default. Use
```
sudo apt install g++-8
export CC=gcc-8
export CXX=g++-8
cmake ....
```
## Ubuntu 14.04.5 LTS ACE with gcc-7 or later

System version is ace-6.0.3. Using a recent gcc gives an error when compiling Gadgetron
```
/usr/include/ace/TSS_T.cpp:357:39: error: no matching function for call to
ACE_Thread::keycreate(ACE_thread_key_t*, void (*)(void*), void*)(void *) this);
```
Details are [here](https://github.com/SyneRBI/SIRF-SuperBuild/issues/169).

You could try to build ACE yourself (`USE_SYSTEM_ACE=OFF`) and update this page.

## OSX (or recent CLang) with Boost 1.65.1
You [might see](https://travis-ci.org/SyneRBI/SIRF-SuperBuild/jobs/465480605)
```
/Users/travis/build/SyneRBI/SIRF-SuperBuild/INSTALL/include/boost/random/uniform_on_sphere.hpp:229:37: error: no member named 'bind2nd' in namespace 'std'
                               std::bind2nd(std::multiplies<RealType>(), 1/sqrt(sqsum)));
```
This seems a bug in that version of Boost, which was fixed in 1.68 (probably earlier). More detail [here](https://github.com/SyneRBI/SIRF-SuperBuild/issues/170)

## OSX with brew HDF5 (9Dec2018)
CMake seems to fail detecting a hdf5 version, [more detail here](https://github.com/SyneRBI/SIRF-SuperBuild/issues/168). This could be a CMake 3.11 problem. It is solved by setting `USE_SYSTEM_HDF5=OFF`.