## Requesting Access

Contact Eric Switzer at NASA and/or Ben Rose

## Loggin in

`ssh hpc.roman.sciencecloud.nasa.gov`

## Best Practices

### Slurm and available nodes

This system uses slurm ([an introduction](https://datascience.101workbook.org/06-hpc/05-job-queue/01-slurm/02-slurm-introduction/#gsc.tab=0)) and the available nodes change often. Use `sinfo --all` to check current node types/names.

Get an interactive job/node via `salloc -p <partition name> --time=00:20:00`.

### Containers

Basics:
```bash
singularity run roman-snpit-env_cpu-dev.sif /bin/bash 
```
or
```bash
singularity run --nv roman-snpit-env_cuda-dev.sif /bin/bash
```

Full details at [[SMCE Containers]]

### Visualization Tools
https://github.com/RomanSpaceTelescope/RST_SMDC_users/blob/main/documentation/image-visualization-tools-setup.md
