# Proposal for database organization on group servers (gyre,...)

## Why we need to be organized

Working with large model outputs or observational datasets requires a lot of disk space,
often distributed over several logical of physical volumes. After a while, it is hard to
keep track of where we have stored files, or other users may have a hard time finding your
data or even duplicate data because they don't know it already exists on the system.

## Proposed structure

Each volume (e.g. /swot/SUM?? ) should follow the same structure. This allows to merge into a global library.
A way to structure could be : 

* results from model : 

volume/simulations/model/domain/experiment

example : volume/simulations/MITgcm/llc/llc_experiment_001

ideally the naming of the experiment should provide information but this is another topic

* observations : 

volume/observations/name_of_product/version_number_if_exists

example : volume/observations/GLODAP/v2

under the version number, we can have subdirectories for original, regridded,...

NB: for some datasets, the choice between putting it into simulations or observations can
be debated. Would an atmospheric reanalysis be observations or simulations. I usually go with
the intended purpose of the dataset (e.g. atmospheric reanalysis is used to force model then 
I label it observations) but this is open for discussion.

* workspaces : 

user-owned directory for post-processing/analysis. Data that is of common interest should be moved
to observations/simulations

volume/workspaces/user

example : volume/workspaces/raphael

## Global library

When every volume has the same structure, it is easy to run a script that builds a global library
that links to every dataset. This provide a single entry point to all the datasets and save us the
burden of browsing through N volumes to find data. An example would be : 


* /home/library/simulations/MITgcm/llc1080/experiment_XXX (link to volume X)
*                                  llc90/eccov4r3 (link to volume Y)
*                           POP/...
*               observations/...
*               workspaces/raphael (link to volume Z)
*                          rpa     (link to volume A)

