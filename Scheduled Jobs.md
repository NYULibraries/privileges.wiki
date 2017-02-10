## Aleph Refresh

There is a daily Jenkins cron job which loads in new values from Aleph and deletes those deleted from Aleph. These values are then reindexed into Solr.

The Development index is kicked off at **2am** each morning and the Production reindex triggers when the Development one has been successfully completed.

[![Build Status](http://jenkins.library.nyu.edu/buildStatus/icon?job=Privileges Guide Production Solr Reindex Cron)](http://jenkins.library.nyu.edu:8080/view/Crons/job/Privileges%20Guide%20Production%20Solr%20Reindex%20Cron/)

## Cleanup Users

Users who haven't logged in for **over a year** are deleted from the Privileges database every year on September 1st. This is just to manage database bloat, it doesn't affect user access to the Privileges application. The job runs across the staging, qa and production environments in succession because we don't really care about holding onto user data for this application.

[![Build Status](http://jenkins.library.nyu.edu/buildStatus/icon?job=Privileges Guide Cleanup Cron)](http://jenkins.library.nyu.edu:8080/view/Privileges%20Guide/job/Privileges%20Guide%20Cleanup%20Cron/)
