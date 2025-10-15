What is the output of the photometry codes/how will it be saved on disk?

# Schema

## Metadata

**Note: the use of {...} in the meta data is a placeholder for software names, such as scone and parsnip.**

* provenance_id (UUID)
* diaobject_id (UUID)
* iau_name (string)
* ra
* ra_err
* dec
* dec_err
* local_surface_brightness{_band} # phrosty via aperture. Campari via modeled scene.


## Data

**Note: the use of {...} in the data is to indicate a second column (named as the key with the brackets stripped), for the error of the previous column.**

(key, unit, type)
* mjd, ---, float
* band, ---, string
* flux{_err} DN/s
* zpt
* NEA, pixels, float
* sky_background, DN/s or DN^2/s^2, float  # all backgrounds, except no galaxy noise.
* vist_id, ---, int/string # should be the same for every snapshot, not every visit. (So ~15,000 values not 150)
* detector, ---, int
* pix_x, ---, int or float
* pix_y, ---, int or float


## Questions

* What would need to change between phrosty and campari?
* 
