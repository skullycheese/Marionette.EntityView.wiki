The EntityController is pretty straightforward, it just acts as a proxy between the service and the router. All of the service methods are called using the Backbone.Radio from each controller method the gets hit when the hash changes. 

One method you will definitely find yourself overriding a lot is the `getEntityService` method on the EntityController. Lets take a look at a simple example of what it is like to create your own EntityController:

```
    ExtensionController = Marionette.EntityController.extend({
        initialize: function (options) {
            var entityOptions = {
                collection: App.Extensions,
                model: ExtensionModel,
                formView: ExtensionFormView,
                listView: ExtensionListView,
                title: 'Extensions',
                region: options.region,
                route: 'extension'
            };

            Marionette.EntityController.prototype.initialize.call(this, entityOptions);
        },
        getEntityService: function (options) {
            return new ExtensionService(options);
        }
    });
```

As you can see, I override the `getEntityService` method to return my own service class that inherits from EntityService. If I did not do this it would default to return a new instance of EntityService.

Aside from the `getEntityService` method you may want to add your own method to respond to a custom EntityRouter you have set up.