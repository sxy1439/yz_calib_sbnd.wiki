Welcome to the yz_calib_sbnd wiki!

Refer to `yz_median_planes_sce.C` if you want to obtain YZ non-uniformity correction after SCE correction, else use yz_median_planes.C for this correction without SCE correction.

**Note** : There's an offline shift of 4.2cm applied on Z-position in the YZ correction macro + dQ/dx macros. This is done temporarily as the input files by far has geometry bug where Z dimension needs to be updated, see this issue in sbndcode https://github.com/SBNSoftware/sbndcode/issues/741.

How to run the macro:

In src : 
```
make
export SBND_DATA_PATH=/cvmfs/sbnd.opensciencegrid.org/products/sbnd/sbnd_data/
export SBNDDATA_VERSION=v01_28_00
```
