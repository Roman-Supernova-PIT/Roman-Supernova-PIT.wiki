# Schema

Note - this is still a work in progress, the current setup is not confirmed/for sure yet

## Metadata - 

Stored in database (or on disc?) as parquet file

**Preliminary meta data**

* provenance_id - I assume this will be important for everything

* diaobject_id - Will want this associated with a particular object

* Are there separate diaobject IDs for the host galaxies themselves? In which case we will likely want to associate those as well

## Data - 

(key, unit, type)

* RA, degrees, float

* Dec, degrees, float

* redshift, None, float

* d_DLR, unitless?, float

* logMass, Log(solar masses), float

* tage, Gyr, float

* tau, Gyr, float

* SFR, log((solar masses)/Gyr), float

* Av, mag, float

* Log(zsol), dex

Optional/needs discussion:

* R062, mag, float

* Z087, mag, float

* Y106, mag, float

* J129, mag, float

* H158, mag, float

* F184, mag, float

* K213, mag, float

##Documentation - stuff that I would normally put in comments

* RA - right ascension of host galaxy center (degrees)

* Dec - declination of host galaxy center (degrees)

* redshift - redshift of host galaxy

* d_DLR - Directional Light Radius - ratio of the radius of the host galaxy to the distance from the SN to the center of the host galaxy.

* logMass - logarithm of the stellar mass of the host galaxy (in solar masses)

* tage - age of the galaxy (Gyrs)

* tau - e-folding time of the galaxy (determines how quickly it drops off)

* SFR - this is a calculated parameter using tage and tau. Currently using the parametric model (SFR propto exp[-tage/tau])

* Av - extinction in the host galaxy (aka dust2 param in fsps). This assumes the Calzetti et al. (2000) attenuation curve

* Log(zsol) - logarithm of galaxy metallicity (in solar metalicity)

* R062 - R band magnitude

* Z087 - Z band magnitude

* Y106 - Y band magnitude

* J129 - J band magnitude

* H158 - H band magnitude

* F184 - F band magnitude

* K213, K band magnitude

