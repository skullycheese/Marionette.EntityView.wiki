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

