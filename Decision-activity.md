Decision activity is a visual, diamond shaped, symbol used in [process flow diagram](Aperte Modeler process diagram) to influence business process sequence flow. A decision has multiple outgoing transitions and when an execution arrives in a decision activity, an automatic evaluation will decide which outgoing transition is taken. 


## General rules

* Conditions are defined on the outgoing transitions.
* Conditions are evaluated in the order they are declared.
* If no transition condition evaluates to _true_, then first transition with no defined condition will be selected.


## Attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| Name | String | True | | The name of this element. |
| Description | String | False | | The additional description for this element. |


## Aperte Modeler examples

### Working with transition conditions

1. Select the desired sequence flow coming out of the decision activity by left clicking it.
2. Open the _Attributes_ palette on the right side of editor.
3. Under the _More attributes_ section, click the value of the _Condition expression_ attribute.
4. Enter the condition to be evaluated.

[[/images/modeler/constructs/decision-condition.png|frame|align=center|alt=Entering transition condition]]