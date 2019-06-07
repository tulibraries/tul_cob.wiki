This document describes the process for moving commits that are in the `qa` branch into the master branch in order to stage the next release.  This process requires a rebase of the `qa` branch which can then be used to create a release candidate PR. The process can be broken down into 3 stages: rebasing of the qa branch; creating a release candidate branch; creating a release candidate.

## Rebasing the qa branch;
For this part of the process what we are trying to do is to move all the commits that will not be part of the release candidate to the bottom of the base, so that when the commits get rebased they appear closer to the top of the new branch. Thus, making it easier to create a release candidate branch that does not include any code that is  not ready to deploy.

* `cd into the tul_cob repository`
* `git checkout qa`
* `git fetch origin qa`
* `get reset --hard FETCH_HEAD`

_The reason we do a reset instead of `git pull origin qa` is that the `qa` branch has potentially been rebased and the local version is not the current version.  This scenario is unlikely but, why risk it._

