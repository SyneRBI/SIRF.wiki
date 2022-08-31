The SIRF root folder (`$SIRF_PATH`) has subfolders with examples that contain Matlab and Python scripts demonstrating how to use SIRF for PET and MR reconstruction. Note however that we recommend that you start with the Jupyter notebooks from the [SIRF Exercises](https://github.com/SyneRBI/SIRF-Exercises/blob/master/README.md)

The structure of the examples subfolder is as follows:

    examples
        Matlab
            MR
                Gadgetron
            PET
            PETMR
            Registration
        Python
            MR
                Gadgetron
            PET
                interactive
            PETMR
            Registration

The contents of subfolders named MR are described [here](https://github.com/SyneRBI/SIRF/tree/readme-update/examples/Python/MR)<!--(https://github.com/SyneRBI/SIRF/wiki/Examples-(MR))--> and the contents of PET folders [here](https://github.com/SyneRBI/SIRF/tree/readme-update/examples/Python/PET)<!--(https://github.com/SyneRBI/SIRF/wiki/Examples-(PET))-->.

Synergistic PET-MR reconstruction has not yet been implemented in SIRF, for now we just provide simplistic scripts in PETMR subfolders showing how we envisage the syntax of the simultaneous use of PET an MR functionality of SIRF.

## Environment variables

Environment variables for correct setup of SIRF are sourced from the [`env_sirf.sh`](https://github.com/SyneRBI/SIRF-SuperBuild/blob/master/env_sirf.sh.in) file (on Unix). 

### Examples data path
The resolution order for the examples data path is:

1. in the directory pointed by `${SIRF_DATA_PATH}` if it sis set by the user externally
1. in the `${SIRF_INSTALL_PATH}/share/SIRF-<version_major>.<version_minor>`