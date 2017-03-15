The EntityFormView is based on another great open source Marionette plugin called [Marionette.FormView](https://github.com/viverae/marionette.formview). The main purpose of the EntityFormView is to expose a way to easily bind to field inputs as well as expose methods for using things like radio buttons, dropdowns, autocomplete ect..

## Properties

**original**  
If the model is not a new one (using model.isNew()) then there is a copy of the model taken and placed into the original property as a plain javascript object.

**_channel**  
The channel is the same channel used by the EntityService.

## Behaviors

**MessageBehavior**  
This behavior takes care of showing validation messages to the user. Here is an example of interacting with the behavior:

```
this.triggerMethod("ShowMessages", 'success', ['Item successfully created!']);
```

You can pass in success, error, or info as the message type and an array of messages you want to display.

## Input Rendering

Input rendering is one of the pieces of this framework that is pretty hands off (unless you decide to build your own input field). There is a view for each input type and the rendering of them is done in the EntityFormView. There are a set of methods set up to make this task easier:

**getDropDownForRegion**  
Parameters: collection, region, dataField, conditions  

**getMultiSelectForRegion**  
Parameters: collection, region, dataField, conditions

**getRadioBtnsForRegion**  
Parameters: collection, region, dataField  

**getAutoCompleteForRegion**  
Parameters:collection, region, dataField

**getTextAreaForRegion**  
Parameters: model, region, dataField

**getCheckboxForRegion**  
Parameters: model, region, dataField

**getImagePickerForRegion**  
Parameters: model, region, dataField  

**getDateTimePickerForRegion**  
Parameters: model, region, dataField, dateType

## Methods  

**getHeaders**  
Parameters: N/A  
Use this method when you want to provide custom headers when you are posting your entity on create or update operations.

**setModelDefaults**  
Parameters: N/A  
When the submit event is called we need to populate the model, that is exactly what this method does. It will retrieve all of the properties based on the data-field attributes and set each attribute on the model.

**showWarningModal**  
Parameters: message, eventName
You have the ability to show a bootstrap modal by calling this method. Here is an example: 

```
this.showWarningModal('This is a test!!', 'testEvent');
```

By setting the eventName the user is presented with Yes and No buttons. If they click yes then the 'warning-modal:yes:testEvent' event is triggered. If they click no then the 'warning-modal:no:testEvent' event is triggered. If the eventName parameter is not set, then no buttons will show.

**onSubmitFail**  
Parameters: errors  
This method gets triggered when the validation fails after a form is submitted. A list of errors are passed into the method in which you can use to present to the user however you want. Currently there is a default method set up, but this can be overridden to define custom behavior.

**onSubmit**  
Parameters: event  
When submit is clicked the errors are cleared and the properties are set on the model before persisting the object to the backend. 

**saveModel**  
Parameters: N/A  
This is pretty self explanatory, it calls the save method off of the Backbone.Model object. When the model is updated an event is called on the current channel ("Entity.Updated." + model.get('id')). If it is created then the "Entity.Created" event is called on the current channel.

**getSubServiceRoute**  
Parameters: name  
This will get the route for a service that is being embedded into the form. It appends the sub-service route to the current route to prevent route name conflicts. 

**getChannel**  
Parameters: N/A  
This will get the backbone.radio channel for the current form view.

**resetForm**  
Parameters: N/A  
If the user wants to reset all changes made to the current entity you can call reset form (which simply rerenders the form).

## Template Context

1. btnClass `String`
2. isNew `bool`