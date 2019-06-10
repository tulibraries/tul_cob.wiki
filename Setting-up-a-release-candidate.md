This document describes the process for moving commits that are in the `qa` branch into the master branch in order to stage the next release.  This process requires a rebase of the `qa` branch which can then be used to create a release candidate PR. The process can be broken down into several stages: cleaning up GitHub PR state; rebasing of the qa branch; creating a release candidate branch; creating a release candidate.

## Cleaning up PR state
To minimize the amount of headache that is potentially caused by the rebase of the `qa` branch we should merge all the work (including WIP) into the qa branch and put a moratorium on new PRs until after the `qa` branch has been rebased.
* Make an announcement on slack that no new PRs should be created unless it's to merge WIP into `qa`.
* Merge all PRs

## Rebasing the qa branch;
For this part of the process what we are trying to do is to move all the commits that will not be part of the release candidate to the bottom of the base, so that when the commits get rebased they appear closer to the top of the new branch. Thus, making it easier to create a release candidate branch that does not include any code that is  not ready to deploy.

The first step is to update your local master and `qa` branch.
* `cd` into the `tul_cob` repository

### Updating local master branch
* `git checkout master`
* `git pull origin master`

### Updating local qa branch
* `git checkout qa`
* `git fetch origin qa`
* `get reset --hard FETCH_HEAD`

_The reason we do a reset instead of `git pull origin qa` is that the `qa` branch has potentially been rebased and the local version is not the current version.  This scenario is unlikely but, why risk it._

## Begin the rebasing process
* `git checkout -b qa-next`
_The reason we checkout a new branch off of `qa` is that we want to be able to undo any messes in case that the rebase fails_
* `git rebase -i master`
* In the rebase editor grab the commits that we want not to release and bring them to the bottom but keep the.
order.
* Once you are done editing the order make a copy of your work so that you can get back to it if something goes wrong.
* Save your work and close the editor (Git will try to apply your changes as you describe).

### Fixing rebase conflicts.
* You may need to fix some rebase conflicts as git tries to apply the changes you defined in the step above.
* Make the change.
* If you have to stage the change `git add <file you changed>`
* `git rebase --continue`
* commit the change.
* run tests locally to make sure branch is not broken.

## Creating a release candidate branch
* `git log` to list out the commit history for the current branch.
* Find the last commit in the copy of the rebase file that you want to include in the release.
* Note the commit hash for that commit
* `git checkout -b rc-<v0.7.4> <commit hash from above>`
* `git push origin rc-v0.7.4`
* Create a pull request against the master branch.

## Creating a release candidate
* Once the above PR greens and is fixed if required we merge that (we MUST NOT do a squash merge)
* Ask DevOps team to run a full reindex on the stage code
* Ask project manager to review the stage environment
* If no changes are required, then tag the release.

### Redo process
If the release candidate requires you to redo the process then the following steps may be taken.
* `git checkout qa-next`
* `git reset --hard qa`
* `git rebase -i master`
* continue from (Fixing rebase conflicts.)

## Update the qa branch with the new qa branch.
* If the above process required some additional changes to master in order to be fix determine if those need to be included in the `qa-next`.
  * If so rebase the new qa against the new master.
    * `git checkout master`
    * `git pull origin master`
    * `git checkout qa-next`
    * `git rebase master`
  * If not replace the old qa with qa-next
    * `git checkout qa`
    * `git reset --hard qa-next`
    * `git push origin qa -f`

* Make an announcement on slack that PR moratorium on `qa` branch is lifted.

