Herein lies important notes for the users of the Fermi Science Tools distributed via conda.

# Using Conda

## Why do I need to include the `-c conda-forge/label/cf201901` channel?

Conda-Forge recently began rebuilding hosted packages using gcc7, which strictly enforces C++11 code standards.  Unfortunately, the Fermitools is not entirely compliant with C++11 and therefore cannot yet be built with these new compilers.  This is something that we hope to rectify in the next release of the Fermitools.
`cf201901` is the label that conda-forge is using to denote packages built with the older (pre-gcc7) compiler suite.  Until the tools are updated to C++11 standards, the `conda-forge/label/cf201901` channel path needs to be included to ensure that the dependencies downloaded for the Fermitools are all compatible and will link properly after installation.  

## Environment Variables

The Fermitools relies on unix environment variables to manage the complexity of internal package interactions.
Consistent with the prior releases of the Fermi Sciencetools, the conda release of the Fermitools will overwrite environment variables when initialized with `conda activate fermi`. This is required for the proper functioning of the tools. Environments can be reset to past state with `conda deactivate`.

## Uninstalling an Environment

If you would like to remove the `fermi` conda environment and all of its associated packages you can `conda remove --name fermi --all`.

## Jupyter Notebooks

In order to use Jupyter Notebooks, you will need to install the nb_conda package: `conda install nb_conda`

# Issue with Specific Tools

## gtorbsim

The sign convention used for the rocking profile in gtorbsim is the opposite of that used in the spacecraft file. For the input rocking profile, a positive rocking angle is used to indicate a rock toward the north orbit pole. However, a positive rocking angle in the spacecraft file indicates a rock toward the south orbit pole.

## Pulsar Tools

Many of the pulsar tools have been deprecated and removed from the Fermitools. They were not being used by the pulsar community and have not really had anyone to support them for a while. The pulsar community instead uses tools like [tempo2](https://www.atnf.csiro.au/research/pulsar/tempo2/) and [PRESTO](https://www.cv.nrao.edu/~sransom/presto/). Please look into using those tools for pulsar analysis.
 
