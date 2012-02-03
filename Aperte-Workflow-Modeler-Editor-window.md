The editor window provides the main modeling tool for the [[Aperte Workflow Modeler]].


## Core functionality overview

The editor window is split into four main functional areas: 

* the action menu (top)
* the shape repository (left),
* the drawing canvas (center),
* the attributes palette (right). 

All of those areas are visible below:
[[/images/modeler/screenshots/modeler-editor-window.png|alt=The editor window|frame|align=center]]


## Adding elements from the shape repository

Shape repository serves as primary way for adding new symbols to the diagram.

1. Left click on the particular element in the shape repository. While keeping the mouse button pressed drag the new element to desired position.
[[/images/modeler/screenshots/modeler-editor-adding-from-shape-repository.png|alt=Dragging the element from the shape repository|frame|align=center]]


## Adding the elements from the shortcut menu

Shortcut menu provides a slightly different approach for working with the process diagram elements.

1. Select the element on the diagram. The shortcut menu becomes visible around the edge of the element. 
2. Left click on the symbol representing desired new element. While keeping the mouse button pressed drag the new element to desired position.
[[/images/modeler/screenshots/modeler-editor-adding-from-shortcut-menu.png|alt=Dragging the element from the shorcut menu|frame|align=center]]


## Editing the element attributes
Each of the elements provides additional configuration attributes that are not visible directly on the diagram. Some of them can influence the way element is displayed, while other are important only to the process execution engine.  

1. To access element attributes open the palette on the right side of the editor window.
[[/images/modeler/screenshots/modeler-editor-opening-the-attributes.png|alt=Opening the attributes menu|frame|align=center]]
2. Depending on the current element selection the content of the attribute palette may vary. If no element is selected, then the palette will show attributes related to the whole process diagram. Below one can see how the palette looks for the task element:
[[/images/modeler/screenshots/modeler-task-main-attributes.png|alt=Task element attributes|frame|align=center]]


## Further lecture

Aperte Workflow Modeler is based on Signavio Core Components library. Although the editor is intuitive, you may want to read more detailed instructions on how to work with its advanced functionalities, which are available the official [Signavio Process Editor User Guide](https://editor.signavio.com/help/en/adding_modeling_elements.htm).


## Aperte Workflow runtime editors 

In the modeler editor window one can access additional, smaller editors, provided by the Aperte Workflow runtime.


#### Aperte Action Editor

Aperte Action Editor is available from the shortcut menu on the process diagram emenets that support it. The editor is indicated by the Aperte Workflow circular logo, usually on the bottom of the element. 

For more information visit the [[main article|Aperte Action Editor]].

#### Aperte Step Editor

Aperte Step Editor is available from the shortcut menu on the process diagram elements that support it. The editor is indicated by the Aperte Workflow circular logo, usually on the bottom of the element. 

For more information visit the [[main article|Aperte Step Editor]].

#### Aperte Process Editor

Aperte Process Editor is accessible from the diagram top bar menu. 

For more information visit the [[main artice|Aperte Process Editor]].


