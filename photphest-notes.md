# 20250604

## Levels of "runnable" definitions
* D1: The person who wrote the software can run it.
* D2: People near the software development, but not the primary developer, can run it. 
* D3: Anyone in the PIT can run it. 
* D4: Anyone can run it. 
(Moved from "L" to "D" and away from "L" is used to describe data processing levels)

## Big-picture deadlines

* 2025-10-01: V1. AWS pipeline demo (internal). OpenUniverse FITS pipeline, ASDF demonstration. 
* 2026-04-01: V2. Full pipeline runs, but not necessarily smoothly/easily.
* 2026-10-01: V3. Software complete, waiting for data and systems to access the data.
* 2027-04-01: V4. Runs on real data from Roman.

## Goals for this week
[photphest project board](https://github.com/orgs/Roman-Supernova-PIT/projects/9/views/1)

***

1. `phrosty` paper pipeline. L1. FITS OpenUniverse files with Lauren's ePSFs (Lauren, ~Rob). 
    * Connect Lauren's ePSFs to `snappl`. 
    * Write script (not in phrosty but that uses phrosty) that produces a LC using the ePSFs. 
2. WCS (GWCS, JWST, ADSF) (Lei). 
    * Plot that shows residuals between GWCS and WCS approximation. 
3. Add variance, score image to `SFFT` (Lei, Michael, ~Lauren). 
4. `MultiSMP` package setup (Cole, Rob).
    * Be able to `pip install`. 
   `MultiSMP` refactoring (Cole, Rob). 
    * Pull `galsim` out into `snappl`. 
    * Cole promises to not care too much about the precision of the results for now. 
    * Change `MultiSMP` name to `campari`. And figure out what the 'c' in `campari` stands for.
5. NAMES
    * E.g., consider Rename `detect_supernova` to `sidecar`. 
6. Investigate `galsim` PSF, try to understand the model (Masao, ~Lauren). 
    * Take either Lauren or Cole's code, Masao figures out how to run it, and then deep-dives.
7. Wrap `detect_supernova` into a package (Michael, ~Rob). 
    * Adapt to package template.
    * Run in environment, and make sure that's what the README says. 
8. File access/config file/packaging/docker (Rob). 
    * `phrosty` and `campari` should use the same config file. 
    * Packages all installable. 
    * Abstract away all truth/`galsim` stuff to `snappl`. 
    * Build tests, particularly pertaining to auxiliary data, e.g., tds.yaml. Difference between unit testing, verification, continuous integration testing, etc. 
    * Build central location for test data so that `snappl`, `phrosty`, `campari`, and `sidecar` share the same test data. 
9. testdata
10. Keep intermediate products. `phrosty` first, then the rest (Lauren, Rob).
11. Decisions on file formats such that a database is adaptable to it later (Rob, Cole, Lauren). 

## Board Plan
![photphestgoals](https://github.com/user-attachments/assets/60a405d2-14de-4beb-82c7-fb3a80ec82db)

## Day 1 Accomplishments
MWV:
7. a. detect_supernova Ran in NERSC SNPIT environment.  Tweaked README
   b. Adapted detect_supernova to pyproject.toml package template.  PR outstanding.  https://github.com/Roman-Supernova-PIT/detect_supernova/issues/2

CFM:
1. campari now uses the package template. Further removed more dependencies on galsim WCS. Added some tests.

LNA: 
1. Converted all pickled ePSF dictionaries to our serialized format. Found I was missing 3 of them, re-ran code, generated them, converted to serialized format. Need to re-tar and upload the new tarball to Zenodo so the dataset associated with the paper is complete... but not worried about the paper's results because at most this drops ~6 stars from the analysis (0-2 per band. Each missing PSF was for different bands). 
2. `snappl` has an A25ePSF class. Need to finish PR with MWV. 

rknop:
1. Help Cole get campari in package template
2. Add Aldoroty 2025 paper EPSFs to snappl.

LH:
1. Read GWCS from Roman ASDF files. Approximate GWCS using Astropy WCS. Evaluate the coordinate transformation accuracy from detector to sky of approximated Astropy WCS compared to original GWCS in ASDF. The error is as low as 2 mas for polynomial degree = 3 or 4, and drop to nearly zero for degree >= 5 (The polynomial transformation in ASDF GWCS is 5).

## Day 2 Accomplishments

LNA:
1. Finished PR from yesterday.
2. Added ability to optionally output intermediate files in `phrosty`. Still needs to pass review. [PR here.](https://github.com/Roman-Supernova-PIT/phrosty/pull/82)

LH:
1. Add score image into RomanSNPIT/SFFT, an optimial product for transient detection.
2. Add variance image into RomanSNPIT/SFFT. It traces variance through the convolutions in SFFT, and output the variance image for decorrelation image where differential PSF photometry will be performed.
3. Improve mask image for better SFFT fitting in RomanSNPIT/SFFT. It can prevent the bright stars and sharp things from fitting, making it more stable. See pull request: (https://github.com/Roman-Supernova-PIT/sfft/pull/9)

## Day 3 Accomplishments

LNA: 
1. Finished PR from yesterday. 
2. Adjusted some arguments in `sfft` to enable future use of noise images. 
3. Update `phrosty` to be compatible with the A25ePSF class. 
4. Got the first ePSF light curves! We learned something important! See below for the R062 and H158 LCs:
![image](https://github.com/user-attachments/assets/793e3e17-a6d0-448e-9e21-0f5877d99b16) 
![image](https://github.com/user-attachments/assets/c93138e0-6658-43aa-8a9b-84260d26f231)

The ePSF scatter is better than OU for H158, but definitely worse for R062 because that photometry has a systematic offset below the model LC. Conclusion: we need color-dependent ePSFs. 

LH:
1. Add ASDF GWCS module into snappl, including the coordinate transformation between detector and sky, and the WCS conversion between ASDF and Astropy. 

MWV:
1. Ran `detect_supernova` on NERSC with new Score Image from SFFT that Lei implemented.  Did simple peak detection with `photutils` and found simulated supernova with threshold of 10.

<img width="1232" alt="supernova_negative_image" src="https://github.com/user-attachments/assets/cc2f69e8-da8c-49d5-a6f9-86b73c33bd7f" />
Caption: Supernova found in subtraction of two direct images.  (lower-left): Image 1; (lower-right) Image 2;  (upper-left) Image 1 - Image 2 diff; (upper-right) Image 1 - Image 2 score image.  The "score image" is the statistical significance of a detection.  It's an image convolved by its own PSF and appropriate normalized by the variance.


Largest remaining artifact are bright stars, which we will mask in a future Issue.

<img width="1232" alt="bright_star_residuals" src="https://github.com/user-attachments/assets/c370cbed-2b8e-4ff4-9896-483c3ed4bddd" />
Caption: Residuals from bright stars.  You can also see the square imprint as an artifact of the way the bright stars were simulated for OpenUniverse, but we also don't expect to get these cores of bright stars exactly right in general.

## Still to do

LNA: 
1. Upload fixed ePSF tarball to Zenodo
2. Incorporate variance image into `phrosty` (including intermediate output)