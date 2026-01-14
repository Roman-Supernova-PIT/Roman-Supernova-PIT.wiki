WORK IN PROGRESS, MODIFIED FROM SPECTRUM_1D

# Background
This is the final output of the host association portion of the Characterization Pipeline. There will be one entry with likely host matches for each SNe.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords. It's allowed to have additional ones.  

```
  { 'meta': { 
                  'provenance_id': UUID,                    # Provenance of this association
                  'diaobject_id': UUID,                     # Object this is an association for
                  'soc_cat': str,                           # SOC catalog used
               }
    'data': {
                  'hostgal_1': UUID,                        # Most likely host galaxy
                  'ra_1': float,                            # RA for the most likely host galaxy
                  'dec_1': float,                           # DEC for the most likely host galaxy
                  'x_centroid_1': float,                    # Column coordinate of the most likely host centroid from image moments
                  'y_centroid_1': float,                    # Row coordinate of the most likely host centroid from image moments
                  'orientation_sky_1': float,               # Position angle from North of the most likely host major axis
                  'kron_radius_1': float,                   # First-moment radius of the most likely host
                  'ixx_1': float,                           # Second-order XX moment of the most likely host
                  'ixy_1': float,                           # Second-order XY moment of the most likely host
                  'iyy_1': float,                           # Second-order YY moment of the most likely host
                  'semimajor_1': float,                     # Length of the semimajor axis of the most likely host
                  'semiminor_1': float,                     # Length of the semiminor axis of the most likely host
                  'soc_key_1': int,                         # Primary key for the most likely host glaxay in the SOC catalog
                  'ddlr_1': float,                          # dDLR separation from the most likely host
                  'sep_1': float,                           # on sky separation from the most likely host
                  'dlr_1': float,                           # directional light radius separation from the most likely host
                  'hostgal_2': UUID,                        # Second most likely host galaxy this
                  'ra_2': float,                            # RA for the second most likely host galaxy
                  'dec_2': float,                           # DEC for the second most likely host galaxy
                  'x_centroid_2': float,                    # Column coordinate of the second most likely host centroid from image moments
                  'y_centroid_2': float,                    # Row coordinate of the second most likely host centroid from image moments
                  'orientation_sky_2': float,               # Position angle from North of the second most likely host major axis
                  'kron_radius_2': float,                   # First-moment radius of the second most likely host
                  'ixx_2': float,                           # Second-order XX moment of the second most likely host
                  'ixy_2': float,                           # Second-order XY moment of the second most likely host
                  'iyy_2': float,                           # Second-order YY moment of the second most likely host
                  'semimajor_2': float,                     # Length of the semimajor axis of the second most likely host
                  'semiminor_2': float,                     # Length of the semiminor axis of the second most likely host
                  'soc_key_2': int,                         # Primary key for the second most likely host glaxay in the SOC catalog
                  'ddlr_2': float,                          # dDLR separation from the second most likely host
                  'sep_2': float,                           # on sky separation from the second most likely host
                  'dlr_2': float,                           # directional light radius separation from the second most likely host
               }
  }
```

# Schema

## Database Table
Keywords for the database
- id : UUID
- provenance_id : UUID
- diaobject_id : UUID
- soc_cat : string
- created_at : timestamp

## Metadata
This is the top-level metadata dict

- provenance_id (UUID or None) # None means it's not in the SNPIT internal database
- diaobject_id (UUID) # None means the object is not in the SNPIT internal database
- soc_cat (str)

## Data
Field unit and type are the same for both the most likely and second most likely hosts

- hostgal_*, --, UUID
- ra_*, deg, float
- dec_*, deg, float
- x_centroid_*, pix, float
- y_centroid_*, pix, float
- orientation_sky_*, deg, float
- kron_radius_*, arcsec, float
- ixx_*, arcsec2, float
- ixy_*, arcsec2, float
- iyy_*, arcsec2, float
- semimajor_*, arcsec, float
- semiminor_*, arcsec, float
- soc_key_*, --, int
- ddlr_*, --, float
- sep_*, arcsec, float
- dlr_*, arcsec, float