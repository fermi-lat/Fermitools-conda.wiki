# Fermitools Quickstart Guide #

The Fermitools and associated data files are distributed via precompiled packages which are hosted on an Anaconda Cloud channel named fermi_dev_externals.  In order to obtain/run the Fermitools you must, at a minimum, have the following system requirements:

### System Requirements

* OS: MacOS or Linux
* Anaconda Python 2.7 version 4.4.0 or above (either the full [Anaconda Python distribution](https://www.anaconda.com/download) or the lightweight [MiniConda distribution](https://conda.io/miniconda.html))

### Installation

Once you have downloaded and installed Anaconda, use the following command to download and setup your Fermitools environment:

`conda create -n fermi -c conda-forge/label/cf201901 -c fermi fermitools` <br/>

This command will create a conda environment named `fermi` and install the Fermitools and dependencies (including Fermitools-data) into the `fermi` environment.

The label `cf201901` is currently required during installation to avoid mismatched symbol errors (see [User Notes](https://github.com/fermi-lat/Fermitools-conda/wiki/User-Notes) for details). We hope to make this unnecessary in a future release of the Fermitools.

### Activation

To enable the Fermitools run:

`conda activate fermi`

This command activates the environment and runs the necessary activation scripts for the Fermitools. You will be dropped into the `fermi` conda environment with the Fermitools setup and ready to go!

#### Addendum for csh/tcsh

If you are using the Fermitools within csh or tcsh you need to take an extra step to set up your conda environment.  At the bottom of your ~/.cshrc or ~/.tcshrc file append the following command on a new line:

`source </path/to/conda>/etc/profile.d/conda.csh`

Where `</path/to/conda>` is replaced with the path to your installation of anaconda2 or miniconda (for example `/foo/bar/anaconda2/` or `/foo/bar/miniconda2/`).  You will need to re-source your .cshrc or .tcshrc file to make sure that the change takes effect in your current shell.

***

**Note:**  If you install any extra software into the `fermi` environment via `conda install` it will be isolated to this environment.  Please keep this in mind.  For more information, please read the Conda documentation on [managing environments](https://conda.io/docs/user-guide/tasks/manage-environments.html).

***

### Updating the Fermitools ###

If you already have an existing installation of the Fermitools on your machine, you can update by activating the conda environment (usually named fermi) the tools are installed in and running the conda update command.

`conda update -c conda-forge/label/cf201901 -c fermi fermitools`

This will grab and install the most recent compatible version of Fermitools from the fermi release channel. After updating re-activate the conda environment to ensure that any changes to the activation script are properly sourced.

`conda activate fermi`

### Updating Fermitools-data

The IRFs and isotropic templates are stored in the fermitools-data package. If you need to update those then run the following command with your fermi environment activated:

`conda update -c conda-forge/label/cf201901 -c fermi fermitools-data`

***

### ModelEditor ###

The XML model editor GUI (called by the ModelEditor command) is dependent on the package pyDS9.  Unfortunately, at this time this package is not available in the `conda-forge` anaconda cloud channel.  In order to use this package you will need to install pyDS9 via `pip`, i.e. `pip install pyds9`.  Once the installation is complete, ModelEditor should start without a problem.

