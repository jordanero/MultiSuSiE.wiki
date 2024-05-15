# Installation

## Error after running `pip install . -U` that starts with ERROR: Could not install packages due to an EnvironmentError

Assuming you're following the conda installation route, this is probably because `pip` is not using the `pip` executable associated with your current conda environment. 
1. This may be because you've loaded python using `module load pythonXXX`. Try unloading python with `module unload pythonXXX`, then running `pip install . -U`
2. Alternatively, identify the path to your conda MultiSuSiE environment directory using `conda env list`, it will probably look something like `/home/jor6523/.conda/envs/MultiSuSiE`. Then, install MultiSuSiE with `\[YOUR_CONDA_MULTISUSIE_ENVIRONMENT_DIRECTORY\]/bin/pip install . -U.`