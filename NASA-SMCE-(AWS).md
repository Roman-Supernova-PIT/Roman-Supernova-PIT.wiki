## Requesting Access

Contact Eric Switzer at NASA and/or Ben Rose

## Loggin in

`ssh hpc.roman.sciencecloud.nasa.gov`

## Best Practices

### Slurm and available nodes

This system uses slurm and the available nodes change often. Use `sinfo --all` to check current node types/names.

Get an interactive job/node via `salloc -p <partition name> --time=00:20:00`.

### Containers

[[SMCE Containers]]