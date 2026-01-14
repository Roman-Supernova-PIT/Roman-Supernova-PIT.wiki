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
                     'class_alg': str,                      # Classification algorithm
                  },
    'data': { 
                     'z': float,                            # Redshift
                     'zERR': float,                         # Redshift uncertainty 
                     'class': str,                          # Transient type
                     'ia_prob': float,                      # Probability of being a SN Ia
                     'ia_rlap': float,                      # RLAP of being a SN Ia
                     'ibc_prob': float,                     # Probability of being a SN Ibc
                     'ibc_rlap': float,                     # RLAP of being a SN Ibc
                     'ii_prob': float,                      # Probability of being a SN II
                     'ii_rlap': float,                      # RLAP of being a SN II
                     'spec_temp': str,                      # Best template for spec typing
                     'spec_phase': float,                   # Best phase for spec typing
                  }
  }
```

# Schema

## Database Table
Keywords for the database
- id : UUID
- provenance_id : UUID
- diaobject_id : UUID
- characterization : str
- class_alg : str
- created_at : timestamp

## Metadata
This is the top-level metadata dict

- provenance_id (UUID or None) # None means it's not in the SNPIT internal database
- diaobject_id (UUID) # None means the object is not in the SNPIT internal database
- characterization (str)
- class_alg (str)

## Data

- z, --, float
- zERR, --, float
- class, --, str
- ia_prob, --, float
- ia_rlap, --, float
- ibc_prob, --, float
- ibc_rlap, --, float
- ii_prob, --, float
- ii_rlap, --, float
- spec_temp, --, str # None means the row is not a spectroscopic classification
- spec_phase, --, float # None means the row is not a spectroscopic classification
