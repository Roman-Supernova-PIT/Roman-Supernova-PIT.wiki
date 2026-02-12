# Background
This is the final output of the Light Curve fitting portion of the Characterization Pipeline.  There will be one entry with fit properties for each SN.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones. Ideally, we want to allow for multiple different fitters, which makes it hard to have columns that should always be present, but we would also like to have the possibility to search on: x1, c, initial mjd, mjd max, snr max per band...

```
  { 'meta': { 
                     'provenance_id': UUID,                 # Provenance of this fit
                     'diaobject_id': UUID,                  # Object this is a fit for
                     'fitter': str                          # Fitter that was used
                  },
    'data': {
                     'pkmjdini': float,                     # Peak MJD initial guess
                     'snrmax': float,                       # the nearest-peak Signal-to-Noise ratio
                     'pkmjd': float,                        # Bestfit Peak MJD
                     'pkmjderr': float,                     # Bestfit Peak MJD uncertainty
                     'fitparam_names': (1d array of strs),  # Array of fit parameter names
                     'fitparam': (1d array of floats),      # Array of fit parameter values
                     'fitparamerr': (1d array of floats),   # Array of fit parameter uncertainties
                     'ndof': float,                         # Number of degrees of freedom in fit
                     'fitchi2': float,                      # Chi^2 value 
                     'fitprob': float                       # Fit probability
}
  }
```

# Schema

## Database Table
Keywords for the database
- id : UUID
- provenance_id : UUID
- diaobject_id : UUID
- fitter: string
- created_at : timestamp

## Metadata
This is the top-level metadata dict

- provenance_id (UUID or None) # None means it's not in the SNPIT internal database
- diaobject_id (UUID) # None means the object is not in the SNPIT internal database

## Data

- PKMJDINI, days, float
- SNRMAX, --, float
- PKMJD, days, float
- PKMJDERR, days, float
- FITPARAM_NAMES, --, (1d array of strs)
- FITPARAM, --, (1d array of floats)
- FITPARAMERR, --, (1d array of floats)
- NDOF, --, float
- FITCHI2, --, float
- FITPROB, --, float