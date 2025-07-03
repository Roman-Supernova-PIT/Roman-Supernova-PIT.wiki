A set of goals of the state of readiness for the SN PIT pipeline(s) in their development up until launch and comissioning.

We will define Version 1, 2, and 3 of the pipeline in practical terms as what can the pipeline do at the end 2025 federal fiscal year (2025 Sep 30), 6 months later and then ready for commissioning.

  * Version 1 (2025 Sep 30)  
  * Version 2 (2026 Mar 31)  
  * Version 3 (2026 Sep 30)  [Launch could be as soon as this month.]
  * Version 4 (2027 Jan 31)  [Nominal commissioning, availability of real L2 data.]

Versions will be tagged and based on packages published to PyPI, or other appropriate publication system, depending on language.

Could consider creating Issues under high-level management or individual repos that list what's needed for each version and have check lists and progress.

## Photometry
  * Version 1:  Basic demonstration with simulated FITS data (OpenUniverse2024)
    * Run 100 lightcurves for difference-image photometry (phrosty), and forward-modeling (campari/MultiSMP) based on an input catalog
    * Demonstrate discovery of at least 10 supernova running detection search
    * Connect output of subtraction cat to input of photometry.
    * Can run on at least two computing systems (e.g., two of: NERSC, DCC, SMCE)
    * Make conservative estimate of resource needs.
  * Version 2:  Pipeline with reasonable results with simulated ASDF data 
    * Demonstrate achieving lightcurve recovery photometry flux requirements with simulated data.
    * Search for speed-ups for fitting efficiency in runtime and memory usage.  Second round of resource needs.
    * Deep coadd templates and reliable PSF handling
    * Measure efficiency and purity of subtraction+detection
    * A catalog->lightcurve can be run by at least one person who is not a SN PIT member
    * Determine data formats for intermediate and output products
  * Version 3:  Near Final: simulated data and available data models 
    * Work to standardize interfaces and libraries with SOC code
    * Ensure we have lightcurves of a format to hand off to cosmology fitting
    * Ready to take early data and adapt to data distribution system
    * Documentation to take new user, with some background in running astronomical codes, through steps to use software.
  * Version 4:  Ready for Commissioning Data  
    * Include all the final work to adapt to as-delivered formats and access
    * Verify that results are reasonable

## Spectroscopy
  Russell
  * Version 1: Basic spectral extraction, still with fits files
    * Simulation
      - Build suite of simulations:
        * large-scale: gets distribution functions right.  gives realistic expectation on size of region of interest for all subsequent modeling --- establishes estimated CPU requirements
        * small-scale: allows for hyper-realistic simulations (full 3d SEDs), control observational systematics (e.g. contamination, S/N, number and diversity of roll angles, PSF modeling)
    * Host Galaxy Modeling
      1. Linear reconstruction: Use of data with many rolls to reconstruct underlying 3d flux cube 
        * Produce extracted flux cubes (in fits, but there is no good library for this)
        * produce "cleaned" 2d prism images (ie. the host galaxy has been subtracted)
        * examine how S/N, number and diversity of rolls, PSF, calibrations, etc affect results
      2. SED Modeling: model host galaxy by galaxy SEDs
        * produce API to call the composite stellar population (CSP) models (this is the "BC03 code")
        * produce code to project a suite of CSPs onto a host of prism images
        * examine different techniques for sampling the posterior between a realization of a library of CSPs and the prism image(s)
      3. Direct Background Subtraction: simply measure host-galaxy light on detector, and subtract it
        * examine different techniques for directly measuring and subtracting host galaxy light (e.g. pixel infilling, spline modeling, parametric model fitting, etc.)
    * Spectral Extraction: conversion from a 2d prism image into a 1d spectrum
      - Implement "Optimal Extraction" technique (see Horne 1986)
        * use basic PSF library (from a parametric family of functions)
        * ignoring bad-pixel masking, but including inverse variance weighting for noise
  * Version 2: Refinement
    * Host-Galaxy Removal
      1. Linear reconstruction
        * extend computing techniques to cloud computing
        * examine ways of reducing reliance on monochromatic PSFs
        * integrate ASDF for input prism images
        * introduce bad pixel masking
        * trade-studies on output file types and relevant metadata
      2. SED Modeling
        * integrate multiple, independent pixels
        * introduce bad pixel masking
        * trade-studies for output file types and relevant metadata
      3. Direct subtraction
        * implement en masse processing of technique (established in V1)
    * Spectral Extraction
      - Implement empirical/effective PSF (ePSF)
        * likely requires tailor-made simulations
        * understanding of subpixel sampling
      - Implement API to combine 1d spectra based on some criteria (e.g. all 1d spectra for a given transient within a date range)
    * Begin Codebase integration: hierarchically bring all components together
      - bring the 3 techniques for host-galaxy removal together
      - bring the extraction and host-galaxy modeling together
      - bring in various utilities and ancillary (eg code to implement trace/dispersion, generation of monochromatic PSFs, etc.)
  * Version 3: Calibration and Realism
    * Continue codebase integration
      - implement end-to-end test
    * Examine realism of the calibrations (e.g. PSF, trace/dispersion, flat field, background, etc.)
    
**--- CONCERN HERE.  The spectroscopy pipeline needs a segmentation map that describes the region of the sky where the modeling should be done.  Not sure where that comes from, who is responsible, and so on. --**

## Calibration

Stefano

## Cosmology

Viv (with Tim Eifler/RSC cosmo working group)

## Characterization (typing, redshifts, salt/others, galaxy mass/other)

David Jones & Bhavin (for redshift parts)

### Host galaxy redshift and stellar population properties:
    * Version 1
        * stellar pops & redshifts (redshifts only):
             * Demonstrate working pipeline capable of producing point
               estimates of redshift with uncertainties and also provide p(z) curves,
               given simulated photometry from HLTDS.
             * Allow at least two different redshift codes as options:
               template-fitting and ML based. For SN Ia cosmology sample provide
               results from both.
             * The ML based redshift fitting code will require a training sample --
               create initial repository just for HLTDS SN Ia cosmology? Larger repo later?
        * spectral classification:
             * SNID-based classification pipeline
             * Flexible rlap, N_templates matching, or best template thresholds
        * photometric classification:
             * SCONE training/classification
        * SALTShaker
             * SALTShaker training template for Roman and LSST
             * Fully integrated in Pippin
    * Version 2:
        * stellar pops & redshifts
             * Allow use of photometry + prism spectroscopy where available.
             * Demonstrate working stellar population inference code (e.g., Prospector,
               LePhare, Bagpipes) that works with the rest of the pipeline.
             * Show that these codes can work with the expected ASDF files.

    * Version 3:
        * stellar pops & redshifts
             * Include documentation and example notebooks for end users.
             * Include ZP corrections to photometry if user provides data from
               telescopes other than Roman.
             * Ensure that outputs from redshift and stellar population fitting codes
               can be passed to downstream cosmology pipeline. E.g., how are p(z)
               curves handled downstream?

    * Version 4:
        * stellar pops & redshifts
             * Final version ready to produce catalogs for cosmology and galaxy evolution.

## Simulation

? asdf sims