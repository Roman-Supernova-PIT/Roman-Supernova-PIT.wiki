The goal is to complete the [Pathfinder resource studies](https://outerspace.stsci.edu/spaces/IWG/pages/381911199/RST+Science+Infrastructure+Overview#RSTScienceInfrastructureOverview-Phase1%3APathfinder). We are keeping internal notes on [Google Sheets](https://docs.google.com/spreadsheets/d/10n7kKzd7M68Q-jrf2RUrODeC5wPIBrARnqRdERbmkHY/edit?pli=1&gid=434976803#gid=434976803).


All 13 independent pipeline codes should test on SMDC with at least two node types. We want cpu-hrs/data. The data could be SCA or SN or anything relevant.

<details>
<summary>13 pipelines</summary>

* Pixel level calibration
* Detection & forced photometry
* Transient host association
* Query external catalogs
* Scene modeling photometry & calibration
* Spectroscopy (one roll angle)
* Spectroscopy (linear reconstruction)
* Catalog calibration corrections
* Redshifts calculations
* Host characterization, spectral
* Host characterization, photometric
* Transient typing & characterization, spectral
* Transient typing & characterization, photometric

</details>

## Example 

Example slurm submission that uses the singularity container.
```bash
#!/bin/bash
#SBATCH --partition=cpu-lg
#SBATCH --job-name=JOBNAME
#SBATCH --exclusive
#SBATCH --time=24:00:00
#SBATCH --output=%x_%j.txt

echo "Job started at $(date)"
echo "Running with $SLURM_JOB_CPUS_PER_NODE"

cd $SLURM_SUBMIT_DIR

singularity exec /data/snpit/roman-snpit-env-cpu-0.1.36.sif python run_assoc_sourceout.py

echo "Job ended at $(date)"
```

`--partition` is name of the AWS node type you want. The most up to date list of available nodes can be found on [Outerspace](https://outerspace.stsci.edu/spaces/IWG/pages/406093952/HPC+in+Science+Cloud) or via `sinfo` on SMDC. If you are comfortable, you can use --partitions in the command line rather than the submit script.

'--exclusive' uses all available cpus on the node rather than defaulting to using only one.

_Warning_: We are using AWS not a physical cluster. So there is no limit to the nodes and therefore no queue time. This means you don't need to do tricks like requesting a single cpu in order to get through the queue faster. Also, we will always pay for the full node even if SLURM only gives your job part of the node. In short, you don't need keys like:
```
--cpus-per-task
--tasks-per-node
```

## Results: Collecting job stats

After running, record the partition used as well as the "Job ID", "Cores", "Job Wall-clock time", and "Memory Utilized" for a given job by running `jobstats <jobid>`. Please communicate these to Ben Rose. If `jobstats` does not work try `scontrol show job <jobid>`.