Herein lies important notes for the users of the Fermi Science Tools distributed via conda.


## Environment Variables

The Fermitools relies on unix environment variables to manage the complexity of internal package interactions.
Consistent with the prior releases of the Fermi Sciencetools, the conda release of the Fermitools will overwrite environment variables when initialized with `source activate fermi`. This is required for the proper functioning of the tools. Environments can be reset to past state with `deactivate fermi`.

## Uninstalling an Environment

If you would like to remove the `fermi` conda environment and all of its associated packages you can `conda env remove --name fermi`.