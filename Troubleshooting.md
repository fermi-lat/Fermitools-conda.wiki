* Make sure that Anaconda or Miniconda Python is the python you are using (you can verify this via the `which python` command)/verify that your Anaconda or Miniconda installation is in your PATH.
* If ModelEditor fails to launch, make sure that you have the pyDS9 package installed via pip.  For instructions on how to do this see the **ModelEditor** section of the Quickstart Guide page.
* In order to use Jupyter Notebooks you will need to install the `nb_conda` package via conda install, i.e. `conda install nb_conda`

## GTBurst
* If gtburst is throwing the error `OSError: [Errno 2] No such file or directory: '~/.gtburst/gtburstGUI.conf'`: Check the `~/.gtburst` directory for a file named `gtburstGUI.conf.db`.  Copying this file to `~/.gtburst/gtburstGUI.conf` seems to 
* If the gtburst GUI doesn't launch sometimes you need to manually perform an update.  Do the following in python:

`>>> from GtBurst import updater`

`>>> updater.update()`