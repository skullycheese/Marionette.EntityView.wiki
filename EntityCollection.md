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

So what's happening here? The first parameter is a Boolean telling the EntityCollection whether or not it should be tracked using a regular backbone collection or backbone.collectionsubset. If it is true it will return an instance of Backbone.CollectionSubset with a parent of App.Extensions and the child will be the filtered collection. In order to access the filtered collection you would use the property `child` off of the `entities` (ex. `entities.child`) object passed into the callback method. The second parameter passed to the call back is the query key, which is used by the query method to get the collection from cache instead of through another async call. The key also allows you to retrieve the total count of the filtered collection through a global index object (ex. `index[key]`). This can be helpful when using a pager or infinite scroll. 

One other thing you may have noticed is the conditions array. This is used to set up filters using Backbone.CollectionSubset. Here is a list of the possible filters:

* like  
  * The like filter gets all models with the text set in the condition for a specific field.
  * This will get all of the models that have the text "test" contained in the field "name.":
```        
            {
               searchType: 'like',
               field: 'name',
               value: 'test'
            }
```
* equals
* contains
* notEquals
* in
* except
* textsearch
