# Background
This is the final output of the Spectroscopy Pipeline.  There will be one spectrum_1d object, entry, file, etc. for each SNe for each epoch.

# Storage in memory

A dict, described below.  Note that the keywords in the various `meta` fields are the required keywords.  It's allowed to have additional ones.  Note that _none_ of the required keywords in the top-level `meta` dictionary need to be set when creating a `snappl.spectrum1d.Spectrum1d` object, as long as enough things are passed to the consructor; they will be automatically filled with information from the things passed to the constructor, and from elsewhere in the data_dict.

```
  { 'meta': { 
                     'provenance_id': UUID,                 # Provenance of this spectrum
                     'diaobject_id': UUID,                  # Object this is a spectrum for
                     'diaobject_position_id': UUID or None, # Updated object position
                     'band': str,                           # Band of the individual images
                     'filepath': str or Path                # Path of file relative to spectrum1d base directory
                  }
    'combined': { 'meta': { 
                     'nfiles': int,                         # Number of files combined
                  },
                  'data': {
                     'lamb': (1d numpy array of floats),
                     'flam': (1d numpy array of floats),
                     'func': (1d numpy array of floats),
                     'count': (1d numpy array of ints)
                  }
    }
    'individual': list of dict
  }
```
where `lamb` is in Å, `flam` is in erg/s/cm²/Å, `func` is the uncertainty on flam, and `count` is the number of individual images that contributed to this data point.

Each dictionary in the individual list holds:
```
  { 'meta': { 
       'image_id': UUID,    # Id of this individual image
       'x0': float,         # Where the object was (0th order?) on this image
       'y0': float          # "
     },
    'data': {
       'lamb': (1d numpy array of floats),
       'flam': (1d numpy array of floats),
       'func': (1d numpy array of floats)
     }
  }
```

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


