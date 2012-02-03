Sequence flow is an element on the process diagram, used to connect two other elements to provide a transition between them. It is represented by a full line with an arrow at one end to indicate its direction.


## Attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| Name | String | True |- | The name of this element. |
| Button type | Enum | False |- | The type of the button associated with this transition. The button is going to be rendered in the USER step from which this transition is starting. |
| Condition expression | String | False |- | If the transition is starting in the [[Decision activity]], this attribute serves as logical value to be evaluated. |
| Description | String | False |- | The additional description for this element. |