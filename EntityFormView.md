The EntityFormView is based on another great open source Marionette plugin called [Marionette.FormView](https://github.com/viverae/marionette.formview). The main purpose of the EntityFormView is to expose a way to easily bind to field inputs as well as expose methods for using things like radio buttons, dropdowns, autocomplete ect..

## Methods  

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

**getHeaders**  
Parameters: N/A  
Use this method when you want to provide custom headers when you are posting your entity on create or update operations.

**setModelDefaults**  
Parameters: N/A  
When the submit event is called we need to populate the model, that is exactly what this method does. It will retrieve all of the properties based on the data-field attributes and set each attribute on the model.
