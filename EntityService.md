The backbone (no pun intended) of the framework is the base class definition EntityService. This is a Marionette Object that makes use of the Backbone.Radio event handling to both respond to controller routes as well as to make the methods available outside of routing actions.

There are a list of options that can be passed into the EntityService that allow for customizations with the service:

## Options

**allowableOperations**  
Type `Array`  
A list of the operations you would like the user to perform, an example of all of the options are:  
`['create', 'delete', 'edit', 'delete-all']`  
If the option is not passed in then the user will not be able to peform that action.

**entityLayoutViewType**  
Type `EntityLayoutView`  
This is a type definition that extends the EntityLayoutView type and will override the parent view being used for the service.

**routing**  
Type `Boolean`  
If this flag is passed in as true, then the service will make use of backbone routing to respond to different user actions, otherwise, there is no routing involved and actions performed will automatically happen without changing the hash. This is especially useful when you want to nest multiple EntityLayoutViews within each other. 

**track**  
Type `Boolean`  
Passing in track as `true` will manage backbone collections using the Backbone.CollectionSubset plugin. Since most requests are cached this helps to make sure the collections stay up to date when models are added or removed. If this is false it returns a regular Backbone.Collection object. The main difference here is that changes to the same entity type on other parts of the app will not be persisted to the collection if track is false.

**route**
Type `String`
The route is used for both the channel name of the EntityService object and identifying which base route should be triggered when responding to user actions.

**listView**  
Type `EntityListView`  
This is a type definition that extends EntityListView and will override the collection view being used for this service.

**formView**  
Type `EntityFormView`  
This is a type definition that extends EntityFormView and will override the view used to generated the form for this service.

**model**
Type `EntityModel`  
This is the type definition that extends EntityModel and will be used as the backbone model for this service.

**collection**  
Type `EntityCollection`  
This is a collection that is used to manage this set of entities 

****

