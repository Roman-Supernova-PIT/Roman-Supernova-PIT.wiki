Allocations

| Computer | CPU      | GPU available | Storage | Current Usage | Access |
|----------|----------|---------------|---------|---------------|--------|
| NCCS     | 35M hrs  | yes           | 5 TB    | calibration & spec? & cat sims later? | contact Rebekah for access|
| Duke DCC | 75 nodes | yes           | 315 TB  | pixel sims & phot?   | contact Dan for access |
| Midway 2 | 1M hrs   | yes           | ~1 TB   | catalog sims  | contact Rick for access |
| NERSC    | 500 hrs  | yes           | 20 TB, shared | testing and collaborations with DESC | contact Ben for access |
| NAS (@Ames) | 0     | yes           | more than NCCS | photometry on GPU? maybe not cat sims | |

---

Data Location 

|     | Cluster | group | File Path | Point of Contact
|:----|:--------|:------|:----------|:----------------|
| Roman-DESC image sims [Roman] | Duke DCC | `cosmology` | `/hpc/group/cosmology/RomanDESC_sims_2024` | Troxel
| Roman-DESC image sims [Roman] | NERSC | `m4385` | `/global/cfs/cdirs/lsst/production/roman-desc-sims/Roman_data` | Rob Knop
| Roman-DESC image sims [Rubin/LSST] | NERSC | `lsst` ('m1727') | `/global/cfs/cdirs/lsst/production/roman-desc-sims/raw_data/` | Rob Knop
| SCC Survey Variations | Midway 2 | |  | Rick Kessler
| HLTDS Time Domain Forecast | Midway 2 | | | Ben Rose


---

* NASA [NCCS](#NCCS)
* Duke [DCC](#DCC)
* U. Chicago [Midway2](#Midway2)
* [NERSC](#NERSC)
* [NAS](#NAS)

---

# NCCS

Not a storage place.
Could be used for image subtraction and forward modeling GPU intensive.  
Spectra likely to be GPU intensive as well
Use the PRISM CPUs when working with data on ADAPT.

Details on ADAPT and getting access to project data are on [Outerspace](https://outerspace.stsci.edu/pages/viewpage.action?pageId=38176139).


# DCC

Easy access which can be maintained - can sort out accounts for PIT members group `cosmology`
Whole Dept. 30,000 available vCPU-cores and 850 GPUs for shared use
Probable use: Storage of image sims in DCC (Roman side 70 TB - DESC bigger)


# Midway2

batch jobs - https://rcc-uchicago.github.io/user-guide/slurm-sbatch/?h=squeue#squeue-status-and-reason-codes

# NERSC

Group m4385 and titled Roman Supernova Cosmology

# NAS

NASA Advanced Supercomputing, at Ames.

Has GPU. Is a lot better support than NCCS. Uses PBS (qsub) not SLURM (sbatch) so PIPPIN would need to be rewritten.