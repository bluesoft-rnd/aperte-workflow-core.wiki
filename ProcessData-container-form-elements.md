Container form elements are part of [[ProcessData widget]] used to group other form elements into more organized aggregations. Usually each of provided container elements is based on one of concrete implementation of Vaadin [ComponentContainer](https://vaadin.com/api/com/vaadin/ui/ComponentContainer.html) interface.


## Common attributes
All container form elements support two attributes in addition to [[common attributes|ProcessData Common Form Element Attributes]].

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| spacing | Boolean | False | False | If set to true, the container will provide additional [spacing](https://vaadin.com/api/com/vaadin/ui/Layout.SpacingHandler.html#setSpacing%28boolean%29) between children elements. |
| widgets | Any Form Element | False |- | List of form elements that are contained by this container. Any other form element can be used here, regardless of its nature or nesting. |

## List of elements

### align
Form element allowing to explicitly define alignment of its children elements. Its usage is constrained by the outer container. The outer container must implement [Layout.AlignmentHandler](https://vaadin.com/api/com/vaadin/ui/Layout.AlignmentHandler.html) interface, otherwise this element will have no visible effect. 

###### attributes 
|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| pos | String | True |- | Allows to set children element alignment. Possible values are: _left-top_, _left-middle_, _left-bottom_, _center-top_, _center-middle_, _center-bottom_, _right-top_, _right-middle_, _right-bottom_. |


### grid
Form element used for grouping other elements into grid structure with predefined number of rows and columns. 

###### attributes
|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| cols | Integer | False |- | Value representing the number of columns inside grid |
| rows | Integer | True |- | Value representing the number of rows inside grid |


### form 
Form element used for grouping other elements into [FormLayout](https://vaadin.com/api/com/vaadin/ui/FormLayout.html).

###### attributes
This form element has no additional attributes.


### hl
Form element used for grouping other elements into horizontal structure.

###### attributes
This form element has no additional attributes.


### vl
Form element used for grouping other elements into vertical structure.

###### attributes
This form element has no additional attributes.