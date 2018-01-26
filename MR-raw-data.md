# General notes
So far only MR image reconstruction using raw data from Siemens Biograph mMR PET-MR scanners is supported.

# Siemens mMR Biograph

## MR raw data export
The MR raw data (i.e. k-space data) is automatically saved on a Siemens scanner and can be exported using the “Twix” tool. After the MR measurement is successfully completed go to “Start” and select “Twix.exe” or open a command window and type “twix” and select “open”. 

This opens the “Twix” tool which lists all the currently available MR raw data. Select the appropriate file and then right click and select “Copy total raid file…”. Confirm and select folder where data shall be saved. For each scan one .dat file is exported which contains the MR raw data and the corresponding header information (i.e. scan and image reconstruction parameters).

## MR raw data conversion to ISMRMRD format
SIRF uses the ISMRMRD data format (<http://ismrmrd.github.io/>) for MR raw and image data. In order to convert the MR raw data exported from MR scanners converters are available for different vendors: <https://github.com/ismrmrd>

In order to convert MR raw data from a Siemens PET-MR scanner, install siemens_to_ismrmrd (<https://github.com/ismrmrd/siemens_to_ismrmrd>) and then use the following command:
 
    siemens_to_ismrmrd –f input_file.dat –o output_file.h5 

This will create one .h5 file which can then be used with SIRF for MR image reconstructions. For more details please see demo: fully_sampled_recon (.py) or (.m). 

If SIRF is installed via the SIRF-SuperBuild, siemens_to_ismrmrd is an optional installation (enabled via `BUILD_siemens_to_ismrmrd`). Please refer the the relevant wiki pages on the SIRF-SuperBuild for details and additional dependencies. 
