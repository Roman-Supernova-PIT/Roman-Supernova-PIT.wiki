This guide will walk you through some of the basics of using containers on the SMCE AWS Roman Cluster.

## Prerequisites

- Access to the SMCE AWS Roman Cluster
- Basic knowledge of terminal commands

## Singularity

The recommended containers are Singularity. This can be loaded directly from `spack`:
```bash
spack load singularityce
```

*Aside:* To get `spack` run `source /shared/spack/share/spack/setup-env.sh`. 

To see all available Singularity options run:
```bash
~$ spack list singularity
singularity      singularity-hpc     singularityce
singularity-eos  singularity-legacy
==> 5 packages
```

### Working with basic (cpu) Docker images

Images will can be pulled via `singularity pull`, for example:
```bash
singularity pull -U docker://rknop/roman-snpit-env:cpu-dev
```

This saves a .sif file in the local directory. So running `ls *.sif` is like `docker list`.

Containers can be run from local images (a cached/`pull`ed image): 
```bash
singularity run roman-snpit-env_cpu-dev.sif /bin/bash 
```
Images can also be download at run time:
```bash
singularity run docker://rknop/roman-snpit-env:cpu-dev /bin/bash 
```

### Singularity and GPUs

Singularity is a leaky container, it is not fully isolated like Docker. Therefore, the options and linked libraries are very different to run on a GPU with Singularity than with with Docker.

A test container can be downloaded by running:
```bash
singularity pull -U docker://rknop/roman-snpit-env:cuda-dev 
```

*To do:* Still working on developing the best way to run a container with GPU access.

```bash
singularity run --nv roman-snpit-env-cuda-dev.sif /bin/bash
```

There is also an example of this in https://roman-supernova-pit.github.io/phrosty/usage.html "Run the container" section.

You can check that things are working with the command `nvidia-smi`. 

This tensor flow example works on smce https://docs.sylabs.io/guides/3.5/user-guide/gpu.html#example-tensorflow-gpu.

## Troubleshooting

- If you encounter any issues, please contact your system administrator or support team


## Appendix, Podman 

Currently not recommended, but here is how we installed it during testing.

```bash
source /shared/spack/share/spack/setup-env.sh
spack load podman@4.5.1
```

---
* author: Benjamin Rose
* date: Feb 27, 2026