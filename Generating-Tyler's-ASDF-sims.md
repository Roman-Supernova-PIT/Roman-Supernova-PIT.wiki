## Go to the Nexus. Use Jupyter notebooks. Sorry.
First of all, do this in the Nexus because the environment is already set up. Go to the Nexus and login with your MyST account: [roman.science.stsci.edu](roman.science.stsci.edu) A personal server on the default settings is fine. If you're doing something like mosaicing a bunch of detectors together you'll probably need the medium server. 

Note that the tutorial used in Method 2 assumes you've gone through the tutorial in Method 1. Also, Roman I-sim wants input units to be maggies, which are defined as: $10^{-0.4 * \mathrm{AB mag}}$. So, you get the mags from sncosmo out, and then convert with this horrendous equation. 

## Method 1 (faster, lower fidelity)
### If you want faster level 2 images, you can run Roman I-Sim to generate level 2 images and then do source injection into the level 2 rate image. 

1. Go to /references/roman_notebooks/notebooks/romanisim/romanisim.ipynb Make a copy of this in some other folder. If you edit the one in the references folder, your changes will disappear when you next log in---it syncs with GitHub every time you load up the Nexus. 

2. Select the Roman Research Nexus kernel.

3. Follow tutorial.

NOTE: The file name format is `{bunch of numbers I don't understand}_{exposure number}_wfi{sca}_{band}_{cal_level}.asdf`. `cal_level` is either `uncal`, which corresponds to level 1 data, or `cal`, which corresponds to level 2 data.

## Method 2 (slower, higher fidelity)
### TL;DR Simulate level 1 images and then use the exposure pipeline to simulate level 2 images.
This shows you how to make a single SN with the SALT3-NIR model using sncosmo with a single galaxy. 

Note that Roman I-sim wants input units to be maggies, which are defined as: 10^(-0.4 * AB mag). So, you get the mags from sncosmo out, and then convert with this horrendous equation. 

1. Go to references > roman_notebooks > notebooks > time_domain_simulations > time_domain_simulations.ipynb. Make a copy of this in some other folder. If you edit the one in the references folder, your changes will disappear when you next log in---it syncs with GitHub every time you load up the Nexus. 

2. Select the Roman Research Nexus kernel. This shows you how to make a single SN with the SALT3-NIR model using sncosmo with a single galaxy. 

3. Skip the first cell, which has: 
```
import os
import sys
import importlib.util

import notebook_data_dependencies as ndd

# Download reference data (if necessary)
result = ndd.install_files(packages=['stpsf'])
ndd.setup_env(result)
```

Currently, for every timestamp in your series of observations, you need a separate catalog. That includes all your stationary things like galaxies--these need to be repeated. When you create your input catalog, which has (RA, dec, point source type (extended or point and if it's extended then you also have galaxy params), a flux column in maggies for each WFI filter you want to simulate which is the truth flux for the source). It ignores extra columns, so feel free to add whatever you need. 