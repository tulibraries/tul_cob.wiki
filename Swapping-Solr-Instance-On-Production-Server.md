## Description

The following instructions will likely no longer apply when we move to a hosted Solrcloud environment.

In order to minimize the downtime associated to doing a full reindex on a production environment, the production instance uses two Solr instances.  One of these instances is the active Solr database, and the other instance is used to run a full reindex without disturbing the production environment.  Once a full reindex is complete then the newly indexed Solr instance needs to replace the old Solr instance.  The procedures for this swap process is what this documentation describes.

### Determining which Solr Instance is the newly indexed database:
* Clone the tul_cob_playbook locally: `git clone git@github.com:tulibraries/tul_cob_playbook.git`
* cd into the repository directory
* pull the latest master branch: `git pull origin qa`
* Open up `./inventory/prod/hosts`
* Note that under the `[solr]` variable there are two definitions one of which is commented out.
* What you want to do is verify that the commented out one is the newly indexed Solr instance:
  * In another terminal window ssh into librarysearch.temple.edu
  * Switch to become the tul_cob user: `sudo su - tul_cob`
  * echo the SOLR_URL variable: `echo $SOLR_URL`
  * Jot that down somewhere and log out: `exit; exit`
  * Verify that the SOLR_URL you jotted down is the same as what is in `./inventory/prod/hosts` or vise versa.

### Updating the ansible playbook (tul_cob_playbook):
If after the process above you determine that the playbook is currently set up correctly and pointing to the non newly indexed Solr instance then you should create a PR to update the production environment solr_url to point to the new indexed.  Otherwise you can just go to the next step:
  * Checkout a new branch off of qa: `git checkout -b swap-production-solr`
  * open `./inventory/prod/hosts`
  * Under the `[solr]` tag... comment out the line that points to the current Solr instance.
  * Uncomment out the line that points to the newly indexed Solr instance.
  * Commit your changes.
  * Create a new PR.
  * Once PR is merged ... create a new PR with the same changes but against master.
    * `git checkout origin master`
    * make sure you have latest master changes: `git pull origin master`
    * get latest merged changes to the qa branch: `git fetch origin qa`
    * Checkout a new staging branch to merge against master.  It should have the name of whatever the next release will be (so if the next release is v0.1.0` then you could checkout something like `git checkout -b rc-v0.1.0`.
    * Cherry pick the swap commit. `git cherry-pick <commit_sha>`
    * Push the release candidate to github.
    * Create a PR against master.
    * Then once that gets merged we create a release for the playbook.

## Create a release for the playbook
  * Go to https://github.com/tulibraries/tul_cob_playbook/releases
  * click on "create new release" button
  * Tag your release against master.
  * Publish it.
 
### Update the airflow playbook (ansible-airflow-playbook)
Currently there is no way to coordinate the value for the solr url that tul_cob_playbook has and the solr_uri that ansible-playbook-airflow has. Therefore we need to create PRs similar to what we did previously to update this value for the ansible-airflow-playbook production environment.
Make the following changes only if you determined it's required (i.e. prod solr_uri for ansible-playbook-airflow is not the same as above).
  * Clone the repository git@github.com:tulibraries/ansible-playbook-airflow.git
  * cd into ansible-playbook-airflow repo.
  * git checkout qa
  * git pull origin qa
  * git checkout -b update-prod-solr-uri
  * Update the solr_uri variable in `airflow_connections:conn_uri` to match the changes we did for tul_cob_playbook.
  * Commit and push branch to github.
  * Create a PR against the qa branch.

(TODO): Do we need to create a deployment for this update?

### Deploying the swap:
We use the newly released production playbook to run the playbook against production but we limit it to the app so that we deploy the change to production.

* cd into the tul_cob_playbook directory.
* `git fetch origin --tags`
* `git checkout v0.1.0`
* `ansible-galaxy install -r requirements.yml`
* Make an announcement on slack #blacklight_project channel that you are about to deploy to production.
* Deploy change using latest tul_cob relase (v0.7.2 in this example): `ansible-playbook playbook.yml -i inventory/prod --limit=app --private-key=~/.ssh/conan_the_deployer -e rails_app_git_branch=v0.7.2`
