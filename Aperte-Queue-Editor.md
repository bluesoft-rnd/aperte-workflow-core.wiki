Aperte Queue Editor is part of the [[Aperte Workflow Modeler Editor window]]. It's focused on providing functionality to edit queues used by the business process.

Aperte Queue Editor is tightly integrated with Aperte Workflow runtime infrastructure. This requires a fully working and running Aperte Workflow installation to be accessible via HTTP to the queue editor.


# Accessing Aperte Queue Editor

Aperte Queue Editor can be accessed from the diagram top menu, by clicking it's action button. This is shown below:
[[/images/modeler/queue-editor/editor-button.png|alt=Accessing the Aperte Queue Editor|frame|align=center]]


# Working with Aperte Queue Editor

Upon accessing the editor opens new popup window split into two main components:

* Queue definitions (left)
* Queue rights (right)

[[/images/modeler/queue-editor/editor-popup.png|alt=Aperte Queue Editor popup window|frame|align=center]]


## Queue definitions 

Queue definition component allows to add, edit and remove queues defined for the business process. Each queue can have multiple attributes. These attributes are then stored inside _Queue Configuration_ attribute in the root diagram element. 

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| Name | String | True | | Name of the queue |
| Description | String | True | | Description of the queue |


## Queue rights

Queue rights component provides a way to edit the roles and their privileges inside one particular queue. Each privilage definition can have multiple attributes. These attributes are then stored inside _Queue Configuration_ attribute in the root diagram element.


This component is not going to be visible until one selects the queue definition in the _Queue definitions_ component. 

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| Name | String | True | | Name of the queue |
| Description | String | True | | Description of the queue |


