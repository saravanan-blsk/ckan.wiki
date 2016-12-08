## Querying column_name mapping-table( datastore)
As part of fixing the issues with importing csv's which has lengthy column names, we will be creating two datastores within the same dataset.
* Datastore for the resource with new(truncated) column names
* Datastore which store the mapping between the original and truncated column names

*Note:*
The names of the datastore for the resource and the mapping table are almost identical, except that mapping table datastore names ends with  `_mapping`.

To use them effectively one has to query both the datastores through the datastore API. The below instruction will help you get started on datastore API.
#### To get the complete list of resources for a dataset:
    <ckan-url>/api/3/action/package_show?id= <id (or) name of the dataset>

#### To get the details of a resource:
    <ckan-url>/api/action/datastore_search?resource_id=<id of the resource>

*Note:*
To access these APIs the user has to be logged in to ckan or use the API key as the `Authorization` header(for http clients).

For more details please refer : [DataStore API](http://docs.ckan.org/en/latest/maintaining/datastore.html#the-datastore-api)

### More Action APIs

#### To get the list of all packages(dataset) :
    <ckan-url>/api/3/action/package_list

#### Search for packages or resources matching a query
    <ckan-url>/api/3/action/package_search?q=<Query>

    <ckan-url>/api/3/action/resource_search?query=<Query>

#### To get the metadata for a resource:
    <ckan-url>/api/action/resource_show?id=<resourceID>

### Post Methods
#### Create a package(dataset):
    <ckan-url>/api/action/package_create

This API takes numerous params for the package creation, an example payload is given below:
>{
"name": "action_api_test",
"description": "Testing the ckan action API",
"owner_org" : "ckan"
}

For more information : [Package create](http://docs.ckan.org/en/latest/api/#ckan.logic.action.create.package_create)

#### Create a resource:
    <ckan-url>/api/action/resource_create

Payload:
>{
   "package_id":"29a40884-e7ca-4225-90f7-e10d9dc38f98",
   "name":"csv_resource",
   "description":"Testing the ckan action API",
   "format":"csv",
   "url":"http://www.sample-videos.com/csv/Sample-Spreadsheet-1000-rows.csv"
}

API docs : [Resource_create](http://docs.ckan.org/en/latest/api/#ckan.logic.action.create.resource_create)