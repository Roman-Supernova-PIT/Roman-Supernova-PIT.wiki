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

## Requesting access

- Complete the NCCS User Administration Request Form, available from the NCCS Web-site
at the following URL: [https://www.nccs.nasa.gov/sites/default/files/NCCS_User_Administration_Request_Form_Fillable_1.pdf](https://nam02.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.nccs.nasa.gov%2Fsites%2Fdefault%2Ffiles%2FNCCS_User_Administration_Request_Form_Fillable_1.pdf&data=05%7C02%7CBen_Rose%40baylor.edu%7Cff5cfb2f02c24c5e875208dc275e6adb%7C22d2fb35256a459bbcf4dc23d42dc0a4%7C0%7C0%7C638428533726416451%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=PHLA3I9aNtTVVsXI8xwHY%2BTsv1NF4GDKS2SUgbUALLg%3D&reserved=0)
    - On the form please specify the following:
    - Type of request: Addition
    - NCCS Computing system to add: b and d
    - Preferred Shell Program: Bourne-again Shell (bash)
    - Computational Project: S2996, Scolnic, Add
- Forward your completed form to Dan for his review and signature
- Dan then signs the completed forms and forwards to the NCCS via [support@nccs.nasa.gov](mailto:support@nccs.nasa.gov), for processing.

Please contact Rebekah, Ben, Dan, or the NCCS support help desk ([support@nccs.nasa.gov](mailto:support@nccs.nasa.gov)) if you run into any problems.



# DCC

Easy access which can be maintained - can sort out accounts for PIT members group `cosmology`
Whole Dept. 30,000 available vCPU-cores and 850 GPUs for shared use
Probable use: Storage of image sims in DCC (Roman side 70 TB - DESC bigger)

## Activating conda

Each time you log in you will need to run (or add to you login script).
```
module load Anaconda3/2024.02
conda activate /hpc/group/cosmology/roman-sn-pit/conda_env/envs/sn-pit-dev
```

The first time, you will need to run `conda init bash` after `module load Anaconda3/2024.02`. This assumes
that you are using bash; if you are using another shell perform the proper conda init.
It may be convenient to adjust environment path names with `conda config --set env_prompt '({name})'`.

<details>

<summary>Conda Installation Instructions</summary>

This is what got me from zero to installing a new env from a file.

```bash
   module load Anaconda3/2024.02
   conda init $SHELL
   cd /hpc/group/cosmology/roman-sn-pit/conda_env/
   conda env create -f sn_pit_dev.yaml -p ./envs/sn-pit-dev
   conda config --set env_prompt '({name})'
   conda activate /hpc/group/cosmology/roman-sn-pit/conda_env/envs/sn-pit-dev
```
</details>


# Midway2

batch jobs - https://rcc-uchicago.github.io/user-guide/slurm-sbatch/?h=squeue#squeue-status-and-reason-codes

# NERSC

Group m4385 and titled Roman Supernova Cosmology

# NAS

NASA Advanced Supercomputing, at Ames.

Has GPU. Is a lot better support than NCCS. Uses PBS (qsub) not SLURM (sbatch) so PIPPIN would need to be rewritten.