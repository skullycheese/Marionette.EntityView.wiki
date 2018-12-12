The main purpose of the EntityFormView is to set up call backs for different form events to allow the developer to easily modify the model before and after submission. 

## Properties

**original**  
If the model is not a new one (using model.isNew()) then there is a copy of the model taken and placed into the original property as a plain javascript object.

**_channel**  
The channel is the same channel used by the EntityService.

**fieldsets**  
An array of each fieldset in the form with the css id (id) and the display text (text).

## Behaviors

**MessageBehavior**  
This behavior takes care of showing validation messages to the user. Here is an example of interacting with the behavior:

```
this.triggerMethod("ShowMessages", 'success', ['Item successfully created!']);
```

You can pass in success, error, or info as the message type and an array of messages you want to display.

## Input Rendering

Input rendering is one of the pieces of this framework that is pretty hands off (unless you decide to build your own input field). There is a view for each input type and the rendering of them is done using the [FieldsMixin](https://github.com/ssinno28/Marionette.EntityView/wiki/FieldsMixin). 

## Methods  

**getHeaders**  
Parameters: N/A  
Use this method when you want to provide custom headers when you are posting your entity on create or update operations.

**setModelDefaults**  
Parameters: N/A  
When the submit event is called we need to populate the model, that is exactly what this method does. It will retrieve all of the properties based on the data-field attributes and set each attribute on the model.

**onSubmitFail**  
Parameters: errors  
This method gets triggered when the validation fails after a form is submitted. A list of errors are passed into the method in which you can use to present to the user however you want. Currently there is a default method set up, but this can be overridden to define custom behavior.

**onSubmit**  
Parameters: event  
When submit is clicked the errors are cleared and the properties are set on the model before persisting the object to the backend. 

**saveModel**  
Parameters: N/A  
This is pretty self explanatory, it calls the save method off of the Backbone.Model object. When the model is updated an event is called on the current channel ("Entity.Updated." + model.get('id')). If it is created then the "Entity.Created" event is called on the current channel.

**getChannel**  
Parameters: N/A  
This will get the backbone.radio channel for the current form view.

**resetForm**  
Parameters: N/A  
If the user wants to reset all changes made to the current entity you can call reset form (which simply rerenders the form).

**renderHeader**  
Parameters: N/A  
Use this method to render the header and append it to ` this.ui.$header`. 

**getMessages**  
Parameters: N/A  
The `getMessages` method is used to allow you to override the default create and save messages. Here is what the base method looks like: 

```
    getMessages: function () {
            return {
                created: 'Item successfully created!',
                createdError: 'Could not create item!',
                updated: 'Item successfully saved!',
                updatedError: 'Could not save item!'
            };
        }
```

## Template Context

1. btnClass `String`
2. isNew `bool`