End event is a visual symbol used on the [process flow diagram](Aperte Modeler process diagram) to mark the exit point in business process. Upon reaching that kind of event, process result is returned. On the diagram end event is represented by circle with thick borders.


## General rules

No outgoing sequence flow is allowed from that type of event.


## Types of end events

### None (Untyped)

Currently [[Aperte Modeler]] supports only _none_ process end event. _None_ end event means that the returned value is not distinguished by the Aperte Workflow engine and its interpretation is yet to be decided.

<center>
[[/images/modeler/constructs/end.png]]
</center>


## Attributes

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| Name | String | True | | The name of this element. |
| Description | String | False | | The additional description for this element. |