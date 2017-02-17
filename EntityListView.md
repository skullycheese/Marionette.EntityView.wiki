The EntityListView is what you want to extend when creating your listing. It is a CollectionView with some added functionality. First it passes some options to its child views including route, allowableOperations and the collection that is being used to render the list. Secondly you can set the table header here using the `getTableHeader` method. 

## Methods

**getTableHeader**  
Parameters: N/A  
When rendering the table header you'll want to use the Marionette.Renderer.render method and return the processed html.

## Properties

**_channel**  
The Backbone.Radio channel used for this particular service.