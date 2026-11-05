Project tracking : https://github.com/orgs/Roman-Supernova-PIT/projects/10

Overview
========

All of this assumes all codes are running in database mode, as it's for our pipeline.

"Inputs" are the things that the orchestration will need to supply to the code so it can run.

"Database Outputs" are our data products saved to the database.

"Dev Storage Outputs" are intermediate files we might want to save for diagnostic purposes, but we don't intend to be part of the "data  products" that we'll keep forever.

"Provenances", both input and output, will all need to be supplied either by config, or by the orchestration manager. Probably this will
be using provenance tags and processes rather than provenance IDs.

Many of the codes below will have additional options that can be specified on the command-line, but that are better specified in a config
file.  This may include options for which PSF we're using, etc.

Database
========

Below, "database" includes two things: (1) the PostgreSQL relational database that stores our tables, and (2) a collection of files, whose
locations are tracked by the PostgreSQL tables.

All interaction with the database happens through snappl.  Snappl also handles some non-database things.  For instance, if you use snappl for reading all Images, then you probably don't need to change *any* code to read database and non-database images, you just pass a different command-line option for the "image collection".  snappl should also generally be used to save lightcurve files, both database and
non-database.

Photometry
==========

sidecar
-------

Transient identification via difference imaging.

Triggered by:
   * New science image(s) becoming available
   * Manually

Inputs: two L2 images, a science image, and a template image

Database Outputs:
   * DiaObject records in the database
   * (Not implemented yet) DiaSource records in the database

Dev Storage Outputs:
   * Are we going to keep anything?  The difference images?

Provenances:
   * (Input) an Image provenance
   * (Output) a DiaObject provenance [thought required]
   * (Output) a DiaSource provenance

Command inputs:
   * `--config`: Path to the sidecar config file.
   * `--image-collection`: For now, this should always be "manual_rdm".
   * `--base-path`: Parent path for ``--template-path`` and ``--science-path``.
   * `--template-path`: Path to template image, relative to ``--base-path``.
   * `--science-path`: Path to science image, relative to ``--base-path``.
   * `--psf-type`: Right now, use "gaussian". Also accepted (and can be used for real Roman images): "STPSF".
   * `--backend4subtract`: Use "numpy".
   * `--no-reject-known-stars`: Pending details from MWV.
   * `--temp-dir`: Directory to write temporary files.
   * `--output-dir`: Directory to write files for keeps. 

Example call from AWS:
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
          "--no-reject-known-stars",
          "--temp-dir",
          "/snpit-dev/dev_storage/sidecar_out/",
          "--output-dir",
          "/snpit-dev/temp_dir/"
        ]
```


phrosty
-------

Lightcurves via difference imaging

Triggered by:
   * New DiaObject either from sidecar an external source (e.g. RAPID)
      --> or maybe not, maybe we only want to do this once there are enough images covering a new DiaObject
   * "Enough" new DiaSource for an existing DiaObject.
   * "Enough" new images that include existing DiaObjects.
      [TODD: think about provenances and incrementally built lightcurves]
   * Manually

Inputs:
   * DiaObject ID (this is enough to specify ra and dec)
   * List of database Image ids for science, another list for template, using the phrosty-defined CSV file format.
       [TODO: write the code that generates this list from the database!]
   * Band

Database Outputs:
   * Lightcurve record saved to the database (both table record and file)
   * diaobject_position record saved to the database

Dev Storage Outputs:
   * Decorrelated difference images (stamps)
   * PSFs

Provenances:
   * (Input) a DiaObject provenance
   * (Input) an Image provenance
   * (Output) a Lightcurve provenance


campari
-------

Lightcurves via scene modeling

Triggered by:
   * New diaobject_position records
   * Manually

Inputs:
   * DiaObject ID (this, together with diaobject_position, is enough to get
     ra/dec. Not sure how fully it's all implemented in Campari yet)
   * List of L2 images ids for science, another for template
      -or-
     Date ranges for science and template, can then get images from the database [is this true, Cole?]
   * Band

Database Outputs:
   * Lightcurve record saved to the database (both table record and file)

Dev Storage Outputs:
   * What are we saving for diagnostic purposes from campari?

Provenances:
  * (Input) a DiaObject provenance
  * (Input) a diaobject_position provenance
  * (Input) an Image provenance
  * (Output) a Lightcurve provenance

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

Strider

Frankenblast

SALT LC fits

SCONE

PARSNIP

External Data communication -- 

RAILS photo-z

Selecting zHD

Host spec

spec standardization - 

--
outside the pipeline includes: salt, scone, parsnip, & others ... 
--

