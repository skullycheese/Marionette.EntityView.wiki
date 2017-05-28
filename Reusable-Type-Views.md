**Please note that for v2 most of the current ReusableTypes will be migrated to use the components available in this [repo](https://github.com/objectivehtml/Marionette-Toolbox).**

There are three view definitions set up for form fields. 

First is the ReusableTypeLayoutView is used for any input type that isn't a checkbox or radio button. It is pretty straightforward, just sets up a channel for this form field and passes the dataField to the template. 

Second is the ReusableTypeView, which adds extra functionality needed for checkbox and radio button fields. 

Third is the ReusableTypeListView which is what you want to use for any form field that needs to render a list (drop downs, chechboxes, radio buttons ect...)

For the most part you may never need to create your own reusable type, since there are already so many set up. If you want to create your own reusable type, then it would be a good idea to take a look at how the current ones are set up [here](/ssinno28/Marionette.EntityView/tree/master/views/reusableTypes).