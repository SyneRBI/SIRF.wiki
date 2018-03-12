# How to get SIRF
We provide 3 different ways to install SIRF with different advantages
## A Virtual Machine
A [[VM | https://en.wikipedia.org/wiki/Virtual_machine]] running Ubuntu with everything pre-installed. Provides the Python interface to SIRF only currently.
* [[ CCP PETMR Virtual Machine information | https://github.com/CCPPETMR/CCPPETMR_VM/blob/master/README.md]]
* [[ Download information | http://www.ccppetmr.ac.uk/downloads]]
## A Docker container
[[Docker | https://en.wikipedia.org/wiki/Docker_(software)]] provides light-weight containers,
more integrated with your own OS. It is most useful on Linux and MacOSX,
although Windows installation is possible. 

Python-only. Note that this docker installation does not work if you want to use SIRF interactively from
a Python IDE.
* [[ SIRF using Docker | SIRF SuperBuild on Docker ]], including installation instructions
## Building the software yourself
This will give you the most flexibility and best performance, but needs more work to get you going.
It is currently the only way to install SIRF with MATLAB.
* [[Installation instructions | Installation-instructions]]
* [[Rebuilding after upgrades | Rebuilding-after-upgrades]]