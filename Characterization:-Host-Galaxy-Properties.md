WORK IN PROGRESS, MODIFIED FROM SPECTRUM_1D

# Background
This is the final output of the host properties portion of the Characterization Pipeline.  There will be one entry with host matching information as well as host properties for each SNe.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones.  

```
  { 'meta': { 
                     'provenance_id': UUID,                 # Provenance of this spectrum
                     'diaobject_id': UUID,                  # Object this is a spectrum for
                     'other_properties': vals or None,      # UPDATE with host properties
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
- filepath : string
- other_properties : UPDATE
- created_at : timestamp

## Metadata
This is the top-level metadata dict

- provenance_id (UUID or None) # None means it's not in the SNPIT internal database
- diaobject_id (UUID) # None means the object is not in the SNPIT internal database

## Data
*For sure*
- logM : float # log stellar mass in solar masses (log[M/M_dot])
- logM_err_high : float # upper 1-sigma error on log mass
- logM_err_low : float # lower 1-sigma error on log mass
- logZ : float # log metallicity in solar metallicity (log[Z/Z_dot])
- logZ_err_high : float # upper 1-sigma error on log metallicity
- logZ_err_low : float # lower 1-sigma error on log metallicity
- tage : float # age of galaxy in Gyrs
- tage_err_high : float # upper 1-sigma error on tage
- tage_err_low : float # lower 1-sigma error on tage
- A_v : float # dust attenuation in mags (for V band)
- A_v : float # upper 1-sigma error on A_v
- A_v : float # lower 1-sigma error on A_v

*Maybe/need more discussion*
- redshift : depends on what we want to do here - are we always fixing the redshift to a know value we wont need this, but if we are sometimes fitting for redshift we should include it here, with additional columns for error, some prior information, and maybe a keyword to indicate whether redshift was fixed or fit for
- LSST_data : str/bool #Indicate whether LSST (or other external data) was used for fitting host properties or if it was only the Roman filters
- SFR100Myr : float # average star formation rate over past 100 Myrs (in M_dot per yr), plus error
- logAGNtau : float # log AGN optical depth (relating to the extinction of an AGN/how obscured it is)
- fAGN : float # fractional AGN contribution to the galaxy luminosity
- MWA : float # stands for mass weighted age - averages the age of all of the stars, but weighted by their mass. This gives an estimate for how long ago the bulk of star formation occurred/when most of the mass formed into stars



