# Setting up on JRC systems

## Proxy settings

To access the repositories and the conda packages, traffic over HTTPS is necessary. This requires the `HTTP_PROXY` and `HTTPS_PROXY` environment variables to be set. Make sure these are set and point to the correct JRC proxy URLs. Note that the HTTPS proxy URL should begin with `http://`, _not_ `https://`.

## conda aliases

At least when using csh (tcsh), there should not be an alias for conda set.

## Using csh instead of bash

First, note the previous section.

The current install script contains bash-specific commands. To modify it for use with csh:
* comment out the line `set -e` by adding a `#` in front.
* For the lines that set variables `REPO_DIR` and `WORK_DIR`, add `set ` in front (note the space after `set`!) 
* For the line that sets `REPO_DIR`, replace the bash expression by the absolute path to the pygetm-rewrite directory, i.e., `set REPODIR=/path/to/getm-rewrite`

## Specify which Fortran compiler to use

In `<GETM-REWRITE-DIR>/install`, append `-DCMAKE_Fortran_COMPILER=<EXE>` to the first cmake command (`cmake ${REPO_DIR}/python`). Here, `<EXE>` is your Fortran compiler, e.g., `gfortran` or `ifort`. The former is needed if cmake tries to use `f95` as Fortran compiler. The latter is needed if you run on cluster where the Intel Fortran compiler is available (and you want to use that).

## Compilation issues with gfortran 8.x

GFortran 8.x has a bug in its support for the `CONTIGUOUS` statement. To work around this, add `-DFABM_USE_CONTIGUOUS=OFF` to the first cmake command (`cmake ${REPO_DIR}...`) in `<GETM-REWRITE-DIR>/install`, as described [on the FABM wiki](/fabm-model/fabm/wiki/Building-and-installing#supported-compilers).

## To include ERSEM or other custom biogeochemical models

In `<GETM-REWRITE-DIR>/install`, append `-DFABM_ERSEM_BASE=<ERSEMDIR>` to the first cmake command (`cmake ${REPO_DIR}...`)

If you want to use your own customized version of JRC biogeochemical models (e.g., medergom, bsem), you can point to your equivalent of `<FABMDIR>/src/models/jrc` with `-DFABM_JRC_BASE=<JRCDIR>`, where `<JRCDIR>` is your custom directory.

## North Sea setup and NaNs

In `<NORTH_SEA_SETUP_DIR>/gotmturb.nml`, change the value of `ubc_type` from 2 to 1.

## MPI problems

When you are setting getm-rewrite up on a cluster, you need to use the cluster's own MPI implementation (and possibly the cluster own Fortran compiler - see [above](#specify-which-fortran-compiler-to-use)). Therefore, you should not create the conda environment from `environment.yml`, but from `environment-min.yml`. To verify whether this has been done, try `which mpiexec` from the pygetm conda environment (after `conda activate pygetm`). If that command returns a path to mpiexec under the miniconda directory, your environment was _incorrectly_ set up with `environment.yml`. In that case, first delete the environment altogether (`conda env remove -n pygetm`), and then, from the getm-rewrite directory, set it up anew with `conda env create -f environment-min.yml`.