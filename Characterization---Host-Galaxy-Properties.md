# Schema

Note - this is still a work in progress, the current setup is not confirmed/for sure yet

## Metadata - 

Stored in database (or on disc?) as parquet file

**Preliminary meta data**

* provenance_id - I assume this will be important for everything

* diaobject_id - Will want this associated with a particular object

* Are there separate diaobject IDs for the host galaxies themselves? In which case we will likely want to associate those as well

## Data - 

(key, unit, type)

* logMass, Log(solar masses), float

* tage, Gyr, float

* tau, Gyr, float

* Av, mag, float

* Log(zsol), dex

### Optional - 

* redshift, None, float
