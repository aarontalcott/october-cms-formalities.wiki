# Formalities. An October CMS Plugin for Using Back End Forms in Front End Templates

Current Version - 1.0.0-alpha

## Principles

Formalities is intended primarily to provide a framework to automatically generate front end forms from your configured [model fields](https://octobercms.com/docs/backend/forms#form-fields) using whatever markup, styles, and widgets you desire. Secondarily, the plugin provides a lightweight default implementation of the front end form that supports the field types most commonly-used in front end forms and allows some limited customization using component properties. This default implementation is designed work within and avoid conflicts with your theme's styles.

## Usage

### The `renderForm` Component

The plugin exposes a component called `renderForm` that, at a minimum, 1) Parses the contents of the specified model form's YAML definition file and sets it into view variables, and 2) Provides an endpoint to save POST data into a new instance of the specified model. By default the component also will render the an HTML form based on the model form's YAML definition. 

#### Component Options

| Property | Description | Example Value | Required | Default| 
| --- | ---| --- | --- | --- |
| `plugin` | The name of the plugin that implements your model. | `Vendor.Plugin` | Yes | None |
| `model` | The name of the model you want bound to the form. | `ExampleModel` | Yes | None |
| `form` | The name of the fields file that defines your form. This option allows you to use a different set of fields than the default to produce your front end form. | `customfields` | No | `fields` |
| `includeCss` | Include the CSS and JS for the default implementation. Set to `false` if you want to use your own styles and js for validation, submission, and tab behaviors. | N/A | No | true |
| `useBrowserValidation` | Whether to add the `required` attribute to inputs representing required model attrbiutes. | N/A | No | `false` |
| `showLabels` | Whether to render field labels. Set to `false` if you want to use placeholders instead of labels. | N/A | No | `true` |

#### Example Component Attachment

```
title = "Components demonstration"
url = "/components"

[renderForm]
plugin=Leapfrog.Model
model=TestModel
form='fields-alternate'
includeCss=false
activeTabClass=active
useBrowserValidation=true
showLabels=false
==
...
{% component 'renderForm' %}
```

#### Component View Variables 

Attaching the component sets the following view variables:

| Variable Name | Description |
| --- | --- |
| `fields` | An array of the form's fields, representing the YAML definition of the form. |
| `plugin` | The name of the plugin that implements the model the form binds to. |
| `model` | The name of the model the form belongs to. |
| `includeCss` | The value of the `includeCss` component property |
| `validate` | The value of the `useBrowserValidation` component property |
| `showLabels` | The value of the `showLabels` component property |

Refer to October's [form field options](https://octobercms.com/docs/backend/forms#form-field-options) for possible properties of each member of field objects in this array. In addition to the properties defined by October, the plugin injects a "name" property containing the field's key.

Tabbed form data is restructured in the `fields` array as follows:

```
['tabs' => [
    [
        'tabTitle' => 'Tab 1 Title'
        'fields' => [...]
    ],
    [   
        'tabTitle' => 'Tab 2 Title',
        'fields' => [...] 
    ]
]
```

#### Component onSave Method

The component also exposes an `onSave` method that attempts to create and save a new instance of the model defined in the `plugin` and `model` component properties, using the data posted from the form. 

#### The Default Form Implementation

The default form implementation consists in the partials located at `/plugins/leapfrog/formalities/components/renderform`, some simple CSS, and two standalone javascript modules that enable a [date picker widget](https://github.com/xylphid/vanilla.datepicker) and a [tabs widget](https://github.com/zoltantothcom/vanilla-js-tabs). 

Partials are included *only* for the following field types:

* Balloon Selector (as checkboxes)
* Checkbox
* Checboxlist
* Datepicker
* Dropdown (viz. select)
* Number 
* Password
* Radio (radio list)
* Section
* Switch (as a pair of radio inputs)
* Text
* Textarea

The default implementation also provides partials for the "Submit" button, input containers, labels, success and error messages, etc.

The component will render the form as defined in your YAML file using these partials. Form submission is handled using [October CMS's AJAX framework](https://octobercms.com/docs/ajax/introduction). Field validation failure messages are displayed under the appropriate inputs. On successful submission the form is hidden and the success message is displayed.

## Using Your Own Templates

You can override any individual partial by including your own version of it at `themes/your-theme/partials/renderform/`. For instance, say you have your own date picker widget you want to use. Just create a file at `themes/your-theme/partials/renderform/fields/datepicker.htm` and add whatever markup you need.

If all you want is access to the fields data and the ability to submit to the component's onSave handler, just override the default.htm partial and use whatever markup you like. **Note, however, that you must include hidden inputs named `model` and `plugin` containing the value of their respective view variables.** This is how the plugin knows what model to create. 

## Notes on Model Definitions

The default implementation submits checkbox list and balloon selector field data in the normal fashion as an array. If you want these fields saved as serialized values, make sure to add the property name to the model's `$jsonable` array. 
