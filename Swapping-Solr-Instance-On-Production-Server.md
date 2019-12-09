## Description

The following instructions will likely no longer apply when we move to a hosted Solrcloud environment.

In order to minimize the downtime associated to doing a full reindex on a production environment, the production instance uses two Solr instances.  One of these instances is the active Solr database, and the other instance is used to run a full reindex without disturbing the production environment.  Once a full reindex is complete then the newly indexed Solr instance needs to replace the old Solr instance.  The procedures for this swap process is what this documentation describes.

### Determining which Solr Instance is the newly indexed database:
* Clone the tul_cob_playbook locally: `git clone git@github.com:tulibraries/tul_cob_playbook.git`
* cd into the repository directory
* pull the latest master branch: `git pull origin master`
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
  * Checkout a new branch off of master: `git checkout -b swap-production-solr`
  * open `./inventory/prod/hosts`
  * Under the `[solr]` tag... comment out the line that points to the current Solr instance.
  * Uncomment out the line that points to the newly indexed Solr instance.
  * Commit your changes.
  * Create a new PR.
  * Once merged create a new release

## Create a release for the playbook
  * Go to https://github.com/tulibraries/tul_cob_playbook/releases
  * click on "create new release" button
  * Tag your release against master.
  * Title the release "Solr Swap Release (<version>)"
  * Add the description "Swap solr instance in production."
  * Publish it.

### Deploying the swap:
We use the newly released production playbook to run the playbook against production but we limit it to the app so that we deploy the change to production.

* cd into the tul_cob_playbook directory.
* `git fetch origin --tags`
* `git checkout v0.1.0`
* `ansible-galaxy install -f -r requirements.yml`
* Make an announcement on slack #blacklight_project channel that you are about to deploy to production.
* Deploy change using latest tul_cob release (v0.7.2 in this example): `ansible-playbook playbook.yml -i inventory/prod --limit=app --private-key=~/.ssh/conan_the_deployer -e rails_app_git_branch=v0.7.2`
* Make announcement on slack that swap happened.
