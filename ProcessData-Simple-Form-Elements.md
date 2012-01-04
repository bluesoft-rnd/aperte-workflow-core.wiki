Simple form elements, as a part of [[ProcessData widget]], are used to render one particular form component e.g. input or checkbox field. They provide no means to to influence their relative positions, so [[container form elements|ProcessData Container Form Elements]] should be used for this task.

## Common attributes

There are no additional attributes specific only to simple form elements. That means only  [[common attributes|ProcessData Common Form Element Attributes]] are shared.


## List of elements


### checkbox
Form element used to display a simple two-state switch. It is based on Vaadin [CheckBox](https://vaadin.com/api/com/vaadin/ui/CheckBox.html) component. 

###### attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
|defaultSelect|Boolean|false|false|If set to true the check box will be selected upon first display of element.|

###### examples

```xml
<checkbox caption="Have you read license?" bind="license_accepted"/>
```

<img src="http://i43.tinypic.com/23mpkko.png" alt="Checkbox form element"/>


### date
Form element used to display and edit date and time value. It is based on Vaadin [DateField](https://vaadin.com/api/com/vaadin/ui/DateField.html) component. By default this field is set to [day resolution](https://vaadin.com/api/com/vaadin/ui/DateField.html#RESOLUTION_DAY).

###### attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
|format|String|true||The [format](https://vaadin.com/api/com/vaadin/ui/DateField.html#setDateFormat%28java.lang.String%29) of the date field.|
|not-before|String|false||Constrains the date field to accept only dates, that are after not-before date. The date format should match format attribute. One can use **current** string literal to use current date.|
|not-after|String|false||Constrains the date field to accept only dates, that are before not-after date. The date format should match format attribute. One can use **current** string literal to use current date.| 
|showMinutes|Boolean|false|false|If set to true the date field [resolution](https://vaadin.com/api/com/vaadin/ui/DateField.html#setResolution%28int%29) will be set to [minute resolution](https://vaadin.com/api/com/vaadin/ui/DateField.html#RESOLUTION_MIN).
|required|Boolean|false|false|If set to true the user will be required to enter a valid date.|

###### examples

```xml
<date caption="Birth date" format="yyyy-MM-dd" not-after="current" required="true"/>
```

<img src="http://i40.tinypic.com/125qtxd.png"/>


### input
Form element used to enter short text from keyboard. It is based on Vaadin [TextField](https://vaadin.com/api/com/vaadin/ui/TextField.html) component.

###### attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
|secret|Boolean|false|false|If set to true the element will be created using [PasswordField](https://vaadin.com/api/com/vaadin/ui/PasswordField.html), making it suitable for confidential data.|
|maxLength|Integer|false||Allows to limit the maximum number of characters user can type into the element.|
|regexp|String|Required if errorKey attribute was used||Its value will be used to compile java regular expression and perform check on user input. XML special characters are unescaped.|
|prompt|String|false||Allows to display textual prompt when the field would otherwise be empty, to prompt the user for input.|
|errorKey|String|Required if regexp attribute was used||Its value will be used to show error notification if regular expression in regexp attribute is not matching user input.|
|baseText|String|false||Allows to set default value of field, shown upon first display of element.|
|requrired|Boolean|false|false|If set to true the user will be required to enter text.|

###### examples

```xml
<input caption="First name" bind="first_name" width="100%" required="true" 
       prompt="Please enter Your first name"/>
<input caption="Last name" bind="last_name" width="100%" required="true"/>
```

<img src="http://i43.tinypic.com/28sa8g4.png" alt="Input form elements. First name input with additional prompt. "/>


### label
Form element used to display non-editable text. It is based on Vaadin [Label](https://vaadin.com/api/com/vaadin/ui/Label.html) component.

###### attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
|mode|Integer|false||Used to switch Label [content mode](https://vaadin.com/api/com/vaadin/ui/Label.html#setContentMode%28int%29).|
|text|String|true||The displayed text of the label. XML special characters are unescaped.|

###### examples

```xml
<label text="This is the text"/>
```

<img src="http://i39.tinypic.com/20p8rau.jpg" alt="Label form element example"/>


### link 
Form element used to display simple textual link to other resource. It is based on Vaadin [Link](https://vaadin.com/api/com/vaadin/ui/Link.html) component. 

###### attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
|url|String|true||Target location of the link in URL format.|

###### examples

```xml
<link caption="Aperte Workflow Homepage" url="http://www.aperteworkflow.org"/>
```

<img src="http://i39.tinypic.com/ix7gqr.png"/>


### script
Form element used to embed scripting into the page. 

###### attributes
|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
|lang|String|false|||
|script|String|false|||


### select
Form element used to select a single item out of predefined set of items. It is based on Vaadin [Select](https://vaadin.com/api/com/vaadin/ui/Select.html) component.

###### elements

|**Element name**|**Type**|**Required**|**Default value**|**Description**|
|:---------------|:-------|:-----------|:----------------|:--------------|
|values|Item|true||List of item form elements inside this select.|
|script|Script|false||Not supported yet.|

###### attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
|defaultSelect|Integer|false||If set its value will be evaluated as index inside the values list, which allows to select the default value on the displayed list.|
|required|Boolean|false|false|If set to true the user will be required to make a valid selection.|

###### examples

```xml
<select caption="Preferred size of coffee" required="true" bind="coffee_size">
    <item key="1" value="Small" />
    <item key="2" value="Medium" />
    <item key="5" value="Huge" />
</select>
```

<img src="http://i40.tinypic.com/2sb8le9.png" alt="Select form element example"/>

### item
Single item inside select form element values list.  

###### attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
|key|String|false||key is used to distinguish current selection|
|value|String|false||value is a text presented in the user interface|

###### examples

```xml
<select caption="Preferred size of coffee" required="true" bind="coffee_size">
    <item key="1" value="Small" />
    <item key="2" value="Medium" />
    <item key="5" value="Huge" />
</select>
```

<img src="http://i40.tinypic.com/2sb8le9.png" alt="Select form element example"/>

### text
Form element used to enter multi-line text from keyboard.

###### attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
|rich|Boolean|false|false|If set to true element is going to be constructed with [RichTextArea](https://vaadin.com/api/com/vaadin/ui/RichTextArea.html) and support rich text editing.|
|limit|Integer|false||Allows to limit the maximum number of characters user can type into the element.|
|visibleLines|Integer|false||Allows to limit the number of text area rows.|
|required|Boolean|false|false|If set to true the user will be required to enter text.|

###### examples

```xml
<text caption="Few words about you" bind="info" width="100%" required="true"/>
```

<img src="http://i40.tinypic.com/hrwhzm.png" alt="Text are form element"/>


### upload
Form element used to handle file uploading. Finished uploads will be stored as process attachments inside **pt_process_instance_attch** table.

###### attributes
none

###### examples

```xml
<upload/>
```

<img src="http://i40.tinypic.com/20u1g07.png" alt="Upload form element example"/>
