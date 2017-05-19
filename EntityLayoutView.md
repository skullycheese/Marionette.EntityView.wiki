The EntityLayoutView is the parent view in which all child views are nested. When creating a service for your entity type you would generally want to create your own EntityLayoutView by extending the base definition.

## Regions

**entityRegion**  
The entityRegion is used for the EntityListView and EntityFormView to be rendered in. 

**pagerRegion**  
The pagerRegion is in place for the PagerBehavior.

**pageSizeRegion**  
The pageSizeRegion has a drop down with the list of page sizes that a user can choose for the entity view.

**filterRegion**  
The filterRegion is where the filters for the current EntityLayoutView is rendered.

## Behaviors

There is only one behavior set for the EntityLayoutView and that is the PagerBehavior. If you would like to know more about how it works you can take a look at it [here](https://github.com/ssinno28/Marionette.EntityView/blob/master/behaviors/PagerBehavior.js).

## Properties  
**_channel**  
The channel is a Backbone.Radio.Channel with the name that is consistent as the route used for the service.

**allowableOperations**  
allowableOperations is an array with the names of the operations the user is allowed to perform.

**route**  
The route used by the service and controller

## Methods

**action**  
Parameters: name, isMultiAction (optional)  
The action method uses a fluent syntax to allow the developer append actions to the top of the EntityLayoutView. Here are the default actions set for the EntityLayoutView:

```
        this.action('getAll')
             .text('All')
             .className('btn-default')
             .callBack(this.getAllClick)
             .add(true);

            this.action('create', false)
                .text('Create')
                .className('btn-primary')
                .callBack(this.createClick)
                .add();

            this.action('deleteAll', true)
                .text('Delete All')
                .className('btn-danger')
                .withModal('deleteAllModal')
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
          this.action('deleteAll', true)
                .text('Delete All')
                .className('btn-danger')
                .withModal('deleteAllModal')
                .add();
```

In the scenario that you prompt the user with a modal, you will want to set up a modal and action the same way you do using the [ModalMixin](https://github.com/ssinno28/Marionette.EntityView/wiki/ModalMixin).

**createClick**  
Parameters: event  
Either triggers the create event or changes the route if routing is enabled.

**getAllClick**  
Parameters: event  
Either triggers the get-all event or changes the route if routing is enabled.

**renderHeader**  
Parameters: N/A  
The renderHeader method uses the Marionette.Renderer service to take the object passed into the EntityService object and append it to the header of the EntityLayoutView. This gets called onDomRefresh.

**renderActions**  
Parameters: N/A  
This will render all of the default actions for the EntityLayoutView.

**renderModals**  
Parameters: N/A  
This will render all of the default modals for the EntityLayoutView.

**renderFilters**  
Parameters: N/A  
The renderFilters method renders a view that extends the FiltersFormView, here is an example from the EntityLayoutView:

```
            var FiltersView = FilterFormView.extend({
                events: {
                    'keyup .name': 'filterByName'
                },
                onRender: function () {
                    this.field('name')
                        .label('Filter By Name', true)
                        .singleLine('Filter By Name');
                },
                filterByName: function (e) {
                    var $target = $(e.target),
                        name = $target.val(),
                        channel = this.getOption('channel');

                    _.debounce(_.bind(function () {
                        if (name.length === 0) {
                            channel.trigger('getAll', 1);
                            return;
                        }

                        channel.trigger('textSearch', name, 'name');
                    }, this), 400)();
                }
            });

            this.showChildView('filterRegion', new FiltersView({channel: this._channel}));
```

You'll want to utilize this in a similar manner as the EntityFormView, except this is much more stripped down and only meant to capture values for filtering entities. In this case I just created an event and triggered a function to filter by name, but if you want to add validation and automatically capture all of the filter field values you'll want to trigger a method called `beforeFormSubmit`. From there you can can set up the onSubmitFail and onSubmit methods which will get called based on whether the values passed validation or not. Take a look at 
[EntityFormView](https://github.com/ssinno28/Marionette.EntityView/blob/master/views/EntityFormView.js) to see how this is done.

**showMultiActions**  
Parameters: event  
The showMultiActions method gets triggered whenever a box is checked for a list view item. If the user has the ability to perform an action against multiple items it will show those actions below the list (Delete All, Publish All, ect..)

**formViewActivated**  
Parameters: N/A  
This method gets triggered form the backbone radio channel on the onDomRefresh event of the EntityFormView. 

## Template Context

1. route `String`
1. btnClass `String`
