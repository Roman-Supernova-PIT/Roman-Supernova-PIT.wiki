WORK IN PROGRESS, MODIFIED FROM SPECTRUM_1D

# Background
This is the final output of the host properties portion of the Characterization Pipeline.  There will be one entry with host matching information as well as host properties for each SNe.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones.  

```
  { 'meta': { 
                     'provenance_id': UUID,                 # Provenance of this spectrum
                     'diaobject_id': UUID,                  # Object this is a spectrum for
                     'LSST_data': boolean                   # Whether LSST data was included in the fit
                     'redshift_prior': str                  # Indicates whether the redshift was fixed, and if not, what kind of redshift prior was used
                     'SFR_model': str                       # Which star formation history was used
                     'gal_age_model': str                   # Which galaxy age metric is used (tage for regular age, MWA for mass weighted age)
                     'other_properties': vals or None,      # UPDATE with host properties
                     'filepath': str or Path                # If we want to save a path of file with potentially more information
                  },
    'data': {
                     'logM': float                          # log stellar mass in solar masses (log[M/M_dot])
                     'logZ': float                          # log metallicity in solar metallicity (log[Z/Z_dot])
                     'age': float                           # galaxy age in Gyrs. May be prospector tage (just the age) or mass weighted age (MWA; averages the age of all of the stars, but weighted by their mass. This gives an estimate for how long ago the bulk of star formation occurred/when most of the mass formed into stars). Model used is indicated by the gal_age_model metadata parameter.
                     'A_v': float                           # dust attenuation in mags (for V band)
                     'redshift': float                      # will either be the fixed redshift value, or the most likely redshift value from the fit (as indicated by the 'redshift_prior' term in metadata)
                     'SFR': float                           # Some star formation rate (in M_dot per yr), the model used is indicated by SFR_model keyword in metadata
                     'logAGNtau': float                     # log AGN optical depth (relating to the extinction of an AGN/how obscured it is)
                     'fAGN': float                          # fractional AGN contribution to the galaxy luminosity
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
- other_properties : UPDATE
- created_at : timestamp

## Metadata
This is the top-level metadata dict

- provenance_id (UUID or None) # None means it's not in the SNPIT internal database
- diaobject_id (UUID) # None means the object is not in the SNPIT internal database
- LSST_data (boolean) # Whether LSST data was included in the fit
- redshift_prior (str) # Indicates whether the redshift was fixed, and if not, what kind of redshift prior was used
- SFR_model (str) # Which star formation history was used
- gal_age_model (str) # Which galaxy age metric is used (tage for regular age, MWA for mass weighted age)


## Data
*For sure*
- logM : float # log stellar mass in solar masses (log[M/M_dot])
- logZ : float # log metallicity in solar metallicity (log[Z/Z_dot])
- age : float # galaxy age in Gyrs. May be prospector tage (just the age) or mass weighted age (MWA; averages the age of all of the stars, but weighted by their mass. This gives an estimate for how long ago the bulk of star formation occurred/when most of the mass formed into stars). Model used is indicated by the gal_age_model metadata parameter.
- A_v : float # dust attenuation in mags (for V band)
- redshift : float # will either be the fixed redshift value, or the most likely redshift value from the fit (as indicated by the 'redshift_prior' term in metadata)
- SFR : float # Some star formation rate (in M_dot per yr), the model used is indicated by SFR_model keyword in metadata
- logAGNtau : float # log AGN optical depth (relating to the extinction of an AGN/how obscured it is)
- fAGN : float # fractional AGN contribution to the galaxy luminosity

*Error terms if we need them*
- logM_err_high : float # upper 1-sigma error on log mass
- logM_err_low : float # lower 1-sigma error on log mass
- logZ_err_high : float # upper 1-sigma error on log metallicity
- logZ_err_low : float # lower 1-sigma error on log metallicity
- tage_err_high : float # upper 1-sigma error on tage
- tage_err_low : float # lower 1-sigma error on tage
- MWA_high : float or None # upper 1-sigma error on MWA
- MWA_low : float or None # lower 1-sigma error on MWA
- A_v_high : float # upper 1-sigma error on A_v
- A_v_low : float # lower 1-sigma error on A_v
- redshift_high : float or None # upper 1-sigma error on redshift, None indicates redshift was fixed
- redshift_low : float or None # lower 1-sigma error on redshift, None indicates redshift was fixed
- SFR_high : float or None # upper 1-sigma error on SFR
- SFR_low : float or None # lower 1-sigma error on SFR
- logAGNtau_high : float or None # upper 1-sigma error on logAGNtau
- logAGNtau_low : float or None # lower 1-sigma error on logAGNtau
- fAGN_high : float or None # upper 1-sigma error on fAGN
- fAGN_low : float or None # lower 1-sigma error on fAGN



