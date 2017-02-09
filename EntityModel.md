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

Although there isn't much functionality implemented in the EntityModel, it is still important to extend your Model with it for future updates.