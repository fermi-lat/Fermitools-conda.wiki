### Fermitools 1.0.0 (v11r07p01) ###
***
* Name change: The Fermi Science Support Center has opted to rename the version of the Fermi
ScienceTools that is released via the Conda package management system 'Fermitools'.  This
is to deliniate between the old binary/source tarball download releases (which will remain
'ScienceTools') and the Fermitools conda package
* The primary goals of this release are to A) Transition to the Conda-based distribution system
and B) Release required irfs and isotropic templates for use with the concurrently
released P305 data set.
* New IRFs and Isotropic Templates are included in this release for use with P305 data.
* This release does NOT have updated Galactic Diffuse Models.  The FSSC recommends continuing to
use the current galactic diffuse model (gll_iem_v06.fits).  This model can be obtained from the
FSSC website or from the fermitools-data conda package.
* A number of compatibility changes and bug fixes were made to the codebase to accomodate the Conda
distribution system transition. 
* The ScienceTools/Fermitools codebase is now accessible via github at this URL: github.com/fermi-lat