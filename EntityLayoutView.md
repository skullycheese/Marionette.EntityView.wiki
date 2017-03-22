The EntityLayoutView is the parent view in which all child views are nested. When creating a service for your entity type you would generally want to create your own EntityLayoutView by extending the base definition.

## Regions

**entityRegion**  
The entityRegion is used for the EntityListView and EntityFormView to be rendered in. 

**pagerRegion**  
The pagerRegion is in place for the PagerBehavior.

## Behaviors

There is only one behavior set for the EntityLayoutView and that is the PagerBehavior. If you would like to know more about how it works you can take a look at it [here](https://github.com/ssinno28/Marionette.EntityView/blob/master/behaviors/pager/PagerBehavior.js).

## Properties  
**_channel**  
The channel is a Backbone.Radio.Channel with the name that is consistent as the route used for the service.

**allowableOperations**  
allowableOperations is an array with the names of the operations the user is allowed to perform.

**route**  
The route used by the service and controller

**_timeoutUtil**  
This is used for deferring an operation from user input.  
```
 var $target = $(e.target),
                name = $target.val();

            this._timeoutUtil.suspendOperation(400, _.bind(function () {
                if (name.length === 0) {
                    this.getChannel().trigger('getAll', 1);
                    return;
                }

                this.getChannel().trigger('textSearch', name, 'name');
            }, this));
```

## Methods

**editClick**  
Parameters: event  
This method is in place to handle the event when someone wants to edit an entity. It checks if routing is enabled and redirects the user accordingly.

**createClick**  
Parameters: event  
Either triggers the create event or changes the route if routing is enabled.

**getAllClick**  
Parameters: event  
Either triggers the get-all event or changes the route if routing is enabled.

**renderHeader**  
Parameters: N/A  
The renderHeader method uses the Marionette.Renderer service to take the object passed into the EntityService object and append it to the header of the EntityLayoutView. This gets called onDomRefresh.

**filterByName**  
Parameters: event  
The filterByName method is triggered by an event when a user starts to type in the name input text box towards the top.

**showListView**  
Parameters: N/A  
This will render the list view in the entityRegion for this EntityLayoutView. Override this if you are looking for any specific functionality when rendering the list view.

**showMultiActions**  
Parameters: event  
The showMultiActions method gets triggered whenever a box is checked for a list view item. If the user has the ability to perform an action against multiple items it will show those actions below the list (Delete All, Publish All, ect..)

**formViewActivated**  
Parameters: N/A  
This method gets triggered form the backbone radio channel on the onDomRefresh event of the EntityFormView. 


## Template Context

1. showCreate `bool`
2. allowDeleteAll `bool`
3. allowPublishAll `bool`
4. allowAddAll `bool`
5. route `String`
6. btnClass `String`
