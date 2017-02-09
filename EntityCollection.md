What the EntityCollection provides is seamless persistence of all of your models across the app. There are two important things to note when talking about the EntityCollection and the first is the query method. A simple example of using the query method would look like this:

```
            var data = {
                conditions: [
                    {
                        searchType: 'in',
                        field: 'entryTypeId',
                        //this is an array that we want to turn into a comma delimited string for 
                        //posting to the server
                        value: this.entryTypeIds.toString()
                    }
                ],
                page: page,
                pageSize: window.pageSize
            };

        App.Extensions.query(true, data)
                .done(function (entities, key) {
                    //show view in region here
                });
```

So what's happening here? 

First, there is an async call made to the url /query with the data object. On the backend you can choose how you want to use the data object when querying a database of your choice.

Secondly, when the data comes back it will parse it and return a collection based on the first parameter. The first parameter is a Boolean telling the EntityCollection whether or not it should be tracked using a regular backbone collection or backbone.collectionsubset. If it is true it will return an instance of Backbone.CollectionSubset with a parent of App.Extensions and the child will be the filtered collection. In order to access the filtered collection you would use the property `child` off of the `entities` (ex. `entities.child`) object passed into the callback method. The second parameter passed to the call back is the query key, which is used by the query method to get the collection from cache instead of through another async call. The key also allows you to retrieve the total count of the filtered collection through a global index object (ex. `index[key]`). This can be helpful when using a pager or infinite scroll. 

One other thing you may have noticed is the conditions array. This is used to set up filters using Backbone.CollectionSubset. Here is a list of the possible filters:

* like
  * This will get all of the models that have the text "test" contained in the field "name.":
* equals
  * This will get all of the models that have a value equal to the value set in the condition for the specified field.
* contains
  * If the field on the model is an array and you would like to see if your value is in that array, you would use this filter.
* notEquals
  * A filter that is used to see if a value is not equal to the field on a model
* in
  * If you want to check if a single value on a field of a model is in an array (used in the example towards the top)
* except
  * If you want to get all of the models that do not have a value in an array
* textsearch
  * This is used for full text search that is done on the server with a tool like lucene or solr. Lunr is a library that is used on the front end to filter based on the search.
