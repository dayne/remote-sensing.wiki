# Normalized Difference Vegetation Index

[wikipedia](http://en.wikipedia.org/wiki/Normalized_Difference_Vegetation_Index) 

> NDVI = (NIR - VIS) / (NIR + VIS) 

* [[MODIS]] : b1 (red) and b2 (NIR) - 250m spectral resolution.
* [[Landsat]] [[ETM+]] : b3 (red) and b4 (NIR) - 30m spectral resolution
* [[AVHRR]] : b1 (vis) and b2 (red/NIR) - 1.1 km spectral resolution
* [[SPOT5]] : b2 (red) and b3 (NIR) - 10m spectral resolution

# Overview

standardized method for comparing vegetation greenness between images with Red and NIR bands.  Values range from -1.0 to 1.0 but the vegetation typically ranges from 0.1 to 0.7.  Snow and clouds will cause values near zero.

[[GINA]] offers a few different [NDVI datasets via WCS](http://docs.gina.alaska.edu/ndvi/) such as eMODIS NDVI weekly composites and AVHRR biweekly and weekly composites. 