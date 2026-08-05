# Background
This is the final output of the host properties portion of the Characterization Pipeline.  There will be one entry per potential host galaxy.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones.  

```
  { 'meta': { 
                     'provenance_id': UUID,                 # Provenance of this photometry
                     'diaobject_id': UUID,                  # Object this is photometry for
                     'image_id_array': array of image_ids   # The image_ids associated with the images used to obtain the host photometry
                     'LSST_data': bool                      # Whether LSST data was included in the fit
                     'redshift_prior': str                  # Indicates whether the redshift is fixed, and if not, what redshift prior is used
                     'SFR_model': str                       # Which star formation history is used
                     'gal_age_model': str                   # Which galaxy age metric is used (tage - regular age, MWA - mass weighted age)
                     'AGN_info': bool                       # Whether 'logAGNtau' and 'fAGN' are included in the fit
                     'filters' : array                      # Array of strings indicating the filters used for the fit
                     'mags' : array                         # Array of floats, the associated magnitudes of each filter listed in 'filters'
                     'mag_errs' : array                     # Array of floats, the associated errors of each filter listed in 'filters'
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
                     'redshift_err_high': float             # upper 1-sigma error on redshift
                     'redshift_err_low': float              # lower 1-sigma error on redshift 
                     'sSFR': float                          # Specific star formation rate associated with 'SFR_model' model (in M_dot per yr)
                     'sSFR_err_high': float                 # upper 1-sigma error on sSFR
                     'sSFR_err_low': float                  # lower 1-sigma error on sSFR
                     'logAGNtau': float.                    # log AGN optical depth 
                     'logAGNtau_err_high': float            # upper 1-sigma error on logAGNtau
                     'logAGNtau_err_low': float             # lower 1-sigma error on logAGNtau
                     'fAGN': float                          # fractional AGN contribution to the galaxy luminosity
                     'fAGN_err_high': float                 # upper 1-sigma error on fAGN
                     'fAGN_err_low': float                  # lower 1-sigma error on fAGN
                 }
  }
```


# Output File Type

- h5 files to save the chains/all fit info for each host galaxy - only if necessary
- txt/asdf files for individual values? - I'm fine with these values just being saved in the database

# Schema

## Database Table
Keywords for the database
- id: UUID
- provenance_id: UUID
- diaobject_id: UUID
- created_at: timestamp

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

- logM, solar masses, float
- logM_err_high, solar masses, float
- logM_err_low, solar masses, float
- logZ, solar metallicity, float
- logZ_err_high, solar metallicity, float
- logZ_err_low, solar metallicity, float
- age, Gyrs, float
- age_err_high, Gyrs, float
- age_err_low, Gyrs, float
- Av, mag, float
- Av_err_high, mag, float
- Av_err_low, mag, float
- redshift, --, float
- redshift_err_high, --, float # None indicates redshift was fixed
- redshift_err_low, --, float # None indicates redshift was fixed
- SFR, M_dot per yr, float
- SFR_err_high, M_dot per yr, float
- SFR_err_low, M_dot per yr, float
- logAGNtau, --, float # None means it was not included in the fit
- logAGNtau_err_high, --, float # None means it was not included in the fit
- logAGNtau_err_low, --, float # None means it was not included in the fit
- fAGN, --, float # None means it was not included in the fit
- fAGN_err_high, --, float # None means it was not included in the fit
- fAGN_err_low, --, float # None means it was not included in the fit
