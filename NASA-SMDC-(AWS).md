AKA: SMDC

## Requesting Access

Contact Eric Switzer at NASA and/or Ben Rose

## Loggin in

`ssh hpc.roman.sciencecloud.nasa.gov`

There is also a cluster in AWS East1 at `hpc-east-1.roman.sciencecloud.nasa.gov`.

## Best Practices

### Slurm and available nodes

This system uses slurm ([an introduction](https://datascience.101workbook.org/06-hpc/05-job-queue/01-slurm/02-slurm-introduction/#gsc.tab=0)) and the available nodes change often. Use `sinfo --all` to check current node types/names.

Get an interactive job/node via `salloc -p <partition name> --time=00:20:00`.

Current node types are available on [Outerspace](https://outerspace.stsci.edu/spaces/IWG/pages/406093952/HPC+in+Science+Cloud). You can get a list of descriptive names of node types by running `sinfo`.  The main SMDC is using the East-2 cluster.

### Containers

Basics:
Containers can be run via: 
```bash
singularity run /data/snpit/roman-snpit-env-cpu-0.1.36.sif /bin/bash 
```
for CPU tasks and 
```bash
singularity run --nv /data/snpit/roman-snpit-env-cuda-dev-0.1.36.sif /bin/bash
```
for GPU tasks.


Full details at [[SMCE Containers]]

### Visualization Tools
https://github.com/RomanSpaceTelescope/RST_SMDC_users/blob/main/documentation/image-visualization-tools-setup.md

## File System

For most things, store data in `/data/snpit` or another `/data` folder.

Also, `/mnt/roman-science` is an s3 mount in us-east1 (we think). If you log into the old/deactivated us-east-1 head node, there is a cpu cluster available via slurm, and the same /mnt/roman-science/ directory
