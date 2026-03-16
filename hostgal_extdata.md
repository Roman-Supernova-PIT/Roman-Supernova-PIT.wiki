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
                     'hostgal_1': float,                    # Most likely host galaxy
                     'soc_key_1': int,                      # Primary key for the most likely host galaxy in the SOC catalog
                     'coadd_object_id_1': int,              # Unique identifier for the coadded objects of the most likely host
                     'photo_z_1': float,                    # Mean photometric redshift for the most likely host
                     'photo_z_err_1': float,                # Sigma photometric redshift error for the most likely host
                     'photo_z_mc_1': float,                 # Montecarlo realization of the photometric redshift PDF for the most likely host
                     'hostgal_2': float,                    # Second most likely host galaxy
                     'soc_key_2': int,                      # Primary key for the second most likely host galaxy in the SOC catalog
                     'coadd_object_id_2': int,              # Unique identifier for the coadded objects of the second most likely host
                     'photo_z_2': float,                    # Mean photometric redshift for the second most likely host
                     'photo_z_err_2': float,                # Sigma photometric redshift error for the second most likely host
                     'photo_z_mc_2': float,                 # Montecarlo realization of the photometric redshift PDF for the second most likely host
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


- hostgal_1, units, type
- coadd_object_id_1, --, `int`
- photo_z_1, --, `float`
- photo_z_err_1, --, `float`
- photo_z_mc_1, --, `float`
- hostgal_2, units, type
- coadd_object_id_2, --, `int`
- photo_z_2, --, `float`
- photo_z_err_2, --, `float`
- photo_z_mc_2, --, `float`