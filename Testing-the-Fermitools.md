This page is for software testers of the Fermitools conda package. When testing these development tools be sure to create a separate conda environment to avoid overwriting your current installation. 

We take special care to separate our testing versions and release candidates from the production code. These are stored in the `alpha` and `beta` labels in the fermi conda channel. Do not use these labels unless you intend to test potential broken software!


## Setting up a test version of the Fermitools ##

Thank you for helping validate the Fermitools!  To obtain the Fermitools and set them up in a fresh environment (named fermi_dev) you can use the command:

`conda create -n fermi_dev -c conda-forge/label/cf201901 -c fermi/label/alpha -c fermi fermitools`

If you already have a Conda environment set up that you would like to test in you can install the tools directly into your active environment using the following command:

`conda install -c conda-forge/label/cf201901 -c fermi/label/alpha fermitools` <br/>

If you are starting from scratch and wondering what I mean by `conda` or are running into other problems please see the [Quickstart Guide](https://github.com/fermi-lat/ScienceTools-conda-recipe/wiki/Quickstart-Guide) or the [Troubleshooting Page](https://github.com/fermi-lat/ScienceTools-conda-recipe/wiki/Troubleshooting).

### Obtaining a specific version ###

If you need to test a specific version of the Fermitools, you can specify the version by setting the name of the package equal to the version number, like so:

`conda create -n fermi_dev -c conda-forge/label/cf201901 -c fermi fermitools=<VERSION>` <br/>
or <br/>
`conda install -c conda-forge/label/cf201901 -c fermi fermitools=<VERSION>` <br/>

Where \<VERSION\> is whatever version number you need to grab.  Note that in order to obtain a specific version of the Fermitools in this manner it MUST be available in the fermi Anaconda Cloud channel. 

### Updating Existing Installation ### 

To update an existing Fermitools installation simply activate the environment that the Fermitools are installed in (usually named `fermi` or `fermi_dev`) and run the following update command:

`conda update -c conda-forge/label/cf201901 -c fermi fermitools`

This will grab and install the most recent compatible version of Fermitools from the fermi release channel.

The current version of the Fermitools is:  **1.0.1** 

The current version of the Fermitools Beta is: **1.1.3** 

## FSSC Testing Scripts ##

The FSSC's unit testing scripts have been incorporated into their own package available via the fermi_dev_externals anaconda cloud channel.  To obtain the scripts simply use the conda install command

`conda install -c fermi fermitools-test-scripts`

**Note:** The scripts will generate a large number of testing products so it is HIGHLY RECOMMENDED you run them from an empty directory created as a testing workspace.  Otherwise you may end up polluting your working directory.  

The four testing scripts you can call are:

`ST-unit-test` <br/>
`ST-AGN-thread-test-Unbinned` <br/>
`ST-AGN-thread-test-Binned` <br/>
`ST-pulsar-test` <br/>

**Note:** When calling the `ST-unit-test` script you must include the `--bit64` flag, otherwise the script may not run correctly.

The AGN thread tests take quite a while to run, so please be patient. 

The ST-unit-test script also tests the import of a number of python modules, a few of which are external to the Fermitools (namely pyds9).  You will see import failures of these if you don't have them installed before running the script.  They can be obtained via `pip`.

