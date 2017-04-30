# Release notes

### 2017-05-01

## Release of Irena 2.64 and Nika 1.77, Indra 1.92
### ALL 
Created new GH repo for manuals and created web site for the users: http://saxs-igorcodedocs.readthedocs.io/ . The site contains port of current manuals version - released version 1.1.0 of the web based manuals as stable and they now contain index and all prior information. This is now main location for these manuals. 

### Irena 
* Made Igor 7 compatible ONLY. Thanks to GeneralProcedures changes will not work on Igor 6. 
* Added buttons with links to web based manual pages to each tool.
* Monthly version check - using Github IgorInstallerCofing.xml to read the latest release version info. 
* Fixed more slow debugging calls, most tools should see improvement in speed, thanks to speedup of data selection functions used by practically every tool. 
* Optimized slit smearing function, slit smearing the data should be up to 6x faster. All packages working with slit smeared data should be faster. Especially fitting of slit smeared data. 
* Unified fit - removed requirement that modeled Qmax is larger than 3*slit length for slit smeared data. Qmax for modeling and fitting now can be anything reasonable. Data are silently extended, modeled, smeared, and truncated, same method as Modeling II. 
* Size distribution - removed requirement that modeled Qmax is larger than 3*slit length for slit smeared data. Qmax for modeling now can be anything reasonable. Data are silently extended, modeled, smeared, and truncated, same method as Modeling II. 
* Size distribution - Optimized speed (~2x improvement). Removed limitation that Qmax > 3*slit length for slit smeared data.
* Size distribution - fixed bug introduced in MaximumEntropy
* Data merging - added name modifier string and defaulted to new folder name even for QRS name systems. 
* Completely removed Modeling I - about 2k lines of code. Moved code where needed and removed about 3 ipf files from loading. 

### Nika 
* Made Igor 7 compatible ONLY. Thanks to GeneralProcedures changes will not work on Igor 6. 
* Monthly version check - using Github IgorInstallerCofing.xml to read the latest release version info. 
* Added buttons with links to web based manual pages to each tool.

### Indra
* Igor 7 required now. 

## 2017-02-22, Irena 2.62, Nika 1.75, and Indra 1.90
### Irena
* Updated manual
* Modified Nexus support, added new library to use it. 
* Moved some common functions to IN2G_GeneralProcedures
* Fix to QRS names which failed on names containing string “spec” in the name. 
* Added checkbox for slit smeared/desmeared USAXS data in Merge 2 data sets tool. 
* Small-angle diffraction - when user selects “oversample” the parameters for peaks (d, q, width) are now calculated at 5x higher resolution than measured Q points. 
* Desmearing - propagate dQ and if does not exist, create dQ based on points distance. 
* Pair Distance Distribution - changed Matrix solving method since the one used was deprecated by Igor 7. 
* Plotting tool - added ability to add top 2pi/Q linked axis. Using Transform axis package from Igor Pro. Added few new styles and modified existing settings. Fixed Gizmo for Igor 7 which stopped working due to Gizmo function syntax changes. 
* WAXS - removed LaueGo capability and added import of PDF-4+ xml files. Fixed help file. 
* Modeling II - if you hold any modifier key (shift/ctrl/opt/alt…) while clicking on parameters change arrows, the step for next step is set 10x smaller. This enables making small changes to the values. Just keep holding the modifier key, first step is still large, subsequent are small. 
* Size distribution - fixed Regularization for Igor 7, modified trust ranges which were using wrong logic. Now large size is estimated 2pi/Q while small size pi/Q.  
* Fixed slow down caused by debugging messages function

### Nika
* Fixed old bug where Sample Thickness was not converted to cm before use. This means that prior experiments with calibration constants need to have calibration constant also scaled by factor of 10 to compensate. Added warning to Panel version check. 
* Modified Nexus support, added new library to use it. Major revision of Nexus import and export of data. 
* Moved some common functions to IN2G_GeneralProcedures
* Removed Utility_JZT from distribution, not needed and causing conflict with JZT package.
* Updated manual. 
* Fixed slow down caused by debugging messages function

### Indra
* Modified Nexus support, added new library to use it. 
* Removed Utility_JZT from distribution, not needed and causing conflict with JZT package. `
* Added OverRideSampleThickness where user can set new sample thickness for range of samples. Set to 0 to ignore. 
* Added Live processing of data same as Nika has.
* Fixed internal bug which caused problems when dark current on UPD was measured too high. 
* Added overwrite for Dark current 5 
* Added overwrite for sample thickness
* Fixed slow down caused by debugging messages function.
* Fixed up readme and reorganized menu to make it easier to find important items.  


