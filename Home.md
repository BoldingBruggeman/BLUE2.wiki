# Setting up on JRC systems

## HTTPS proxy settings

To access the repositories and the conda packages, traffic over HTTPS is necessary. This requires the `HTTP_PROXY` and `HTTPS_PROXY` environment variables to be set. Make sure these are set and point to the correct JRC proxy URLs. Note that the HTTPS proxy URL should begin with `http://`, _not_ `https://`.

## conda aliases

At least when using csh (tcsh), there should not be an alias for conda set.

## Using csh instead of bash

First, note the previous section.

The current install script contains bash-specific commands. To modify it for use with csh:
* comment out the line `set -e` by adding a `#` in front.
* For the lines that set variables `REPO_DIR` and `WORK_DIR`, add `set ` in front. 
* For the line that sets `REPO_DIR`, replace the bash expression by the absolute path to the pygetm-rewrite directory, i.e., `set REPODIR=/path/to/getm-rewrite`