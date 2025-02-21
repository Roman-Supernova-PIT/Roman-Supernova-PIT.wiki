**I want to work with the OpenUniverse sims. Where do I start?**

See my slides about this: [https://docs.google.com/presentation/d/1qcSATHqcus2co623QINdPB-urO_POS6nUp4kLEVSFd0/edit?usp=sharing](https://docs.google.com/presentation/d/1qcSATHqcus2co623QINdPB-urO_POS6nUp4kLEVSFd0/edit?usp=sharing)

***

**Where can I find the OpenUniverse sims?**

* They are publicly available here: [https://irsa.ipac.caltech.edu/data/theory/openuniverse2024/overview.html](https://irsa.ipac.caltech.edu/data/theory/openuniverse2024/overview.html)
* The transient models (truth light curves) are here: [https://zenodo.org/records/14749318](https://zenodo.org/records/14749318)
* The path to the sims in DCC is `/hpc/group/cosmology/OpenUniverse2024/`. 
The SNANA parquet files (tables with things like RA, dec, z, ...) are at `/hpc/group/cosmology/OpenUniverse2024/roman_rubin_cats_v1.1.2_faint`. 
The corresponding SNANA truth light curves are in `/hpc/group/cosmology/OpenUniverse2024/ROMAN+LSST_LARGE_SNIa-normal`. 
* The path to the sims in NERSC is `/global/cfs/cdirs/lsst/shared/external/roman-desc-sims/Roman_data`. 
* You can also check [https://github.com/Roman-Supernova-PIT/Roman-Supernova-PIT/wiki/Computing-Resources#datasets-and-locations](https://github.com/Roman-Supernova-PIT/Roman-Supernova-PIT/wiki/Computing-Resources#datasets-and-locations) for the locations of the OpenUniverse datasets. 
* The corresponding publication is at [https://ui.adsabs.harvard.edu/abs/2025arXiv250105632O/abstract](https://ui.adsabs.harvard.edu/abs/2025arXiv250105632O/abstract).

*** 

**What's a good OpenUniverse test SN Ia to use?**

Use object ID 20172782. It is relatively nearby, bright, separated from its host galaxy, and well-sampled. 

RA = 7.551093989996849 \
Dec = -44.8071792854653 \
z ~ 0.36 

A good template image (i.e. the SN is not in this image) to use is R062, 6, 17. \
A good science image (i.e. the SN is in this image) to use is R062, 35083, 8. 

*** 

**How do I identify images with certain coordinates, or find transients with certain criteria?**

Use Rob's database: [https://github.com/Roman-Supernova-PIT/roman-desc-simdex/blob/main/documentation.ipynb](https://github.com/Roman-Supernova-PIT/roman-desc-simdex/blob/main/documentation.ipynb)

*** 

**How do I get the correct PSF for the OpenUniverse sims?**

I don't know. The input PSFs are from `galsim` (https://github.com/Roman-Supernova-PIT/phrosty/blob/main/phrosty/imagesubtraction.py#L239), but I can't get our scatter lower than ~20 mmag using these. I have gotten our scatter down to ~8 mmag using `photutils.psf.EPSFBuilder` (https://photutils.readthedocs.io/en/latest/user_guide/epsf.html), with dividing a chip into a 4x4 grid and using stars across multiple images from that chip (because the PSF is a function of the detector itself, not where the telescope is pointing). 

*** 

**How do I zeropoint the OpenUniverse sims?**

See the below code snippet. Note that you can only zeropoint the information in the truth files this way--_not_ something you measure yourself with your own photometry code. 

```
from galsim import roman

exptime = {'F184': 901.175,
           'J129': 302.275,
           'H158': 302.275,
           'K213': 901.175,
           'R062': 161.025,
           'Y106': 302.275,
           'Z087': 101.7}

area_eff = roman.collecting_area
# This is what’s in the ‘mag’ column of the truth txt files:
truth_txt[‘mag’] = -2.5 * np.log10(truth_txt[‘flux’]) + roman.getBandpasses()[band].zeropoint

# This is what’s in the image headers: 
header[‘ZPTMAG’] = 2.5 * np.log10(exptime[band] * area_eff)

zeropointed_truth_mags = truth_txt[‘mag’] + header[‘ZPTMAG’]

```

***

**Where are the simulated difference images?**

There is currently no set of premade difference images. However, you can run `phrosty` by following Rob's tutorial: https://github.com/Roman-Supernova-PIT/phrosty/tree/main/examples/perlmutter