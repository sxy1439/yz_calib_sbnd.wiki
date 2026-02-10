Welcome to the yz_calib_sbnd wiki!

Refer to `yz_median_planes_sce.C` if you want to obtain YZ non-uniformity correction after SCE correction, else use yz_median_planes.C for this correction without SCE correction.

**Note** : There's an offline shift of 4.2cm applied on Z-position in the YZ correction macro + dQ/dx macros. This is done temporarily as the input files by far has geometry bug where Z dimension needs to be updated, see this issue in sbndcode https://github.com/SBNSoftware/sbndcode/issues/741.       ---- [UPDATE (02/10/2026): This has been fixed and I've tried to comment out or remove this shift from all the macros, but please remove it if I missed it]

How to run the macro:

In src : 
```
make
export SBND_DATA_PATH=/cvmfs/sbnd.opensciencegrid.org/products/sbnd/sbnd_data/
export SBNDDATA_VERSION=v01_28_00
```
Last two exports are needed when you're running macros with SCE correction.
Do `make clean` and then `make` again if you've made any changes to `file_handling.*` macros.

Then, to run yz correction macro, you'd need input flag depending on which input you want to run. Refer to `openInputFile` in `src/file_handling.cpp` for all the options available. You can also modify it to add your list of files you want to run. Don't forget to `make clean` and then `make` afterwards.

So, to run with list of data dev files, in root:
```
.L yz_median_planes_sce.C
yz_median_planes_sce("doData_v10_14_02")
```
Thereafter, to get dQ/dx before and after correction, `dqdxHists_yzOnly_planes_sce.C` macro can be used, which takes the above flag + output of YZ macro as the inputs. Here's an example:

```
.L dqdxHists_yzOnly_planes_sce.C
dqdxHists_yzOnly_planes_sce("doData_v10_14_02", "../output_files/2026Janfallprod_maps/yz_data2025_v10_14_02.root")
```
To get the MC maps for inputs dataset corresponding to same version as data above (v10_14_02), use this flag - `doMC2025_v10_14_02`  
