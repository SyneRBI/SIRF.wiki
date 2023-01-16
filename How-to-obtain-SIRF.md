# How to get SIRF
We provide 3 different ways to install SIRF with different advantages

## A Virtual Machine
A [VM](https://en.wikipedia.org/wiki/Virtual_machine) running Ubuntu with everything pre-installed.
* Python-only
* [Download/install/usage information](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/VirtualBox/documentation/README.md)

## A Docker container
[Docker](https://en.wikipedia.org/wiki/Docker_(software)) provides light-weight containers,
more integrated with your own OS.
* Python-only
* Most useful on Linux and MacOSX, though Windows installation is possible (depending on Windows version and if graphical interactivity is required, setting up X11 or VNC)
* Using a Python IDE is possible depending on your host OS, preferred IDE, and whether you need the IDE installed in the host, in the container, or both.
* See [SIRF using Docker](https://github.com/SyneRBI/SIRF-SuperBuild/tree/master/docker/README.md) for more information, including installation instructions.
* David Atkinson's [SIRF/CIL Docker on Mac video](https://mediacentral.ucl.ac.uk/Player/C1eAhHAi) and [PowerPoint file](https://mediacentral.ucl.ac.uk/assoc_files/C1eAhHAi_0.pptx?token=16abhFB8) (also useful for non-MacOS users)


## Building the software yourself
This will give you the most flexibility and best performance, but needs more work to get you going.
* Currently the only way to install SIRF with MATLAB.
* [[Installation instructions ]]
* [[Rebuilding after upgrades ]]

## Conda
* coming soon
