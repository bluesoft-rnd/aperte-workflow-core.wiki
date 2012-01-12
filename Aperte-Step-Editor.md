Aperte Step Editor is part of the [[Aperte Workflow Modeler Editor window]], focused on providing functionality to design the graphical user interface with widgets and use deployed automatic process steps. Because the editor must be applied to existing process step, it's only available from the element shortcut menu. The editor presence is indicated by the Aperte Workflow logo, usually on the bottom of the element.

Aperte Step Editor is tightly integrated with Aperte Workflow runtime infrastructure. This requires a fully working and running Aperte Workflow installation to be accessible via HTTP to the step editor. Otherwise, the editor won't function. Although this may introduces certain restrictions, it allows the editor to browse all the widgets and automatic steps deployed as OSGi bundles.


# Human task

Aperte Step Editor can be invoked on any human task. This operation is shown below:
[[/images/modeler/screenshots/modeler-aperte-editor-human.png|alt=Accessing the Aperte Step Editor on the human task element|frame|align=center]]

Upon accessing the Aperte Step Editor on a human task a new popup window is opened. The window is split into three main components:

* Attribute editor (left)
* Widget browser (right)
* Step structure (bottom)

[[/images/modeler/screenshots/modeler-aperte-editor-popup-user.png|alt=Editor popup window for human task|frame|align=center]]


## Attribute editor

Attribute editor provides means to edit step attributes that are not directly represented in the Aperte Workflow Modeler Editor window. These additional attributes are then stored inside _Aperte Configuration_ attribute. 

|**Attribute name**|**Type**|**Required**|**Default value**|**Description**|
|:-----------------|:-------|:-----------|:----------------|:--------------|
| Step Name | String | True | | Name of the step |
| Commentary | String | False | | User commentary for the step |
| Assignee | String | False | | Allows to set value for _assignee_ property of [JPDL task](http://docs.jboss.org/jbpm/v4/userguide/html_single/#task) |
| Candidate groups | String | False | | Allows to set value for _candidate-group_ property of [JPDL task](http://docs.jboss.org/jbpm/v4/userguide/html_single/#task) |
| Swimlane | String | False | | Allows to set value for _swimlane_ property of [JPDL task](http://docs.jboss.org/jbpm/v4/userguide/html_single/#task) |
| Step structure | 


## Widget browser

Widget browser allows to browse installed Aperte Workflow widgets. Those widgets are displayed in tree structure, grouped by the bundle package that provides them. Widgets can be dragged into Step structure view. 


## Step structure

Step structure allows to visualize hierarchical widget structure inside the step. It also provides a simple interface for editing widget attributes. This is demonstrated below:

[[/images/modeler/screenshots/modeler-aperte-editor-step-structure.png|alt=Step structure displaying the LiferayUserData wiget parameters|frame|align=center]]


# Automatic step

Aperte Step Editor can be invoked on any automatic step. This operation is shown below:
[[/images/modeler/screenshots/modeler-aperte-editor-automatic.png|alt=Accessing the Aperte Step Editor on the automatic step element|frame|align=center]]

Upon accessing the Aperte Step Editor on an automatic step a new popup window is opened. The window allows to edit step attributes that are not directly represented in the Aperte Workflow Modeler Editor window. These additional attributes are then stored inside _Aperte Configuration_ attribute. 

[[/images/modeler/screenshots/modeler-aperte-editor-popup-automatic.png|alt=Editor popup window for automatic step|frame|align=center]]
