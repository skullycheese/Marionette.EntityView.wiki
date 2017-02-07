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
