**It is important to note that when setting up your models you should avoid nesting other models when using this framework.**

There should be instead a referencing id or array of ids, this will allow you to properly use the filtering built into the [EntityCollection](https://github.com/ssinno28/Marionette.EntityView/wiki/EntityCollection/).

Although there isn't much functionality implemented in the EntityModel, it is still important to extend your Model with it for future updates.

## Methods

**beforeSave**  
Parameters: key, val, options  
This method gets called before the model is saved and allows you to do any additional updates to the model before it is persisted to the server.

**setUrl**  
Parameters: url  
This simply sets the URL for the model.