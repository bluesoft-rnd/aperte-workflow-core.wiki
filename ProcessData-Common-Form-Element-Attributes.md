Each of form elements can use following attributes. By default all of them are optional, some form elements may change this and decide to require their particular subset. When in doubt, always check the concrete form element to make sure what is actually needed. 


### Workflow attributes
|**Attribute name**|**Type**|**Required**|**Default value**|**Role**|
|:-----------------|:-------|:-----------|:----------------|:-------|
|attributeClass|String|false||Full name of implementation class that stores process attributes.|
|bind|String|true|Name of the process value that will be binded to the element.|


### Dictionary attributes
|**Attribute name**|**Type**|**Required**|**Default value**|**Role**|
|:-----------------|:-------|:-----------|:----------------|:-------|
|dict|String|false||Value that represents the _dictionaryId_ for the process dictionary.|
|provider|String|false||Value that represents the _providerId_ for the process dictionary.|


### UI attributes
|**Attribute name**|**Type**|**Required**|**Default value**|**Role**|
|:-----------------|:-------|:-----------|:----------------|:-------|
|caption|String|false||Value that will be used as [component caption](https://vaadin.com/api/com/vaadin/ui/Component.html#setCaption%28java.lang.String%29 component caption).|
|readonly|Boolean|false|false|If set to true, the component will be displayed as read only.
|style|String|false||Value that will be added as [component style name](https://vaadin.com/api/com/vaadin/ui/Component.html#setReadOnly%28boolean%29). The component style name is rendered as HTML class name.| 


### Size attributes
|**Attribute name**|**Type**|**Required**|**Default value**|**Role**|
|:-----------------|:-------|:-----------|:----------------|:-------|
|fullSize|Boolean|false|false|If set to true, the component size will be changed to [100%x100%](https://vaadin.com/api/com/vaadin/terminal/Sizeable.html#setSizeFull%28%29).|
|height|String|false||Value that will be used as [component heiht](https://vaadin.com/api/com/vaadin/terminal/Sizeable.html#setHeight%28java.lang.String%29).|
|undefinedSize|Boolean|false|false|If set to true, any previous size settings on the component are going to be cleared.|
|width|String|false||Value that will be used as [component width](https://vaadin.com/api/com/vaadin/terminal/Sizeable.html#setWidth%28java.lang.String%29).
