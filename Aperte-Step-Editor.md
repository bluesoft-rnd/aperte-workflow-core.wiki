Aperte Step Editor is part of the [[Aperte Workflow Modeler Editor window]], focused on providing functionality to design the graphical user interface using widgets and configure automatic process steps. 

Aperte Step Editor is tightly integrated with Aperte Workflow runtime infrastructure. It requires a fully working and running Aperte Workflow installation to be accessible via HTTP to the step editor. Otherwise, the editor won't function. Although this may introduce certain restrictions, it allows the editor to browse all the widgets and automated steps deployed as OSGi bundles.

# Accessing Aperte Step Editor

Because the editor has to be applied to existing process step, it's only available from the element shortcut menu. The editor presence is indicated by the Aperte Workflow logo, usually on the bottom of the element.

# Human task

Aperte Step Editor can be invoked on any task node. This operation is shown below:
[[/images/modeler/step-editor/editor-human.png|alt=Accessing the Aperte Step Editor on the human task element|frame|align=center]]

Upon accessing the Aperte Step Editor on a task a new popup window is opened. The window is split into three tabs:

* User Interface Definition
* Assignment
* Permissions

Tabs are described in subsequent sections.

## User Interface Definition

This tab is used to create user interface, consisting of hierarchy of widgets. User is able to drag and drop available widgets and configure them to create a desired hierarchy tree. 
Widgets are provided as plugins, so for detailed description please refer to plugins documentation on this [[wiki | home]].

Image below shows User Interface Definition tab's overview.

[[/images/modeler/step-editor/step editor.png|alt=Editor popup window for human task: User Interface|frame|align=center]]


## Assignment

Assignment tab provides means to edit step assignment attributes, which are not directly represented in the Aperte Workflow Modeler Editor window. 

[[/images/modeler/step-editor/step editor assignment.png|alt=Editor popup window for human task: Assignment|frame|align=center]]

## Permissions

This tab allows to configure access to the task, for example *Search* permission allows process instances in this task to be found by users with specified roles. 

[[/images/modeler/step-editor/step editor permissions.png|alt=Editor popup window for human task: Assignment|frame|align=center]]


# Automated step

Aperte Step Editor can be invoked on any automatic step. This operation is shown below:
[[/images/modeler/step-editor/editor-automatic.png|alt=Accessing the Aperte Step Editor on the automatic step element|frame|align=center]]

Upon accessing the Aperte Step Editor on an automatic step a new popup window is opened. The window allows to edit step attributes that are not directly represented in the Aperte Workflow Modeler Editor window. These additional attributes are then stored inside _Aperte Configuration_ attribute. 

[[/images/modeler/step-editor/step editor auto.png|alt=Editor popup window for automatic step|frame|align=center]]
