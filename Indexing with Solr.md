## Loading the data from Aleph and indexing in Websolr
The NYU permission matrix is stored and managed in the Exlibris inventory system Aleph. The Privileges application harvests the data from Aleph into ActiveRecord and then allows for additional permission entries to be added directly to the application without any repercussions in Aleph.

The Aleph tables with the permissions currently have to be mounted on the local file system and then a rake task in Privileges uses the [exlibris-aleph](https://github.com/NYULibraries/exlibris-nyu) gem to pull the relevant information out.

```
~$ RAILS_ENV={rails_env} bundle exec rake rake privileges:load_aleph
```

This loads up the proper `rails_env` database with the most recent permissions from Aleph.

## Indexing and delay
~~Because all the permission data is indexed in a cloud implementation of Solr (i.e. WebSolr) there is a delay between when changes are saved by admins in the database and when the changes are reflected to frontend users. The actual indexing is also queued as a background job with [delayed_job](https://github.com/collectiveidea/delayed_job) so admins can continue their changes while the application does the heavy lifting. The delay might be several minutes, but the indexing ultimately allows for faster retrieval of the data.~~

### Update note on active reindexing

November, 2014 - We are no longer reindexing permissions immediately when they are changed in the backend because it requires too much processing time, especially when changing something on a permission, which cascades to every single privilege definition and essentially requires a full reindex. The full reindex is roughly a 10 minute process that renders the application otherwise unusable.

#### What this affects

Changes will continue to appear immediately in the frontend and backend as display is done at the database level, not the index level. However, if an admin deletes or hides all the privileges for, say, the NYU Bobst sublibrary for NYU Adjunct Faculty then a user may expect the dropdown of permissions for that patron status to say "(no access)" next to it and be unselectable, saving them a click. Now it will be clickable and show a table saying "No Privileges" when clicked until the nightly reindex.

#### Technical Note
This was previously done using the [delayed_job](https://github.com/collectiveidea/delayed_job) gem, which creates a database entry for each job and has a worker than runs the jobs in the background. However, this wasn't working because when a permission changed that required reindexing each patron_status_permission, this would create a database entry for each job (thousands) and then try to run those in the background. This defeated the purpose. I experimented with triggering a delayed full reindex but as this will empty the index partially for a while I concluded it makes more sense to continue to run this job in the wee hours.
