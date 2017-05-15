There isn't much to the EntityModel at the moment, right now it is just used to set the URL for the model:

```
var EntityModel;
(function ($, _, Backbone) {
    EntityModel = Backbone.EntityModel = Backbone.Model.extend({
        setUrl: function (base) {
            this.url = base;
        }
    });
})(jQuery, _, Backbone);
```

**It is important to note that when setting up your models you should avoid nesting other models when using this framework.**

There should be instead a referencing id or array of ids, this will allow you to properly use the filtering built into the [EntityCollection](https://github.com/ssinno28/Marionette.EntityView/wiki/EntityCollection/).

Although there isn't much functionality implemented in the EntityModel, it is still important to extend your Model with it for future updates.