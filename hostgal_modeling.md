# Background
This is the final output of the host modeling portion of the Characterization Pipeline.  There will be one entry per potential host galaxy.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones.  

```
  { 'meta': { 
                     'provenance_id': UUID,                 # Provenance of this spectrum
                     'diaobject_id': UUID,                  # Object this is a spectrum for
                     'redshift': float,                     # Redshift of the object
                     'age': float,                          # log of the age in years
                     'metallicity': float,                  # Metallicity at the supernova location in log(Z/Z_solar)
                     'sfr': float,                          # SFR at the supernova location in solar masses/yr
                     'dust': float,                         # Dust mass at the supernova location in solar masses
                     
                  },
    'data': {
                     
                 }
  }
```


# Output File Type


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

## Data
- 2D spectra
- The code currently outputs a 2D array per parameter. Here is a list of all possible parameters. Not all the parameters will be used in production, but the decision on which parameters we will have has not yet been made.
* tau
* Tcut
* sfr
* epsilon
* age
* mu
* tauV
* zmet 
* logzsol 
* pmetals 
* gas_logu 
* gas_logz 
* imf1 
* imf2 
* imf3 
* imf_upper_limit 
* imf_lower_limit 
* sf_start 
* sf_trunc 
* tage 
* fburst 
* tburst 
* sf_slope 
* tau 
* const 
* dust_tesc 
* dust1 
* dust2 
* dust3 
* frac_nodust 
* frac_obrun 
* dust_index 
* dust1_index 
* mwr 
* duste_gamma 
* duste_umin 
* duste_qpah 
* fagn 
* agn_tau 
* agb_dust 
* dell 
* delt 
* redgb 
* agb 
* fcstar 
* sbss 
* fbhb 
* pagb 
* frac_xrb
* vdmc
* mdave
* igm_factor
* masscut
* uvb
* logt_wmb_hot