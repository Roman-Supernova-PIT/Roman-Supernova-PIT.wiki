This guide will walk you through some of the basics of using containers on the SMCE AWS Roman Cluster.

## Prerequisites

- Access to the SMCE AWS Roman Cluster
- Basic knowledge of terminal commands


### Working with PIT images

We already have container files on the SMDC. For now they are in /data/snpit but might move to a subfolder later.

Containers can be run via: 
```bash
singularity run /data/snpit/roman-snpit-env-cpu-0.1.41.sif /bin/bash 
```
for CPU tasks and 
```bash
singularity run --nv /data/snpit/roman-snpit-env-cuda-dev-0.1.41.sif /bin/bash
```
for GPU tasks.

If you want an writable python environment, so you can use `pip install -e .`
```bash
singularity overlay create --sparse --size 1024 pit_overlay.img
singularity run --overlay pit_overlay.img /data/snpit/roman-snpit-env-cpu-0.1.41.sif /bin/bash
```

Once inside the container, run
```bash
python -m virtualenv new_venv
source new_venv/bin/activate
```
Now you can pip install your own package.

### Example of running romanisim

Do the above to get your own overlay and Python environment.  Then you can pip install romancal:

```
pip install romancal
```
The pip install takes a while.  Perhaps 10 minutes.  I (MWV) am not sure why; filesystem lots of small-file access, compiling on S3, mumble, mumble.

Now you're going to get a specified node that's not the login node to get enough memory to do anything.  The login nodes you get only has ~< 4 GB of memory.  Since we're in a system set up to emulate SBATCH, we can `salloc` to get a node.

First exit from the container above so we can return to an environment in which we have SBATCH tools:

```
salloc -p mem-med --time 00:20:00
```
Notes:
  * The --time part is optional, but I'm in the general habit of specifying a time limit in case I forget to log out of nodes.
  * The `salloc` command will tell you the name of the node you get, and you can ssh into that node from another session from the SMDC login node.  E.g., 
```
wmwoodvasey@ip-10-20-1-79:~$ salloc -p mem-med --time 00:20:00
salloc: Granted job allocation 3300
salloc: Waiting for resource configuration
salloc: Nodes mem-med-dy-r6i-2xlarge-1 are ready for job
```
And then I can `ssh mem-med-dy-r6i-2xlarge-1` from another login to SMDC.

Then from that new node:

```
singularity run --overlay pit_overlay.img /data/snpit/roman-snpit-env-cpu-0.1.41.sif /bin/bash
source new_venv/bin/activate
```

To get your environment

And set the environment variables for CRDS  (eventually you'll want these in a bashrc, and this is an example of the kind of environment curating we'd like to provide):
```
export CRDS_PATH=${HOME}/crds_cache
mkdir -p ${CRDS_PATH}
export CRDS_SERVER_URL=https://roman-crds.stsci.edu
```

Create a catalog file
```
printf "ra,dec,type,n,half_light_radius,pa,ba,F087\n270.36,65.52,PSF,-1.0,0.0,0.0,1.0,3e-9" > catalog.csv
```

and run `romanisim-make-image`:

```
romanisim-make-image out_bright.asdf --psftype stpsf --catalog catalog.csv --usecrds
```

[MWV: 2026-05-15]  I found running `romanisim-make-image` qualitatively slower on SMDC than on NERSC.  I'll gather more quantitative timing information in the future.  I took 4 minutes on the `med-mem` node I used on SMDC.

You can do the above in batch with two files.  An SBATCH file, we could call it `test.sbatch`, to control the job and whose only line is to run the container:
```
#!/bin/bash
#SBATCH -p mem-med
#SBATCH --time 00:20:00
#SBATCH --output test.out

singularity run --overlay pit_overlay.img /data/snpit/roman-snpit-env-cpu-0.1.41.sif /bin/bash ${PWD}/test.sh
```

(MWV: The ${PWD} above isn't necessary, or even really correct.  I put it there to remind me that make sure you know where the script file is in an absolute sense is important if you're running the `sbatch` from a different directory.)

and then the `test.sh` file that is actually run by the `singularity run ... /bin/bash` line:

```
source ${HOME}/new_venv/bin/activate

export CRDS_PATH=${HOME}/crds_cache
mkdir -p ${CRDS_PATH}
export CRDS_SERVER_URL=https://roman-crds.stsci.edu

romanisim-make-image out_bright.asdf --psftype stpsf --catalog catalog.csv --usecrds
```

The submit by running `sbatch test.sbatch` from the environment you're in when you first log in to SMDC (the singularity image doesn't have the sbatch related software installed).

### Pulling new containers 

For this to complete in a reasonable amount of time, you need to work somewhere where you have fast temporary access.  A `mem-med` node will work for this.

Get the node with
```
salloc -p mem-med
```

Once you're there, leave that terminal open.  In another terminal, run `squeue --me` to figure out which node you were allocated, and then `ssh` into that same node.  (The reason for this is that the session you're in from the `salloc` command does not have all of your groups set up!  This is a problematic shortcoming of SMDC.)

In this second session on the `mem-med` node, run:
```
APPTAINER_TMPDIR=/dev/shm apptainer pull <imagename>.sif <imagelocation>
```

where `<imagename>.sif` is where the singularity image is written.  If you're doing this for yourself, put it where you're want it.  If you're doing this for the PIT, then you will want `<imagename>.sif` to be one of:

* `/data/snpit/roman-snpit-env-cpu-x.y.z.sif`
* `/data/snpit/roman-snpit-env-cpu-dev-x.y.z.sif`
* `/data/snpit/roman-snpit-env-cuda-dev-x.y.z.sif`

`<imagelocation>` is where the image lives.  There are a few places you can get them, but the most reliabile is probably `docker://rknop/roman-snpit-env:<whichimage>-x.y.z`, where `<whichimage>` is one of `cpu`, `cpu-dev`, or `cuda-dev` (and should match what you put in `<imagename>`.

`x.y.z` is the current version of the image.  To figure out what's current look at the `environment` github repo and (ROB DOCUMENT).

**When you're done**, make sure to log out of both terminals that are logged into the node you salloced, and run `squeue --me` to make sure you don't still have a node allocated.  Otherwise, you'll sit there and keep the node locked up for all time.

### Singularity and GPUs (older notes)

Singularity is a leaky container, it is not fully isolated like Docker. Therefore, the options and linked libraries are very different to run on a GPU with Singularity than with with Docker.

Run a container with:

```bash
singularity run --nv /data/snpit/roman-snpit-env-cuda-dev-0.1.46.sif /bin/bash
```

where you might replace `0.1.46` with a newer version.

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