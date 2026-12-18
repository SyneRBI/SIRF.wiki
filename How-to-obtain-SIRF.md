# How to get SIRF
We provide several different ways to install SIRF and 1 way to run it in the cloud, all with different advantages. They are roughly ordered from "user only" to "developer".

Note that the distributions below also give you access to [STIR](https://stir.sourceforge.net/), although sometimes a bit more work is needed for full STIR functionality.

## Running in GitHub Codespaces
You can run the SIRF-Exercises directly in the cloud without any set-up, if you have a GitHub account, see
the [SIRF-Exercises documentation](https://github.com/SyneRBI/SIRF-Exercises/blob/master/DocForParticipants.md#using-github-codespaces).

Note that GitHub Codespaces are a great way to explore, but free for limited usage only.

## A Docker container
[Docker](https://en.wikipedia.org/wiki/Docker_(software)) provides light-weight containers,
more integrated with your own OS.
* Using a Python IDE is possible depending on your host OS, preferred IDE, and whether you need the IDE installed in the host, in the container, or both.
* See [SIRF using Docker](https://github.com/SyneRBI/SIRF-SuperBuild/tree/master/docker/README.md) for more information, including installation instructions.

## A Virtual Machine
**Note**: our VM is currently out-of-date. Hopefully we will be able to upload a new one soon.

A [VM](https://en.wikipedia.org/wiki/Virtual_machine) for VirtualBox running Ubuntu with everything pre-installed.
* [Download/install/usage information](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/VirtualBox/documentation/README.md)

## Conda
Available for CPU, CUDA 12/13, and Linux/Windows/Mac. Problems? [Report issues here](https://github.com/SyneRBI/SIRF-SuperBuild/issues/1050).

We recommend installing [Miniforge](https://conda-forge.org/download/), but Anaconda, mamba etc should all work. Of course, you will want to install SIRF in a [conda environment](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html).

dependency | `-c` channel
--|--
`synerbi/label/dev::sirf` | `synerbi`
[`stir`](https://github.com/UCL/STIR/wiki/Installing-STIR-with-conda) | `conda-forge`
**————— optional —————** |
[`sirf-data`](https://github.com/SyneRBI/SIRF_data) | `synerbi`
[`sirf-contrib`](https://github.com/SyneRBI/SIRF-Contribs) | `synerbi`
[`sirf-exercises`](https://github.com/SyneRBI/SIRF-Exercises) | `synerbi`
[`ccpi/label/dev::cil`](https://github.com/TomographicImaging/CIL/#conda) | `ccpi`
[`ccpi-regulariser`](https://github.com/TomographicImaging/CCPi-Regularisation-Toolkit#installation) (requires CUDA GPU) | `ccpi`
[`pet-rd-tools`](https://github.com/conda-forge/pet-rd-tools-feedstock/) | `conda-forge`
[`ismrmrd`, `siemens_to_ismrmrd`, etc](https://github.com/SyneRBI/abandonware-feedstocks) | `synerbi`
[`tomophantom`](https://dkazanc.github.io/TomoPhantom/howto/installation.html) | `httomo`
[`gadgetron`](https://github.com/SyneRBI/gadgetron/blob/synerbi/conda/recipe.yaml) | `synerbi`


e.g. for SIRF & CIL:

```sh
conda create -n sirfenv -c conda-forge -c ccpi -c synerbi synerbi/label/dev::sirf ccpi/label/dev::cil
```
(as usual, you will likely want to add `matplotlib` and any other packages that you need to the line above).

We will drop the `*/label/dev::` prefixes once enough people confirm that the packages are stable.

## Devcontainer and Visual Studio Code
A [devcontainer](https://code.visualstudio.com/docs/devcontainers/containers) allows code development in an isolated environment.
* [usage information](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/README.md#running-sirf-in-a-devcontainer)

## Building the software yourself
This will give you the most flexibility and best performance, but needs more work to get you going. Only try this if you know what you are doing...
* [[Installation instructions ]]
* [[Rebuilding after upgrades ]]
