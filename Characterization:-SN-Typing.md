WORK IN PROGRESS, MODIFIED FROM SPECTRUM_1D

# Background
This is the final output of the SN typing portion of the Characterization Pipeline. There will be an entry for each SNe for each spectroscopic and photometric typing, potentially multiple if we use different classifiers.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones.  

```
  { 'meta': 
                     'provenance_id': UUID,                 # Provenance of this characterization
                     'diaobject_id': UUID,                  # Object this is the characterization for
                     'characterization': str,               # Spectroscopic or photometric
                  },
    'data': { 
                     'classifier': str,                     # Classifier used
                     'z': float,                            # Redshift
                     'zERR': float,                         # Redshift uncertainty 
                     'classification': str,                 # Transient type
                     'confidence': float                    # Confidence of classification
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
- characterization : str
- created_at : timestamp

## Metadata
This is the top-level metadata dict

- provenance_id (UUID or None) # None means it's not in the SNPIT internal database
- diaobject_id (UUID) # None means the object is not in the SNPIT internal database
- characterization (str)

## Data

- classifier, --, str
- z, --, float
- zERR, --, float
- classification, --, str
- confidence, --, float
