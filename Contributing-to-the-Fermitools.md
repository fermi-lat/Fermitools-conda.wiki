# For Developers #

Thank you for contributing to the Fermitools project and making Fermi data analysis even better!  This page is meant to assist developers who wish to work on or test the Fermitools package **as a whole**.  If you wish to contribute code to individual repositories you can do so using standard git methodology. 

## Repoman ##

In order to checkout the multiple repositories which make up the Fermitools you must use the repoman tool set up by Brian Van Klaveran.  Repoman is a tool which checks out container packages (such as ScienceTools or GlastRelease) along with their related dependencies.  To get repoman, one need only to install the Fermi version of it via pip:

`pip install fermi-repoman`

It is recommended that you have SSH keys set up for use with your Github account.  For instructions on how to do that see the Github documentation here:  [https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

If you prefer to use https protocol you will need to specify the remote base you wish repoman to use by either setting the `REMOTE_BASE` environment variable or providing repoman the flag `--remote-base` followed by the location of the fermi-lat github organization (i.e. `--remote-base https://github.com/fermi-lat`).

Repoman has a number of flags which can be passed to it to customize its operation.  For the sake of brevity this document will only cover what you need to know to check out the Fermitools, however, if you would like to know more about repoman's operation you can reference the official documentation located here: https://fermi-lat.github.io/repoman/ 

To check out the most recent master branches of all of the Fermitools packages use the following command:

`repoman checkout --develop ScienceTools conda`

The `--develop` flag tells repoman to grab the master branch versions of all the ScienceTools constituant packages.  In order to grab any changes that are _specific_ to Fermitools (the ScienceTools conda distribution) the `conda` branch name is appended to the end of the command.

Repoman grabs branches in a superseding order from left to right.  The `--develop` flag tells repoman to start with the master branch of every repository.  Adding `conda` at the end of the command tells repoman to check each repository for a branch named 'conda' (which has been used for conda development/patches by the dev team) and check that out instead if it exists.  This is an extremely useful feature in the common case where you may have a test branch (hypothetically named `patch-1`) located in one or more repositories that you wish to check out if it exists instead of the master branch.  In that case you could use the command `repoman checkout --develop ScienceTools conda patch-1`.  The branch hierarchy for that checkout would therefore be `patch-1>conda>master`.

## Conda Build ##

Fermitools is integrated into a distributable package using the Conda Build utility.  When developing a holistic
 