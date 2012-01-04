Setup Deadline Step implementation allows to set deadlines as process instance attributes

## Attributes

|**Attribute**|**Type**|**Required**|**Default value**|**Role**|
|:------------|:-------|:-----------|:----------------|:-------|
| taskName | String | False | _all outgoing process transition names_ | Comma separated list of task names that should have their deadlines set. | 
| templateName | String | False | deadlineEmailTemplate | The name of the template that is going to be rendered. |
| unit | String | False | day | Time unit symbol used to evaluate the deadline. Allowed values are _day_ or _min_. |
| value | String | False | | Numeric value used to evaluate the deadline. Only integer values are supported. |


## Dates

The step implementation uses several dates to create the deadline. Date value is resolved from step parameters defined in process definition 

1. If parameter name matches the date name then parameter value is used.
2. Otherwise, if parameter with name _${dateName}Attribute_ is found, then the date value is going to be obtained from process instance runtime attributes. The parameter value is going to be resolved as attribute name and property using the standard property notation, e.g. _myStringAttribute.lentgh_. If parameter value does not contain any property than by default _value_ property is going to be used.

Please note, that no date parsing is performed, so all parameters and attributes used should be assignable to [Date](http://docs.oracle.com/javase/6/docs/api/java/util/Date.html) reference.

|**Date name**|**Required**|**Default value**|**Role**|
|:------------|:-----------|:----------------|:-------|
| baseDate | False | _current date_ | This date is used as starting point from calculating the dueDate.
| dueDate | False | _calucated_ | The date of the deadline. If it's not specified it's going to be calculated using the baseDate and step attributes. |





