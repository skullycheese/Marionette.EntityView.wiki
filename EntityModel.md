There isn't much to the EntityModel at the moment, right now it is just used to set the URL for the model:

```
var EntityModel;

(function ($, _, Backbone) {

    EntityModel = Backbone.EntityModel = Backbone.Model.extend({

        setUrl: function (base) {

            this.url = base;

            /*this.url = base + (base.charAt(base.length - 1) == '/' ? '' : '/') + this.id;*/

        }

    });

})(jQuery, _, Backbone);
```