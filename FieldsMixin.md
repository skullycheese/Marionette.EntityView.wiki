The FieldsMixin is used to add the ability to easily append fields to a view and then capture their values. 

Here is an example of adding a field onRender:

```
        this.field('name')
                .label('Name')
                .fieldset('country-settings', 'Country Settings')
                .required('The name is required!')
                .singleLine();
```

Whats happening here? 

First, we are setting the field name equal to the model property we want to track. Then adding a label and specifying which fieldset we would like to attach the field to. Next, we are adding some validation by saying the field is required and then passing in a message as the first parameter. Lastly, we tell it what editor type we want to use.

**There is no need to setup the html for this element, it will automatically be generated. If you want to have a custom template for this field you'll want to pass an underscore template through to the .template() function.**

## Setup Methods

These methods are used before setting up the field validations and editor. 

**label**  
Parameters: label, srOnly
This is required when setting up a field, you'll have to pass in the label text you want. Setting srOnly to true will apply the sr-only class. 

**template**  
Parameters: template  
If you would like to override the template you can chain this method in and pass in an underscore template.

**fieldset**  
Parameters: fieldsetId, text  
The text parameter is optional, whereas the fieldsetId is always required. The fieldset Id is literally the id of the html element you want to render this field in. If the fieldset doesn't already exist, it will be rendered.

**el**  
Parameters: $el  
An alternative to using fieldset is using the el method. You can pass in a jquery element and your field will be appended to that element.

## Editor Types

**wyswig**  
Parameters: N/A  
The wyswig option will use CKEditor to capture the field value.

**markdown**  
Parameters: mdeOptions  
Creates a markdown editor for you using the [SimpleMDE](https://github.com/sparksuite/simplemde-markdown-editor) editor. You can pass in the options for this editor as the first parameter.

**dropdown**  
Parameters: collection  
The dropdown will take an EntityCollection or regular Backbone.Collection and render a dropdown. Each model will have to be an id for the value and a name for the display text.

**tagsinput**  
Parameters: collection  
The tagsinput field type will take an EntityCollection and render the [bootstrap tags input plugin](https://bootstrap-tagsinput.github.io/bootstrap-tagsinput/examples/). Each model will have to be an id for the value and a name for the display text.

**autocomplete**  
Parameters: collection  
The autocomplete takes an EntityCollection and will render a bootstrap dropdown element that will filter the items based on the text entered.

**radioBtns**  
Parameters: collection  
Renders all of the items in the collection passed in as radio buttons. 

**textArea**  
Parameters: N/A  

**checkbox**  
Parameters: N/A

**imagePicker**  
Parameters: N/A

**dateTimePicker**    
Parameters: dateFormat

**timePicker**  
Parameters: dateFormat

**datePicker**  
Parameters: dateFormat

**singleLine**  
Parameters: placeholderTxt

**custom**  
Parameters: view  
For the custom field you can pass in a custom View and the dataField and value will be passed into the constructor of that view.

**checkboxes**  
Parameters: collection

**service**  
Parameters: serviceType, serviceOptions  
A service is another EntityView that can be nested within the current form view. Here is an example:

```
     this.field('stateIds')
                .fieldset('state-ids', 'States')
                .service(StateService, {
                    countryId: this.model.get('id'),
                    embedded: true,
                    formRegion: App.mainRegion
                });
```

For more information on how the services work please reference [EntityService](https://github.com/ssinno28/Marionette.EntityView/wiki/EntityService).

**document**  
Parameters: channel, type, id  
A document get serialized into a JSON string before being sent to the server. You'll want to pass in a channel along with the type of entity and the id. By doing this you can set up a reply for fields for a document of any particular type of entity. For Example: 

```
 this.field('document')
                .fieldset('page-content', 'Page Content')
                .document(Backbone.Radio.channel('fasttrack'), 'page', this.model.get('id'));
```

And you can setup fields to be captured for the document by doing this: 

```
 channel.reply('document:page:cj1o0oa9e0001003njcatvwyz', function (docField) {
        docField('body')
            .label('Body Content')
            .required('The body content is required!!')
            .wyswig();
    });
```

You can also specify if you want a particular field to be used across all documents of a specific type without including the id:

```
 channel.reply('document:page', function (docField) {
        docField('body')
            .label('Body Content')
            .required('The body content is required!!')
            .wyswig();
    });
```

A function called docField gets passed to the reply and you can use that to set up fields the same way that you would using the EntityFormView.

**multiSelect**  
Parameters: collection, conditions, displayField  
For the multiSelect you have to pass in the collection of the type being selected along with any conditions and a displayField. The displayField is just for the value that you see when selecting an item.

**captcha**  
Parameters: siteKey  
In case the form is rendered on the front end of the site, you can set up a captcha field like so:

```
      this.field('grecaptcha')
          .label('Captcha')
          .rule('captchaInvalid', 'Your captcha is invalid!!',
                function (val) {
                   return val.length > 0;
                })
          .captcha('6LcqMyUUAAAAAAznxNWCDqzkHFBCWOUlOCI_c8Ae');
```

## Validations

**min**  
Parameters: message, min

**required**  
Parameters: message

**max**  
Parameters: message, max

**numeric**  
Parameters: message

**alpha**  
Parameters: message

**alphanum**  
Parameters: message

**email**  
Parameters: message

**boolean**  
Parameters: message

**rule**  
Parameters: name, message, func  
In order to define a custom rule you would call the rule() method and pass in a name, along with a message and a function that returns true or false.

```
          this.field('age')
	      .label('Your Age')
	      .fieldset('user-settings')
	      .required('Your Age is required!!')
              .numeric('This field should be a number!')
	      .min('There is a minimum age of 23 required!', 23)
	      .rule('testRule', 'The age cannot be greater than 50!', function(val){return val <= 50;})
              .singleLine();
```
As long as the function evaluates to true, there will be no error thrown.