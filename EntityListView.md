The EntityListView is what you want to extend when creating your listing. It is a CollectionView with some added functionality. First it passes some options to its child views including route, allowableOperations and the collection that is being used to render the list. Secondly you can set the table header here using the `getTableHeader` method. 

## Behaviors

**SortableListBehavior**  
This behavior is activated conditionally based on whether or not the user passes in the embedded option as true to the EntityService. This allows the user to drag and drop items to sort them based on a model property called placement on the current model.

## Methods

**getTableHeader**  
Parameters: N/A  
When rendering the table header you'll want to use the Marionette.Renderer.render method and return the processed html.

## Properties

**_channel**  
The Backbone.Radio channel used for this particular service.