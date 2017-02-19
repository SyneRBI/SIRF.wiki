MATLAB and Python demo files are provided as described below. Demo files are located in `SIRF/src/xGadgetron/examples/Matlab` or `SIRF/src/xGadgetron/examples/Python`. Matlab files also need `ccp_libload.m` on your path (this is in the same folder as the demos).

`acquisitions_handling.m` Demonstrates some methods for accessing and manipulating data.

`coil_sensitivity_maps.py`
Python only. Demonstrates methods for calculating coil sensitivity maps.

`fully_samp_basic.m`
Demo showing reconstruction of fully sampled MR data. Includes info on example data sets.

`fully_sampled_recon.m` & `fully_sampled_recon.py`
Alternative demo for recon of fully sampled data.

`fully_sampled_recon_single_chain.m` & `fully_sampled_recon_single_chain.py`
Demo with data procssing and recon in a single chain

`fully_sampled_recon_threee_chains.m` & `fully_sampled_recon_threee_chains.py`
Demo showing the data reading and reconstruction process split into 3 separate Gadgetron chains with data interaction (filtering applied) between the chains.

`gen_us_data.m`  (requires `add_noise.m`)
Matlab function to simulate the ISMRMRD HDF5 data from a GRAPPA undersampled acquisition.

`grappa_basic.m` & `grappa_basic.py`
Demo showing basic reconstruction of data acquired with GRAPPA undersampling.

`grappa_detail.m` & `grappa_detail.py`
Similar to `grappa_basic.m` or `grappa_detail.py` but with more annotations in code, output of g-factors and explicit mention of Gadgets.