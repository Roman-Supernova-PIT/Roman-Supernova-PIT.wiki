What is the output of the photometry codes/how will it be saved on disk?

# Schema

## Database table

(This is just for backend information.)

* id — UUID, id of the lightcurve
* provenance_id — UUID, the provenance of the lightcurve
* diaobject_id — UUID, the id of the object this is a lightcurve for
* diaobject_position_id — UUID, the id of the improved position used for this lightcurve
* band — string, the band
* filepath — string, the filepath relative to the configuredbase lightcurve path
* created_at — timestamp, when the database record was created


## Metadata

**Stored in memory as a dict**

**Written to disk as the metadata of a parquet file**

The following are required fields.  There may be additional fields to this.

**Note: the use of {...} in the meta data is a placeholder for software names, such as scone and parsnip.**

* provenance_id (UUID or None)  # None means it's not in the SNPIT internal database
* diaobject_id (UUID)  # None means the object is not in the SNPIT internal database
* diaobject_position_id (UUID or None)   # None means it was taken from the diaobject table
* iau_name (string or None)
* band (string)
* ra
* ra_err # May be None if errors aren't available
* dec
* dec_err # May be None if errors aren't available
* ra_dec_covar  # May be None if errors aren't available
* local_surface_brightness{_band} # For the host galaxy, not including sky. Included for all bands available, no guarantees. Calculation depends on lightcurve software.


## Data

**Stored in memory as an Astropy QTable (cf: `snappl/lightcurve.py::Lightcurve`, the `lightcurve` property).**

**Written to disk as a parquet file.**

The following columns are _required_, and must come in this order.  There may be additional columns following these coloumns.

(key, unit, type)
* mjd, days, float
* flux, DN/s, float
* flux_err, DN/s, float
* zpt, ---, float            # AB magnitude m of object is m = -2.5 * log( flux ) + zpt
* NEA, pixels², float   # See below
* sky_rms, DN/s, float  # Background noise, all backgrounds (read noise, sky, etc.), but no galaxy background noise
* pointing, ---, int/string      # will eventually have a different name, we're using this temporarily (at least through Nov)
* sca, ---, int
* pix_x, ---, float   # x-position of SN on the detector (0-offset)
* pix_y, ---, float   # y-position of SN on the detector (0-offset)

## NEA

NEA means "Noise-Equivalent Area".  It's defined as the area of sky over which you must sum the noise (without weighting) in order to get the sky-noise contribution to PSF weighted photometry.  Mathematically:

NEA = ( Σ | PSF_i |² ) / Σ (PSF_i²) 

Nominally, this sum is supposed to be out to ∞, but in practice as long as you do it on a clip that has ~99%+ of the PSF flux, it's good enough.

https://arxiv.org/pdf/2506.04402

## Questions

* What would need to change between phrosty and campari?
* 
