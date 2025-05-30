A set of goals of the state of readiness for the SN PIT pipeline(s) in their development up until launch and comissioning.

We will define Version 1, 2, and 3 of the pipeline in practical terms as what can the pipeline do at the end 2025 federal fiscal year (2025 Sep 30), 6 months later and then ready for commissioning.

Version 1 (2025 Sep 30)  
Version 2 (2026 Mar 31)  
Version 3 (2026 Sep 30)  [Launch could be as soon as this month.]
Version 4 (2027 Jan 31)  [Nominal commissioning, availability of real L2 data.]

Versions will be based on packages published to (e.g.,) PyPI.

Could consider creating Issues under high-level management or individual repos that list what's needed for each version and have check lists and progress.

## Photometry
Version 1:  Basic demonstration with simulated FITS data (OpenUniverse2024)
  * Run 100 lightcurves for phrosty, and MultiSMP based on input catalog
  * Demonstrate discovery of at least 10 supernova running detection search, connect output cat to input of photometry.
  * Can run on at least two computing systems (e.g., two of: NERSC, DCC, SMCE)
Version 2:  Pipeline with reasonable results with simulated ASDF data 
  * Demonstrate achieving lightcurve recovery photometry flux requirements with simulated data.
  * Search for speed-ups for fitting efficiency.
  * Deep coadd templates and reliable PSF handling
  * Measure efficiency and purity
  * A catalog->lightcurve can be run by at least one person who is not a SN PIT member
Version 3:  Near Final: simulated data and available data models 
  * Work to standardize interfaces and libraries with SOC code
  * Ensure we have lightcurves of a format to hand off to cosmology fitting
  * Ready to take early data and adapt to data distribution system
Version 4:  Ready for Commissioning Data  
  * Include all the final work to adapt to as-delivered formats and access
  * Verify that results are reasonable

## Spectroscopy

## Calibration

## Cosmology

## Characterization

## Simulation