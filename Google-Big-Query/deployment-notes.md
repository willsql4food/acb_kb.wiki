# Deploying Azure Data Factory - Google Analytics Capture

## Background

GA4 data can be imported to Azure using ADF via GBQ.  The GA4 data are emitted to GBQ daily, and each day's data is stored in its own table (e.g. _events_20240116_)

For this reason, rather than storing a watermark timestamp for a data set, GBQ consumption can be done for a whole object in many cases.

There is a 1M record limit on query results, so some tables will have to be done in a batch.  Notably, ___events___ will be queried in several parts each day.

Data in GBQ can be refreshed by GA for several days; determine if you wish to refresh the data for several days, take what is initially available, or wait and take only the final version.

GBQ cost is partially based on the amount of data stored, so it's prudent to delete from GBQ data already loaded to Azure.

## Setup
### Google Analytics (GA) & Google Big Query (GBQ)

* Setup GA to emit data to GBQ 
    * `users`, `pseudonymous_users`, `events`
* In your Google Project, create a service account credential and capture key file
* Place key file on Self-Hosted Integration Runtime host
* Assure Java Runtime Environment is installed on the SHIRT host
* Configure a Linked Service to use the shirt and the key file
    * Test connection

### SQL Load Control
* Add table to track GA objects
    * Include a variable where clause for batch loading
    * Include a loaded flag
    * Include row counts expected and loaded (can use for audit)
    * Include mechanism for refresh load
    * Include flag for source table deletion
    * Determine if this can be accomplished in existing Watermark scheme

## Terms & Acronyms

__GA4__ - Google Analytics 4

__GBQ__ - Google Big Query

__ADF__ - Azure Data Factory

__SHIRT__ - Self-Hosted Integration RunTime

__JRE__ - Java Runtime Environment
