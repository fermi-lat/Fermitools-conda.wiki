## Setting up the Fermitools ##

Thank you for helping validate the Fermitools!  To obtain the Fermitools and set them up in a fresh environment (named fermi) you can use the command:

`conda create -n fermi -c conda-forge -c fermi_dev_externals fermitools`

If you already have a Conda environment set up that you would like to test in you can install the tools directly into your active environment using the following command:

`conda install -c conda-forge -c fermi_dev_externals fermitools` <br/>

If you are starting from scratch and wondering what I mean by `conda` or are running into other problems please see the [Quickstart Guide](https://github.com/fermi-lat/ScienceTools-conda-recipe/wiki/Quickstart-Guide) or the [Troubleshooting Page](https://github.com/fermi-lat/ScienceTools-conda-recipe/wiki/Troubleshooting)

### Obtaining a specific version ###

If you need to test a specific version of the Fermitools, you can specify the version by setting the name of the package equal to the version number, like so:

`conda create -n fermi -c conda-forge -c fermi_dev_externals fermitools=<VERSION>` <br/>
or <br/>
`conda install -c conda-forge -c fermi_dev_externals fermitools=<VERSION>` <br/>

Where \<VERSION\> is whatever version number you need to grab.  Note that in order to obtain a specific version of the Fermitools in this manner it MUST be available in the fermi_dev_externals Anaconda Cloud channel. 

The current version of the Fermitools is:  **0.0.7** 

## FSSC Testing Scripts ##

The FSSC's unit testing scripts are located within their own repository in the fermi-lat Github organization.  You can find them [here](https://github.com/fermi-lat/test-scripts.git).  To use the scripts, clone the repository to your machine and call whichever script you wish to run.  

**Note:** The scripts will generate a large number of testing products so it is HIGHLY RECOMMENDED you run them from an empty directory created as a testing workspace.  Otherwise you may end up polluting your working directory.  

The three testing scripts you can call are:

`ST-unit-test` <br/>
`ST-AGN-thread-test` <br/>
`ST-pulsar-test` <br/>

**Note:** When calling the `ST-unit-test` script you must include the `--bit64` flag, otherwise the script may not run correctly.

The ST-unit-test script also tests the import of a number of python modules, a few of which are external to the Fermitools (namely pyroot and pyds9).  You will see import failures of these if you don't have them installed before running the script.  They can be obtained via `pip`.

## Analysis Threads ##

You can find the FSSC Analysis threads [here](https://fermi.gsfc.nasa.gov/ssc/data/analysis/scitools/).  If you do not know which thread you should be testing please contact your Fermitools Testing Coordinator.


