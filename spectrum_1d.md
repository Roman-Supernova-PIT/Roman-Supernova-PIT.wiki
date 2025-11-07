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
where 'flam' is in _what units?_ and 'func' is the uncertainty on flam.

Each dictionary in the individual list holds:
```
  { 'meta': { 'image_id': UUID, 'x0': float, 'y0': float },
    'data': numpy recarray with fields ('lamb', '<f8'), ('flam', '<f8'), ('func', '<f8'), ('count', '<u2')
```
where 'func' is the uncertainty on flam.  (What is `x0`?)

# Output File Type

HDF5

# Schema

## Database Table
Keywords for the database
- id : UUID
- provenance_id : UUID
- diaobject_id : UUID
- diaobject_position_id : UUID
- band (likely always P120 or prism) : string
- filepath : string
- epoch : MJD*1000 in millidays (`int( floor( <average MJD of constituent images> * 1000 + 0.5 ) )`)
- created_at : timestamp

There is also an association table that joins the 1d spectrum table to its constituent l2 images.

The `epoch` field is not very convenient for users, but users won't have to worry about that.  Actual APIs will take epochs in days. 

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


