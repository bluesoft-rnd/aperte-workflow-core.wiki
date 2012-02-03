Aperte Action Editor is a part of the Aperte Workflow Modeler Editor window, designed to configure action parameters.

# Accesing Action Editor

In order to open editor's window, select an arrow representing the action and click on Aperte Workflow logo, which appears below.

[[/images/modeler/action-editor/editor-button.png|frame|align=center|alt=Accessing the Aperte Action Editor]]

# Action Editor window overview

Figure below presents sample Action Editor appearance:

[[/images/modeler/action-editor/action editor.png|frame|align=center|alt=Aperte Action Editor]] 

Select element at the top corner of the window allows to select action mode.
Besides default button, allowing to change process instance status, action in Aperte Workflow supports also the *Comment* mode. In this mode, before proceeding with an action, user has to enter a comment. 

In both modes, the action has a few attributes:

| **Parameter** | **Description** |
|:--|--:|
| Description | Tooltip text for button used to perform an action |
| Label | Action button's caption |
| Priority | Button's display priority. Compared to other possible actions priorities decides on action button's position |
| Auto hide | Boolean - if true, automatically hides step window if the action was already performed |
| Skip saving | Boolean - if true, step form's data won't be saved before performing the action |

Only *Priority* attribute is required.