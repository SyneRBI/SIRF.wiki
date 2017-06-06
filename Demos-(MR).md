MATLAB and Python demo files are provided. Matlab demos will provide improved graphical output if the user has the MATLAB Image Processing Toolbox installed. 

All MR demo files currently use Gadgetron behind-the-scenes as the reconstruction engine, however the demos located in the folders named "MR" (with no "Gadgetron" in the name) hide this from the user and in principle could use a different engine in the future. The folders are:

    SIRF/examples/Matlab/MR
    SIRF/examples/Matlab/MR/Gadgetron
    SIRF/examples/Python/MR
    SIRF/examples/Python/MR/Gadgetron

For MATLAB, the demo and code folders need to be on your MATLAB path. Assuming there is an environment variable set called "HOME" you can modify the MATLAB path as follows:
  
    addpath( fullfile( getenv('HOME'), 'SIRF', 'examples', 'Matlab' , 'MR')) ;
    addpath( fullfile( getenv('HOME'), 'SIRF', 'examples', 'Matlab' , 'MR', 'Gadgetron' )) ;

    
Although most demos make use of gadgets from the Gadgetron, this is hidden from the user in the 'MR' demos. Only demos in 'MR/Gadgetron' use gadgets explicitly.

### GRAPPA Undersampled reconstructions
`generate_undersampled_data.m`  (requires `add_noise.m`)
Matlab function to create an ISMRMRD HDF5 data file simulating a GRAPPA undersampled acquisition.

`grappa_and_steepest_descent.m` Demo showing use of functionality for getting coil sensitivity maps and setting an acquisition model.

`grappa_basic.m` & `grappa_basic.py`
Demo showing basic reconstruction of data acquired with GRAPPA undersampling. No explicit gadgets mentioned.

`Gadgetron/grappa_detail.m` & `Gadgetron/grappa_detail.py`
Similar to `grappa_basic.m` or `grappa_basic.py` but with more annotations in code, output of g-factors and explicit mention of Gadgets.

### Fully Sampled Data Reconstructions
`fully_sampled_recon.m` 
Alternative Matlab demo for recon of fully sampled data. 

`Gadgetron/fully_sampled_recon_single_chain.m` & `Gadgetron/fully_sampled_recon_single_chain.py`
Demo with data procssing and recon in a single gadget chain

`Gadgetron/fully_sampled_recon_three_chains.m` & `Gadgetron/fully_sampled_recon_three_chains.py`
Demo showing the data reading and reconstruction process split into 3 separate Gadgetron chains with data interaction (filtering applied) between the chains.


### Other
`using acquisition_data.m` & `using acquisition_data.py` show how to access and manipulate acquisition data.

`using acquisition_model.m` & `using acquisition_model.py` show how to generate simulated acquisition data and backproject it into image space.

`coil_sensitivity_maps.py`
Python only. Demonstrates methods for calculating coil sensitivity maps.

