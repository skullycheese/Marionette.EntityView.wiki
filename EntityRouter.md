The EntityRouter extends the Marionette.AppRouter to add a little bit more functionality. Firstly, I did not want to be adding the same routes over and over again for each router concerning CRUD actions. What the EntityRouter does is add the routes for each method that can be called in the EntityController. It does this by utilizing the `urlRoot` parameter and allowing you to override that when creating your router. Here is an example:

```
   ExtensionRouter = Marionette.EntityRouter.extend({
        urlRoot: 'extension'
    });
```

Its as simple as that! You now have a router that has routes corresponding to the edit, create, getAll and getType methods for any particular EntityController.

## Adding More Routes

It is recommended that you use the [Marionette.AppRouter.appRoute](http://marionettejs.com/docs/v2.4.4/marionette.approuter.html#add-routes-at-runtime) method in order to add more routes.