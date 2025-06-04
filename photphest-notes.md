# 20250604

## Levels of ``runnable'' definitions
* L1: The person who wrote the software can run it.
* L2: People near the software development, but not the primary developer, can run it. 
* L3: Anyone in the PIT can run it. 
* L4: Anyone can run it. 

## Big-picture deadlines

* 20251001: L2. AWS pipeline demo (internal). OpenUniverse, ASDF. 
* 20260401: L3. Full pipeline runs, but not necessarily smoothly/easily.
* 20261001: L3. Software complete, waiting for data and systems to access the data.
* 20270401: L4. 

## Goals for this week

* `phrosty` paper pipeline. L1. FITS OpenUniverse files with Lauren's ePSFs (Lauren). 
* WCS (GWCS, JWST, ADSF) (Lei). 
* Add score image to `phrosty` (Lei). 
* `MultiSMP` package setup.
* `MultiSMP` refactoring. 
* Change `MultiSMP` name to `campari`. And figure out what the 'c' in `campari` stands for.
* Investigate `galsim` PSF, try to understand the model (Masao). 
* Wrap `detect_supernova` into a package (Michael). 
* Rename `detect_supernova` to `sidecar` (Michael). 
* File access/config file/packaging/docker. `phrosty` and `campari` should use the same config file (Rob). 
* Abstract away all truth/`galsim` stuff to `snappl` (Rob). 
* Build tests, particularly pertaining to auxiliary data, e.g., tds.yaml. Difference between unit testing, verification, continuous integration testing, etc. 
* Build central location for test data so that `snappl`, `phrosty`, `campari`, and `sidecar` share the same test data. 