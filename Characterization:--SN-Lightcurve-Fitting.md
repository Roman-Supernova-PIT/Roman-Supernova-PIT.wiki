WORK IN PROGRESS, MODIFIED FROM SPECTRUM_1D

# Background
This is the final output of the Light Curve fitting portion of the Characterization Pipeline.  There will be one entry with fitting properties for each SNe for each epoch.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones.  

```
  { 'meta': { 
                     'provenance_id': UUID,                 # Provenance of this spectrum
                     'diaobject_id': UUID,                  # Object this is a spectrum for
                     'other_properties': vals or None,      # UPDATE with properties from lc fits
                     'band': str,                           # Band of the individual images
                     'filepath': str or Path                # If we want to save a path of file with potentially more information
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
- band (likely always P120 or prism) : string
- filepath : string
- other_properties : UPDATE
- created_at : timestamp

## Metadata
This is the top-level metadata dict

- provenance_id (UUID or None) # None means it's not in the SNPIT internal database
- diaobject_id (UUID) # None means the object is not in the SNPIT internal database

## Data

- UPDATE


