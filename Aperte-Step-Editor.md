Aperte Step Editor is part of the [[Aperte Workflow Modeler Editor window]], focused on providing functionality to design the graphical user interface with widgets and use deployed automatic process steps. Because the editor must be applied to existing process step, it's only available from the element shortcut menu. The editor presence is indicated by the Aperte Workflow logo, usually on the bottom of the element.

Aperte Step Editor is tightly integrated with rest of the Aperte Workflow infrastructure. A working Aperte Workflow installation must be accessible via HTTP to the step editor, otherwise it won't function. Although this introduces certain restrictions, it allows the editor to browse all the widgets and automatic steps deployed as OSGi bundles.


## Supported diagram elements

## Human task

Aperte Step Editor can be invoked on any human task. That kind of task is distinguished by person silhouette in the top left corner and _Tasktype_ attribute set to _USER_.

[[/images/modeler/screenshots/modeler-aperte-editor-human.png|alt=Accessing the Aperte Step Editor on the human task element|frame|align=center]]


Upon accessing the Aperte Step Editor on a human task a new popup window is opened. The window is split into two main parts:

* Attribute editor (left)
* Widget browser (right)

[[/images/modeler/screenshots/modeler-aperte-editor-popup-user.png|alt=Aperte Step Editor for the human task element|frame|align=center]]


## Automatic task

Aperte Step Editor can be invoked on Task with _Tasktype_ attribute set to _USER_.

[[/images/modeler/screenshots/modeler-aperte-editor-automatic.png|alt=Accessing the Aperte Step Editor on the automatic task element|frame|align=center]]
