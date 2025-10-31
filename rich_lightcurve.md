If you want to query a LC from the database (most likely for down stream characterization computations or for data releases) what is the schema of what is returned? 

# Schema

## Metadata

The PIT database will do its best to fill in all these parameters. If something is not known a value of 

**Note: the use of {...} in the meta data is a placeholder for software names, such as scone and parsnip.**

* provenance_id (UUID)
* object_id (UUID)
* name (string) -- (it's not clear this will be defined) 
* ra
* ra_err
* dec
* dec_err
* local_surface_brightness{_band} # phrosty via aperture. Campari via modeled scene.
* redshift # there is not one, which are we tracking?
* redshift_err
* redshift_source # spec, photo-z, sn, host
* class
* prob_Ia_{classifier}
* summary stats of things like mjd, peak flux, ...

## Data

**Note: the use of {...} in the data is to indicate a second column (named as the key with the brackets stripped), for the error of the previous column.**

(key, unit, type)
* mjd, ---, float
* band, ---, string
* flux{_err} DN/s
* zpt
* NEA, pixels², float
* sky_rns, DN/s, float  # all backgrounds, except no galaxy noise.
* pointing, ---, int/string # should be the same for every snapshot, not every visit. (So ~15,000 values not 150)
* sca, ---, int
* pix_x, ---, int or float
* pix_y, ---, int or float

# In memory

* astropy.table using data and table level .info

# Questions

* Is there a way to package many light curves into one file?