
Please check below for solutions to common problems and known bugs. If you still can't find a solution, please see [Error Reporting](https://github.com/fermi-lat/ScienceTools-conda-recipe/wiki/Error-Reporting).

### Python Setup
* Make sure that Anaconda or Miniconda Python is the python you are using (you can verify this via the `which python` command)/verify that your Anaconda or Miniconda installation is in your PATH.
* In order to use Jupyter Notebooks you will need to install the `nb_conda` package via conda install, i.e., `conda install nb_conda`

### Activating Conda

* Activation fails with an error like `:] Event not found."`  
We have found that custom command prompts that contain terms like `[\!]` cause the activation to fail in the latest conda version (4.5), at least in csh.  Escaping the final bracket, e.g., `[\!\]`, seems to fix the problem.  We have filed an error report with the Conda developers.
* You receive a warning like:  
```WARNING: You have LD_LIBRARY_PATH set. This might interfere with the correct functioning of conda and the Fermi ST```<br>
or<br>
```WARNING: You have PYTHONPATH set. This might interfere with the correct functioning of conda and the Fermi ST```<br> 
Having the PYTHONPATH or LD_LIBRARY_PATH set will likely not interfere with the tools.  If you encounter a problem with the tools after seeing this warning on setup, try rerunning the problem command with these variables unset.
* You receive the message `cat: EOF: No such file or directory`  
This message can happen when activating the tools in csh/tcsh environments.  It is a known issue with the csh activation script of the tools and is currently being patched.  This should not affect tool functionality.

### Pulsar Tools

* You get the message that the pulsar tools, like gtpsearch or gtpspec, are not found or installed. 
That is because many of the pulsar tools have been deprecated and removed from the Fermitools.  They were not being used by the pulsar community and have not really had anyone to support them for a while.  The pulsar community instead uses tools like [tempo2](https://www.atnf.csiro.au/research/pulsar/tempo2/).  Please look into using those tools for pulsar analysis. 

### ModelEditor
* If ModelEditor fails to launch, make sure that you have the pyDS9 package installed via pip.  For instructions on how to do this see the [ModelEditor](https://github.com/fermi-lat/ScienceTools-conda-recipe/wiki/Quickstart-Guide#modeleditor) section of the Quickstart Guide page.

### GTBurst
* If gtburst is throwing the error `OSError: [Errno 2] No such file or directory: '~/.gtburst/gtburstGUI.conf'`: Check the `~/.gtburst` directory for a file named `gtburstGUI.conf.db`.  Copying this file to `~/.gtburst/gtburstGUI.conf` seems to fix the issue
* If the gtburst GUI doesn't launch sometimes you need to manually perform an update.  Do the following in python:
  ```
     >>> from GtBurst import updater
     >>> updater.update()
  ```

### Other Messages or Errors

#### External program cannot load shared library

If you are attempting to run an external program while the conda environment is activated and you are seeing a 'Cannot load shared library' error, prepend the location of the environment's libraries to the from of your `$LD_LIBRARY_PATH`:

bash: `export  LD_LIBRARY_PATH=$CONDA_PREFIX/lib:$LD_LIBRARY_PATH`   
(t)csh: `setenv LD_LIBRARY_PATH $CONDA_PREFIX/lib:$LD_LIBRARY_PATH`  

#### WARNING: version mismatch between CFITSIO header (v3.43) and linked library (v3.41)

This warning occurs due to the fact that astropy carries a different version of CFITSIO than the version the FSSC builds the conda binaries against.  This should not cause any issues with analysis.


