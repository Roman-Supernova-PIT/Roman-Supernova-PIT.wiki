# Computing Systems

## Systems and Allocations
| Computer | Institution | CPU      | GPU | Storage | Current Usage | Contact for Access |
|----------|-------------|----------:|-----|---------:|---------------|--------|
| [NCCS](#NCCS)     | NASA | 35M core hrs  | yes           | 80 TB    | calibration & spec? & cat sims later? | Ben Rose |
| [DCC](#DCC) | Duke | 15 cosmo-nodes (60 cores, 500 GB RAM) | yes           | 315 TB  | pixel sims & phot?   | Dan Scolnic |
| [Midway2](#Midway2) | U. Chicago | 1M core hrs   | yes           | ~1 TB   | catalog sims  | Rick Kessler |
| [NERSC](#NERSC)    | DOE/LBNL | 15k node hrs  | 2k node hrs | 20 TB, shared | testing and collaborations with DESC | Rob Knop or Ben Rose |
| [NAS](#NAS)  | NASA/Ames | 0     | yes           | >5 TB | photometry on GPU? maybe not cat sims | tbd |
| [[Roman Research Nexus]] | STScI | low | low | low | testing pipelines | Ben |
| [[NASA SMDC (AWS)]] | Goddard | low | lower | many TB | testing data flow | Ben & Eric Switzer | 


---

## Datasets and Locations

### Open Universe (Roman-DESC) image sims

| Cluster | group | File Path | Point of Contact| Notes|
|:--------|:------|:----------|:----------------|:-----|
| Duke DCC | `cosmology` | `/hpc/group/cosmology/OpenUniverse2024` | Troxel | Roman only |
| NERSC | `m4385` | `/global/cfs/cdirs/lsst/shared/external/roman-desc-sims/Roman_data` | Rob Knop | Roman only |
| NERSC | `lsst` ('m1727') | `/global/cfs/cdirs/lsst/production/roman-desc-sims/raw_data` | Rob Knop | Rubin & LSST |
| NERSC | `lsst` ('m1727') | `/global/cfs/cdirs/lsst/www/DESC_TD_PUBLIC/Roman+DESC` | Rob Knop | Transient truth files |
| NASA NCCS | s2996 | `/discover/nobackup/projects/snpit/OpenUniverse2024` | Ben Rose | Roman TDS only |
| Roman Science Platform |  | | | in asdf format |
| Open Universe AWS Bucket | `s3://nasa-irsa-simulations/openuniverse2024/roman/` | Nothing permanent, but you can use mount-s3 to make it available where you want.  E.g., `mkdir s3_mount; mount-s3 --no-sign-request s3://nasa-irsa-simulations/openuniverse2024/roman/ s3_mount`
 | | Roman only |

### Roman ImSim/ RomanCal image sims (examples made by Rebekah Hounsell)

| Cluster | group | File Path | Point of Contact | Notes |
|:--------|:------|:----------|:-----------------|:------|
| Midway  |       | /project2/rkessler/SURVEYS/ROMAN/USERS/rhounsell/romanisim | Rebekah Hounsell | |
| NERSC   |       | /global/cfs/cdirs/m4385/sample_asdf_data | Rob Knop | |

### Catalog sims

| Cluster | group | File Path | Point of Contact| Notes|
|:--------|:------|:----------|:----------------|:-----|
| Midway 2 | |  | Rick Kessler | SCC Survey Variations |
| Midway 2 | | `$SNANA_ROMAN_USERS/brose3/roman`, `$PIPPIN_OUTPUT/PIPPIN_ROMAN_TRANS/`| Ben Rose | Hourglass | 
| NERSC | | `/global/cfs/cdirs/m4385/Sundial` | Jillian Paulin | Sundial | 
| Midway 2 | | `$PIPPIN_OUTPUT/JP_JUN24_SUNDIAL` | Jillian Paulin | Sundial | 
| SMDC | | `/data/snpit/sundial` | Jillian Paulin | Sundial | 


### TVAC data

| Cluster | group | File Path | Point of Contact| Notes|
|:--------|:------|:----------|:----------------|:-----|
| NASA NCCS, adapt | j1001 | ? | Rebekah Hounsell | TVAC 2 data |

### SOC-HLTDS-sims-v0.1
| Cluster | group | File Path | Point of Contact| Notes|
|:--------|:------|:----------|:----------------|:-----|
| NASA SMCE| | /data/brose/SOC-HLTDS-sims-v0.1 | Tyler Desjardins (STScI) | Sample asdf and parquet files + truth tables. |
| NERSC   | | /pscratch/sd/m/masao/roman_snpit/SOC-HLTDS-sims-v0.1 | Tyler Desjardins (STScI) | |

## Desired sample datasets

* Single example SCA for each filter
* 1 SCA (1 filter is fine) all epochs.

---
# Activating the SNPIT env

Each time you log in you will need to run (or add to you login scripts):

- DCC: `source /hpc/group/cosmology/roman-sn-pit/conda_env/setup_roman_snpit.sh`
- NERSC: `source /global/cfs/cdirs/m4385/setup_roman_snpit.sh`
- Roman Science Platform: `source /teams/orca/environment/setup_roman_snpit.sh`
- NCCS: `source /discover/nobackup/projects/snpit/environment/setup_roman_snpit.sh`


It may be convenient to adjust your Conda environment display setting with `conda config --set env_prompt '({name})'`.
This makes it so Conda environments defined by a path only show the final folder, and not the full path.

<details>

<summary>Conda Zero to Running</summary>

This is what got me (Ben Rose) from zero to installing a new env from a file on the DCC.

```bash
   module load Anaconda3/2024.02
   conda init zsh
   cd /hpc/group/cosmology/roman-sn-pit/conda_env/
   conda env create -f sn_pit_dev.yaml -p ./envs/sn-pit-dev
   conda config --set env_prompt '({name})'
   conda activate /hpc/group/cosmology/roman-sn-pit/conda_env/envs/sn-pit-dev
```
</details>

---
# System Details



## NCCS

Not a storage place.
Could be used for image subtraction and forward modeling GPU intensive.  
Spectra likely to be GPU intensive as well
Use the PRISM CPUs when working with data on ADAPT.

Details on ADAPT and getting access to project data are on [Outerspace](https://outerspace.stsci.edu/pages/viewpage.action?pageId=38176139).

### Requesting access

- Complete the NCCS User Administration Request Form, available from the NCCS Web-site
at the following URL: [https://www.nccs.nasa.gov/sites/default/files/NCCS_User_Administration_Request_Form_Fillable_1.pdf](https://nam02.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.nccs.nasa.gov%2Fsites%2Fdefault%2Ffiles%2FNCCS_User_Administration_Request_Form_Fillable_1.pdf&data=05%7C02%7CBen_Rose%40baylor.edu%7Cff5cfb2f02c24c5e875208dc275e6adb%7C22d2fb35256a459bbcf4dc23d42dc0a4%7C0%7C0%7C638428533726416451%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=PHLA3I9aNtTVVsXI8xwHY%2BTsv1NF4GDKS2SUgbUALLg%3D&reserved=0)
    - On the form please specify the following:
    - Type of request: Addition
    - NCCS Computing system to add: b
    - Preferred Shell Program: Bourne-again Shell (bash)
    - Computational Project: S2996, Rose, Add
    - Section IV. Select no to EAR and ITAR.
    - If you want access to calibration data, include the following
        - section II, question 3: select add for d
        - section II, question 4: include "ROMANST; PRISM" and mark Add.
        - Computational Project: j1001, Jennifer Yin, Add
- Forward your completed form to [Ben Rose](mailto:ben_rose@baylor.edu) for his review and signature
- Ben will send the application to Jennifer Yin [xianghong.yin@nasa.gov](mailto:xianghong.yin@nasa.gov) if needed.
- Ben will request NASA identities via Ryan Smallcomb [ryan.smallcomb@nasa.gov](mailto:ryan.smallcomb@nasa.gov).
- Ben then signs the completed forms and forwards to the NCCS via [support@nccs.nasa.gov](mailto:support@nccs.nasa.gov), for processing.

Please contact Ben Rose or the NCCS support help desk ([support@nccs.nasa.gov](mailto:support@nccs.nasa.gov)) if you run into any problems.


## DCC

Easy access which can be maintained - can sort out accounts for PIT members group `cosmology`
Whole Dept. 30,000 available vCPU-cores and 850 GPUs for shared use
Probable use: Storage of image sims in DCC (Roman side 70 TB - DESC bigger)

### Requesting Access

Contact Dan Scolnic.


### Example of Interactive Node

`srun -n 1 -N 1 -t 4:00:00 --mem 20000 -p cosmology --account=cosmology --pty bash -I`

## Midway2

batch jobs - https://rcc-uchicago.github.io/user-guide/slurm-sbatch/?h=squeue#squeue-status-and-reason-codes

## NERSC

Group m4385 and titled Roman Supernova Cosmology

### Requesting Access

Follow instructions at https://docs.nersc.gov/accounts/ and use group ID m4385.

## NAS

NASA Advanced Supercomputing, at Ames.

Has GPU. Is a lot better support than NCCS. Uses PBS (qsub) not SLURM (sbatch) so PIPPIN would need to be rewritten.