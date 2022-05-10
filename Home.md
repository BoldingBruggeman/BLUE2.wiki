# Setting up on JRC systems

## HTTPS proxy settings

To access the repositories and the conda packages, traffic over HTTPS is necessary. This requires the `HTTP_PROXY` and `HTTPS_PROXY` environment variables to be set. Make sure these are set and point to the correct JRC proxy URLs. Note that the HTTPS proxy URL should begin with `http://`, _not_ `https://`.

## conda aliases

At least when using csh (tcsh), there should not be an alias for conda set.
