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

## Editor Types

**wyswig**

**dropdown**

**autocomplete**

**radioBtns**

**textArea**

**checkbox**

**imagePicker**

**dateTimePicker**

**timePicker**

**datePicker**

**singleLine**

**custom**

**checkboxes**

**service**

**document**

**multiSelect**

## Validations