The EntityListItemView is used by the EntityListView as its childView. When extending the EntityListItemView there are a few things you want to keep in mind. The first is that you want to set a template for the fields:

```
    var LocationListItemView = Marionette.EntityListItemView.extend({
        model: LocationModel,
        fieldsTemplate: locationListItemTpl
    });
``` 

There is already a template set for the EntityListItemView which takes care of adding actions (create, edit, delete) as well as adding a wrapper around your fields. The fieldsTemplate property can be left undefined, but if you add it, it will render the template in your listing as a way to customize the columns you want to see in it.

## Regions

**fieldsRegion**  
This is where your fields will be rendered for the fieldsTemplate.

## Properties

**_channel**  
This is the Backbone.Radio channel used for the current service

## Methods

**appendAction**  
Parameters: action, icon  
This will append a link in the dropdown menu for that particular list item and format the link as follows:

```
#' + this.route + '/' + action + '/' + this.model.get('id') + '/
```

## TemplateContext

1. allowEdit `bool`
2. allowDelete `bool`
3. allowDeleteAll `bool`
4. allowPublishAll `bool`
5. allowAddAll `bool`

