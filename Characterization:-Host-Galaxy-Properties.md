WORK IN PROGRESS, MODIFIED FROM SPECTRUM_1D

# Background
This is the final output of the host properties portion of the Characterization Pipeline.  There will be one entry with host matching information as well as host properties for each SNe.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones.  

```
  { 'meta': { 
                     'provenance_id': UUID,                 # Provenance of this spectrum
                     'diaobject_id': UUID,                  # Object this is a spectrum for
                     'LSST_data': bool                      # Whether LSST data was included in the fit
                     'redshift_prior': str                  # Indicates whether the redshift is fixed, and if not, what redshift prior is used
                     'SFR_model': str                       # Which star formation history is used
                     'gal_age_model': str                   # Which galaxy age metric is used (tage - regular age, MWA - mass weighted age)
                     'AGN_info': bool                       # Whether 'logAGNtau' and 'fAGN' are included in the fit
                     'filters' : array                      # Array of strings indicating the filters used for the fit
                     'mags' : array                          # Array of floats, the associated magnitudes of each filter listed in 'filters'
                     'mag_errs' : array                      # Array of floats, the associated errors of each filter listed in 'filters'
                     'filepath': str or Path                # If we want to save a path of file with potentially more information
                  },
    'data': {
                     'logM': float                          # log stellar mass in solar masses (log[M/M_dot])
                     'logM_err_high': float                 # upper 1-sigma error on log mass
                     'logM_err_low': float                  # lower 1-sigma error on log mass
                     'logZ': float                          # log metallicity in solar metallicity (log[Z/Z_dot])
                     'logZ_err_high': float                 # upper 1-sigma error on log metallicity
                     'logZ_err_low': float                  # lower 1-sigma error on log metallicity
                     'age': float                           # galaxy age in Gyrs. May be prospector tage (just the age) or mass weighted age 
                     'age_err_high': float                  # upper 1-sigma error on age
                     'age_err_low': float                   # lower 1-sigma error on age
                     'Av': float                            # dust attenuation in mags (for V band)
                     'Av_err_high': float                   # upper 1-sigma error on A_v
                     'Av_err_low': float                    # lower 1-sigma error on A_v
                     'redshift': float                      # either a fixed redshift value, or fit redshift associated with 'redshift_prior'
                     'redshift_err_high': float or None     # upper 1-sigma error on redshift, None indicates redshift was fixed
                     'redshift_err_low': float or None      # lower 1-sigma error on redshift, None indicates redshift was fixed 
                     'SFR': float                           # Star formation rate associated with 'SFR_model' model (in M_dot per yr)
                     'SFR_err_high': float                  # upper 1-sigma error on SFR
                     'SFR_err_low': float                   # lower 1-sigma error on SFR
                     'logAGNtau': float or None             # log AGN optical depth (None means it was not included in the fit)
                     'logAGNtau_err_high': float or None    # upper 1-sigma error on logAGNtau
                     'logAGNtau_err_low': float or None     # lower 1-sigma error on logAGNtau
                     'fAGN': float or None                  # fractional AGN contribution to the galaxy luminosity
                     'fAGN_err_high': float or None         # upper 1-sigma error on fAGN
                     'fAGN_err_low': float or None          # lower 1-sigma error on fAGN
                 }
  }
```


# Output File Type

- h5 files to save the chains/all fit info for each host galaxy - only if necessary
- txt/asdf files for individual values? - I'm fine with these values just being saved in the database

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
- LSST_data (bool) # Whether LSST data was included in the fit
- redshift_prior (str) # Indicates whether the redshift was fixed, and if not, what kind of redshift prior was used
- SFR_model (str) # Which star formation history was used
- gal_age_model (str) # Which galaxy age metric is used (tage for regular age, MWA for mass weighted age)
- AGN_info (bool) # Whether AGN optical depth ('logAGNtau') and fractional AGN contribution ('fAGN') are included as parameters in the fit
- filters (array) # Array of strings indicating the filters (telescope + filter name) used for estimating host galaxy properties
- mags (array) # Array of floats, the magnitudes associated with each of the corresponding filters listed in 'filters'
- mag_errs (array) # Array of floats, the error (in magnitudes) on each corresponding filter magnitudes listed in 'filters' and 'mags'

## Data

- logM : float # log stellar mass in solar masses (log[M/M_dot])
- logM_err_high : float # upper 1-sigma error on log mass
- logM_err_low : float # lower 1-sigma error on log mass

- logZ : float # log metallicity in solar metallicity (log[Z/Z_dot])
- logZ_err_high : float # upper 1-sigma error on log metallicity
- logZ_err_low : float # lower 1-sigma error on log metallicity

- age : float # galaxy age in Gyrs. May be prospector tage (just the age) or mass weighted age (MWA; averages the age of all of the stars, but weighted by their mass. This gives an estimate for how long ago the bulk of star formation occurred/when most of the mass formed into stars). Model used is indicated by the gal_age_model metadata parameter.
- age_err_high : float # upper 1-sigma error on age
- age_err_low : float # lower 1-sigma error on age

- Av : float # dust attenuation in mags (for V band)
- Av_err_high : float # upper 1-sigma error on A_v
- Av_err_low : float # lower 1-sigma error on A_v

- redshift : float # will either be the fixed redshift value, or the most likely redshift value from the fit (as indicated by the 'redshift_prior' term in metadata)
- redshift_err_high : float or None # upper 1-sigma error on redshift, None indicates redshift was fixed
- redshift_err_low : float or None # lower 1-sigma error on redshift, None indicates redshift was fixed

- SFR : float # Some star formation rate (in M_dot per yr), the model used is indicated by SFR_model keyword in metadata
- SFR_err_high : float or None # upper 1-sigma error on SFR
- SFR_err_low : float or None # lower 1-sigma error on SFR

- logAGNtau : float or None # log AGN optical depth (relating to the extinction of an AGN/how obscured it is - None means it was not included in the fit)
- logAGNtau_err_high : float or None # upper 1-sigma error on logAGNtau
- logAGNtau_err_low : float or None # lower 1-sigma error on logAGNtau

- fAGN : float or None # fractional AGN contribution to the galaxy luminosity (None means it was not included in the fit)
- fAGN_err_high : float or None # upper 1-sigma error on fAGN
- fAGN_err_low : float or None # lower 1-sigma error on fAGN
