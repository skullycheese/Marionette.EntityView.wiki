The ModalMixin adds functionality for easily appending modals to your view and template by using a fluent syntax. It is currently mixed into the EntityListView, EntityLayoutView and EntityFormView.

Here is an example:

```
  this.modal('deleteItemModal')
      .message('Are you sure you want to delete this item?')
      .title('Delete Item?')
      .choice('Yes', 'yes')
      .choice('No', 'no', true)
      .add();
``` 

Here is an example of what your button html should look like in order to properly show/hide the modal:

```
<button data-toggle="modal" data-target="#delete-item-modal" class="delete-item-modal-show btn btn-default">Delete</button>
```

The child modal view binds an event to the class that is formatted from the modal name (in this case delete-item-modal). If you add -show after the modal class name it will properly bind the show event. 

You would want to call this method on the onRender method of your view. You'll want to first specify either a title or message and then follow by adding choices. 

## Methods

**title**
Parameters: text  
Specifies the title of the modal

**message**  
Parameters: text  
Specifies the body message of the modal

**choice**  
Parameters: text, type, dismiss  
A choice becomes a button appended to the bottom of the modal. The text is the button text and the type gets appended to the end of the event name. For instance, you would capture the click event on your view by specifying child events like so:

```
        childViewEvents: {
            'modal:delete-item-modal:yes': 'deleteItemYes'
        }
```

Passing in true for the dismiss parameter will force the modal dialogue to close without firing a child view event.

**add**  
Parameters: $el, text  
Both $el and text are optional parameters and are only used if you would like to automatically append the button that triggers the modal to show to your view. The $el tells it where to append it and the text is the text of the button:

```
            this.modal('addStatesModal')
                .message('Are you sure you want to add all states from a backup geo database?')
                .title('Add States?')
                .choice('Yes', 'yes')
                .choice('No', 'no', true)
                .add(this.ui.$actions, 'Add States');
```