WORK IN PROGRESS, MODIFIED FROM SPECTRUM_1D

# Background
This is the final output of the host association portion of the Characterization Pipeline.  There will be one entry with likely host matches for each SNe.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones.  

```
  { 'meta': { 
                  'provenance_id': UUID,                    # Provenance of this association
                  'diaobject_id': (1d array of UUIDs),      # Object this is an association for
                  'filepath': str or Path                   # If we want to save a path of file with potentially more information
               }
    'data': {
                  'hostgal_1': UUID,                        # Most likely host galaxy this matches to
                  'ddlr_1': float,                          # dDLR separation from the most likely host
                  'sep_1': float,                           # on sky separation from the most likely host
                  'dlr_1': float,                           # directional light radius separation from the most likely host
                  'hostgal_2': UUID,                        # Second most likely host galaxy this matches to
                  'ddlr_2': float,                          # dDLR separation from the second most likely host
                  'sep_2': float,                           # on sky separation from the second most likely host
                  'dlr_2': float,                           # directional light radius separation from the second most likely host
               }
  }
```


# Output File Type

Text (UPDATE)

# Schema

## Database Table
Keywords for the database
- id : UUID
- provenance_id : UUID
- diaobject_id : UUID
- filepath : string
- created_at : timestamp

## Metadata
This is the top-level metadata dict

- provenance_id (UUID or None) # None means it's not in the SNPIT internal database
- diaobject_id (UUID) # None means the object is not in the SNPIT internal database

## Data

- hostgal_1, --, UUID
- ddlr_1, --, float
- sep_1, arcsec, float
- dlr_1, arcsec, float
- hostgal_2, --, UUID
- ddlr_2, --, float
- sep_2, arcsec, float
- dlr_2, arcsec, float


