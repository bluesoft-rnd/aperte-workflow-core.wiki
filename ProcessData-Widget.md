This widget allows user to submit new or edit existing process instance variable. Because those values can be evaluated as different types (date, text, selection), ProcessData widget requires more flexibility than standard widgets. That's why it aggregates smaller components, that we refer to as _Form Elements_, to render itself.


## Attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:----------:|:----------------|:--------------|
|caption|String|False||Allows to set the widget caption text.|
|widgetsDefinition|String|True||Contains XML definition of form elements that will be used to render the ProcessData widget fields. Form elements are described in ''Available form elements'' section on this page.|


## Permissions

|**Permission name**|**Description**|
|:------------------|:--------------|
| EDIT | Required to edit any form element inside this widget. Otherwise the form element is read only. |


## Available form elements

### Simple form elements 
See dedicated page [[ProcessData Simple Form Elements]].

### Container form elements
See dedicated page [[ProcessData Container Form Elements]].


## Example

<img src="http://i41.tinypic.com/2mcyrlk.png"/>