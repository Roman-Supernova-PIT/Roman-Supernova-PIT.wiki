# Background
This is the final output of the Spectroscopy Pipeline.  There will be one spectrum_1d object, entry, file, etc. for each SNe for each epoch.

# Output File Type
This can likely be parquet files.

# Schema

## Database Table
Keywords for the database
- id
- provenance_id
- diaobject_id
- band (likely always P120 or prism)
- filepath
- date (or epoch)
- made_on

## Metadata
Extra data stored in the output files
- provenance_id (UUID or None) # None means it's not in the SNPIT internal database
- diaobject_id (UUID) # None means the object is not in the SNPIT internal database
- diaobject_position_id (UUID or None) # None means it was taken from the diaobject table

## Data
This is the data stored in the output file.  There will be 

- lamb, A, float
- flam, erg/s/cm2/A, float
- flam_unc, erg/s/cm2/A, float
- count, ---, int  (this will be the number of measurements stacked into this spectral bin)
- pointing
- SCA, ---, int

