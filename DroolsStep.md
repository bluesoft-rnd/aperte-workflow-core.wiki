This step implementation is part of [[Drools Step plugin]]. It provides means to invoke a predefined [Drools](http://www.jboss.org/drools) rule. During rule evaluation process instance object and all of it's attributes are available as rule facts. The result is stored in _result_ process variable.


## Parameters

|**Parameter name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| ruleUrl | String | True | | Resource path of the drools rule _.drl_ source file. If the path is not absolute, it is going to be prepended with _drools.rules.baseurl_ setting from _pt_setting_ table. |


## Example

```xml

```