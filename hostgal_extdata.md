# Background
This is the external information for a given galaxy.  There will be one entry with information for each potential host galaxy.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones.  

```
  { 'meta': { 
                     'provenance_id': UUID,                 # Provenance of this info
                     'diaobject_id': UUID,                  # Object this is info for
                  },
    'data': {
                     'hostgal_photometry': float,           # Host galaxy properties found
                     'z_phot': float,                       # Photometric redshift
                     'z_phot_err': float,                   # Error on photometric redshift
                     'z_spec': float,                       # Spectroscopic redshift
                     'z_spec_err': (1d array of strs),      # Error on spectroscopic redshift
}
  }
```

# Schema

## Database Table
Keywords for the database
- id : UUID
- provenance_id : UUID
- diaobject_id : UUID
- created_at : timestamp

## Metadata
This is the top-level metadata dict

- provenance_id (UUID or None) # None means it's not in the SNPIT internal database
- diaobject_id (UUID) # None means the object is not in the SNPIT internal database

## Data

- hostgal_photometry, units, type
- z_phot, -- , float
- z_phot_err, -- , float
- z_spec, -- , float
- z_spec_err, -- , float