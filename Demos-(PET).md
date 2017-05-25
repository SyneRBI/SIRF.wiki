SIRF distribution comes with a set of demo scripts. Those covering SIRF PET functionality are located in folders 

    SIRF/examples/Matlab/PET
    SIRF/examples/Python/PET

# Basic level demos

Demos of this group help basic users to get started with SIRF: they show how to use SIRF with minimal user's effort. 

    osem_reconstruction.m and osem_reconstruction.py

These demos illustrate PET reconstruction by Ordered Subsets Expectation Minimization (OSEM) algorithm. They actually use the OSMAPOSL, an Ordered Subsets (OS) version of the One Step Late algorithm (OSL) from Green et al for Maximum a Posteriori (MAP) maximisation, see http://stir.sourceforge.net/documentation/doxy/html/classstir_1_1OSMAPOSLReconstruction.html. Here it is applied to Maximum Likelihood (ML) objective function, in which case it is equivalent to OSEM.

    ossps_reconstruction.py

This demo illustrates PET reconstruction by Ordered Subsets Separable Paraboloidal Surrogate reconstruction algorithm, see
http://stir.sourceforge.net/documentation/doxy/html/classstir_1_1OSSPSReconstruction.html.

# Advanced demos

Demos of this group are for users that are after greater involvement with the reconstruction process.

    user_osmaposl.m and user_osmaposl.py

These demos show how to use SIRF functionality in implementation of user's own reconstruction algorithm, using OSMAPOSL algorithm as an example.


Work in progress...