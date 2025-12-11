WORK IN PROGRESS, MODIFIED FROM SPECTRUM_1D

# Background
This is the final output of the Light Curve fitting portion of the Characterization Pipeline.  There will be one entry with fitting properties for each SN.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones.  

```
  { 'meta': { 
                     'provenance_id': UUID,                 # Provenance of this spectrum
                     'diaobject_id': UUID,                  # Object this is a spectrum for
                     'fitter': str                          # Fitter that was used
                     'filepath': str or Path                # If we want to save a path of file with potentially more information
                  },
    'data': {
                     'zHEL': float,                         # Heliocentric redshift
                     'zHELERR': float,                      # Heliocentric redshift uncertainty
                     'zCMB': float,                         # CMB redshift
                     'zCMBERR': float,                      # CMB redshift uncertainty
                     'zHD': float,                          # Hubble diagram redshift that includes a VPEC correction
                     'zHDERR': float,                       # Hubble diagram redshift uncertainty that includes VPEC uncertainty
                     'VPEC': float,                         # Peculiar velocity
                     'VPECERR': float,                      # Peculiar velocity uncertainty 
                     'PKMJDINI': float,                     # Peak MJD intial guess
                     'SNRMAX': float,                       # the nearest-peak Signal-to-Noise ratio
                     'PKMJD': float,                        # Bestfit Peak MJD
                     'PKMJDERR': float,                     # Bestfit Peak MJD uncertainty
                     'x1': float,                           # Bestfit stretch parameter
                     'x1ERR': float,                        # Bestfit stretch parameter uncertainty
                     'c': float,                            # Bestfit color parameter
                     'cERR': float,                         # Bestfit color parameter uncertainty
                     'mB': float,                           # Best fit apparent magnitude in Bessel B parameter
                     'mBERR': float,                        # Best fit apparent magnitude uncertainty
                     'x0': float,                           # Bestfit amplitude 
                     'x0ERR': float,                        # Bestfit amplitude uncertainty
                     'NDOF': float,                         # Number of degrees of freedom in fit
                     'FITCHI2': float,                      # Chi^2 value 
                     'FITPROB': float                       # Fit probability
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


