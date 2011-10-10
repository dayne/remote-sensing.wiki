# SPOT5
 
Launched in 2002.  It is the fifth in the SPOT [[satellites]] series.  It has the SPOT5 HRG and SPOT5 HRS [[sensors]] on board.

* [satimaingcorp's spot5 specs page](http://www.satimagingcorp.com/satellite-sensors/spot-5.html) -all the relavant details on one page.
* [wikipedia's SPOT satellite](http://en.wikipedia.org/wiki/SPOT_(satellite))

## HRG sensor

The primary work horse for imaging with SPOT5 it provides the following bands:

* 2.5m PAN:
 * 480-710 nm
* 10m MultiSpectral 
 * Green: 500-590 nm
 * Red: 610-680 nm
 * Near IR: 780-890 nm
* 20m Shortwave IR
 * 1,580-1,750 nm

The lack of a blue band means you can not create natural color imagery from SPOT5 data.  You have to generate psuedo-natural color imagery.  The PixelFactory application is able to create a blue band by doing voodoo involving the PAN band that include the blue wavelengths.

## HRS sensor

The HRS sensor is a panchromatic imagery that points forward and backward allowing stereopair collection which in turn can be used to make the SPOT DEM product.  The SPOT DEM has a post spacing of about 20m.  Making it much better than most of the DEM data available for Alaska users (USGS NED 2 arc second ~ 60m postings).   This DEM is has been used widely as a void filler for the [[SRTM]] project.
