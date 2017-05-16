The EntityListItemView is used by the EntityListView as its childView. When extending the EntityListItemView there are a few things you want to keep in mind. The first is that you want to set a template for the fields:

```
    var LocationListItemView = Marionette.EntityListItemView.extend({
        model: LocationModel,
        fieldsTemplate: locationListItemTpl
    });
``` 

There is already a template set for the EntityListItemView which takes care of adding actions (create, edit, delete) as well as adding a wrapper around your fields. The fieldsTemplate property can be left undefined, but if you add it, it will render the template in your listing as a way to customize the columns you want to see in it.

## Regions

**fieldsRegion**  
This is where your fields will be rendered for the fieldsTemplate.

## Behaviors

**SortableItemBehavior**  
This behavior is activated conditionally based on whether or not the user passes in the embedded option as true to the EntityService. This allows the user to drag and drop items to sort them based on a model property called `placement` on the current model.

## Methods

**action**  
Parameters: name  
The action method uses a fluent syntax to allow the developer append actions for each individual listing:

```
      this.action('edit')
          .text('Edit')
          .callBack(this.editClick)
          .add();
```

Current methods that you can call are:

* text
  * Sets the text of the link
* className
  * Sets the css class for the link
* template
  * Passes in a custom underscore template to be used instead of the default
* callBack
  * Sets a reference to the callback method to be used when the action is clicked
* withModal
  * You should pass in the name of a modal that is used to prompt the user before executing the action:
* add
  * This simply adds the button, you can pass in true if you want the action rendering to ignore the allowableOperations and always render the button.

```
   this.action('delete', true)
       .text('Delete')
       .withModal('deleteItemModal')
       .add();
```

In the scenario that you prompt the user with a modal, you will want to set up a modal and action the same way you do using the [ModalMixin](https://github.com/ssinno28/Marionette.EntityView/wiki/ModalMixin).

**editClick**  
Parameters: event  
This method is in place to handle the event when someone wants to edit an entity. It checks if routing is enabled and redirects the user accordingly.

**renderFieldsView**  
Parameters: N/A  
This method get called onRender and renders the fields template in the fieldsRegion. Override as needed.

**renderActions**  
Parameters: N/A  
This method renders the default actions for each item (edit & delete). It gets called onRender.

**getChannel**  
Parameters: N/A  
If you would like to access the channel outside of the view, you can use this method.

## TemplateContext

1. route`String`
2. embedded `bool`

