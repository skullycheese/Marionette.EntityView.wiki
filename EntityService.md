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

## Methods

The beauty of backbone is that you can easily extend type definitions and override methods to suit your needs. In the EntityService there are a number of methods that are meant to be overridden to give the developer flexibility in dealing with the behavior of the app. Here are the ones to make note of:

**getHeader**  
The getHeader method allows you to pass in an object that is used by the Marionette.renderer.render method to render the header for the EntityLayoutView. Here is an example of how you would override this method:  

`getHeader: function () {
            return {params: {title: 'My Title!'}, template: headerTemplate};
        }`

As you can see we have a params variable which acts as the data object that is passed into the render method and a template, which should be set to an underscore template.

You can also pass in undefined if you want no header rendered at all or not override it and get a header based on the title passed into the service.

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
