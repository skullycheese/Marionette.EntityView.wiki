The ModalMixin adds functionality for easily appending modals to your view and template by using a fluent syntax.

Here is an example:

```
  this.modal('deleteItemModal')
                .message('Are you sure you want to delete this item?')
                .title('Delete Item?')
                .choice('Yes', 'yes')
                .choice('No', 'no', true)
                .add();
``` 