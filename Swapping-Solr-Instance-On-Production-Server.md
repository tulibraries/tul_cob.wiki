## Description

The following instructions will likely no longer apply when we move to a hosted Solrcloud environment.

In order to minimize the downtime associated to doing a full reindex on a production environment, the production instance uses two Solr instances.  One of these instances is the the active Solr database, and the other instance is used to run a full reindex without disturbing the production environment.  Once a full reindex is complete then the newly indexed Solr instance needs to replace the old Solr instance.  The procedures for this swap process is what this documentation describes.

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

### Updating the ansible plybook (tul_cob_playbook):

### Deploying the swap: