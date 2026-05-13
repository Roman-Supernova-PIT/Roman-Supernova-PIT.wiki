This guide will walk you through some of the basics of using containers on the SMCE AWS Roman Cluster.

## Prerequisites

- Access to the SMCE AWS Roman Cluster
- Basic knowledge of terminal commands


### Working with PIT images

We already have container files on the SMDC. For now they are in /data/snpit but might move to a subfolder later.

Containers can be run via: 
```bash
singularity run /data/snpit/roman-snpit-env-cpu-0.1.36.sif /bin/bash 
```
for CPU tasks and 
```bash
singularity run --nv /data/snpit/roman-snpit-env-cuda-dev-0.1.36.sif /bin/bash
```
for GPU tasks.

If you want an writable python environment, so you can use `pip install -e .`
```bash
singularity overlay create --sparse --size 1024 pit_overlay && singularity run --overlay pit_overlay /data/snpit/roman-snpit-env-cpu-0.1.36.sif /bin/bash
```

Once inside the container, run
```bash
python -m virtualenv new_venv
source new_venv/bin/activate
```
Now you can pip install your own package.

### Pulling new containers 

Do this with caution, and use the script `/data/snpit/snpit-batch-cpu.sh` or `*-gpu.sh`. 

### Singularity and GPUs (older notes)

Singularity is a leaky container, it is not fully isolated like Docker. Therefore, the options and linked libraries are very different to run on a GPU with Singularity than with with Docker.

A test container can be downloaded by running:
```bash
singularity pull docker://rknop/roman-snpit-env:cuda-dev 
```
on Mar 10, 2026, this was taking 85 mins to download.

```bash
singularity run --nv /data/snpit/roman-snpit-env-cuda-dev-0.1.36.sif /bin/bash
```

There is also an example of this in https://roman-supernova-pit.github.io/phrosty/usage.html "Run the container" section.

You can check that things are working with the command `nvidia-smi`. 

This tensor flow example works on smce https://docs.sylabs.io/guides/3.5/user-guide/gpu.html#example-tensorflow-gpu.

## Troubleshooting

- If you encounter any issues, please contact your system administrator or support team

### if you don't have singularity.

The recommended containers are Singularity. This can be loaded directly from `spack`:
```bash
spack load singularityce
```
- this singularityce might be dead now.

*Aside:* To get `spack` run `source /shared/spack/share/spack/setup-env.sh`. 

To see all available Singularity options run:
```bash
~$ spack list singularity
singularity      singularity-hpc     singularityce
singularity-eos  singularity-legacy
==> 5 packages
```


## Appendix, Podman 

Currently not recommended, but here is how we installed it during testing.

```bash
source /shared/spack/share/spack/setup-env.sh
spack load podman@4.5.1
```

---
* author: Benjamin Rose
* date: Feb 27, 2026