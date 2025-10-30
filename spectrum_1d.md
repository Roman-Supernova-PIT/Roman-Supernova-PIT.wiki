# Background
This is the final output of the Spectroscopy Pipeline.  There will be one spectrum_1d object, entry, file, etc. for each SNe for each epoch.

# Storage in memory

A dict:

```
  { 'meta': dict,
    'combined': { 'meta': { 'nfiles': int },
                  'data': numpy recarray with fields: ('lamb', '<f8'), ('flam', '<f8'), ('func', '<f8'), ('count', '<u2')
                }
    'individual': list of dict
  }
```
where 'func' is, I think, the uncertainty on flam.

Each dictionary in the individual list holds:
```
  { 'meta': { 'filename': str, 'x0': int },
    'data': numpy recarray with fields ('lamb', '<f8'), ('flam', '<f8'), ('func', '<f8'), ('count', '<u2')
```
where 'func' is, I think, then uncertainty on flam

# Output File Type

HDF5

# Schema

## Database Table
Keywords for the database
- id : UUID
- provenance_id : UUID
- diaobject_id : UUID
- diaobject_position_id : UUID
- image_ids : list of UUID
- band (likely always P120 or prism) : string
- nfiles : int (number of files combined in individual spectrum)
- filepath : string
- date (or epoch) : days (mjd)
- created_at : timestamp

## Metadata
This is the top-level metadata dict

- provenance_id (UUID or None) # None means it's not in the SNPIT internal database
- diaobject_id (UUID) # None means the object is not in the SNPIT internal database
- diaobject_position_id (UUID or None) # None means it was taken from the diaobject table

## Data

- lamb, A, float
- flam, erg/s/cm2/A, float
- func, erg/s/cm2/A, float (uncertainty on flam)
- count, ---, int  (this will be the number of measurements stacked into this spectral bin)


