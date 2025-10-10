We need a way to pass light curves between different parts of our pipeline.

# Schema

## Metadata

The PIT database will do its best to fill in all these parameters. If something is not known a value of 

**Note: the use of {...} in the meta data is a placeholder for software names, such as scone and parsnip.**

* provenance_id (UUID)
* object_id (UUID)
* name (string) -- (it's not clear this will be defined) 
* ra
* dec
* redshift
* class
* prob_Ia_{classifier}

## Data

**Note: the use of {...} in the data is to indicate a second column (named as the key with the brackets stripped), for the error of the previous column.**

(key, unit, type)
* mjd, ---, float
* band, ---, string
* flux{_err} DN/s
* zpt

# On disk

parquet

# In memory

astropy.table using data and table level .info


----

Notes on what would be in the "catalog of transients" file/database view.

Repeat info:
* name
* ra
* dec
* redshift
* class
* prob_Ia_{classifier}

Additional info:
* x1{_err}
* c{_err}
* host_id
* host_logmass{_err}
* host_logsfr{_err}
* host_u-r{_err}