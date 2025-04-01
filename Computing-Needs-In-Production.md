# Breakdown of need

For the whole HLTDS (SN Ia+), we are looking at 75k objects, 12.5M photometric values, and 575k spectra. (From hourglass. Will be updated)


| Pipeline Component | kCPU-hrs | kGPU-hrs | max ram | I/O bound | Temp Storage | Long term storage | Data release |
|:-------------------|----------|----------|---------|-----------|--------------|-------------------|--------------|
| **Calibration** |
| Calibration Validation |
| Applying Photometric Calibration | 
| **Photometry** |
| Deep Template Creation | 
| Transient Detection | 
| DIA photometry | | 500 | 100 GB (on GPU) | 
| SMP photometry |
| **Prism** | 
| Prism host subtraction | | unknown | 500 GB |
| 2D to 1D spectra |
| **Characterization** |
| Training SN Models & Classifiers | 1.5 | yes | 54 GB | --- |  
| Typing and LC fitting | 
| Catalog Creation | | --- | --- | --- | --- | --- | 20 GB | 

* Temp storage is for during the analysis
* Long term storage is for internal reference files, like difference images

---

# Examples

* phrosty GPU time is ~2 min per object at 40 GB ram per object
    * lets say its 2 min per 50 photometric data pts
    * uses a whole A100 GPU for one object.

* 340 core hours and 54 GB for one training run of SALTShaker with 5000k objects (Kene Anumba)
* 250 core hours and 40 GB for training SCONE for Hourglass (Ben Rose)
* 100 core hours and 40 GB for classifying with SCONE for Hourglass (Ben Rose)