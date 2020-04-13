# Process for setting up a full reindex of the catalog
## Step 1: Alma Publishing Profile
The first step is to republish the Blacklight publishing profile.  The directions can be found here: [Alma Publishing Profiles](https://tulibdev.atlassian.net/wiki/spaces/SAD/pages/18756018/Alma+Publishing+Profiles).  It is important to click on **Republish** when setting up a full reindex.  If you click run, it only exports an incremental update of new/updated/deleted records. This usually takes about 24 hours to complete.  You will receive email confirmation when the job is finished.

## Step 2: SSH into Alma
* SSH into Alma and then cd into /sftp/almasftp/incoming.  Check that there are roughly 400 files that include the datestamp for the date the alma export ran. (ex. alma_bibs__2020040907_17946669940003811_new_272.xml.tar.gz)

* export the environment variables for AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY.

* Sync the files to the s3 bucket using this command: 
`aws s3 sync . s3://tulib-airflow-prod/almasftp --exclude ‘*’ --include ‘alma_bibs_*tar.gz’`

## Step 3: Check s3 bucket
Log into AWS and assume the viewer role.  Go to the bucket that you just synced the files to and ensure that they are present.  There are usually about 400 files in a full reindex.  We have sometimes had issues with not all of the files being transferred, so it is important to check that the amount of files looks correct.

## Step 4: Check tul_cob-catalog-solr and cob_index
We base the solr_configs variables on the latest versions of tul_cob-catalog-solr and cob_index, so both repositories need to be checked to see whether there were changes since the last full reindex was completed.  If there were changes, prepare a new release in tul_cob-catalog-solr.  The solr release is what Airflow uses, so that release needs to be published in order to have the full reindex run correctly.  

If cob_index changes were made, prepare a draft release. We don't want to publish the cob_index release until we are ready to switch the production full reindex. We combine the versions from catalog-solr and cob_index for the collection name.  The version numbers correlate to the solr and cob_index changes.  The first number is for solr changes, the second is for cob_index updates.  For example, if the previous release was 3.0.5.0 and there were changes in both solr and cob_index, the new version would be 4.0.6.0.

## Step 5: Update solr_config variables in Airflow
In the Airflow user interface, go to Admin and click on variables.  Find the CATALOG_SOLR_CONFIG for the environment that you are running the full reindex for (ex. CATALOG_SOLR_CONFIG_QA) and update the configset to equal the new tul_cob-catalog-solr release that you created.

Ensure that the related oai_harvest dag is not currently running and toggle it off (ex. in QA environment, qa_sc_catalog_oai_harvest). Then turn the full reindex dag on and click the trigger_dag button on the right hand side. You can click on the lime green circle to go the the currently running dag.  This will show you a graph view of the tasks.  To monitor the progress, you need to occasionally click the refresh arrows as the view does not update without a refresh.  You should monitor that the job is still running and hasn't failed.  This takes quite a while to run, usually more that 6 hours.

## Step 6: Update application variables
Once the full reindex has completed successfully, you need to update the .env files in tul_cob with the new SOLR_URL by updating the version number in the SOLR_URL variable. We usually change the variables for all 3 environments at the same time.  The QA site will use the new collection once the PR is merged to QA, the stage environment when we merge QA and master, and prod won't switch over until the prod_deploy is approved in circleCI. 

