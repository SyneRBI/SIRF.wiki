# Known problems with system configurations

Cross-platform development of software that relies on many other packages is challenging. Many of the packages are built with [CMake](http://cmake.org/) and test for dependencies and their versions. However, those tests are not always up-to-date or sufficient. We try to help by providing the [SIRF-SuperBuild](https://github.com/CCPPETMR/SIRF-SuperBuild/). It tests a few other dependencies and allows you to build certain packages yourself. Nevertheless, there are some cases where all this isn't sufficient. This page is constructed to list a few cases with known problems that we're unlikely to fix.

## Ubuntu 14.04.5 LTS ACE with gcc-7 or later

System version is ace-6.0.3. Using a recent gcc gives an error when compiling Gadgetron
```
/usr/include/ace/TSS_T.cpp:357:39: error: no matching function for call to
ACE_Thread::keycreate(ACE_thread_key_t*, void (*)(void*), void*)(void *) this);
```
see [an example Travis log](https://api.travis-ci.org/v3/job/465480691/log.txt). This is likely due to the fact that the ACE configuration files don't know about this compiler yet. A probably related message on compiling ACE 6.1 and later with gcc-8.1 [is here](https://stackoverflow.com/questions/51156629/compiling-error-with-ace-lib-on-slackware-14-2-64-bit).

You could try to build ACE yourself (`USE_SYSTEM_ACE=OFF`) and update this page.

