AKA: SMDC

## Requesting Access

Contact Eric Switzer at NASA and/or Ben Rose

## Logging in

`ssh hpc.roman.sciencecloud.nasa.gov`

There is also a cluster in AWS East1 at `hpc-east-1.roman.sciencecloud.nasa.gov`.

## Best Practices

### Slurm and available nodes

This system uses slurm ([an introduction](https://datascience.101workbook.org/06-hpc/05-job-queue/01-slurm/02-slurm-introduction/#gsc.tab=0)) and the available nodes change often. Use `sinfo --all` to check current node type names.

Get an interactive job/node via `salloc -p <node type name> --time=00:20:00`.

A more complete description of the specifications for each node time is available at [Outerspace](https://outerspace.stsci.edu/spaces/IWG/pages/406093952/HPC+in+Science+Cloud).  The main SMDC is using the East-2 cluster.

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

Also, `/mnt/roman-science` is an s3 mount in us-east1.

## Recommended `ssh` settings

Full details can be found at https://github.com/RomanSpaceTelescope/rst-smdc-onboarding/blob/main/hpc-ssh-walkthrough.md. An example ssh-config setting 

```
Host smdc-hpc
  HostName hpc.roman.sciencecloud.nasa.gov
  User <username>
  IdentityFile <location of private key>
  ServerAliveInterval 60
  ServerAliveCountMax 3

Host smdc-hpc-east1
  HostName hpc-east-1.roman.sciencecloud.nasa.gov
  User <username>
  IdentityFile <location of private key>
  ServerAliveInterval 60
  ServerAliveCountMax 3
```