There is a daily Jenkins cron job which loads in new values from Aleph and deletes those deleted from Aleph. These values are then reindexed into Solr.

The Development index is kicked off at **2am** each morning and the Production reindex triggers when the Development one has been successfully completed.

The build status for this job:

[![Build Status](http://jenkins.library.nyu.edu/buildStatus/icon?job=Privileges Guide Production Solr Reindex Cron)](http://jenkins.library.nyu.edu/view/Crons/job/Privileges%20Guide%20Production%20Solr%20Reindex%20Cron/)
