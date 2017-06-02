Welcome to the Marionette.EntityView wiki! There are a few things to note before you dive deep into the core components of the application, first is the purpose of this framework.

My hope was to make it easy to build forms and support relationship between entities with limited setup time. This library makes it simple to scaffold listings by only needing the [controller](https://github.com/ssinno28/Marionette.EntityView/wiki/EntityController), [collection](https://github.com/ssinno28/Marionette.EntityView/wiki/EntityCollection), [model](https://github.com/ssinno28/Marionette.EntityView/wiki/EntityModel) and [form](https://github.com/ssinno28/Marionette.EntityView/wiki/EntityFormView). Once those are set up many tasks are taking care of for you including listings and actions. From there if you want to override other functionality you easily can.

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
Setting this to true will enable logging and turn on Backbone.Radio debugging.

**FILE_BROWSER_URL**  
The FILE_BROWSER_URL property is used for wiring up the filemanager.js plugin (see [here](https://github.com/servocoder/RichFilemanager)).


## Additional Setup

If you plan on using the ImageFieldPicker you will want to include Filemanager in your project and add this script to the top of your html file:

```
    <script type="text/javascript">
             var urlobj = null,
            oWindow = null;
        function BrowseServer(obj) {
            urlobj = obj;
            OpenServerBrowser(
                '/wwwroot/lib/rich-filemanager/index.html',
                screen.width * 0.7,
                screen.height * 0.7);
        }
        function OpenServerBrowser(url, width, height) {
            var iLeft = (screen.width - width) / 2;
            var iTop = (screen.height - height) / 2;
            var sOptions = "toolbar=no,status=no,resizable=yes,dependent=yes";
            sOptions += ",width=" + width;
            sOptions += ",height=" + height;
            sOptions += ",left=" + iLeft;
            sOptions += ",top=" + iTop;
            oWindow = window.open(url, "BrowseWindow", sOptions);
        }
        function FindByAttributeValue(attribute, value) {
            var All = document.getElementsByTagName('*');
            for (var i = 0; i < All.length; i++) {
                if (All[i].getAttribute(attribute) == value) {
                    return All[i];
                }
            }
        }
        function SetUrl(url, width, height, alt) {
            var el = FindByAttributeValue('data-field', urlobj);
            if (el === undefined) {
                el = FindByAttributeValue('data-property', urlobj);
            }
            var imgEl = document.getElementById('uploadedImage' + urlobj);
            if (url !== '' && url !== null && url !== undefined) {
                imgEl.setAttribute('src', url);
                imgEl.parentElement.setAttribute('style', '');
                el.value = url;
            } else {
                imgEl.parentElement.setAttribute('style', 'display:none;');
            }
            oWindow = null;
        }
    </script>
```

If you want to show the file manager outside of the image field picker, simply create button or link with the id #file-manager.