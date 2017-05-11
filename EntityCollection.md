What the EntityCollection provides is seamless persistence of all of your models across the app. There are two important things to note when talking about the EntityCollection and the first is the query method. 

### Query method  
A simple example of using the query method would look like this:

```
            var data = {
                conditions: [
                    {
                        searchType: 'in',
                        field: 'entryTypeId',
                        //this is an array that we want to turn into a comma delimited string for 
                        //posting to the server
                        value: this.entryTypeIds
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

First, there is an async call made to the URL /query with the data object. On the back end you can choose how you want to use the data object when querying a database of your choice, but one thing to note is that you will want to return an object with two properties: entities (your array of models) and count (this is used for paging and infinite scroll on the front end). The count needs to be the total count of entities for that particular query and you should only return the amount of entities specified by the `App.pageSize` variable (default is 10).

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
  * This is used for full text search that is done on the server with a tool like lucene or solr. Lunr is a library that is used on the front end to filter based on the search. You'll want to add the fields you want to index for each model on your collection like so:  

```
    var BlogEntryCollection = Backbone.EntityCollection.extend({
        model: BlogEntryModel,
        url: '/resource',
        indexFields: [
            {name: 'name'},
            {name: 'body'}
        ]
    });
```

## Methods

**baseUrl**  
Parameters: N/A  
This does exactly what it sounds like, gets the base URL for all collection IO bound calls. If the App.API_URL property is defined then it uses that, otherwise it returns an empty string. Alternatively you can override this method if your collection needs a specific base URL.

**getUrl**  
Parameters: data, appendPath  
The getUrl method comes in handy if you don't want to POST your data in the body of the request. The first object is the data object with all the key value pairs you want to send to the server. Here is an example of how it will construct the url:

```
var data = {
locationId: 10
};

var url = collection.getUrl(data, true)
//If the collection url is /api/locations then this will return /api/locations/locationId/10 and if there is a baseUrl set then it will return http://example.com/api/locations/locationId/10
```

Instead of appending it as query strings it places the parameters right in the URL. If neither parameters are passed in it just gets the URL of the collection (ex. /api/locations or http://example.com/api/locations if a baseUrl is set).

**setAttributes**  
Parameters: model, data  
This method gets called before a model is added to the collection. The model is passed in along with the data object that was used in the query or fetch call. This is here to allow the developer to set attributes on a model that may not be on it when it comes back from the server.

**getHeaders**  
Parameters: N/A  
If you want to pass any custom headers when making a request to retrieve your models you can override this method and return an object literal with the key value pairs of your headers.

**getFilters**  
Parameters: N/A  
The filters are set up on an object called Marionette.EntityFilters. The getFilters method is set up in case you would like to extend the Marionette.EntityFilters object and overwrite or create your own filters.

**addRange**  
Parameters: models (object array), data  
If you want to add an array of objects to your collection outside of the fetch and query methods then you can do that by passing in the array of objects to the addRange method. The data parameter is optional and is used to set the URL on the model when it is being added as well as to pass into the setAttributes method when that is called.

## Operations

**getById**  
Parameters: id, async  
Normally with backbone when you want to get a model from a collection you would simply use the collection.get(id) method. The problem with that is, if the model hasn't been populated into the collection yet then it will come back as null. The getById method was put in place to first check if the model is already in the collection, and if it isn't it will do an async call to fetch it from the server and add it to the collection instead. If you want to make the call synchronous then you can pass in false as the second parameter.

**deleteByIds**  
Parameters: ids  
If you want to delete multiple models at once and persist that to the server then you can use this method. You simply need to pass an array of ids to this method and it will construct a URL (ex. /ids/1,3,4,10) with a method type of DELETE. Refer to the getUrl method if you want to know how URLs are constructed.

**fetch**  
Parameters: track, data  
The fetch method works in a very similar fashion to the query method, except instead of sending the data in the body of the request it will append it to the URL. It uses the getUrl method to construct the URL. If you add a params property to the data object then it will append those values using query parameters. Here is an example:  

```
var data = {
     locationId: 10
     params: {page: 1, pageSize: 10}
    };

App.Extensions.fetch(true, data)
                .done(function (entities, key) {
                    //show view in region here
                });

//If the collection url is /api/locations then this will return /api/locations/locationId/10 and if there is a baseUrl set then it will return http://example.com/api/locations/locationId/10?page=1&pageSize=10
```

**query**  
See [above](#query-method)