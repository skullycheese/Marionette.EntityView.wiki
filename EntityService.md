The backbone (no pun intended) of the framework is the base class definition EntityService. This is a Marionette Object that makes use of the Backbone.Radio event handling to both respond to controller routes as well as to make the methods available outside of routing actions.

There are a list of options that can be passed into the EntityService that allow for customizations with the service:

## Options

**allowableOperations** optional  
Type `Array` default `['create', 'delete', 'edit', 'delete-all']`  
A list of the operations the user is allowed to perform. If the option is not passed in then the user will not be able to perform that action.

**entityLayoutViewType** optional  
Type `EntityLayoutView`    
This is a type definition that extends the EntityLayoutView type and will override the parent view being used for the service.

**routing** optional  
Type `Boolean` default `false`    
If this flag is passed in as true, then the service will make use of backbone routing to respond to different user actions, otherwise, there is no routing involved and actions performed will automatically happen without changing the hash. This is especially useful when you want to nest multiple EntityLayoutViews within each other. 

**track** optional  
Type `Boolean` default `false`  
Passing in track as `true` will manage backbone collections using the Backbone.CollectionSubset plugin. Since most requests are cached this helps to make sure the collections stay up to date when models are added or removed across the app. If this is false it returns a regular Backbone.Collection object. The main difference here is that changes to the same entity type in other parts of the app will not be persisted to the collection if track is false. For more information on how Backbone.CollectionSubset works, take a look at the plugin [here](https://github.com/anthonyshort/backbone.collectionsubset).

**route**  
Type `String`  
The route is used for both the channel name of the EntityService object and identifying which base route should be triggered when responding to user actions.

**listView** optional  
Type `EntityListView`  
This is a type definition that extends EntityListView and will override the collection view being used for this service.

**formView**  
Type `EntityFormView`  
This is a type definition that extends EntityFormView and will override the view used to generated the form for this service. It is mandatory that you create your own form view for each entity type and pass it into the service.

**model**  
Type `EntityModel`  
This is the type definition that extends EntityModel and will be used as the backbone model for this service.

**collection**  
Type `EntityCollection`  
This is a collection that is used to manage this set of entities, the collection passed in should extend EntityCollection.

**title** optional  
Type `String`  
This is the title that is shown at the top of the EntityLayoutView

**region**  
Type `Marionette.Region`  
This is the region the service will use to show the EntityLayoutView 

**filterField**  optional  
Type `String`  
This is the name of the model property you want to filter on for the text search in the EntityLayoutView.

**sortable** optional  
Type `Boolean`  
If this is passed in, the entity service assumes that the model has an int property called "placement" and will make the list sortable with no paging. Every time an item is dragged, the placement property is updated for each model.

**embedded** optional    
Type `Boolean`  
Set this flag to true if this service will be embedded into another EntityView. If you are using the .field() method in the EntityFormView then embedded will automatically be marked true for you. 

**formRegion** optional    
Type `Marionette.Region` or a function that returns `Marionette.Region`  
You can set a region you would like your form to be rendered in if it is not the same as the service region. **This should only be used if routing is set to true**.

**pageSize** optional    
Type `Integer`  
This is how many entities are displayed when listing the results.

**pageSizes** optional    
Type `Array`  
An array of the different page sizes you would like the user to choose between.

## Methods

The beauty of backbone is that you can easily extend type definitions and override methods to suit your needs. In the EntityService there are a number of methods that are meant to be overridden to give the developer flexibility in dealing with the behavior of the app. Here are the ones to make note of:

**getHeader**  
The getHeader method allows you to pass in an object that is used by the Marionette.renderer.render method to render the header for the EntityLayoutView. Here is an example of how you would override this method:  

`getHeader: function () {
            return {params: {title: 'My Title!'}, template: headerTemplate};
        }`

As you can see we have a params variable which acts as the data object that is passed into the render method and a template, which should be set to an underscore template.

You can also pass in undefined if you want no header rendered at all or not override it and get a header based on the title passed into the service.

**getFormHeader**  
Parameters: name  
Override the getFormHeader method if you want to change the header for the form. The name is passed in, in case you want the name of the entity to be in the header. This method works in a similar fashion to `getHeader`.

**getBtnClass**  
This method is pretty self explanatory, there are button classes used for the forms rendered within an EntityLayoutView and you can override this method to change the classes used:

` getBtnClass: function () {
            return 'tiny round';
        }`

**getNewModel**  
When first passing your model into a form view there may be some properties you want to set based on query parameters or session. That is where the getNewModel method comes in. Here is an example:  

```
 getNewModel: function () {    
            var entity = new this.model();  
            entity.set({locationId: App.locationId});  
            return entity;   
        }
```

Now this model will be passed into your EntityFormView when you hit the create route.

**getFormOptions**  
There may be some options you want to pass into EntityFormView. By overriding the getFormOptions method you can return an object that gets merged with your form view and you will easily be able to access using the `this` keyword in the form view.
```
        getFormOptions: function () {  
            return {test: 'This is a test!'};  
        }
```
## Entity Operations

There are a set of operations set up through the EntityService by default that allow you to get up and running with specific views:

**create**  
When the create method is called, a new model is created (using the getNewModel method) and the entityRegion in the EntityLayoutView is replaced with the custom EntityFormView set up for this service.

**edit**  
When you want to edit a particular entity for a service you would call the edit method on that service and pass in the id. The entityRegion is then replaced with the EntityFormView set up for this service.

**delete**  
When you want to delete a particular entity you would call the delete method on that service. Simply pass in the id of the entity and it will be removed from the collection as well as deleted on the server.

**textSearch**  
By default there is a search box on every EntityLayoutView. That search box makes use of the textSearch method on the EntityService. If you pass in the text and the field you want to sort by, it will make a call to the server with a data object composed of conditions (see [EntityCollection](https://github.com/ssinno28/Marionette.EntityView/wiki/EntityCollection)) and then filter your list view with those results.

**getAll**  
The getAll method just does that, it gets all of the entities of this type to populate the EntityListView in the entityRegion. The getAll method takes a page number and a Boolean flag indicating if the collection should bypass the cache and always go to the server. **Please note, you have to make sure the EntityLayoutView is rendered before calling getAll!**

**getType**  
getType should be called when first rendering the EntityLayoutView. There are two parameters, the first being a mandatory page number and the second is a flag indicating whether or not it should bypass the cache. If the EntityLayoutView is already rendered, it will skip rendering it and call the getAll method.
