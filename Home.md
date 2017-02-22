Welcome to the Marionette.EntityView wiki! There are a few things to note before you dive deep into the core components of the application, first is how the App is set up. 

If you take a look at the [template file](https://github.com/ssinno28/Marionette.EntityView/blob/master/entityview.template.js), you'll see that if the Marionette Application object hasn't already been set up, it will be set up for you. 

Another thing to note is that if you have a hidden input on the page with an id of config, it will parse the value as JSON and extend the App object with the values in the JSON. It is important to note that the JSON in the value should be URI encoded for proper parsing. 

As of right now there are also some utility functions set up on the App object.

## Methods

**getCache**  
Parameters: key, (optional) store  
There is a simple caching mechanism set up where you can store key value pairs where the value can either be a value or a function. If the store is passed in and the key isn't found it will set the cache for you.

**setCache**  
Parameters: key, store  
This simply sets the cache

**isMobile**  
Parameters: N/A  
This checks the user agent to see if the visit is from a mobile browser.

## Properties

**pageSize**  
This is pretty straightforward, it is used for the pager when deciding how many entities to show per page.

## Config Options

I've set these up as config options to be read from a hidden input on the page since these will most likely be dictated by the server.

**API_URL**  
If need to set an absolute URL for CORS requests across the app, setting the API_URL property on the App object will automatically prefix all of your URLs with it.

**DEBUG_MODE**  
Setting this to true will disable logging and turn on Backbone.Radio debugging.

**FILE_BROWSER_URL**  
The FILE_BROWSER_URL property is used for wiring up the filemanager.js plugin (see [here](https://github.com/simogeo/Filemanager)).


