# Overview
This page documents how to build SIRF from source.
See [[ this page | How-to-obtain-SIRF]] for alternative (and easier) ways to get SIRF.

A strength of SIRF is that it uses the expertise of other well-developed Open Source packages for medical image reconstruction. A downside is that these external packages and their dependencies need to be installed. We developed the [SuperBuild](https://github.com/SyneRBI/SIRF-SuperBuild) to help with that.

# Using the SIRF SuperBuild

Follow the instructions in its [README](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/README.md). The SuperBuild has been **tested on Linux and MacOS**. Work is in progress for the Windows platform.

This wiki contains specifics for installing prerequisites etc:
- [Ubuntu](SIRF-SuperBuild-Ubuntu)
- [MacOS](SIRF-SuperBuild-on-MacOS)
- [Installing dependencies with Conda](Building-SIRF-and-CIL-with-conda)
- [Known problems with system configurations](Known-problems-with-system-configurations)

Please also check our pages with instructions for [SIRF and MATLAB](SIRF-and-MATLAB), and 
[SIRF and Python](SIRF-and-Python).

# Alternative manual installation of dependencies and SIRF
This is ***not recommended***. Only do this if you have experience with building several software packages.
You can find more (outdated) information on [Step by step building of dependencies and SIRF](Step-by-step-building-of-dependencies-and-SIRF-(outdated)).
