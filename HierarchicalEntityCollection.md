The HierarchicalEntityCollection inherits from EntityCollection and adds a few features for managing parent/child relationships. In order for this collection type to be used correctly the models themselves have to have a field named parentIds that includes an array of the parent ids for each entity. 

## Methods

**getChildren**  
Parameters: parentId, limit, includeEntity  
The getChildren method does as it implies, it gets the children based on the parent id, a limit passed in and you can pass in includeEntity has a flag to include the parent entity in the returned collection. 

**getParents**  
Parameters: id, limit, includeEntity  
This method will get the parents of the current entity and only recurse up as many times as the limit threshold. 

**getTopLevel**  
Parameters: track  
If you only want to get the top most parent you would use this method.