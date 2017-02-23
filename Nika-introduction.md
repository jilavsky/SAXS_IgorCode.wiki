# Nika package capabilities

Main Nika page http://usaxs.xray.aps.anl.gov/staff/ilavsky/nika.html

Nika package has been developed to convert 2D (area detector data) to 1D intensity "lineouts". While its main application is for small-angle scattering, Nika can handle data for wide-angle scattering (WAXS, powder diffraction,...) as well as grazing incidence SAXS/WAXS. 

Nika can import wide range of image formats (about 20) used by scientific detectors. It is relatively easy to extend Nika to read custom data format either using Nika binary reader or by writing custom Igor function. 

As part of the processing data can be corrected for transmission, normalized for time or incident flux, background and dark field can be subtracted and data can be calibrated by calibration constant. Lineouts can be either circular average, sector average, vertical or horizontal line, ellipsoid around the beam center or even arbitrary line on the detector. Nika will estimate intensity uncertainties and _q_ resolution based on detector pixel size, beam size and, if used, also q-binning. Nika can generate data with x-axis being either scattering vector _q_, two theta, or d spacing, using either linear spacing (suitable for diffraction data ) or log spacing (suitable for small angler scattering data).

Resulting normalized, subtracted and calibrated data can be exported as 2D data in Nexus files and in 1D data either in Nexus files or in ASCII files. Or the data can be used directly by Irena package from this depository.   

Nika contains separate tools to perform specific smaller tasks:
Geometry calibration of the instruments (using diffraction standards such as Ag Behenate, LaB6, Si, etc.)
Mask design
Flat field correction
