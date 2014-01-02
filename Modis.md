# Moderate-Resolution Imaging Spectroradiometer

main web links: [wikipedia](http://en.wikipedia.org/wiki/Moderate-Resolution_Imaging_Spectroradiometer) - [NASA](http://modis.gsfc.nasa.gov) - [NASA's MODIS specs](http://modis.gsfc.nasa.gov/about/specifications.php)

### Overview
On [[Terra]] and [[Aqua]] [[satellites]].  NASA's [MODIS specs](http://modis.gsfc.nasa.gov/about/specifications.php) page is pretty awesome but the highlights:

* whisk-broom sensor - 2330 km swathwidth
* 32 bands - highlights
 * 1-2: 250 m spatial res: band 1 (red .62 - .67µm) and band 2 (NIR .841 - .876µm) - Land/Clouds/Aerosols
 * 3-7: 500 m spatial res: 3 (blue .459 - .479µm) , 4 (yellow .545 - .565µm) , 5 (NIR 1.230 - 1.250µm)
 * 8-19: 1000 m spatial res: 8,9 ( blue ) 10, 11,12 (green) 13,14,15 (red) 17,18,19 (NIR)
 * 20-32: 1000 m spatial res: Mid Infrared from 3.66µm up to 14.385µm
* MODIS ATM solar irradiance curve - Comparison of EMR from Sun incident at top of atmosphere and from Earth surface
 * http://upload.wikimedia.org/wikipedia/commons/5/5e/MODIS_ATM_solar_irradiance.jpg
* Deliveries:
 * level 1 swath available from [[GINA]]
 * Granules: NASA breaks up into 5 minute granules for download: 2330km by 2040km - 288 granules acquired in a day.
 * MODIS tile format : 1200km x 1200km non-overlapping in MODIS equal area sinusoidal projection centered on 0 lat 0 lon.
  * extreme distortion in shape and area for Alaskan users
* [differences between Terra and Aqua (from NSIDC's perspective)](http://nsidc.org/data/modis/terra_aqua_differences/index.html)

### Notes:

[[NDVI]] from MODIS from red (b1) and NIR (b2):

> (b2 - b1) / (b2 + b2)

This means MODIS derived [[NDVI]] is 250 resolution [source](http://www.pecad.fas.usda.gov/cropexplorer/modis_summary/modis_description.cfm?regionid=us&mtitle=Terra%20NDVI) - [confirmed](http://www.glcf.umd.edu/data/ndvi/description.shtml)

The [NASA direct readout](http://directreadout.sci.gsfc.nasa.gov/) people provide some useful tools for processing raw MODIS data.

### Processing MODIS:

* [CREFL](http://directreadout.sci.gsfc.nasa.gov/index.cfm?section=home&page=news2010#12/9/2010) - Corrected Reflectance
 * useful tool for atmospheric correction

### Image Highlights

* http://imgur.com/gallery/7g8SuN2 - MODIS Thermal of Bering Straights