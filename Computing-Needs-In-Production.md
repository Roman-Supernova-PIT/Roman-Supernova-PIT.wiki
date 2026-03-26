# Breakdown of need

For the whole HLTDS (SN Ia+), we are looking at 75k objects, 12.5M photometric values, and 575k spectra (from 14.3k hosts). (From hourglass, and will be updated. For the prism, there are the same number of pointings between Hourglass and the recommendation of the committee---with two deep pointings become wide.)


| Pipeline Component | kCPU-hrs | kGPU-hrs | Max RAM | Co-located? | I/O bound | Temp Storage | Long term storage | Data release |
|:-------------------|----------|----------|---------|-------------|-----------|--------------|-------------------|--------------|
| **Calibration** |
| Calibration Validation |
| Applying Photometric Calibration, pixels| | | | | | | HLTDS L2 | |
| **Photometry** |
| Deep Template Creation | 50 | 50 | 256 (CPU)/40 (GPU) | | | 0.5*HLTDS L2 | 0.1*HLTDS L2 | |
| Transient Detection (duplicate of DIA) | 100 | 500 | 40 GB (GPU) |  | | 4*HLTDS L2 | 2*HLTDS L2 | 
| DIA photometry | 100 | 500 | 40 GB (GPU) |  | | 2*HLTDS L2 | 100px x 100px cutouts |
| SMP photometry | 375 | --- | 256 GB (~8GB/CPU) | 
| **Prism** | 
| Prism host subtraction | 100–500 | --- | 512 GB | no | | | 512px x 512px cutouts
| 2D to 1D spectra | de minimus | --- | de minimus | | no | 
| **Characterization** |
| Training SN Models & Classifiers | 1.5 | yes | 54 GB | mostly no | --- |  
| Typing and LC fitting | 0.5 | --- | | no |
| Catalog Creation | | --- | --- | --- | --- | --- | 20 GB | 
| |
| **Total** | **1,600** | **1,050** | **< 500 GB** & **40 GB (on GPU)** | 

* Temp storage is for during the analysis or < 1 month. And assumes that we will re-do everything at once.
* Long term storage is for internal reference files, like difference images
* HLTDS L2 includes science and error arrays

---

# Examples

* detection only needs two images in memory, phrosty holds all of them.
* Need to use some CPU time to manage the GPU. This is not separate time, but coordinated with the GPU.
* phrosty GPU time is ~2 min per object at 40 GB ram per object
    * lets say its 2 min per 50 photometric data pts
    * uses a whole A100 GPU for one object.

* 1 hour per object per band. 5 bands, 75,000 objects (lots of CCSN) = 375 kCPU-hrs. From scaling up DES with Michael, Rob, Rick and Ben (Apr 24, 2025).
* 256 GB RAM is worse case scenario. We can likely reduce this with smart programing.

* Host subtraction, 1hr-days per host
    * optimistically 7 hr/ host * 7000 SNIa hosts = 50 kCPU-hrs 
    * if it takes 6 days/host * 7000 SNIa hosts * 24 hr/host = 1,000 kCPU-hrs
    * Uncertain if this scales up (from laptop results) better with many low-core count CPUs or few large-core count CPUs
* 2D-1D, 0.02 s/spectra * 575,000 spectra = 3.2 CPU-hrs. (Russel Ryan, Apr 1, 2025)
* spectral characterization, similar to 2D-1D.

* 340 core hours and 54 GB for one training run of SALTShaker with 5000k objects (Kene Anumba, Apr 1, 2025)
* 250 core hours and 40 GB for training SCONE for Hourglass (Ben Rose, Apr 1, 2025)
* 100 core hours and 40 GB for classifying with SCONE for Hourglass (Ben Rose, Apr 1, 2025)

* LCFITS: For SNIa, the SN+host photo-z fit take ~1 sec on average. For SNCC it takes x3 longer.  For physical mix of SNIa and SNCC the LCFIT speed is 2 sec/event for full sample. For systematics fits on sample after cuts (very few CCSN), about 1/sec. (Rick Kessler, Apr 21, 2025)
    * 75k objects * 2 sec/object + 20 systematics * (15k SNIa * 1 sec/SNIa) = 125 cpu-hrs