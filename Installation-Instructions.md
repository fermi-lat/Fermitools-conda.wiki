# Introduction #

As part of a major development cycle overhaul undertaken by the FSSC and the LAT software development team at SLAC the Fermitools (formally ScienceTools) will, as of release v11r06p03, be distributed via the Conda package management system.  This decision was made to improve the user experience by allowing Conda to handle the installation and setup of third-party dependencies thereby greatly reducing the library mismatch and version incompatibility errors that make up a significant percentage of technical bug reports.  Migrating to Conda also simplifies the Fermitools release process and allows users to update the tools via a simple update command as opposed to re-installing the entire package.  Fermitools via Conda will facilitate a quicker software patch/release cycle and a smoother user experience.

# Installing the Fermitools #

In order to obtain the Fermitools you must first install and set up the Anaconda distribution of Python.

## Setting up Conda ##

In order to obtain the Fermitools the Anaconda distribution of python first needs to be installed.  Anaconda is distributed in two different formats: Anaconda and Miniconda.  The FSSC recommends using Miniconda, as it is more lightweight, but either version will work.  The installers for these distributions can be found via the URLs below: 

| **Anaconda** | **Miniconda** |
|--------------|---------------|
|https://www.anaconda.com/download | https://conda.io/miniconda.html |

###Requirement:### The Fermitools require **Python2.7**.  Ensure you have installed the correct Anaconda/Miniconda python distribution before proceeding.



