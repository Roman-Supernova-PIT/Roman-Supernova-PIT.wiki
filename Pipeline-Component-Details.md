Overview
========

All of this assumes all codes are running in database mode, as it's for our pipeline. 

All software to be delivered to the community should have its own independent documentation. See the ["narrative documentation"](https://roman-supernova-pit.github.io/package-template/docs.html) section of our packaging guidelines. For an example, see [the phrosty documentation](https://roman-supernova-pit.github.io/phrosty/).

"Inputs" are the things that the orchestration will need to supply to the code so it can run. You should list "high-level" inputs (e.g., "an L2 image, RA, Dec") as well as "command inputs", which describe each input into an actual command to run the code. Many of the codes below will have additional options that can be specified on the command-line, but that are better specified in a config file. This may include options for which PSF we're using, etc. You may be asked to move these sorts of things to a config file in the future.

"Database Outputs" are our data products saved to the database. Questions about database outputs should be directed to Rob. 

"Dev Storage Outputs" are intermediate files we might want to save for diagnostic purposes, but we don't intend to be part of the "data products" that we'll keep forever. e.g., difference images.

"Provenances", both input and output, will all need to be supplied either by config, or by the orchestration manager. Probably this will be using provenance tags and processes rather than provenance IDs.

"Compute" describes your computing requirements: runtime, CPUs, and RAM. This can be approximate, but should be empirically supported (e.g., "when I run this interactively it takes a few minutes" is fine)

Database
========

Below, "database" includes two things: (1) the PostgreSQL relational database that stores our tables, and (2) a collection of files, whose locations are tracked by the PostgreSQL tables.

Photometry
==========

sidecar
-------

Summary: Transient identification via difference imaging.

Triggered by:
   * New science image(s) becoming available
   * Manually

Inputs (high-level): two L2 images, a science image, and a template image

Database Outputs:
   * DiaObject records in the database
   * (Not implemented yet) DiaSource records in the database

Dev Storage Outputs:
   * Decorrelated difference image (decorr_diff_*.fits)
   * Decorrelated PSF (decorr_psf_*.fits)
   * Difference image (diff*_.fits)
   * Score image (score_*.fits)
   * Detections (NEEDS MORE DETAIL TO DIFFERENTIATE FROM score_detection*) (detection_*.ecsv)
   * Detection scores (NEEDS MORE DETAIL TO DIFFERENTIATE FROM detction*) (score_detection_*.ecsv)

Provenances:
   * (Input) an Image provenance
   * (Output) a DiaObject provenance [thought required]
   * (Output) a DiaSource provenance

Compute: 
   * Runtime: ~few min (one science/template pair)
   * CPUs: 1
   * GPUs: 1 (optional)
   * RAM: If assumed to be the same as `phrosty`, 48 GB (see `phrosty` section)

Command inputs:
   * `--config`: Path to the sidecar config file.
   * `--image-collection`: For now, this should always be "manual_rdm".
   * `--base-path`: Parent path for ``--template-path`` and ``--science-path``.
   * `--template-path`: Path to template image, relative to ``--base-path``.
   * `--science-path`: Path to science image, relative to ``--base-path``.
   * `--psf-type`: Right now, use "gaussian". Also accepted (and can be used for real Roman images): "STPSF".
   * `--backend4subtract`: Use "numpy".
   * `--temp-dir`: Directory to write temporary files.
   * `--output-dir`: Directory to write files for keeps. 

Example call (AWS, ECS RunTask):
```
        "Command": [
          "python",
          "/opt/venv/lib/python3.11/site-packages/sidecar/pipeline.py",
          "--config",
          "/sidecar/config/sidecar_config.yaml",
          "--image-collection",
          "manual_rdm",
          "--base-path",
          "/snpit-dev/input_data/output_images_SCAx2_ZYJH_40day/",
          "--template-path",
          "SNPIT_VISIT606900033_WFI01_F106_L2.asdf",
          "--science-path",
          "SNPIT_VISIT602000033_WFI01_F106_L2.asdf",
          "--psf-type",
          "gaussian",
          "--backend4subtract",
          "numpy",
          "--temp-dir",
          "/snpit-dev/dev_storage/sidecar_out/",
          "--output-dir",
          "/snpit-dev/temp_dir/"
        ]
```


phrosty
-------

Summary: Lightcurves via difference imaging and forced photometry.

Documentation: [Link](https://roman-supernova-pit.github.io/phrosty/usage.html#phrosty-functionality) 

Triggered by:
   * New DiaObject either from sidecar (min. 2 detections, any epoch/filter) an external source (e.g. RAPID)
   * One new image that includes the existing DiaObject
   * "Completion" of observations for a given DiaObject (need to define "completion"--maybe _N_ consecutive observations with S/N < _x_?) (the complete LC run will yield the updated positions that are passed to campari).
   * Manually

Inputs (high-level): _x_ template images (L2), _y_ science images (L2), RA, Dec, band, object ID.

Database Outputs:
   * Lightcurve record saved to the database (both table record and file)
   * diaobject_position record saved to the database

Dev Storage Outputs:
   * Decorrelated difference image (full frame and stamp; *.fits)
   * Decorrelated PSFs (*.fits)
   * "Zeropoint image" (Decorrelated and sky-subtracted science image; full frame and stamp; *.fits)
   * Variance image (full frame and stamp; *.fits)
   * If "keep_intermediate" is toggled on:
      * Sky-subtracted images (*.fits)
      * Detection mask (*.fits)
      * Input PSFs (*.fits)
      * Aligned template variance image (*.fits)
      * Cross-convolved science image (*.fits)
      * Cross-convolved template image (*.fits)
      * Difference image (*.fits)
      * Decorrelation kernel (*.fits)

Provenances:
   * (Input) a DiaObject provenance
   * (Input) an Image provenance
   * (Output) a Lightcurve provenance

Compute: 
   * Runtime: ~few min (one science/template pair)
   * CPUs: 1
   * GPUs: 1 (optional)
   * RAM: 47550.87 MB (48 GB) (profiled using `tracemalloc.get_traced_memory()` on 2 OpenUniverse images)

Command inputs:
   * `--oid`: Object name/DiaObject ID 
   * `-b`: Band
   * `-r`: RA
   * `-d`: Dec
   * `-s`: List of science images in a csv with header `path observation_id sca mjd band`.
   * `-t`: List of template images in a csv with header `path observation_id sca mjd band`. 
   * `--base-path`: Parent path for ``--template-path`` and ``--science-path``.

Sample API for an ASDF file:
```
SNPIT_CONFIG=/Users/laldorot/Documents/phrosty_workingdir/phrosty_config_local.yaml  \
python phrosty/pipeline.py \
--oid 11 \
-b J129 \
-r 9.366435 \
-d -43.958825 \
--base-path /Users/laldorot/Documents/phrosty_workingdir/ \
-t phrosty/tests/11_instances_templates_1.csv \
-s phrosty/tests/11_instances_science_2.csv \
```

campari
-------

Summary: Lightcurves via scene modeling

Triggered by:
   * New diaobject_position records
   * Manually

Inputs (high-level): L2 images, RA, Dec, filter, object ID/name

Database Outputs:
   * Lightcurve record saved to the database (both table record and file)

Dev Storage Outputs:
   * What are we saving for diagnostic purposes from campari?
Cole's suggestion: Campari has the ability to save the final cutouts with images of both the transient, the modeled image, and the residuals. These might be worth saving for sanity checking sake. I can also save the entire model that was used to fit the image, which would mean the SN can be rerun with different weights essentially instantly if need be.

Provenances:
  * (Input) a DiaObject provenance
  * (Input) a diaobject_position provenance
  * (Input) an Image provenance
  * (Output) a Lightcurve provenance

Command line inputs:
   * `-f`: filter
   * `-p`: a path with images to glob, OR
   * `-i`: File with list of images. This can come in several formats. If each line has three entries separated by commas, 
        they will be interpreted as Pointing, SCA, band, and campari will look up the images in the 
        desired image collection. If each line has two entries, they will be interpreted as Pointing, SCA.
        If only one entry per line, it will be interpreted as a file path to an image relative to the base path.
   * `--ra`: RA
   * `--dec`: Dec
   * `--start`: Start date of the transient, MJD. Only necessary if this can't be fetched from the Diaobject
   * `--bp`: base path, images are searched for relative to this
   * `--name`: Diaobject name
   * `--diaobject-id` Diaobject id

Sample API for an ASDF file, running on East1:
```
SNPIT_CONFIG="/home/cfmeldorf/packages/campari/examples/East1/campari_config_test.yaml \
python campari/pipeline.py \
-f J129 \
--ra 9.366435 \
--dec -43.958825 \
--bp /Users/laldorot/Documents/phrosty_workingdir/ \
-i phrosty/tests/11_instances_science_2.csv \
``` 

Compute:
* Runtime: Approximately 30 seconds per image used when using Gaussian PSFs. STPSFs, which are very slow, can balloon this.
* CPUs: 1 (However, can be run in parallel for faster processing for small scale analyses.)
* GPUs: 1 (optional)
* RAM: Peaks at about 0.6 GB, regardless of number of images in single threaded mode. 

<img width="576" height="455" alt="image" src="https://github.com/user-attachments/assets/366578f4-0a18-426a-b4c0-1eac1176efe3" />


# Spectroscopy
============

snpit_spec_pipeline
-------

Pipeline orchestration.

**Triggered by: N/A**

**Inputs:**
* YAML config/Dict/Dataclass
* Per-target dither FITS/ASDF
* Sky FITS

**Database Outputs: N/A**

**Dev Storage Outputs: N/A**

**Provenances: N/A**

---

snpit_spec_wcsalign
-------

WCS alignment for L2 images.

**Triggered by:**

**Inputs:**
* L2 images (all 18 SCA) (FITS/ASDF)
* Reference catalog

**Database Outputs:**

**Dev Storage Outputs:**
* WCS aligned exposure (same format)

**Provenances:**

---

snpit_spec_background
-------

Sky background subtraction for L2 images.

**Triggered by:**

**Inputs:**
* L2 image (FITS/ASDF)
* Sky model FITS

**Database Outputs:**

**Dev Storage Outputs:**
* Sky-subtracted exposure (same format)
* `*_debug.fits`

**Provenances:**

---

snpit_spec_hostsub
-------

Host galaxy contamination subtraction.

**Triggered by:**

**Inputs:**
* WCS-aligned, background-subtracted L2 images
* SN/host/contam (RA, Dec)

**Database Outputs:**

**Dev Storage Outputs:**
* `*_hostsub` cutout image
* `*_snonly` FITS
* `*_contammodel` FITS
* `HostSubtractionResults`

**Provenances:**

---

snpit_spec_extract
-------

1D spectral extraction and dither combination.

**Triggered by:**

**Inputs:**
* Calibrated 2D spectral cutout
* Target (RA, Dec)

**Database Outputs:**

**Dev Storage Outputs:**
* `*_combined_x1d.ecsv` (wavelength, flux, var)
* Per-dither `*_x1d.ecsv`
* `ExtractionResults`

**Provenances:**

---

roman_wfss (flux-cube reconstruction mode)
-------

Wide-field slitless spectroscopy host subtraction and flux-cube reconstruction.

**Triggered by:**

**Inputs:**
* WCS-aligned, background-subtracted L2 images
* Seg-map
* Target IDs
* *(Optional)* Prior direct-imaging

**Database Outputs:**

**Dev Storage Outputs:**
* Flux-cube FITS

**Provenances:**

---

roman_wfss (point source extraction mode)
-------

Wide-field slitless spectroscopy 1D point-source extraction via linear modeling.

**Triggered by:**

**Inputs:**
* WCS-aligned, background-subtracted L2 images
* Seg-map
* Target (Ra, Dec)

**Database Outputs:**

**Dev Storage Outputs:**
* 1D flux vector

**Provenances:**

---

roman_wfss (flux-cube projection mode)
-------

Forward-simulation of dispersed 2D detector images.

**Triggered by:**

**Inputs:**
* 3D flux cube
* Direct image
* Seg-map

**Database Outputs:**

**Dev Storage Outputs:**
* Dispersed 2D image FITS

**Provenances:**

---

snpit_spec_utils
-------

Core helper library and data structures.

**Triggered by: N/A**

**Inputs: N/A**
* *(Library only -- imported)*

**Database Outputs: N/A**

**Dev Storage Outputs: N/A**

**Provenances: N/A**


Characterization
================

Martini
-------
Summary: Identifies the most likely host for Roman transients

**Inputs**
* RA
* Dec
* Galaxy Catalog including:
    * Semi-major and semi-minor axis for APA method
    * Ellipse coefficients for GE method

**Database Outputs**
* hostgal_1
* ra_1
* dec_1
* x_centroid_1
* y_centroid_1
* orientation_sky_1
* kron_radius_1
* ixx_1
* ixy_1
* iyy_1
* semimajor_1
* semiminor_1
* soc_key_1
* ddlr_1
* sep_1
* dlr_1
* hostgal_2
* ra_2
* dec_2
* x_centroid_2
* y_centroid_2
* orientation_sky_2
* kron_radius_2
* ixx_2
* ixy_2
* iyy_2
* semimajor_2
* semiminor_2
* soc_key_2
* ddlr_2
* sep_2
* dlr_2

**File Outputs**
* Galaxy catalog sorted by dDLR with additional columns:
    * Seperation
    * DLR
    * dDLR

**Provenances**
* (input) Diaobject provenance (?)
* (output) Host association provenance

**Compute**
* Runtime: < 1s per object (400 objects per 30 seconds)
* CPUs: 1
* GPUs: None
* RAM: 100 MB

**Command Inputs**


Strider
-------
Summary: 

**Inputs**
* Wavelength
* Flux (wavelength, visit)
* Flux error (wavelength, visit)
* Observer times (times of visits)

**Database Outputs**


**File Outputs**
* results dictionary with:
    * classification - raw calibrated class probabilities
    * redshift - the marginal posterior, primary and competing basins, and coverage-calibrated sets when available
    * signal - signal reliability, without a fitted signal calibration, source probability and grade are null

**Provenances**
* (input) spectrum provenance
* (output) spectral classification provenance (?)

**Compute**
* Runtime: 2s per _spectrum_ (e.g. ~20 seconds for transient with 10 epochs) on CPU; 0.5s per _spectrum_ on GPU
* CPUs: 1
* GPUs: 1 (tested on A100 at NERSC)
* RAM: up to 10 GB for transients with 100+ spectra (CPU); up to 2 GB (GPU)

**Command Inputs**


Frankenblast-wrapper
--------------------

Summary: Runs frankenblast to get host galaxy properties

**Inputs**
* diaobject_id
* provenance_id
* galID
* field (wide or deep)
* RA
* Dec
* magnitudes
* magerrs
* LSST_data (True or False - whether LSST photometry is included)
* subaru_data (True or False - whether subaru photometry is included)
* redshift (can be None if unknown)

**Database outputs**
* logM
* logM_err_high
* logM_err_low
* redshift (sometimes None if redshift was known for the fit)
* redshift_err_high
* redshift_err_low
* logZ
* logZ_err_high
* logZ_err_low
* Av
* Av_err_high
* Av_err_low
* tau (e-folding time)
* tau_err_high
* tau_err_low
* age 
* age_err_high
* age_err_low
* SFR
* SFR_err_high
* SFR_err_low
* logsSFR (in Mdot/yr)
* logsSFR_err_high
* logsSFR_err_low

**File Outputs**
* .h5 file with posteriors
* parquet file with meta and data including median and 1- 2- and 3-sigma ranges for:
    * log host mass
    * redshift (sometimes None if not fit)
    * log solar metallicity
    * Av
    * Tau (e-folding time)
    * age 
    * SFR
    * log sSFR (Mdot/yr)

**Provenances**
* (input) SN diaobject (?)
* (input) Host photometry provenance (?)
* (output) host properties fit provenance (?)

**Compute**
* Runtime: ~6 minutes per galaxy (but longer for missing bands)
* CPUs: 1
* GPUs: None
* RAM: 2GB

**Command Inputs**
```
python witchesbrew.py \
  --diaobject-id 1234 \
  --provenance-id 1234 \
  --galid 12345678 \
  --field deep \
  --ra 0.000 \
  --dec 0.000 \
  --magnitudes "[20.0, 20.1, 20.2, 20.3, 20.4]" \
  --magerrs "[0.01, 0.02, 0.03, 0.4, 0.05]" \
  --lsst-data False \
  --subaru-data False
```

SALT LC fits
------------
Summary:

**Inputs**

**Database outputs**

**File outputs**

**Provenances**

**Compute**
* Runtime:
* CPUs:
* GPUs:
* RAM:

**Command Inputs**



PARSNIP - Early LC classification
----------------------------------
Summary: Obtains an early lightcurve classification using Parsnip

**Inputs**
* path to light curve parquet file. Must include:
    * Meta:
        * name
        * field
        * redshift (can be nan)
        * host galaxy redshift (can be nan) 
    * Data
        * mjd
        * band
        * flux
        * flux_err

**Database outputs**
* TBD - (is this going in the database? Or elsewhere?)

**File outputs**
* csv file of predictions (need to double check. can change this)

**Provenances**
* TBD

**Compute**
* Runtime: 30s for one object (much faster in bulk)
* CPUs: 8 (default)
* GPUs: None
* RAM: 800 MB

**Command Inputs**
* TBD


roman_scmf
----------
Summary: Binary classification (SN Ia vs non-SN Ia) of transient light curves using FPCA (light-curve fitter) and CatBoost (classifier).

**Inputs**
* Light curves (HEAD/PHOT FITS files), with:
    * Meta:
        * SNID
        * REDSHIFT_HELIO
        * REDSHIFT_HELIO_ERR (optional)
    * Data
        * MJD
        * BAND
        * FLUXCAL
        * FLUXCALERR
        * FIELD (optional)

**Database outputs**
* P_SNIa - probability of being an SN Ia

**File outputs**
* CSV file of FPCA features per light curve (peak absolute magnitude and FPCA weights per band, redshift)
* CSV file of classifications (SNID, P_SNIa, Best_Type: SNIa / Non-SNIa)
* CSV files of the full fit parameters, their errors and goodness of fit

**Provenances**
* (input) Transient diaobject provenance
* (input) Transient photometry provenance
* (output) Transient type provenance

**Compute** (SMDC compute node)
* Runtime: ~0.9 s per transient (fitting: 19 s, classification: 2 s, for 23 transients)
* CPUs: 1
* GPUs: None
* RAM: ~190 MB

**Command Inputs**

**Command Inputs**

```
roman-scmf-fit
  --lc-dir /path/to/lc_dir     # required: folder with the HEAD/PHOT light curves
  --field ALL                  # optional: N_WIDE | S_WIDE | N_DEEP | S_DEEP | WIDE | DEEP | ALL (default: ALL)
  --n-comp 2                   # optional: number of FPCA components, 1-4 (default: 2)
  --mjd-min 61927              # optional: keep observations with MJD >= this (default: no cut)
  --mjd-max 62672              # optional: keep observations with MJD <= this (default: no cut)
```

```
roman-scmf-classify
  --field ALL                  # optional: field used in roman-scmf-fit (default: ALL)
  --threshold 0.5              # optional: SN Ia if P_SNIa > threshold (default: 0.5)
```

External Data communication -- 
---------------------------
Summary: Pulls photometry and redshifts (photo-z or spec-z) from external catalogs

**Inputs**
* RA 
* Dec
* Search radius (arcsecs)

**Database outputs**
* TBD

**File outputs**
* TBD

**Provenances**
* (Input) host galaxy/host association provenance ?
* (Input) SN diaobject ?
* (Output) External search provenance?

**Compute**
* Runtime:
* CPUs:
* GPUs:
* RAM:

**Command Inputs**

Spectral Standardization --
-----------------------
Summary: Performs standardization of SNe Ia

**Inputs**
* SNe Ia spectra and/or SNe Ia lightcurves
* redshift
* estimated time of peak brightness
* host mass?
* trained salt model?

**Database outputs**
* time shift
* color shift
* brightness shift

**File outputs**


**Provenances**
* (input) SN diaobject
* (input) SN lightcurve/spectra provenance
* (output) Standardization provenance

**Compute**
* Runtime: 10s per supernova
* CPUs: 1
* GPUs: 1 (recommended; Note - at least 20 SN to take advantage of GPU)
* RAM: 5 GB

**Command Inputs**

--------------------
RAILS photo-z

Selecting zHD

Host spec

SCONE

