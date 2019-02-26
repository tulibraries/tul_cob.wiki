To be cleaned up. 

## Overview 

- For a full reindex:
  1. Within Alma, a Blacklight FTP publication job is run on the established search set of all Alma resources that are not suppressed. This results in multi-record per file dumps, where the records are non-standard MARC XML (MARC with added fields).
  2. Those files are dumped onto a (linode? box name or ip address?) FTP server. 
  3. Once the Alma publication job is complete, manual notification to a member of developer team to start a full reindex job. (proposed: this changes to automatic notification to an Airflow queue). 
  4. Partial updates are paused.
  5. Steps for an index are performed (documented elsewhere I believe / hope).
  6. Once the indexing is complete, partial updates are resumed from the date-time of step 4. 

- For a partial reindex:
  1. Within Alma, a Blacklight OAI publication job runs continuously (how frequent?) on an established search set of Alma resources that are not suppressed (and updated? or is that calculated somewhere else?). This results in a OAI-PMH XML feed from a OAI Endpoint API that shows a changeset at the bibliographic record level (i.e. CRUD action, and if anything other than delete [suppress], the full MARC XML of the updated record).
  2. Those records show up in the Alma OAI PMH Endpoint (available over HTTP[s?] and... accessible via authorization tokens?).
  3. Steps for an index are performed continuously (how frequent? i think every 6 minutes?) on a harvest from that OAI Endpoint. This is running currently both in Jenkins and in Airflow (proposed: move this entirely to Airflow).


## Error handling & logging

Is happening somewhere in space.

## Issues

### Holdings not being updated

See JIRA tickets related to work + steps on the reported issue: https://tulibdev.atlassian.net/browse/BL-819