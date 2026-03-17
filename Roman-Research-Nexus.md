# The Roman Research Nexus

Can be accessed via: http://roman.science.stsci.edu

Once there, you need to log in with your MyST account information

## There are 3 servers you can bring up
* your own, with individual resource allocations
* a supernova team server with different resource allocations
* a collaborative team server to work together, but save files you want to persist to /team/sn411

<img width="900" height="534" alt="Screenshot 2026-03-17 at 10 06 47 AM" src="https://github.com/user-attachments/assets/c9beaac0-48e5-456c-8a5b-bb357c27c2bd" />

In the image above, you can see there is a blue dot where my Personal Server has been selected. When I press the start server button, that will be instantiated. 

If you want to use the team server, make sure it is selected and the blue dot appears.

If you want to use the collaborative team server to work with someone at the same time, make sure you click the link that says "sn411 Real Time Collaboration Server"



## After you log in with your MyST account, and bring up a team server
You can use an environment file that we have saved in the /teams/sn411 directory to create a new kernel for yourself
Dont create it in the collaborative server as it will not persist.

## There is an environment file with software to install that makes it the current versions we are testing:
/teams/sn411/environment.yml 

This is what is currently staged for installation:
```
name: snpit411 
channels:
  - conda-forge
dependencies:
  - python>=3.12
  - pip
  - pip:
    - GalSim>=2.8.4
    - astropy>=7.2.0
    - gwcs>=1.0.3
    - roman_datamodels>=0.30.0
    - romanisim>=0.13.0
    - s3fs
    - stpsf
```

## You have to create a kernel, where the last thing is the string you’ll see when you select a kernel in the nexus
`kernel-create snpit411 /teams/sn411/environment.yml  "SNPIT411"`

## Once that is done, make sure you have deactivated the default env, roman-cal
You should see (base) in your prompt, and then you can issue: 

`source kernel-deactivate`

## Now you should see your prompt put you in (base)
activate the new kernel:    `source kernel-activate snpit411`

If you need more software, you can pip install into the environment from this point.

## Now can see what kernels are availalable:
`jupyter kernelspec list`

### Example
```(/home/sosey/envs/conda/snpit411) sosey@notebook:~/envs/conda$ jupyter kernelspec list


Available kernels:
  python3      /home/sosey/envs/conda/snpit411/share/jupyter/kernels/python3
  roman-cal    /home/sosey/.local/share/jupyter/kernels/roman-cal
  snpit411     /home/sosey/.local/share/jupyter/kernels/snpit411
```

from the file menu in jupyterlab, you should see “New Launcher” and now the kernel shows up:

<img width="475" height="404" alt="kernel view" src="https://github.com/user-attachments/assets/06614830-5df3-4e86-8c3d-912223a94474" />

You can remove specs from the kernel list:
`jupyter kernelspec remove snpit411`

# March 17, 2026
the environment spec in this page installs the latest version of romanisim and it's dependencies. These have not yet been installed in the default environment for the Nexus. As such, there are a few things that users need to update on their own servers to ensure that everything works as expected.

These are the environment variables that control how CRDS knows what data to get you:
```
CRDS_PATH=/home/sosey/crds_cache
CRDS_SERVER_URL=https://roman-crds.stsci.edu
CRDS_CONTEXT=roman_0041.pmap
```
As reference files change, or are added, the CRDS_CONTEXT needs to be updated.
Set this to the following:
`export CRDS_CONTEXT='roman_0046.pmap'`

That is the latest version of the reference files. You can find it on the front page of the server, which is the CRDS_SERVER_URL 
<img width="1204" height="233" alt="Roman CRDS" src="https://github.com/user-attachments/assets/f831f4d2-67fe-415f-b5db-a8104db7fab5" />

### Bug in 0.13.0 romanisim
After install, edit the script where romanisim was installed, in ris_make_utils.py:

```
try:
        if getattr(args, 'webbpsf', False) or getattr(args, 'stpsf', False):
            log.warning('Warning: webbpsf and stpsf arguments are deprecated, please use '
                        '"--psftype stpsf" instead.')
            del args.stpsf
            del args.webbpsf
            args.psftype = 'stpsf'
    except AttributeError:
        log.warning('Warning: webbpsf and stpsf arguments are deprecated, please use '
                        '"--psftype stpsf" instead. Setting psftype to stpsf.')
        args.psftype = 'stpsf'
```

Then this bug below should go away:
```
2026-03-17 16:14:11 WARNING  Warning: webbpsf and stpsf arguments are deprecated, please use “--psftype stpsf” instead.
Traceback (most recent call last):
  File “/home/kessler/romanisim/./romanisim_snpit.py”, line 689, in <module>
    run_sim(args, full_cat, sca, band_soc, mjd)
    ~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File “/home/kessler/romanisim/./romanisim_snpit.py”, line 413, in run_sim
    ris.simulate_image_file(args, metadata, full_cat, rng, persist)
    ~~~~~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File “/home/kessler/envs/conda/snpit411/lib/python3.14/site-packages/romanisim/ris_make_utils.py”, line 329, in simulate_image_file
    del args.webbpsf
        ^^^^^^^^^^^^
AttributeError: ‘Namespace’ object has no attribute ‘webbpsf’
```
see https://github.com/spacetelescope/romanisim/pull/342
