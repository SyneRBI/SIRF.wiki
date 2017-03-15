MATLAB and Python demo files are provided. Matlab demos will provide improved graphical output if the user has the MATLAB Image Processing Toolbox installed. 

All MR demo files currently use Gadgetron behind-the-scenes as the reconstruction engine, however the demos located in the folders named "MR" (with no "Gadgetron" in the name) hide this from the user and in principle could use a different engine in the future. The folders are:

    SIRF/examples/Matlab/MR
    SIRF/examples/Matlab/MR/Gadgetron
    SIRF/examples/Python/MR
    SIRF/examples/Python/MR/Gadgetron

For MATLAB, the demo and code folders need to be on your MATLAB path. Assuming there is an environment variable set called "HOME" you can modify the MATLAB path as follows:
  
    addpath( fullfile( getenv('HOME'), 'SIRF', 'src', 'common')) ;
    addpath( fullfile( getenv('HOME'), 'SIRF', 'src', 'iUtilities')) ;
    addpath( fullfile( getenv('HOME'), 'SIRF', 'src', 'xGadgetron', 'mGadgetron')) ;
    addpath( fullfile( getenv('HOME'), 'SIRF', 'examples', 'Matlab' , 'MR')) ;
    addpath( fullfile( getenv('HOME'), 'SIRF', 'examples', 'Matlab' , 'MR', 'Gadgetron' )) ;

    
Most demos make explicit use of gadgets from the Gadgetron, but this is hidden from the user in `grappa_basic` and `fully_sampled_recon`.

### GRAPPA Undersampled reconstructions
`gen_us_data.m`  (requires `add_noise.m`)
Matlab function to create an ISMRMRD HDF5 data file simulating a GRAPPA undersampled acquisition.

`grappa_and_steepest_descent.m` Demo showing use of functionality for getting coil sensitivity maps and setting an acquisition model.

`grappa_basic.m` & `grappa_basic.py`
Demo showing basic reconstruction of data acquired with GRAPPA undersampling. No explicit gadgets mentioned.

`grappa_detail.m` & `grappa_detail.py`
Similar to `grappa_basic.m` or `grappa_detail.py` but with more annotations in code, output of g-factors and explicit mention of Gadgets.

### Fully Sampled Data Reconstructions
`fully_samp_basic.m`
Demo showing reconstruction of fully sampled MR data. Includes info on example data sets.

`fully_sampled_recon.m` 
Alternative Matlab demo for recon of fully sampled data. 

`fully_sampled_recon_single_chain.m` & `fully_sampled_recon_single_chain.py`
Demo with data procssing and recon in a single gadget chain

`fully_sampled_recon_single_chain_short.py`  Python demo that uses one gadget and a gadget set to perform the complete reconstruction.

`fully_sampled_recon_threee_chains.m` & `fully_sampled_recon_threee_chains.py`
Demo showing the data reading and reconstruction process split into 3 separate Gadgetron chains with data interaction (filtering applied) between the chains.


### Other
`acquisitions_handling.m` Gives a flavour of methods for accessing and manipulating data.

`coil_sensitivity_maps.py`
Python only. Demonstrates methods for calculating coil sensitivity maps.

