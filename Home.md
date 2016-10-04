# AATSR Ungridding Operator

This is an adaption (port) by Phil Beavis of the GBT-UBT-Tool v1.6 by Alasdhair Beaton, published in 2015 at https://github.com/Telespazio-VEGA-UK/GBT-UBT-Tool . Please refer to the original documentation there; also the AATSR Expert Support Laboratory Technical Note: Instrument Pixel Co-ordinates and Measurement Times from AATSR Products, Andrew R. Birks, March 2010, available at  https://earth.esa.int/pub/ESA_DOC/ENVISAT/AATSR/Instrument_Pixel_Coordinates_and_Measurement_Time.pdf

Advanced Along-Track Scanning Radiometer (AATSR) produces a Top of Atmosphere (TOA) Level 1B product of gridded brightness temperature and reflectance in multiple bands. The product represents a whole orbit, ascending at night, descending in daytime and ascending again at night. These products have been processed and archived in Envisat (*.N1) format. However the original low level data for latitude, longitude and acquisition time was not retained explicitly in the product.

> “Because of the conical scanning geometry of the AATSR instrument, measured AATSR instrument pixels lie on a  series  of  curves  defined by the intersection of the scan cone with the surface of the Earth. In order to present the  data  on  a  rectangular  grid,  AATSR  Level  1B processing includes a regridding stage in which the measured instrument  pixels  are  relocated  by  migrating  each  one  to  a  nearby  image  position.  The  image  pixel  positions form a quasi-Cartesian grid centred on the satellite ground track.” (Birks)

This AATSR Ungridding Operator is implemented as AatsrUngiddingOp, a specialised type of PixelOperator. The SNAP environment effectively replaces the processing management and product read-write functionality. The new Operator achieved a 40% net reduction in source code compared to the GBT-UBT-Tool.

![Processing Parameters Dialog](https://github.com/senbox-org/snap-regridding/blob/master/ProcessingParametersDialog.png)

Some advanced features of the GBT-UBT-Tool have been omitted:
* Options to trim and subset the product were not included as these would change the product size and are available elsewhere. 
* The optional orthorectification using DEM file requires additional orbit propagation libraries and for simplicity is not included in the new Operator. 
* The instrument Field of View (FOV) bands was implemented as an option, but the code (method 3) could not be ported due to difficulties with JAI libraries. The two alternative methods were tried but the results appeared suspect. Therefore the FOV parameters have been hidden altogether from the user interface.
* No other changes were (knowingly) made to algorithm.

Testing revealed two issues:
 
1.  The new bands appear to be shifted down in the y direction (y --> y+1); this behaviour is also present in the GBT-UBT-Tool. It could be a minor bug in the original algorithm. It was not possible to address this in the time available, so it should be noted as a **known Issue**.

2. In the SNAP desktop viewer, the new bands and the image bands were displayed in opposite East-West sense, i.e. pixels reversed in the x direction (x --> 511-x). It is not clear at this stage how this discrepancy arises. It could be inherent in SNAP or in the GBT-UBT-Tool code or a mismatch between them in the way the PixelOperator is used. In any case, a workaround has been implemented as an optional processing parameter, to manually flip the product, assuming a standard product width of 512 pixels. This is enabled by default, so now the new product **appears correctly** as expected when viewed in SNAP.

Notes and test report ALTS.REP.032 available on request from Telespazio VEGA UK Ltd. Further testing and evaluation by expert users would be welcome.
 
The source code was published on 4 October 2016 at: https://github.com/senbox-org/snap-regridding
