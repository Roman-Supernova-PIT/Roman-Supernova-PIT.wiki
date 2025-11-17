# Schema

Note - this is still a work in progress, the current setup is not confirmed/for sure yet

## Metadata - 

Stored in database (or on disc?) as parquet file

**Preliminary meta data**

* provenance_id - I assume this will be important for everything

* diaobject_id - Will want this associated with a particular object

## Data - 

(key, unit, type)

* redshift, None, float

* classification, None, Boolean?

* confidence, None (percentage or fraction?), float

* SNR, None, float
