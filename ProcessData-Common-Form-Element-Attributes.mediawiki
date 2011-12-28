Each of form elements can use following attributes. By default all of them are optional, some form elements may change this and decide to require their particular subset. When in doubt, always check the concrete form element to make sure what is actually needed. 



===== workflow =====
* '''attributeClass''' - string value, full name of implementation class that stores process attributes.
* '''bind''' - string value that represents process property name.

===== dictionary =====
* '''dict'''  - string value that represents the dictionaryId for the process dictionary. 
* '''provider''' - string value that represents the providerId for the process dictionary.

===== ui =====
* '''caption''' - string value that will be used as [https://vaadin.com/api/com/vaadin/ui/Component.html#setCaption%28java.lang.String%29 component caption].
* '''readonly''' - boolean value, if true the component will be displayed as [https://vaadin.com/api/com/vaadin/ui/Component.html#setReadOnly%28boolean%29 read only].
* '''style''' - string value that will be added as [https://vaadin.com/api/com/vaadin/ui/Component.html#setReadOnly%28boolean%29 component style name] that will be rendered as HTML class name. 

===== size =====
* '''fullSize''' - boolean value, if true the component size will be changed to [https://vaadin.com/api/com/vaadin/terminal/Sizeable.html#setSizeFull%28%29 100% x 100%].
* '''height''' - string value that will be used as [https://vaadin.com/api/com/vaadin/terminal/Sizeable.html#setHeight%28java.lang.String%29 component height].
* '''undefinedSize''' - boolean value, if true any size settings on the component are going to be [https://vaadin.com/api/com/vaadin/terminal/Sizeable.html#setSizeUndefined%28%29 cleared]. 
* '''width''' - string value that will be used as [https://vaadin.com/api/com/vaadin/terminal/Sizeable.html#setWidth%28java.lang.String%29 component width].

