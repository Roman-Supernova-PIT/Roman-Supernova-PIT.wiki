AKA: SMDC

## Requesting Access

* Notify Ben Rose that you are making a request.
* Submit a ticket at https://github.com/RomanSpaceTelescope/rst-smdc-onboarding/issues or https://github.com/orgs/RomanSpaceTelescope/projects/1.
    * Caveat: you need to be a member of the Roman Space Telescope Github Org, or know a colleague who is who can submit a ticket on your behalf.
* Send your public ssh key to [eric.r.switzer@nasa.gov](mailto:eric.r.switzer@nasa.gov)

Further details at https://outerspace.stsci.edu/spaces/IWG/pages/406093952/HPC+in+Science+Cloud.

## Logging in

`ssh <user>@hpc.roman.sciencecloud.nasa.gov`

There is also a cluster in AWS East1 at `hpc-east-1.roman.sciencecloud.nasa.gov`. An example ssh-config setting:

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

Full details can be found at https://github.com/RomanSpaceTelescope/rst-smdc-onboarding/blob/main/hpc-ssh-walkthrough.md. 

## File System and storage

For most things, store data in `/data/snpit` or another `/data` folder. For lot of files (like sims) use `/mnt/roman-science-east-2/snpit`. Also, `/mnt/roman-science` is an s3 mount in us-east1—physically close to the RRN servers.

Current file system descriptions can be found at https://outerspace.stsci.edu/spaces/IWG/pages/413204740/RST+Science+Infrastructure+Primer#RSTScienceInfrastructurePrimer-Filesystems. 


## Best Practices

### Slurm and available nodes

This system uses slurm ([an introduction](https://datascience.101workbook.org/06-hpc/05-job-queue/01-slurm/02-slurm-introduction/#gsc.tab=0)) and the available nodes change often. Use `sinfo --all` to check current node type names.

Get an interactive job/node via `salloc -p <node type name> --time=00:20:00`.

A more complete description of the specifications for each node time is available at [Outerspace](https://outerspace.stsci.edu/spaces/IWG/pages/406093952/HPC+in+Science+Cloud).  The main SMDC is using the East-2 cluster.

### Packages via spack

https://github.com/Roman-Supernova-PIT/Roman-Supernova-PIT/wiki/SMCE-Containers#troubleshooting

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


